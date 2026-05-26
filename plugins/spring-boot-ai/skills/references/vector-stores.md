# Vector Stores

Reference: Spring AI 1.1.7
Source: https://docs.spring.io/spring-ai/reference/api/vectordbs.html

## VectorStoreRetriever Interface (Read-Only)

```java
@FunctionalInterface
public interface VectorStoreRetriever {
    List<Document> similaritySearch(SearchRequest request);

    default List<Document> similaritySearch(String query) {
        return this.similaritySearch(SearchRequest.builder().query(query).build());
    }
}
```

## VectorStore Interface (Read + Write)

```java
public interface VectorStore extends DocumentWriter, VectorStoreRetriever {
    void add(List<Document> documents);
    void delete(List<String> idList);
    void delete(Filter.Expression filterExpression);
    default void delete(String filterExpression) { ... }
    default <T> Optional<T> getNativeClient() { return Optional.empty(); }
}
```

## SearchRequest Builder

```java
SearchRequest request = SearchRequest.builder()
    .query("user query text")
    .topK(4)
    .similarityThreshold(0.75)
    .filterExpression("country == 'UK' && year >= 2020")
    .build();

List<Document> results = vectorStore.similaritySearch(request);
```

### FilterExpressionBuilder (Fluent DSL)

```java
FilterExpressionBuilder b = new FilterExpressionBuilder();

// Simple equality
Expression exp = b.eq("country", "BG").build();

// AND with multiple conditions
Expression exp = b.and(b.eq("genre", "drama"), b.gte("year", 2020)).build();

// IN and NOT
Expression exp = b.and(
    b.in("genre", "drama", "documentary"),
    b.not(b.lt("year", 2020))
).build();

// IS NULL / IS NOT NULL
Expression exp = b.isNull("year").build();
Expression exp = b.isNotNull("year").build();
```

### Filter String Syntax

- `"country == 'BG'"`
- `"genre == 'drama' && year >= 2020"`
- `"genre in ['comedy', 'documentary', 'drama']"`

Operators: `==`, `>`, `>=`, `<`, `<=`, `!=`, `&&`, `||`, `in`, `nin`, `not`.

## Document

```java
Document document = new Document("The World is Big",
    Map.of("country", "Netherlands", "year", 2024));
```

## Writing to Vector Store

```java
// Add documents
JsonReader jsonReader = new JsonReader(new FileSystemResource("data.json"),
    "price", "name", "shortDescription");
List<Document> documents = jsonReader.get();
vectorStore.add(documents);
```

## Reading from Vector Store

```java
// Using VectorStoreRetriever (read-only)
@Autowired
VectorStoreRetriever retriever;

List<Document> results = retriever.similaritySearch("user question");

// With filters
SearchRequest request = SearchRequest.builder()
    .query("question")
    .topK(5)
    .similarityThreshold(0.7)
    .filterExpression("country == 'UK'")
    .build();
List<Document> filtered = retriever.similaritySearch(request);
```

## Deleting Documents

```java
// By ID
vectorStore.delete(List.of(document.getId()));

// By Filter.Expression
Filter.Expression filter = new Filter.Expression(
    Filter.ExpressionType.EQ,
    new Filter.Key("country"),
    new Filter.Value("Bulgaria")
);
vectorStore.delete(filter);

// By String filter expression
vectorStore.delete("country == 'Bulgaria'");
```

## Schema Initialization

Some vector stores need schema initialization:

```yaml
spring:
  ai:
    vectorstore:
      pgvector:
        initialize-schema: true
```

## Batching Strategy

The `TokenCountBatchingStrategy` batches documents based on token counts to avoid exceeding embedding model limits:

```java
@Configuration
public class EmbeddingConfig {
    @Bean
    public BatchingStrategy customBatchingStrategy() {
        return new TokenCountBatchingStrategy(
            EncodingType.CL100K_BASE,
            8000,
            0.1
        );
    }
}
```

Default max input tokens: 8191 (OpenAI). Reserve percentage: 10%. Throws `IllegalArgumentException` if a single document exceeds the limit.

## Separation of Read and Write Operations

```java
// Write service
@Service
class DocumentIndexer {
    private final VectorStore vectorStore;
    DocumentIndexer(VectorStore vectorStore) { this.vectorStore = vectorStore; }
    public void indexDocuments(List<Document> docs) { vectorStore.add(docs); }
}

// Read-only service
@Service
class DocumentRetriever {
    private final VectorStoreRetriever retriever;
    DocumentRetriever(VectorStoreRetriever retriever) { this.retriever = retriever; }
    public List<Document> findSimilar(String query) {
        return retriever.similaritySearch(query);
    }
}
```

## Supported Vector Store Implementations

| Store | Starter Artifact |
|---|---|
| PGvector | `spring-ai-starter-vector-store-pgvector` |
| Redis | `spring-ai-starter-vector-store-redis` |
| Chroma | `spring-ai-starter-vector-store-chroma` |
| Qdrant | `spring-ai-starter-vector-store-qdrant` |
| Pinecone | `spring-ai-starter-vector-store-pinecone` |
| MongoDB Atlas | `spring-ai-starter-vector-store-mongodb-atlas` |
| Azure AI Search | `spring-ai-starter-vector-store-azure` |
| Elasticsearch | `spring-ai-starter-vector-store-elasticsearch` |
| Milvus | `spring-ai-starter-vector-store-milvus` |
| Neo4j | `spring-ai-starter-vector-store-neo4j` |
| OpenSearch | `spring-ai-starter-vector-store-opensearch` |
| Weaviate | `spring-ai-starter-vector-store-weaviate` |
| Cassandra | `spring-ai-starter-vector-store-cassandra` |
| Oracle | `spring-ai-starter-vector-store-oracle` |
| MariaDB | `spring-ai-starter-vector-store-mariadb` |
| GemFire | `spring-ai-starter-vector-store-gemfire` |
| Typesense | `spring-ai-starter-vector-store-typesense` |
| SAP Hana | `spring-ai-starter-vector-store-hana` |
| SimpleVectorStore | Use for testing only |
