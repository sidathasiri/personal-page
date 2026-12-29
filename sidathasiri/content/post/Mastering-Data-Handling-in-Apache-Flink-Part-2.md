---
layout: post
title: "Mastering Data Handling in Apache Flink, Part 2: Duplicates, Late Events and Failures"
date: 2026-12-30T00:00:00+05:30
author: "Sidath Munasinghe"
keywords: "apache flink, flink 2.2, stream processing, flink deduplication, allowed lateness, dead letter queue, late events, async io, enrichment, exactly-once, kafka, java, sidath, munasinghe"
description: "Handle duplicates, late events, bad records and failures in one Apache Flink pipeline, with tested Java code and the trade-offs behind every choice."
URL: "/2026/12/30/Mastering-Data-Handling-in-Apache-Flink-Part-2/"
image: "/images/posts/Mastering-Data-Handling-in-Apache-Flink-Part-2/main-cover-image.jpg"
---

> **This is a two-part series.** You're reading Part 2. Start here if you missed it: [Part 1: Time, State and Sources](/2026/12/29/Mastering-Data-Handling-in-Apache-Flink-Part-1/)

In [Part 1](/2026/12/29/Mastering-Data-Handling-in-Apache-Flink-Part-1/), we left a dashboard showing the wrong number. It says the store took $194.50 in the minute starting at 12:00. Finance says $154.50, and finance is right.

These five orders are all it takes to get there:

```text
{"orderId":"ord_1","amount":40.00,"placedAt":"12:00:05"}
{"orderId":"ord_3","amount":15.50,"placedAt":"12:00:58"}
{"orderId":"ord_2","amount":99.00,"placedAt":"12:00:40"} ← out of order
{"orderId":"ord_1","amount":40.00,"placedAt":"12:00:05"} ← duplicate
{"orderId":"ord_4","amount":"N/A"}                       ← malformed
```

Our Flink job already copes with the out-of-order one. But the duplicate is still counted twice, and the malformed one puts the whole job in a restart loop. In this post we'll fix both, then handle the problems that come next: missing details, late orders, and results that get written twice.

Each section works the same way. We'll look at what goes wrong, why the obvious fix isn't enough, what Flink offers instead, and what it costs you.

## Where we left off

The job works out live revenue per country, and raises an alert when an order looks suspicious. `orders` and `payments` come from Kafka, and customer details are in a PostgreSQL table:

![Orders and payments flowing through the Flink job to its four outputs, with customer details looked up in PostgreSQL](/images/posts/Mastering-Data-Handling-in-Apache-Flink-Part-2/pipeline.svg)

If you haven't read Part 1, or it's been a while, these are the ideas we'll lean on:

- **Watermark**: Flink's estimate of how far along in time it is. It's the newest order time minus a margin, 10 seconds in our case. A window closes when the watermark reaches its end.
- **`keyBy`**: sends all events with the same key to the same **subtask**, one of the parallel copies of a step.
- **State**: what Flink remembers for each key, such as an order waiting for its payment.
- **Checkpoint**: a regular snapshot of all state, plus the job's position in Kafka. After a crash, Flink goes back to the last one.
- **Side output**: an extra output from a step, next to the main one. We used one for orders that were never paid.

We'll take the boxes in the diagram from left to right.

## Bad records: don't let one event stop the job

Here's the broken order again:

```json
{"orderId":"ord_4","amount":"N/A"}
```

The simplest deserializer throws an exception when it meets this. That fails the job, and Flink restarts it from the last checkpoint. The bad record is still in Kafka, so the job reads it again and fails again. **One bad record can keep the whole job in a restart loop.**

The quick fix is to catch the error and skip the record. The job survives, but now orders vanish and nobody knows. When the numbers are money, that's worse than crashing.

What we want is a third option: keep going, and put the bad record somewhere we can look at it. That needs two small steps.

**Step 1: the deserializer never throws.** Instead of returning an `Order`, it returns a wrapper that holds either a good order or a description of the problem:

```java
public record ParsedOrder(Order order, String raw, String problem) {}
```

For a good record, `problem` is `null`. For a bad one, `order` is `null`, and `raw` still has the original text.

```java
public class OrderDeserializer
    extends AbstractDeserializationSchema<ParsedOrder> {

  private static final ObjectMapper JSON = JsonMapper.builder()
      .addModule(new JavaTimeModule())     // lets Jackson read Instant
      .build();

  public OrderDeserializer() {
    super(ParsedOrder.class);
  }

  @Override
  public ParsedOrder deserialize(byte[] message) {
    String raw = message == null
        ? ""
        : new String(message, StandardCharsets.UTF_8);
    try {
      Order order = JSON.readValue(raw, Order.class);
      String problem = findProblem(order);
      return problem == null
          ? new ParsedOrder(order, raw, null)
          : new ParsedOrder(null, raw, problem);
    } catch (JsonProcessingException e) {
      return new ParsedOrder(null, raw, "not a valid order");
    }
  }

  private static String findProblem(Order order) {
    if (order == null || order.orderId() == null
        || order.customerId() == null || order.amount() == null
        || order.placedAt() == null) {
      return "missing field";
    }
    if (order.placedAt().isAfter(Instant.now().plusSeconds(300))) {
      return "placed in the future";
    }
    return null;
  }
}
```

`findProblem` covers records that are valid JSON but still make no sense. It also rejects orders from the future. In Part 1 we saw that a single order stamped 2030 would drag the watermark years ahead, so it has to be stopped here, before Flink sees its time.

The source now produces `ParsedOrder` objects, so the watermark strategy from Part 1 has to change with it. A bad record has no order time we can trust, so we give it the lowest possible timestamp:

```java
WatermarkStrategy<ParsedOrder> orderTime = WatermarkStrategy
    .<ParsedOrder>forBoundedOutOfOrderness(Duration.ofSeconds(10))
    .withTimestampAssigner((parsed, kafkaTimestamp) ->
        parsed.order() == null
            ? Long.MIN_VALUE               // never moves the watermark
            : parsed.order().placedAt().toEpochMilli())
    .withIdleness(Duration.ofSeconds(30));
```

Apart from the type, the `KafkaSource` stays the same. We'll call the stream it produces `parsedOrders`.

**Step 2: split the stream.** Good orders carry on as normal, and bad ones leave through a side output, which is identified by an `OutputTag`:

```java
public class SplitOrders extends ProcessFunction<ParsedOrder, Order> {

  public static final OutputTag<String> BAD_ORDERS =
      new OutputTag<>("bad-orders") {};

  @Override
  public void processElement(ParsedOrder parsed, Context ctx,
      Collector<Order> out) {
    if (parsed.problem() == null) {
      out.collect(parsed.order());         // the normal path
    } else {
      ctx.output(BAD_ORDERS,               // the side path
          parsed.problem() + ": " + parsed.raw());
    }
  }
}
```

A side output has to be read explicitly, using the same tag. **If you forget, the bad records are dropped without a warning:**

```java
SingleOutputStreamOperator<Order> validOrders =
    parsedOrders.process(new SplitOrders());

DataStream<String> badOrders =
    validOrders.getSideOutput(SplitOrders.BAD_ORDERS);
```

From here on, the rest of the job only ever sees valid orders. The bad ones go to their own Kafka topic, usually called a **dead-letter topic**:

```java
KafkaSink<String> deadLetters = KafkaSink.<String>builder()
    .setBootstrapServers("kafka:9092")
    .setRecordSerializer(KafkaRecordSerializationSchema.builder()
        .setTopic("orders-dead-letter")
        .setValueSerializationSchema(new SimpleStringSchema())
        .build())
    .setDeliveryGuarantee(DeliveryGuarantee.AT_LEAST_ONCE)
    .build();

badOrders.sinkTo(deadLetters);
```

Don't skip the `setDeliveryGuarantee` line. The default is `NONE`, which means records can be lost.

Two things to keep in mind:

- **A dead-letter topic only helps if someone looks at it.** Set an alert on how fast it grows. One bad record is noise, but a thousand in a minute usually means someone changed a schema.
- **It's for bad data, not for bad days.** If the database is down, the orders themselves are fine. Retry those instead of sending them here.

## Duplicates: remembering what you've seen

`ord_1` arrived twice. This is usually nobody's bug. A service sends an order, the network drops the reply, and the service sends it again to be safe. Kafka now holds two perfectly valid copies.

The obvious fix is a `HashSet` of order IDs in your function. It works on your laptop, then causes three problems in production: it's empty after every restart, it never stops growing, and Flink doesn't know it exists, so it isn't saved in checkpoints.

**Keyed state** fixes all three. We key by `orderId`, so both copies reach the same subtask, and we keep one small flag for each order:

```java
public class RemoveDuplicates
    extends KeyedProcessFunction<String, Order, Order> {

  private ValueState<Boolean> seen;

  @Override
  public void open(OpenContext ctx) {
    ValueStateDescriptor<Boolean> descriptor =
        new ValueStateDescriptor<>("seen", Boolean.class);
    descriptor.enableTimeToLive(
        StateTtlConfig.newBuilder(Duration.ofDays(1)).build());
    seen = getRuntimeContext().getState(descriptor);
  }

  @Override
  public void processElement(Order order, Context ctx,
      Collector<Order> out) throws Exception {
    if (seen.value() == null) {      // first time for this order ID
      seen.update(true);
      out.collect(order);
    }
  }
}
```

`seen` is the flag. It's `null` the first time an order ID shows up, so we set it and pass the order on. The second time it's already set, so nothing comes out.

```java
DataStream<Order> orders = validOrders
    .keyBy(Order::orderId)
    .process(new RemoveDuplicates());
```

This is the `orders` stream the rest of the post works with. The first copy goes straight through, so removing duplicates doesn't add any waiting.

The line to think about is `enableTimeToLive`. **Time to live** (TTL) tells Flink to forget a flag one day after it was written. Without it, you'd remember every order the store has ever taken.

So how long should it be? Long enough to cover the longest gap you expect between two copies:

| | Short TTL (an hour) | Long TTL (a week) |
| --- | --- | --- |
| **State size** | Small | Large |
| **Catches quick retries** | Yes | Yes |
| **Catches someone resending yesterday's file** | No | Yes |

As a rough estimate, if each flag takes about 100 bytes, a million orders a day comes to around 100 MB for each day you remember. That's cheap, so I'd lean towards longer.

Two details can surprise you:

- **TTL follows the machine's clock, not event time.** If you replay a month of orders in an hour, nothing expires during that hour.
- **The key decides what counts as a duplicate.** Using `orderId` works because our topic has one event per order. If it also carried updates such as "shipped", they'd be thrown away as duplicates. In that case, use a unique event ID.

In Flink SQL, the same pattern is a [`ROW_NUMBER()` query](https://nightlies.apache.org/flink/flink-docs-release-2.2/docs/dev/table/sql/queries/deduplication/) that keeps the first row for each key.

## Enrichment: adding what the event doesn't know

Our orders say who bought something, but not where they live:

```json
{"orderId":"ord_2","customerId":"cus_7","amount":99.00}
```

We want revenue per *country*, and the country is in a `customers` table in the store's PostgreSQL database. So for each order, the job has to look up the customer and attach what it finds. That's **enrichment**.

We do this after removing bad records and duplicates, so we don't spend queries on orders we're about to throw away.

### The obvious way: a query inside `map()`

The first idea is usually to run the query for each order as it passes through:

```java
orders.map(order ->
    new EnrichedOrder(order, findCustomer(order.customerId())));
```

The result is correct, but it's slow. A subtask handles one event at a time, so while it waits for the database, every order behind it waits too. If a query takes 5 ms, one subtask can't get past 200 orders a second, however fast your machine is. Nearly all that time is spent doing nothing.

You could raise the parallelism, but then you're paying for more machines to do more waiting.

### Asking without waiting

Flink's answer is **async I/O**. The subtask sends a query and moves on to the next order without waiting for the reply:

![Blocking lookups run one after another, while async lookups overlap and finish much sooner](/images/posts/Mastering-Data-Handling-in-Apache-Flink-Part-2/async-lookup.svg)

There's a trap here that the [Flink docs](https://nightlies.apache.org/flink/flink-docs-release-2.2/docs/dev/datastream/operators/asyncio/) warn about. Flink doesn't make your code asynchronous. It calls your function for one order at a time, on a single thread, so if the function waits for the database, you're back to the slow version.

PostgreSQL's standard Java driver does wait. So we hand each query to a small group of our own threads, and let those do the waiting. If your database has a truly asynchronous client, as DynamoDB does, use that and skip the threads.

We'll also add a cache. Customers rarely move country, so there's no reason to ask the same question for every order they place.

Here's the first half of the class, which sets up three things:

- **`database`** is a pool of open connections, using the HikariCP library.
- **`dbThreads`** are the threads that wait for the database, one for each connection.
- **`cache`** remembers customers we've already looked up, using the Caffeine library.

```java
public class AddCustomer
    extends RichAsyncFunction<Order, EnrichedOrder> {

  private static final int CONNECTIONS = 10;

  private final String jdbcUrl;

  private transient HikariDataSource database;
  private transient ExecutorService dbThreads;
  private transient AsyncCache<String, Customer> cache;

  public AddCustomer(String jdbcUrl) {
    this.jdbcUrl = jdbcUrl;
  }

  // Flink calls this once per subtask, before the first order
  @Override
  public void open(OpenContext ctx) {
    HikariConfig config = new HikariConfig();
    config.setJdbcUrl(jdbcUrl);
    config.setMaximumPoolSize(CONNECTIONS);
    config.setConnectionTimeout(2_000);  // ms, the default is 30 s
    database = new HikariDataSource(config);

    dbThreads = Executors.newFixedThreadPool(CONNECTIONS);

    cache = Caffeine.newBuilder()
        .maximumSize(100_000)
        .expireAfterWrite(Duration.ofMinutes(10))
        .buildAsync();
  }
```

The second half does the work. `asyncInvoke` is the method Flink calls for each order, and `result` is how we hand back the answer when it's ready:

```java
  // Flink calls this for every order, so it must return quickly
  @Override
  public void asyncInvoke(Order order,
      ResultFuture<EnrichedOrder> result) {
    // Not in the cache? Run the query on one of our own threads
    cache.get(order.customerId(), (id, unused) ->
            CompletableFuture.supplyAsync(
                () -> findCustomer(id), dbThreads))
        .whenComplete((customer, error) -> {
          if (error != null) {
            result.completeExceptionally(error);
          } else {
            Customer found = customer != null
                ? customer
                : new Customer(order.customerId(),
                    "unknown", "unknown");
            result.complete(
                List.of(new EnrichedOrder(order, found)));
          }
        });
  }

  private Customer findCustomer(String id) {
    String sql = "SELECT tier, country FROM customers WHERE id = ?";
    try (Connection connection = database.getConnection();
         PreparedStatement query = connection.prepareStatement(sql)) {
      query.setQueryTimeout(2);          // seconds
      query.setString(1, id);
      try (ResultSet row = query.executeQuery()) {
        return row.next()
            ? new Customer(id, row.getString(1), row.getString(2))
            : null;                      // no such customer
      }
    } catch (SQLException e) {
      throw new IllegalStateException("Lookup failed for " + id, e);
    }
  }

  @Override
  public void close() {
    if (dbThreads != null) dbThreads.shutdownNow();
    if (database != null) database.close();
  }
}
```

`asyncInvoke` returns right away. The code inside `whenComplete` runs later, once the customer has been found, isn't there, or the query has failed.

Now we plug it into the pipeline:

```java
AsyncRetryStrategy<EnrichedOrder> retry =
    new AsyncRetryStrategies
        .FixedDelayRetryStrategyBuilder<EnrichedOrder>(3, 500)
        .ifException(RetryPredicates.HAS_EXCEPTION_PREDICATE)
        .build();

DataStream<EnrichedOrder> enriched =
    AsyncDataStream.unorderedWaitWithRetry(
        orders.keyBy(Order::customerId),
        new AddCustomer(jdbcUrl),
        10, TimeUnit.SECONDS,   // total time allowed per order
        100,                    // orders waiting at once, per subtask
        retry);                 // retry 3 times, 500 ms apart
```

Each of those choices has a reason:

- **`keyBy(Order::customerId)`** sends all of a customer's orders to the same subtask. Each customer is then cached in one place, instead of once in every subtask.
- **`unorderedWait...`** passes each order on as soon as its answer arrives. `orderedWait...` keeps the original order, but then one slow query holds up everything behind it. Our windows go by event time, so they don't need it.
- **The limit of 100** protects your job's memory. When it's reached, Flink stops reading more orders until some finish.

Does it make a difference? I ran 1,000 orders through one subtask, with each query slowed down to 20 ms on purpose:

| Version | Time | Queries |
| --- | --- | --- |
| Query inside `map()` | 22 s | 1,000 |
| Async, every customer different | 3 s | 1,000 |
| Async with cache, 50 customers | 1 s | 50 |

Treat those as an illustration from my laptop, not a benchmark. The pattern is what matters: overlapping the waits helps a lot, and not asking at all helps even more.

You may be wondering why the cache isn't kept in Flink state. It can't be: Flink doesn't support keyed state inside an async function. So this cache lives in ordinary memory and starts empty after a restart. That's fine, because the database still has the real data.

### When the lookup goes wrong

The job now depends on another system, so we have to decide what happens when that system lets us down. There are three cases, and they need different answers.

**The customer isn't there.** Maybe the row hasn't been written yet. We don't drop the order, because the money is real. We label it `unknown`, and the total still adds up. `unknown` also becomes a number you can watch: if it suddenly grows, something is wrong upstream. The cache doesn't store missing customers, so the next order checks again.

**The database is slow.** By default, a lookup that runs out of time fails the whole job and restarts it. Flink giving up doesn't cancel the query either, so it can keep a connection busy long after nobody wants the answer. That's why the query has its own, shorter timeout of 2 seconds.

A slow lookup won't make orders late, though. Watermarks don't overtake orders that are still waiting for an answer, so the window waits for them. You get a later result, not a wrong one.

**The database is down.** It's tempting to label these orders `unknown` as well, and keep going. I wouldn't. The customers do exist, and once a window has published its totals under `unknown`, those numbers stay wrong. I'd rather have revenue arrive late than wrong.

So the retries cover short problems, and for longer ones we let the job fail. Flink restarts from the last checkpoint, which includes the orders that were still waiting, and looks them up again.

I tested this by stopping the database while the job was running. After a quick database restart, the retries covered the gap and the job carried on. When I stopped it for 14 seconds, the job restarted three times, then caught up. All 600 orders came through with the right country.

One more number to check before you deploy: **the database sees 10 connections *per subtask*.** With a parallelism of 8, that's up to 80, and PostgreSQL allows 100 by default.

### When a lookup isn't the right choice

A lookup with a cache is a good default when the data changes rarely and there's too much of it to load up front. There are two common alternatives:

| | Load it all at startup | Lookup with a cache | Stream the changes (CDC) |
| --- | --- | --- | --- |
| **Good for** | Small, fixed lists, like country names | Large tables that change rarely | Very high volume, or changes that must show up quickly |
| **How fresh** | As old as the last restart | Up to the cache time, 10 minutes here | Usually seconds behind |
| **Load on the database** | One read per subtask | One query per cache miss | No query per order |
| **If the database is down** | Keeps running, but can't restart | Short gaps are retried, longer ones stop the job | Keeps using the last known values |
| **The catch** | Must fit in memory | Depends on the database being up | More systems to run |

**CDC** stands for change data capture. A tool such as Debezium or Flink CDC reads the database's log of changes and turns it into a stream, which you `connect` to the orders and keep in Flink state. It's powerful, but it's a lot to run for data that hardly ever changes.

If you write your jobs in Flink SQL, you don't need any of the Java above. A [lookup join](https://nightlies.apache.org/flink/flink-docs-release-2.2/docs/dev/table/sql/queries/joins/#lookup-join) does the same job, and the [JDBC connector](https://nightlies.apache.org/flink/flink-docs-release-2.2/docs/connectors/table/jdbc/#lookup-cache) has a cache you can switch on. It runs its queries one at a time, though, so the cache matters even more.

Whichever you pick, remember what a lookup tells you: **the customer's country now, not when the order was placed.** Reprocess last month's orders and anyone who has moved since then will be counted in their new country. If that matters, the best fix is upstream: have the order service put the country in the order itself.

## Windows and late events

We finally have clean orders with a country attached, so we can answer the original question: how much did each country spend in each minute?

A **window** groups events by time. Ours is a *tumbling* window, which means fixed one-minute blocks with no overlap. The tricky part is what we met in Part 1: some orders arrive after their window has closed, and by default Flink drops them.

You could make the watermark margin bigger, but then every result waits longer for the sake of a few slow orders. Flink gives you two better tools, and they work well together:

![A window that stays open until the watermark reaches its end, then accepts updates for five minutes, then sends anything later to a side output](/images/posts/Mastering-Data-Handling-in-Apache-Flink-Part-2/late-events.svg)

- **Allowed lateness** keeps the window around after its first result. If a late order turns up in time, Flink sends out a corrected result.
- **A side output for late data** catches whatever arrives after even that.

Isn't allowed lateness just a longer margin with another name? Not quite. Both catch the same late orders, but they differ in **when you see the first result**. Here's the 12:00 window with each one:

| | Longer margin (5 min 10 s) | 10 s margin + 5 min allowed lateness |
| --- | --- | --- |
| **First result** | Once an order from 12:06:10 arrives | Once an order from 12:01:10 arrives |
| **A late order arrives before 12:06:10** | Included in that first result | A corrected result is sent |
| **Results per window** | One | One, plus one for each late order |

A longer margin says "wait, then answer once". Allowed lateness says "answer now, and correct it if needed". For a live dashboard, seeing a good number five minutes sooner is usually worth an occasional correction. If whatever reads your results can't handle corrections, the longer margin is the better choice.

In code, each one is a single line:

```java
OutputTag<EnrichedOrder> tooLate = new OutputTag<>("too-late") {};

SingleOutputStreamOperator<CountryRevenue> revenue = enriched
    .keyBy(enrichedOrder -> enrichedOrder.customer().country())
    .window(TumblingEventTimeWindows.of(Duration.ofMinutes(1)))
    .allowedLateness(Duration.ofMinutes(5))
    .sideOutputLateData(tooLate)
    .aggregate(new SumAmount(), new AddWindow());

DataStream<EnrichedOrder> lateOrders = revenue.getSideOutput(tooLate);
```

`tooLate` is an `OutputTag`, the same idea we used for bad records. The last line reads it, so those orders can go to their own topic and be reconciled later.

The final step, `aggregate`, uses two small classes. `SumAmount` keeps the running total:

```java
public class SumAmount implements
    AggregateFunction<EnrichedOrder, BigDecimal, BigDecimal> {

  public BigDecimal createAccumulator() { return BigDecimal.ZERO; }

  public BigDecimal add(EnrichedOrder enriched, BigDecimal total) {
    return total.add(enriched.order().amount());
  }

  public BigDecimal getResult(BigDecimal total) { return total; }

  public BigDecimal merge(BigDecimal a, BigDecimal b) {
    return a.add(b);
  }
}
```

It adds each order to the total as it arrives, so the window stores one number instead of every order. `merge` is only used by window types that can be joined together, but the interface asks for it.

A bare total doesn't say which country or minute it belongs to, so `AddWindow` adds that when the window closes:

```java
public record CountryRevenue(
    String country, Instant windowStart, BigDecimal total) {}

public class AddWindow extends ProcessWindowFunction<
    BigDecimal, CountryRevenue, String, TimeWindow> {

  @Override
  public void process(String country, Context ctx,
      Iterable<BigDecimal> totals, Collector<CountryRevenue> out) {
    out.collect(new CountryRevenue(
        country,
        Instant.ofEpochMilli(ctx.window().getStart()),
        totals.iterator().next()));
  }
}
```

### One window, more than one result

I ran the five events from the start of this post through the full job, with every order from the same country. Then I sent two more orders for 12:00. The first was late but within the five minutes, and the second came after that:

```text
LK  12:00  154.50    <- the first result
LK  12:00  160.00    <- corrected: a late order of 5.50
too late:  ord_8     <- side output, not lost
```

The first line is finance's number. The duplicate, the malformed record and the out-of-order event were all handled.

The second line needs care. **It replaces the first, it doesn't add to it.** If whatever reads your results simply adds them up, it'll report $314.50. So store each result by country and window start, and let a newer one overwrite the older one. In a data lake, table formats such as Apache Iceberg can do this for you.

Here are your options side by side:

| | Drop (default) | Allowed lateness | Side output |
| --- | --- | --- | --- |
| **Late orders are** | Lost | Added to the result | Kept separately |
| **Results per window** | One | One or more | One |
| **Extra state** | None | Windows are kept longer | None |
| **Use it when** | Small gaps don't matter | Readers can handle corrections | You need to account for everything |

For revenue, I'd use the last two together, as we did here.

## Delivery guarantees: what "exactly-once" really covers

Flink is known for "exactly-once" processing. It's true, but it's easy to read too much into it.

What it means is that each event affects Flink's **state** exactly once. After a crash, state and Kafka positions go back to the same moment, so nothing is counted twice. It doesn't mean each event is *processed* once, and it says nothing about results that have already left the job:

![After a crash, Flink goes back to the last checkpoint and writes the same results to the output again](/images/posts/Mastering-Data-Handling-in-Apache-Flink-Part-2/replay.svg)

Anything written after the last checkpoint gets written again. Flink can take back its own state, but it can't take back a message it has already sent.

There are two ways to deal with this:

- **Make repeats harmless.** If writing the same result twice leaves the output unchanged, repeats don't matter. Overwriting a row by its key works like this. It's called an *idempotent* write.
- **Use transactions.** The sink writes its results but keeps them hidden until the checkpoint completes. If the job crashes first, the hidden results are thrown away.

With Kafka, you ask for transactions like this:

```java
KafkaSink<String> exactlyOnce = KafkaSink.<String>builder()
    .setBootstrapServers("kafka:9092")
    .setRecordSerializer(KafkaRecordSerializationSchema.builder()
        .setTopic("paid-orders")
        .setValueSerializationSchema(new SimpleStringSchema())
        .build())
    .setDeliveryGuarantee(DeliveryGuarantee.EXACTLY_ONCE)
    .setTransactionalIdPrefix("order-monitoring")
    .setProperty("transaction.timeout.ms", "900000")   // 15 minutes
    .build();
```

Three things have to be right, or it won't work as you expect:

- **Consumers must set `isolation.level` to `read_committed`.** The default is to read everything, including results from transactions that never finished.
- **The transaction timeout must fit your broker.** Kafka brokers allow 15 minutes by default, and Flink's sink asks for more than that. When I left the setting out, the job failed at startup. It also has to be longer than your checkpoints and restarts take, or you can lose data.
- **The ID prefix must be unique** for each job that writes to the same Kafka cluster.

To see the difference, I sent 1,000 orders through a job and crashed it on purpose between two checkpoints:

| Setting | Records a consumer sees |
| --- | --- |
| At-least-once | 1,141 |
| Exactly-once, reading everything | 1,149 |
| Exactly-once, `read_committed` | 1,000 |

The middle row is the interesting one. Setting up only the sink gets you nothing if the reader isn't set up too.

The price is delay. Results become visible only when a checkpoint completes, so with a 60-second interval, consumers can wait up to a minute. That's why we don't use transactions everywhere. Here's what I'd pick for each of our outputs:

| Output | Guarantee | Why |
| --- | --- | --- |
| Revenue | Overwrite by country and window | We need that for corrections anyway |
| Alerts | At-least-once | A repeated alert is better than one that's a minute late |
| Dead letters | At-least-once | People read these, so a repeat does no harm |
| Late orders | At-least-once | Each has an `orderId`, so repeats are easy to spot |

None of them needs a transaction. I'd save those for output that another system adds up and that has no key to overwrite by.

## The whole pipeline

We've built this one piece at a time, so here it is in one place. The classes are the ones from both posts. I've left out the sources, sinks and settings we've already seen (`orderSource`, `orderTime`, `retry`, `tooLate` and `deadLetters`), and the others are built the same way:

- **`paymentSource`** and **`paymentTime`** do for payments what `orderSource` and `orderTime` do for orders.
- **`revenueTable`**, **`lateOrdersTopic`** and **`alertsTopic`** are the sinks for our other three outputs.

```java
StreamExecutionEnvironment env =
    StreamExecutionEnvironment.getExecutionEnvironment();
env.enableCheckpointing(60_000);

// 1. Read orders and set the bad ones aside
SingleOutputStreamOperator<Order> validOrders = env
    .fromSource(orderSource, orderTime, "orders").uid("orders")
    .process(new SplitOrders()).uid("split-orders");

validOrders.getSideOutput(SplitOrders.BAD_ORDERS)
    .sinkTo(deadLetters).uid("dead-letters");

// 2. Remove duplicates
DataStream<Order> orders = validOrders
    .keyBy(Order::orderId)
    .process(new RemoveDuplicates()).uid("remove-duplicates");

// 3. Look up each customer's country
DataStream<EnrichedOrder> enriched = AsyncDataStream
    .unorderedWaitWithRetry(
        orders.keyBy(Order::customerId),
        new AddCustomer(jdbcUrl),
        10, TimeUnit.SECONDS, 100, retry).uid("add-customer");

// 4. Add up revenue per country and minute
SingleOutputStreamOperator<CountryRevenue> revenue = enriched
    .keyBy(enrichedOrder -> enrichedOrder.customer().country())
    .window(TumblingEventTimeWindows.of(Duration.ofMinutes(1)))
    .allowedLateness(Duration.ofMinutes(5))
    .sideOutputLateData(tooLate)
    .aggregate(new SumAmount(), new AddWindow()).uid("revenue");

revenue.sinkTo(revenueTable).uid("revenue-table");
revenue.getSideOutput(tooLate)
    .sinkTo(lateOrdersTopic).uid("late-orders");

// 5. Match payments, and raise an alert for unpaid orders
DataStream<Payment> payments = env
    .fromSource(paymentSource, paymentTime, "payments")
    .uid("payments");

orders.keyBy(Order::orderId)
    .connect(payments.keyBy(Payment::orderId))
    .process(new MatchPayment()).uid("match-payment")
    .getSideOutput(MatchPayment.UNPAID)
    .sinkTo(alertsTopic).uid("alerts");

env.execute("order-monitoring");
```

Read the numbered comments from top to bottom and you have the diagram from the start of this post. Every step also has a `uid`, so the job can be restored from a savepoint after you change it.

The order of the steps matters too. Bad records go first, so nothing after them has to worry about missing fields. Duplicates go next, so we don't look up the same order twice or count it twice. After that, `orders` feeds two separate branches: one for revenue and one for payments.

I ran exactly this job on the same events. It gave $154.50, then the correction to $160.00, with `ord_4` in the dead letters and `ord_8` in the late orders. The orders without a payment went out as alerts.

## Choosing the right pattern

Most of these decisions come down to one question. Here's where I'd start for each, and what would change my mind:

| Decision | Start with | Switch when |
| --- | --- | --- |
| **Which clock?** | Event time | You only care about right now, as in a live health check: processing time |
| **SQL or Java?** | SQL, for filters, joins and totals | You need timers, side outputs or your own state logic: DataStream |
| **Where does state live?** | HashMap, in memory | State won't fit in memory, or you can't predict its size: RocksDB, on disk |
| **How do you forget state?** | TTL | Something must happen at the end: a timer |
| **How do you add outside data?** | Async lookup with a cache | The data is small and fixed: load it at startup. The volume is very high: CDC |
| **What about late events?** | Allowed lateness and a side output | Small gaps don't matter: drop them |
| **How do you write results?** | Overwrite by key | There's no key to overwrite by: transactions |

We used Java here because our job needs timers, side outputs and custom matching. If yours is mostly "join these and sum that", try SQL first. It's far less code to maintain.

## What bites in production

None of these show up on your laptop. All of them show up at 3 a.m.

- **Checkpoints never turned on.** They're off by default. Without them, a crash stops the job and everything it remembered is gone.
- **An idle partition.** The job says `RUNNING` and no results come out. Set `withIdleness`, as we did in Part 1.
- **State without an ending.** Memory or disk use climbs for weeks, then the job falls over. Every piece of state needs a TTL or a timer.
- **A hot key.** If most orders come from one country, one subtask does most of the work while the rest sit idle. Adding machines won't help, because a key can't be split. Add up partial totals first, using a finer key, then combine them.
- **More source subtasks than Kafka partitions.** The extra ones have nothing to read.
- **A side output nobody reads.** The data is dropped without a word.
- **No room to grow.** *Max parallelism* is the most a job with state can ever scale to, and you can't change it later without losing that state. If you don't set it, small jobs get 128.

### What to watch

You don't need fifty dashboards. These few numbers catch most problems:

| Metric | What it tells you |
| --- | --- |
| `pendingRecords` | How far behind Kafka you are. It should come back down after a busy spell |
| `currentOutputWatermark` | Whether time is moving. If it's stuck, look for an idle or slow input |
| `lastCheckpointDuration` and `numberOfFailedCheckpoints` | Whether you could recover from a crash right now |
| `lastCheckpointSize` | Whether state keeps growing |
| `backPressuredTimeMsPerSecond` | Whether a step is being held up by a slower one after it |
| `numRestarts` | Whether the job is failing quietly and recovering |

Add your own counters for dead letters, late orders and `unknown` countries. Flink can't know that those matter to you.

### A note on AWS

[Amazon Managed Service for Apache Flink](https://docs.aws.amazon.com/managed-flink/latest/java/flink-2-2.html) supports Flink 2.2 and runs the cluster and checkpoints for you. It controls some settings itself, so check which ones before you rely on them in code. Everything else in this post is still your job: watermarks, keys, state, late events and what happens when a lookup fails.

## The short version

We started with a dashboard that said $194.50 and a finance team that said $154.50. Now both say $154.50, and the dashboard doesn't have to wait until morning.

If you remember only a few things, make it these:

- **Never let a record disappear quietly.** Bad ones go to a dead-letter topic, and late ones go to a side output.
- **Decide what counts as a duplicate, and how long to remember it.** The key and the TTL are both your choice.
- **Don't wait for lookups one at a time.** Use async I/O with a cache, and decide what happens when the database is down.
- **Exactly-once stops at the edge of Flink** unless your sink, and whoever reads from it, does its part.

Real streams will always be late, repeated and a little broken. You can't fix that, but you can decide what happens when they are.

**Missed the first post?** Start with [Part 1: Time, State and Sources](/2026/12/29/Mastering-Data-Handling-in-Apache-Flink-Part-1/)

### Further reading

These cover each topic in more depth:

- [State time to live](https://nightlies.apache.org/flink/flink-docs-release-2.2/docs/dev/datastream/fault-tolerance/state/#state-time-to-live-ttl)
- [Side outputs](https://nightlies.apache.org/flink/flink-docs-release-2.2/docs/dev/datastream/side_output/)
- [Windows and allowed lateness](https://nightlies.apache.org/flink/flink-docs-release-2.2/docs/dev/datastream/operators/windows/)
- [Async I/O](https://nightlies.apache.org/flink/flink-docs-release-2.2/docs/dev/datastream/operators/asyncio/)
- [Kafka connector](https://nightlies.apache.org/flink/flink-docs-release-2.2/docs/connectors/datastream/kafka/), including delivery guarantees
- [Production readiness checklist](https://nightlies.apache.org/flink/flink-docs-release-2.2/docs/ops/production_ready/)
- [Streaming enrichment patterns](https://aws.amazon.com/blogs/big-data/common-streaming-data-enrichment-patterns-in-amazon-managed-service-for-apache-flink/), from the AWS Big Data Blog
