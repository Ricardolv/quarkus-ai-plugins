# Readers, Writers, and Processors — Quarkus Batch

## CDI Artifact Rules

All batch artifacts must be:
1. Annotated with `@Named("refName")` matching the `ref` in job XML
2. Scoped as `@Dependent` — batch runtime controls lifecycle
3. CDI-injectable (can `@Inject` any CDI bean)

```java
import jakarta.batch.api.chunk.ItemReader;
import jakarta.enterprise.context.Dependent;
import jakarta.inject.Named;
import jakarta.inject.Inject;
```

## ItemReader

```java
@Named("orderReader")
@Dependent
public class OrderReader implements ItemReader {

    @Inject OrderRepository repo;

    @Inject
    @BatchProperty(name = "startDate")
    String startDate;

    private Iterator<Order> iterator;
    private int currentIndex = 0;

    @Override
    public void open(Serializable checkpoint) {
        // Restore from checkpoint on restart
        int startFrom = checkpoint != null ? (int) checkpoint : 0;
        List<Order> orders = repo.findPending(LocalDate.parse(startDate));
        iterator = orders.listIterator(startFrom);
        currentIndex = startFrom;
    }

    @Override
    public Object readItem() {
        if (!iterator.hasNext()) return null;   // null = end of data
        currentIndex++;
        return iterator.next();
    }

    @Override
    public Serializable checkpointInfo() {
        return currentIndex;    // saved at each commit interval
    }

    @Override
    public void close() {
        // release resources if needed
    }
}
```

### Cursor-Based Reader (large datasets)

```java
@Named("largeCsvReader")
@Dependent
public class LargeCsvReader implements ItemReader {

    private BufferedReader reader;
    private long lineNumber = 0;

    @Override
    public void open(Serializable checkpoint) throws Exception {
        Path file = Path.of("/data/large-file.csv");
        reader = Files.newBufferedReader(file);
        long skip = checkpoint != null ? (long) checkpoint : 0;
        // Skip already-processed lines on restart
        for (long i = 0; i < skip; i++) reader.readLine();
        lineNumber = skip;
    }

    @Override
    public Object readItem() throws Exception {
        String line = reader.readLine();
        if (line == null) return null;
        lineNumber++;
        return parseCsvLine(line);
    }

    @Override
    public Serializable checkpointInfo() {
        return lineNumber;
    }

    @Override
    public void close() throws Exception {
        if (reader != null) reader.close();
    }
}
```

## ItemProcessor

```java
@Named("orderProcessor")
@Dependent
public class OrderProcessor implements ItemProcessor {

    @Inject PricingService pricing;

    @Override
    public Object processItem(Object item) throws Exception {
        Order order = (Order) item;

        if (order.amount().compareTo(BigDecimal.ZERO) <= 0) {
            return null;    // null = filter out this item (not written)
        }

        BigDecimal tax = pricing.calculateTax(order);
        return new EnrichedOrder(order, tax);
    }
}
```

- Return `null` to **filter** an item (it's counted in `FILTER_COUNT` metric, not written)
- Throw an exception to **skip** (if in skippable list) or **fail** the step

## ItemWriter

```java
@Named("enrichedOrderWriter")
@Dependent
public class EnrichedOrderWriter implements ItemWriter {

    @Inject EnrichedOrderRepository repo;

    @Override
    public void open(Serializable checkpoint) {
        // initialize connection, file handle, etc.
    }

    @Override
    public void writeItems(List<Object> items) throws Exception {
        List<EnrichedOrder> orders = items.stream()
            .map(i -> (EnrichedOrder) i)
            .toList();
        repo.saveAll(orders);    // one batch insert per commit interval
    }

    @Override
    public Serializable checkpointInfo() {
        return null;    // writers typically don't need checkpoint state
    }

    @Override
    public void close() {
        // flush and close resources
    }
}
```

## Batchlet (Non-Chunk Step)

For operations that don't fit the read-process-write model:

```java
import jakarta.batch.api.Batchlet;
import jakarta.batch.runtime.context.JobContext;

@Named("archiveBatchlet")
@Dependent
public class ArchiveBatchlet implements Batchlet {

    @Inject JobContext jobContext;
    @Inject ArchiveService archiveService;

    @Inject
    @BatchProperty(name = "archiveDir")
    String archiveDir;

    private volatile boolean stopRequested = false;

    @Override
    public String process() throws Exception {
        archiveService.archiveProcessedFiles(archiveDir);
        return stopRequested ? "STOPPED" : "COMPLETED";   // exit status
    }

    @Override
    public void stop() throws Exception {
        stopRequested = true;   // signal graceful stop
    }
}
```

## Skip and Retry Policies

```xml
<chunk item-count="50" skip-limit="100" retry-limit="3">
  <reader  ref="myReader"/>
  <processor ref="myProcessor"/>
  <writer  ref="myWriter"/>

  <!-- Exceptions that cause the item to be skipped (logged, not fatal) -->
  <skippable-exception-classes>
    <include class="com.example.DataFormatException"/>
    <include class="com.example.ValidationException"/>
  </skippable-exception-classes>

  <!-- Exceptions that trigger a retry of the entire chunk -->
  <retryable-exception-classes>
    <include class="java.sql.SQLTransientException"/>
    <include class="java.net.SocketTimeoutException"/>
  </retryable-exception-classes>

  <!-- Exceptions that cause immediate step failure (override retryable/skippable) -->
  <no-rollback-exception-classes>
    <include class="com.example.CriticalException"/>
  </no-rollback-exception-classes>
</chunk>
```

## Custom Checkpoint Algorithm

```java
import jakarta.batch.api.chunk.CheckpointAlgorithm;

@Named("timeBasedCheckpoint")
@Dependent
public class TimeBasedCheckpoint implements CheckpointAlgorithm {

    private long lastCheckpoint = System.currentTimeMillis();
    private static final long INTERVAL_MS = 30_000;   // checkpoint every 30s

    @Override
    public int checkpointTimeout() { return 0; }

    @Override
    public void beginCheckpoint() { lastCheckpoint = System.currentTimeMillis(); }

    @Override
    public boolean isReadyToCheckpoint() {
        return System.currentTimeMillis() - lastCheckpoint >= INTERVAL_MS;
    }

    @Override
    public void endCheckpoint() {}
}
```

```xml
<chunk>
  <reader ref="myReader"/>
  <writer ref="myWriter"/>
  <checkpoint-algorithm ref="timeBasedCheckpoint"/>
</chunk>
```

## ItemReadListener / ItemWriteListener

```java
import jakarta.batch.api.chunk.listener.ItemReadListener;

@Named("readAuditListener")
@Dependent
public class ReadAuditListener implements ItemReadListener {

    private static final Logger log = Logger.getLogger(ReadAuditListener.class);

    @Override public void beforeRead() {}
    @Override public void afterRead(Object item) {
        log.debugf("Read: %s", item);
    }
    @Override public void onReadError(Exception ex) {
        log.errorf(ex, "Read error");
    }
}
```

```xml
<step id="my-step">
  <chunk item-count="100">
    <reader ref="myReader"/>
    <writer ref="myWriter"/>
    <listeners>
      <listener ref="readAuditListener"/>
    </listeners>
  </chunk>
</step>
```

## Common Pitfalls

- **`readItem()` throwing instead of returning `null`** — return `null` to signal end of stream; throwing causes a step failure or skip depending on policy
- **`writeItems()` receiving raw `Object`** — always cast inside `writeItems`; the list contains whatever `processItem()` returned (or the raw reader output if no processor)
- **Shared state in `@Dependent` artifact** — safe for a single job execution, but if the same artifact class is used in two steps it gets a new instance each time (correct behavior)
- **`checkpointInfo()` returning non-serializable** — checkpoint state is persisted to the batch repository; ensure the returned object implements `Serializable`
- **`@Transactional` on writer** — not needed; chunk processing runs in a container-managed transaction per commit interval automatically
