# RAG and Vector Stores — Quarkus LangChain4j

## Overview

Retrieval-Augmented Generation (RAG) grounds LLM responses in your own data by:
1. **Ingestion**: Embedding documents and storing vectors
2. **Retrieval**: Finding relevant chunks for a user query
3. **Augmentation**: Injecting retrieved context into the LLM prompt

## Extension Dependencies

```xml
<!-- Embedding model provider (choose one) -->
<dependency>
  <groupId>io.quarkiverse.langchain4j</groupId>
  <artifactId>quarkus-langchain4j-openai</artifactId>  <!-- includes embedding model -->
</dependency>

<!-- Vector store (choose one) -->
<dependency>
  <groupId>io.quarkiverse.langchain4j</groupId>
  <artifactId>quarkus-langchain4j-pgvector</artifactId>
</dependency>
<!-- or: quarkus-langchain4j-redis, quarkus-langchain4j-chroma,
         quarkus-langchain4j-mongodb-atlas, quarkus-langchain4j-pinecone -->
```

## Vector Store Configuration

### pgvector (PostgreSQL)

```properties
quarkus.datasource.db-kind=postgresql
quarkus.datasource.username=${DB_USER}
quarkus.datasource.password=${DB_PASSWORD}
quarkus.datasource.jdbc.url=jdbc:postgresql://localhost:5432/mydb

quarkus.langchain4j.pgvector.dimension=1536        # matches embedding model output size
quarkus.langchain4j.pgvector.table=document_embeddings
quarkus.langchain4j.pgvector.create-table=true

quarkus.langchain4j.openai.embedding-model.model-name=text-embedding-3-small
```

### Redis

```properties
quarkus.redis.hosts=redis://localhost:6379

quarkus.langchain4j.redis.dimension=1536
quarkus.langchain4j.redis.index-name=document_index
```

### Chroma

```properties
quarkus.langchain4j.chroma.url=http://localhost:8000
quarkus.langchain4j.chroma.collection-name=my_collection
```

## Document Ingestion (ETL Pipeline)

```java
import dev.langchain4j.data.document.Document;
import dev.langchain4j.data.document.loader.FileSystemDocumentLoader;
import dev.langchain4j.data.document.splitter.DocumentSplitters;
import dev.langchain4j.data.segment.TextSegment;
import dev.langchain4j.model.embedding.EmbeddingModel;
import dev.langchain4j.store.embedding.EmbeddingStore;
import dev.langchain4j.store.embedding.EmbeddingStoreIngestor;
import jakarta.enterprise.context.ApplicationScoped;
import jakarta.inject.Inject;

@ApplicationScoped
public class DocumentIngestionService {

    @Inject EmbeddingModel embeddingModel;
    @Inject EmbeddingStore<TextSegment> embeddingStore;

    public void ingest(Path filePath) {
        Document document = FileSystemDocumentLoader.loadDocument(filePath);

        EmbeddingStoreIngestor ingestor = EmbeddingStoreIngestor.builder()
            .documentSplitter(DocumentSplitters.recursive(500, 50))  // chunk size, overlap
            .embeddingModel(embeddingModel)
            .embeddingStore(embeddingStore)
            .build();

        ingestor.ingest(document);
    }

    public void ingestAll(Path directory) {
        List<Document> docs = FileSystemDocumentLoader.loadDocuments(directory);
        EmbeddingStoreIngestor.builder()
            .documentSplitter(DocumentSplitters.recursive(500, 50))
            .embeddingModel(embeddingModel)
            .embeddingStore(embeddingStore)
            .build()
            .ingest(docs);
    }
}
```

## Simple RAG with EmbeddingStoreContentRetriever

```java
import dev.langchain4j.rag.content.retriever.EmbeddingStoreContentRetriever;
import jakarta.enterprise.context.ApplicationScoped;
import jakarta.enterprise.inject.Produces;
import jakarta.inject.Inject;

@ApplicationScoped
public class RagConfig {

    @Inject EmbeddingModel embeddingModel;
    @Inject EmbeddingStore<TextSegment> embeddingStore;

    @Produces
    @ApplicationScoped
    public EmbeddingStoreContentRetriever contentRetriever() {
        return EmbeddingStoreContentRetriever.builder()
            .embeddingStore(embeddingStore)
            .embeddingModel(embeddingModel)
            .maxResults(5)             // top-K chunks to retrieve
            .minScore(0.7)             // minimum cosine similarity threshold
            .build();
    }
}
```

```java
// AI service using the retriever
@RegisterAiService(retrievalAugmentor = SimpleRetrievalAugmentor.class)
@ApplicationScoped
public interface DocumentQaService {

    @SystemMessage("""
        You are a helpful assistant answering questions about company documentation.
        Use ONLY the provided context. If the answer is not in the context, say so.
        """)
    String answer(@UserMessage String question);
}
```

## Custom RetrievalAugmentor

```java
import dev.langchain4j.rag.RetrievalAugmentor;
import dev.langchain4j.rag.DefaultRetrievalAugmentor;
import dev.langchain4j.rag.content.retriever.ContentRetriever;
import dev.langchain4j.rag.query.router.DefaultQueryRouter;
import jakarta.enterprise.context.ApplicationScoped;
import jakarta.inject.Inject;

@ApplicationScoped
public class ProductKnowledgeAugmentor implements RetrievalAugmentor {

    @Inject EmbeddingStoreContentRetriever retriever;

    private final RetrievalAugmentor delegate;

    @PostConstruct
    void init() {
        // delegate is built once and reused
    }

    @Override
    public UserMessage augment(UserMessage userMessage, Metadata metadata) {
        return DefaultRetrievalAugmentor.builder()
            .contentRetriever(retriever)
            .build()
            .augment(userMessage, metadata);
    }
}
```

For advanced use (query rewriting, multi-source retrieval):

```java
@ApplicationScoped
public class AdvancedAugmentor implements RetrievalAugmentor {

    @Inject EmbeddingStoreContentRetriever primaryRetriever;
    @Inject WebSearchContentRetriever webRetriever;   // optional second source

    @Override
    public UserMessage augment(UserMessage userMessage, Metadata metadata) {
        return DefaultRetrievalAugmentor.builder()
            .queryRouter(new DefaultQueryRouter(primaryRetriever, webRetriever))
            .build()
            .augment(userMessage, metadata);
    }
}
```

## Metadata Filtering

Restrict retrieval to a document subset using metadata:

```java
import dev.langchain4j.store.embedding.filter.MetadataFilterBuilder;

EmbeddingStoreContentRetriever filteredRetriever = EmbeddingStoreContentRetriever.builder()
    .embeddingStore(embeddingStore)
    .embeddingModel(embeddingModel)
    .maxResults(5)
    .dynamicFilter(query -> MetadataFilterBuilder.metadataKey("category")
        .isEqualTo(extractCategory(query.text())))
    .build();
```

## Testing RAG Pipelines

```java
@QuarkusTest
class DocumentQaTest {

    @Inject DocumentQaService qaService;

    @InjectMock EmbeddingStore<TextSegment> embeddingStore;

    @BeforeEach
    void seedStore() {
        // pre-load test segments
        TextSegment segment = TextSegment.from("Quarkus uses CDI for dependency injection.");
        embeddingStore.add(embedding, segment);
    }

    @Test
    void testAnswer() {
        String answer = qaService.answer("How does Quarkus handle DI?");
        assertThat(answer).containsIgnoringCase("CDI");
    }
}
```

## Common Pitfalls

- **Dimension mismatch** — embedding model output size must match the vector store dimension; `text-embedding-3-small` = 1536, `text-embedding-ada-002` = 1536, `nomic-embed-text` = 768
- **No minScore set** — without a minimum similarity threshold, irrelevant chunks may be retrieved and confuse the LLM
- **Chunk size too large** — very large chunks waste context window space; 300–600 tokens with 50-token overlap is a good starting point
- **Re-ingesting on every startup** — check if the store already has documents before running the ETL pipeline; most stores provide a `count()` method
- **Embedding model ≠ chat model provider** — you can mix providers (e.g., OpenAI embeddings + Ollama chat); configure each independently
