# Tool Calling and RAG

Reference: Spring AI 1.1.7

## Tool Calling

**Detailed reference:** `references/tool-calling.md` — covers the complete Tool Calling API: @Tool annotation, MethodToolCallback, FunctionToolCallback, @Bean dynamic specification, ToolCallingManager, ToolContext, Return Direct, JSON Schema, Tool Argument Augmentation, exception handling, and observability.

### Quick Reference

**Declarative (@Tool):**
```java
class DateTimeTools {
    @Tool(description = "Get the current date and time in the user's timezone")
    String getCurrentDateTime() { ... }
}

ChatClient.create(chatModel)
    .prompt("What day is tomorrow?")
    .tools(new DateTimeTools())
    .call()
    .content();
```

**Programmatic (FunctionToolCallback):**
```java
ToolCallback toolCallback = FunctionToolCallback
    .builder("currentWeather", new WeatherService())
    .description("Get the weather in location")
    .inputType(WeatherRequest.class)
    .build();
```

**Dynamic (@Bean):**
```java
@Bean
@Description("Get the weather in location")
Function<WeatherRequest, WeatherResponse> currentWeather() { ... }

// Usage
.toolNames("currentWeather")
```

**Default tools on ChatClient.Builder:**
```java
ChatClient.builder(chatModel)
    .defaultTools(new DateTimeTools())     // @Tool approach
    .defaultToolCallbacks(toolCallback)    // programmatic approach
    .defaultToolNames("currentWeather")    // dynamic approach
    .build();
```

**Limitations:**
- Method tools: no `Optional`, async types, reactive types, functional types
- Function tools: no primitives, `Optional`, collections, async types, reactive types

## Retrieval Augmented Generation (RAG)

### QuestionAnswerAdvisor (Naive RAG)

```java
ChatResponse response = ChatClient.builder(chatModel)
    .build().prompt()
    .advisors(QuestionAnswerAdvisor.builder(vectorStore).build())
    .user(userText)
    .call()
    .chatResponse();
```

### Custom SearchRequest

```java
var qaAdvisor = QuestionAnswerAdvisor.builder(vectorStore)
    .searchRequest(SearchRequest.builder()
        .similarityThreshold(0.8d)
        .topK(6)
        .build())
    .build();
```

### Dynamic Filter Expressions at Runtime

```java
String content = chatClient.prompt()
    .user("Please answer my question XYZ")
    .advisors(a -> a.param(QuestionAnswerAdvisor.FILTER_EXPRESSION, "type == 'Spring'"))
    .call()
    .content();
```

### Custom Prompt Template for Q&A

```java
PromptTemplate customPromptTemplate = PromptTemplate.builder()
    .renderer(StTemplateRenderer.builder()
        .startDelimiterToken('<').endDelimiterToken('>').build())
    .template("""
        <query>
        Context information is below.
        ---------------------
        <question_answer_context>
        ---------------------
        Given the context and no prior knowledge, answer the query.
        """)
    .build();

QuestionAnswerAdvisor qaAdvisor = QuestionAnswerAdvisor.builder(vectorStore)
    .promptTemplate(customPromptTemplate)
    .build();
```

## Modular RAG (RetrievalAugmentationAdvisor)

### Naive RAG with Modular API

```java
Advisor retrievalAugmentationAdvisor = RetrievalAugmentationAdvisor.builder()
    .documentRetriever(VectorStoreDocumentRetriever.builder()
        .similarityThreshold(0.50)
        .vectorStore(vectorStore)
        .build())
    .build();
```

### Advanced RAG with Query Transformation

```java
Advisor retrievalAugmentationAdvisor = RetrievalAugmentationAdvisor.builder()
    .queryTransformers(RewriteQueryTransformer.builder()
        .chatClientBuilder(chatClientBuilder.build().mutate())
        .build())
    .documentRetriever(VectorStoreDocumentRetriever.builder()
        .similarityThreshold(0.50)
        .vectorStore(vectorStore)
        .build())
    .build();
```

### Allowing Empty Context

```java
Advisor advisor = RetrievalAugmentationAdvisor.builder()
    .documentRetriever(VectorStoreDocumentRetriever.builder()
        .similarityThreshold(0.50)
        .vectorStore(vectorStore)
        .build())
    .queryAugmenter(ContextualQueryAugmenter.builder()
        .allowEmptyContext(true)
        .build())
    .build();
```

## RAG Modules

### Query Transformation

```java
// CompressionQueryTransformer - compresses conversation + query into standalone query
QueryTransformer queryTransformer = CompressionQueryTransformer.builder()
    .chatClientBuilder(chatClientBuilder)
    .build();
Query transformedQuery = queryTransformer.transform(query);

// RewriteQueryTransformer - rewrites verbose/ambiguous queries
QueryTransformer rewriteTransformer = RewriteQueryTransformer.builder()
    .chatClientBuilder(chatClientBuilder)
    .build();

// TranslationQueryTransformer - translates query to embedding model's language
QueryTransformer translationTransformer = TranslationQueryTransformer.builder()
    .chatClientBuilder(chatClientBuilder)
    .targetLanguage("english")
    .build();
```

### Query Expansion

```java
MultiQueryExpander queryExpander = MultiQueryExpander.builder()
    .chatClientBuilder(chatClientBuilder)
    .numberOfQueries(3)
    .build();
List<Query> queries = queryExpander.expand(new Query("How to run a Spring Boot app?"));
```

### Document Retrieval

```java
DocumentRetriever retriever = VectorStoreDocumentRetriever.builder()
    .vectorStore(vectorStore)
    .similarityThreshold(0.73)
    .topK(5)
    .filterExpression(new FilterExpressionBuilder()
        .eq("genre", "fairytale")
        .build())
    .build();
List<Document> documents = retriever.retrieve(new Query("What is the main character?"));
```

### Dynamic Filter Expressions with Supplier

```java
DocumentRetriever retriever = VectorStoreDocumentRetriever.builder()
    .vectorStore(vectorStore)
    .filterExpression(() -> new FilterExpressionBuilder()
        .eq("tenant", TenantContextHolder.getTenantIdentifier())
        .build())
    .build();
```

### Request-Specific Filter Expression

```java
Query query = Query.builder()
    .text("Who is Anacletus?")
    .context(Map.of(VectorStoreDocumentRetriever.FILTER_EXPRESSION, "location == 'Whispering Woods'"))
    .build();
List<Document> documents = documentRetriever.retrieve(query);
```

### Document Joining

```java
DocumentJoiner documentJoiner = new ConcatenationDocumentJoiner();
List<Document> joined = documentJoiner.join(documentsForQuery);
```

## ETL Pipeline

The ETL pipeline loads, transforms, and indexes documents into a vector store. Key components:

- **DocumentReader**: Reads from sources (JSON, PDF, TXT, etc.)
- **DocumentTransformer**: Splits, summarizes, or filters documents
- **DocumentWriter**: Writes documents to a vector store

```java
// Example with JsonReader
JsonReader jsonReader = new JsonReader(new FileSystemResource("data.json"),
    "price", "name", "shortDescription", "description", "tags");
List<Document> documents = jsonReader.get();
vectorStore.add(documents);
```
