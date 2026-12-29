---
layout: post
title: "Mastering Data Handling in Apache Flink, Part 1: Time, State and Sources"
date: 2026-12-29
author: "Sidath Munasinghe"
keywords: "apache flink, apache flink tutorial, flink 2.2, stream processing, event time, watermarks, flink state, checkpoints, keyed state, kafka, java, sidath, munasinghe"
description: "Why is it so hard to count money in real time? Learn how Apache Flink solves it with event time, watermarks, keyed state and checkpoints, in plain Java."
URL: "/2026/12/29/Mastering-Data-Handling-in-Apache-Flink-Part-1/"
image: "/images/posts/Mastering-Data-Handling-in-Apache-Flink-Part-1/main-cover-image.jpg"
---

> **This is a two-part series.** You're reading Part 1. Next: [Part 2: Duplicates, Late Events and Failures](/2026/12/30/Mastering-Data-Handling-in-Apache-Flink-Part-2/)

The live dashboard says the store took $194.50 in the minute starting at 12:00. The next morning, finance adds up the same minute and gets $154.50.

Nothing crashed. Nobody touched the code. So where did the extra $40 come from?

Here's what the dashboard was reading:

```text
{"orderId":"ord_1","amount":40.00,"placedAt":"12:00:05"}
{"orderId":"ord_3","amount":15.50,"placedAt":"12:00:58"}
{"orderId":"ord_2","amount":99.00,"placedAt":"12:00:40"} ← out of order
{"orderId":"ord_1","amount":40.00,"placedAt":"12:00:05"} ← duplicate
{"orderId":"ord_4","amount":"N/A"}                       ← malformed
```

There's the $40: `ord_1` was sent twice and counted twice. And that's only one of the problems hiding in five lines of data.

This is the first of two posts on getting numbers like this right with Apache Flink. In this one, we'll look at why the problem is harder than it seems, and build up the ideas Flink uses to solve it. In [Part 2](/2026/12/30/Mastering-Data-Handling-in-Apache-Flink-Part-2/), we'll use them to fix every broken event above.

The code is Java on Flink 2.2. If you know roughly what a Kafka topic is, you're ready.

## The problem Flink solves

Finance had it easy. By morning all the data was in, so they could remove the duplicates, throw out the broken row and then add up. **A stream never gives you that moment, because it never ends.** You have to give an answer while events are still arriving.

So why not just write a small program that reads orders from Kafka and adds them up?

```java
for (ConsumerRecord<String, Order> record : consumer.poll(timeout)) {
  total = total.add(record.value().amount());
}
```

It's a fair question. It takes an afternoon, and it works in the demo. Then it meets real life:

- **The program restarts, and the total goes back to zero.** So you save it to a database after every order. Now it's slow. And if it crashes after saving the total but before recording its place in Kafka, it counts the last order twice.
- **An order arrives twice.** You have to remember every order you've seen, and that list has to survive a restart too.
- **An order arrives late.** It was placed at 12:00:58 but shows up at 12:01:03. If you go by the clock on the wall, it's counted in the wrong minute. If you go by the order's own time, when do you decide that 12:00 is finished?
- **One machine isn't enough.** You add a second one, and now the two copies of `ord_1` can land on different machines. Neither knows about the other.

You can solve each of these. But after a few months, the adding up is ten lines of your code, and the rest is about memory, time and recovery. You set out to build a revenue counter, and ended up building a stream processing engine.

**That engine is what Flink gives you.** You write the logic, and it takes care of the hard parts underneath:

| The hard part | What Flink gives you |
| --- | --- |
| Remembering things safely | **State**, a memory that's saved for you and restored after a crash |
| Knowing when a minute is over | **Event time** and **watermarks**, which go by when things happened, not when they arrived |
| Picking up where you left off | **Checkpoints**, which save your memory and your place in Kafka together |
| Using many machines | **Keys**, which send related events to the same place |

Those are the ideas this post explains, one at a time.

Flink isn't always the answer, though. If an hourly report is good enough, a scheduled query is much simpler. If each event can be handled by itself, with nothing to remember, a plain consumer or a Lambda function will do. Flink earns its place when the answer depends on **many events, over time, and has to be right while the data is still coming in**.

## The pipeline we'll build

To keep things concrete, we'll build one pipeline across both posts. Our online store wants two things: live revenue per country, and an alert when an order looks suspicious. It works with three sources of data:

- **`orders`**: published to Kafka by several services, so events can be duplicated and out of order.
- **`payments`**: payment confirmations, on their own Kafka topic and their own schedule.
- **`customers`**: a PostgreSQL table with each customer's tier and country. It isn't a stream, so the job looks customers up when it needs them.

![Orders and payments flowing through the Flink job to its four outputs, with customer details looked up in PostgreSQL](/images/posts/Mastering-Data-Handling-in-Apache-Flink-Part-1/pipeline.svg)

Two of the four outputs exist only for events that went wrong. Malformed records go to a dead-letter topic, and events that missed their window go to a late-events stream. Nothing disappears silently, which matters a lot when the numbers are money.

## How Flink runs your code

The code you write describes a graph: sources, transformations, sinks. It doesn't process anything until you call `execute()`, which hands the graph to the cluster. There, a **JobManager** coordinates the work and one or more **TaskManagers** do it ([architecture docs](https://nightlies.apache.org/flink/flink-docs-release-2.2/docs/concepts/flink-architecture/)).

Each step in the graph runs as several parallel copies called **subtasks**. With a parallelism of 4, four copies of the deduplication step run at once, probably on different machines.

That raises a question. If `ord_1` arrives twice and each copy lands on a different subtask, how would either one know it's a duplicate?

It wouldn't. That's what `keyBy` is for:

```java
KeyedStream<Order, String> byOrder = orders.keyBy(Order::orderId);
```

`keyBy` sends every event with the same key to the same subtask. Flink stores state the same way, partitioned by that key, so everything it remembers about `ord_1` sits right next to the code handling `ord_1`. There are no locks and no shared database to call.

So choosing a key is a design decision: **it defines which events can see each other.** Our job changes key as the question changes:

| Question | Key |
| --- | --- |
| Have I seen this order before? | `orderId` |
| Is this customer behaving oddly? | `customerId` |
| How much did we sell in this country? | `country` |

Each change of key usually means sending events across the network, so it's worth doing only when the question really changes.

## Time and watermarks

An order is placed at 12:00:58 and reaches Flink at 12:01:03. Which minute does it belong to?

- **Processing time** says 12:01, because that's what the machine's clock read on arrival.
- **Event time** says 12:00, because that's when the customer clicked.

Processing time is simpler and adds no waiting. But its results depend on network delays, and on when you run the job. Replay yesterday's orders this afternoon and every one of them lands in this afternoon's revenue. For anything you'd put in a report, you want event time.

Event time has a catch, though. If events arrive out of order, when is it safe to say that 12:00 is finished?

### Watermarks: deciding when to stop waiting

Flink can't wait forever, so it needs a rule for when to stop. The usual rule is simple: **take the newest order time seen so far, and subtract a fixed margin.** The result is called the **watermark**.

With a margin of 10 seconds, seeing an order placed at 12:01:05 puts the watermark at 12:00:55. In effect, Flink is saying: "I believe I've now seen everything up to 12:00:55."

A window closes when the watermark reaches its end. So the 12:00 window doesn't close when the clock on the wall says 12:01. It closes when the *watermark* gets to 12:01:00.

Let's follow five orders, from top to bottom:

![Five orders arriving in turn, with the watermark after each one and whether the 12:00 window is open or closed](/images/posts/Mastering-Data-Handling-in-Apache-Flink-Part-1/watermark.svg)

- **B arrives, placed at 12:01:05.** We've seen an order from the next minute, but the watermark is only at 12:00:55. The 12:00 window stays open in case something is still on its way.
- **C is what we were waiting for.** It was placed before B but arrived after it. The window is still open, so C is counted. The watermark doesn't move, because C isn't the newest order.
- **D closes the window.** It moves the watermark to 12:01:02, which is past 12:01:00. Flink adds up A and C and sends out the result.
- **E is too late.** It belongs to the 12:00 window, but that result has already gone out. By default, Flink drops E without an error. We'll give orders like E a second chance in Part 2.

C and E were both out of order. The difference is that C arrived within the 10-second margin and E didn't. **That's what "late" means here: the watermark reached the end of the window before the order did.**

In code, the margin and the time field are the only two things you provide:

```java
WatermarkStrategy<Order> orderTime = WatermarkStrategy
    .<Order>forBoundedOutOfOrderness(Duration.ofSeconds(10))
    .withTimestampAssigner((order, kafkaTimestamp) ->
        order.placedAt().toEpochMilli());
```

`forBoundedOutOfOrderness` sets the margin. `withTimestampAssigner` tells Flink where to find the order time. Leave that out and you'd get the timestamp Kafka attached to the record, which may not be when the order was placed.

Notice that only orders move the watermark. If they stop arriving, it stops too, and the last window stays open. We'll run into that again with quiet Kafka partitions.

### How big should the margin be?

Every second you add to the margin catches more stragglers and delays every result by another second. There's no universally right number, but there is a sensible way to find yours:

1. Measure the delay between `placedAt` and arrival on real traffic.
2. Choose a margin that covers the delay you normally see, rather than the worst you've ever seen.
3. Send whatever still misses it down a separate path for late events.

Step 3 is what makes step 2 safe. If one mobile app comes back online after three hours, you don't want every revenue figure to run three hours behind just in case.

Watch out for timestamps from the future as well. This strategy follows the *highest* timestamp it has seen, so one order stamped 2030 drags the watermark years ahead, and every normal order after it counts as late. So check timestamps before you trust them. We'll do that in Part 2.

## Connecting the sources

Our pipeline reads two streams from Kafka, `orders` and `payments`. We'll start with `orders` alone, add `payments`, then see what happens when one of the inputs goes quiet. The `customers` table isn't a stream, so we'll leave it for Part 2.

### One source: who keeps your place?

Reading `orders` from Kafka takes a few lines:

```java
KafkaSource<Order> orderSource = KafkaSource.<Order>builder()
    .setBootstrapServers("kafka:9092")
    .setTopics("orders")
    .setGroupId("order-monitoring")
    .setStartingOffsets(OffsetsInitializer.earliest())
    .setValueOnlyDeserializer(new OrderDeserializer())
    .build();

DataStream<Order> orders =
    env.fromSource(orderSource, orderTime, "orders");
```

`OrderDeserializer` is our own small class that turns the JSON bytes of a Kafka record into an `Order` object. For now it assumes every record is valid, which will come back to bite us.

The last line passes in the `orderTime` watermark strategy from earlier. Giving it to the source, rather than adding it further down, lets Flink track time separately for each Kafka partition. That will matter in a moment.

The interesting question is what happens after a crash. An ordinary Kafka consumer picks up from the offsets it committed to the broker. Flink doesn't. It periodically takes a **checkpoint**, a consistent snapshot of the job's state *together with* its position in every partition, and recovery restores both.

They have to travel together. Suppose the job remembers having seen `ord_1`, but its offset rewinds to before `ord_1` arrived. The order would be read again and mistaken for a duplicate. With state and offsets from the same instant, that can't happen.

Flink does commit offsets to Kafka when a checkpoint completes, but only so your monitoring tools can show progress ([Kafka connector docs](https://nightlies.apache.org/flink/flink-docs-release-2.2/docs/connectors/datastream/kafka/)). So there's a trap here: start the job fresh, without a checkpoint or savepoint, and the code above ignores those offsets and reads from the earliest record again.

### Two sources: union or connect?

Flink has two basic ways to bring streams together:

| | `union` | `connect` |
| --- | --- | --- |
| **Event types** | All the same | Can be different |
| **What you get** | One merged stream | Two inputs that share state |
| **Use it when** | Web and mobile orders arrive on separate topics | One stream needs to know about the other |

The `payments` stream is read from its own topic with a second `KafkaSource`, set up just like the first. Orders and payments are different types, and we want to match them, so it's `connect`. Both sides are keyed by `orderId`, which brings an order and its payment to the same subtask:

```java
SingleOutputStreamOperator<PaidOrder> paidOrders = orders
    .keyBy(Order::orderId)
    .connect(payments.keyBy(Payment::orderId))
    .process(new MatchPayment());
```

A `SingleOutputStreamOperator` is just a `DataStream` with a few extra abilities, and we'll need one of them later.

`MatchPayment` is a class we write ourselves. You'd expect it to see the order first, then the payment. Don't count on it: these are separate topics with separate delays. So whichever one arrives first has to wait for the other.

To wait, it has to be remembered somewhere, and that's what Flink's **state** is for. We need two places to keep things:

- **`waitingOrder`** holds an order whose payment hasn't arrived yet.
- **`waitingPayment`** holds a payment whose order hasn't arrived yet.

Both are a `ValueState`, which stores a single value per key. Our key is `orderId`, so every order ID gets its own pair, and `ord_1` never sees what's waiting for `ord_2`.

You work with a `ValueState` through three methods:

- **`value()`** reads what's stored, or returns `null` if there's nothing there.
- **`update(...)`** stores a value, replacing any earlier one. So `waitingOrder.update(order)` means "remember this order until its payment arrives".
- **`clear()`** deletes it.

None of them asks which order ID you mean. Flink already knows, because it uses the key of the event being processed.

Here's the whole class:

```java
public class MatchPayment
    extends KeyedCoProcessFunction<String, Order, Payment, PaidOrder> {

  private ValueState<Order> waitingOrder;
  private ValueState<Payment> waitingPayment;

  @Override
  public void open(OpenContext ctx) {
    waitingOrder = getRuntimeContext().getState(
        new ValueStateDescriptor<>("order", Order.class));
    waitingPayment = getRuntimeContext().getState(
        new ValueStateDescriptor<>("payment", Payment.class));
  }

  // Flink calls this for every order
  @Override
  public void processElement1(Order order, Context ctx,
      Collector<PaidOrder> out) throws Exception {
    Payment payment = waitingPayment.value();
    if (payment == null) {
      waitingOrder.update(order);       // no payment yet, so wait
    } else {
      out.collect(new PaidOrder(order, payment));
      waitingPayment.clear();   // matched, so forget it
    }
  }

  // Flink calls this for every payment
  @Override
  public void processElement2(Payment payment, Context ctx,
      Collector<PaidOrder> out) throws Exception {
    Order order = waitingOrder.value();
    if (order == null) {
      waitingPayment.update(payment);   // no order yet, so wait
    } else {
      out.collect(new PaidOrder(order, payment));
      waitingOrder.clear();   // matched, so forget it
    }
  }
}
```

The class has three methods, and Flink calls all of them for you:

- **`open`** runs once per subtask, before any events arrive. It sets up the two pieces of state.
- **`processElement1`** runs for each event from the *first* stream. That's `orders`, because we wrote `orders.connect(payments)`.
- **`processElement2`** runs for each event from the *second* stream, `payments`.

The two `processElement` methods do the same thing from opposite sides: check whether the other half is already waiting. If it is, send out the pair. If not, store this half and wait.

Matching is the first step inside the fraud rules box in our diagram, because an order whose payment doesn't match is worth a look.

One loose end: an order that's never paid would wait in state forever. We'll deal with that in the section on state.

### The slowest input sets the clock

More inputs bring a problem that catches almost everyone once. **When an operator has several inputs, its event time is the lowest watermark among them.** That's the only safe choice, since the slowest one may still deliver something old.

It also means that one quiet input can stop time for everything:

![A quiet partition holding the 12:00 window open, and the same partition marked idle so the window can close](/images/posts/Mastering-Data-Handling-in-Apache-Flink-Part-1/slowest-input.svg)

I reproduced this with a three-partition topic and orders in only two of them. The 12:00 window never produced a result. There was no error, no restart and no warning, and the job status said `RUNNING` the whole time.

The fix is one line, telling Flink to stop waiting for an input that has gone quiet:

```java
orderTime.withIdleness(Duration.ofSeconds(30))
```

With that in place, the same data produced its result. It matters in more places than you might expect:

- **Partitions without traffic**, typically on a small topic or overnight.
- **Parallelism higher than the partition count.** The extra subtasks have nothing to read, and they don't mark themselves idle.
- **Streams that are naturally slow.** Imagine a `refunds` topic that gets a few events an hour. Connect it to `orders` without idleness and it will hold up every window after that point.

Don't set the timeout too low, though. If a partition is only slow and Flink moves on without it, its events may count as late when they do arrive. And if *every* input goes quiet, idleness won't help: no events means nothing to move the clock.

## State: what Flink remembers, and for how long

`waitingOrder` and `waitingPayment` were our first pieces of state. Both were a `ValueState`, but there are other kinds, and it helps to pick the one that fits:

| Kind | Holds, for each key | Example |
| --- | --- | --- |
| `ValueState` | One value | The order waiting for its payment |
| `ListState` | A list | A customer's orders in the last ten minutes |
| `MapState` | Keys and values | How many orders a customer placed per country |

You could keep a `Map` inside a `ValueState`, but with RocksDB, which we'll get to below, the whole map would be read and written on every change. `MapState` touches only the entry you need.

### Every piece of state needs an ending

State doesn't clean itself up. If you add state for each order, you also need to decide when it goes away. There are two ways to do that:

- **Time to live** (TTL) tells Flink to forget something after a set time. It happens quietly, so it suits data nobody will miss. We'll use it in Part 2.
- **A timer** calls your code at a time you choose. Use it when something should *happen* at the end.

That's what we need for the loose end in `MatchPayment`: orders that are never paid. After 30 minutes we want to stop waiting, and also raise an alert.

The alert needs its own way out, because the main output of `MatchPayment` is for matched pairs. Flink functions can have extra outputs for this, called **side outputs**. Each one is identified by an `OutputTag`. So we add a tag for the unpaid orders, and a limit on how long to wait:

```java
public static final OutputTag<Order> UNPAID =
    new OutputTag<>("unpaid") {};

private static final long MAX_WAIT = Duration.ofMinutes(30).toMillis();
```

Next, whenever `processElement1` stores an order, it also sets a timer:

```java
waitingOrder.update(order);       // no payment yet, so wait
ctx.timerService().registerEventTimeTimer(
    order.placedAt().toEpochMilli() + MAX_WAIT);
```

`processElement2` does the same with `paidAt`, so a payment without an order doesn't stay forever either. Then Flink calls `onTimer` when the time comes:

```java
@Override
public void onTimer(long timestamp, OnTimerContext ctx,
    Collector<PaidOrder> out) throws Exception {
  Order order = waitingOrder.value();
  if (order != null) {
    ctx.output(UNPAID, order);       // still unpaid, raise an alert
  }
  waitingOrder.clear();
  waitingPayment.clear();
}
```

If the payment did arrive, `waitingOrder` is already empty and the timer does nothing. If it didn't, the order goes out through the `UNPAID` side output. We read that with the same tag:

```java
DataStream<Order> unpaid =
    paidOrders.getSideOutput(MatchPayment.UNPAID);
```

This is the extra ability we needed from `SingleOutputStreamOperator`. The `unpaid` stream can now go to the alerts topic.

This is an event-time timer, so it goes off when the *watermark* reaches that time. That's what we want. If the job is down for an hour and then catches up, orders don't get reported as unpaid just because the job was late.

### Surviving a crash

All of this is only safe if Flink saves it, and **checkpoints are off by default**. Turning them on takes one line:

```java
env.enableCheckpointing(60_000);     // every 60 seconds
```

Now Flink saves all state, along with its position in Kafka, once a minute. After a crash it goes back to the last checkpoint and re-reads at most about a minute of events. A shorter interval means less to redo, but more work while running.

**Savepoints** are closely related, and easy to mix up with checkpoints:

| | Checkpoint | Savepoint |
| --- | --- | --- |
| **Who takes it** | Flink, automatically | You, on purpose |
| **What it's for** | Recovering from a crash | Deploying a new version of your job |
| **Who deletes it** | Flink | You |

To restore a savepoint, Flink has to match the saved state to the steps in your new code. By default, it does that with IDs generated from the shape of the job, so adding one step can break the match. Name the steps yourself and you avoid the problem:

```java
.process(new MatchPayment()).uid("match-payment")
```

Do this from day one. It's awkward to add once a job is running with state you care about.

### Where the state lives

The last choice is where Flink keeps state while the job runs:

| | HashMap (default) | RocksDB |
| --- | --- | --- |
| **Stored in** | Java memory | Local disk, with a memory cache |
| **Speed** | Faster | Slower, as every read and write converts to bytes |
| **Size limit** | Available memory | Available disk |
| **Checkpoints** | Full copy each time | Can save only what changed |

Start with the default if your state fits comfortably in memory. Move to RocksDB when it doesn't, or when you can't predict how big it'll get. It's a configuration change, not a code change, though a running job has to move across with a savepoint.

## So, is the dashboard right yet?

Let's take stock. Our job reads from Kafka, puts orders in the right minute even when they arrive out of order, matches them with payments and survives a crash. That's a lot more than the small program at the start could do.

So I added a simple total for each minute, which we'll build properly in Part 2, and ran the five events from the start of this post through it. One more order from the next minute followed, so that the 12:00 window could close.

Nothing came out. The job reached `ord_4`, the one with `"amount":"N/A"`, and crashed. Flink did its duty and restarted from the last checkpoint, which led straight back to `ord_4`. In the 16 seconds I left it running, it started five times and never produced a result.

Then I took that order out and tried again:

```text
12:00  194.50
```

There it is again, the same wrong number we started with. The out-of-order event is handled, but `ord_1` is still counted twice.

That's the lesson I'd take from this first half. **Flink gives you the tools to get the right answer, but it doesn't know what "right" means for your data.** It can't tell that two orders are the same one, or what to do with an amount of "N/A". That part is up to us.

### What to remember

- **Streams don't end,** so you have to decide when a result is ready. Watermarks are how Flink decides.
- **Keys decide which events can see each other.** Choose them by the question you're asking.
- **The slowest input sets the clock.** One quiet input can hold up everything.
- **State is Flink's memory.** Turn on checkpoints to keep it safe, and give every piece of it an ending.

In [Part 2](/2026/12/30/Mastering-Data-Handling-in-Apache-Flink-Part-2/), we'll get the dashboard to $154.50. We'll deal with the bad record and the duplicate, add each customer's country from a database, give late orders a second chance, and find out what "exactly-once" really promises.

**Next in the series:** [Part 2: Duplicates, Late Events and Failures](/2026/12/30/Mastering-Data-Handling-in-Apache-Flink-Part-2/)

### Further reading

- [Flink architecture](https://nightlies.apache.org/flink/flink-docs-release-2.2/docs/concepts/flink-architecture/)
- [Generating watermarks](https://nightlies.apache.org/flink/flink-docs-release-2.2/docs/dev/datastream/event-time/generating_watermarks/)
- [Kafka connector](https://nightlies.apache.org/flink/flink-docs-release-2.2/docs/connectors/datastream/kafka/)
- [Working with state](https://nightlies.apache.org/flink/flink-docs-release-2.2/docs/dev/datastream/fault-tolerance/state/)
- [Checkpoints and savepoints compared](https://nightlies.apache.org/flink/flink-docs-release-2.2/docs/ops/state/checkpoints_vs_savepoints/)
