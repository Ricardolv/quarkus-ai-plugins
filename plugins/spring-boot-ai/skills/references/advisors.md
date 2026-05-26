# Advisors API: Guardrails, Pre/Post-Processing, and Cross-Cutting Concerns

Reference: Spring AI 1.1.7
Source: https://docs.spring.io/spring-ai/reference/api/advisors.html

## Overview

The Spring AI Advisors API provides a flexible and powerful way to intercept, modify, and enhance AI-driven interactions in your Spring applications. It is the primary mechanism for defining **guardrails** — security, safety, and logic for pre/post-processing around LLM calls.

**Key benefits:**
- Encapsulate recurring Generative AI patterns (chat memory, RAG, safety)
- Transform data sent to and from LLMs
- Provide portability across models and use cases
- Participate in the Observability stack (metrics and traces)

## Core Components

The API lives in `org.springframework.ai.chat.client.advisor.api`.

### Base Interface

```java
public interface Advisor extends Ordered {
    String getName();
}
```

### Sub-Interfaces

```java
public interface CallAdvisor extends Advisor {
    ChatClientResponse adviseCall(
        ChatClientRequest chatClientRequest, CallAdvisorChain callAdvisorChain);
}

public interface StreamAdvisor extends Advisor {
    Flux<ChatClientResponse> adviseStream(
        ChatClientRequest chatClientRequest, StreamAdvisorChain streamAdvisorChain);
}
```

### Supporting Types

- **`ChatClientRequest`** — Unsealed Prompt request with mutable builder
- **`ChatClientResponse`** — Chat completion response
- **`advise-context`** (inside both) — Shared mutable state across the advisor chain
- **`CallAdvisorChain` / `StreamAdvisorChain`** — Chain that invokes advisors sequentially; `nextCall()` / `nextStream()` to pass to the next advisor

## Advisor Execution Flow

```
Client → ChatClientRequest (with advise-context)
       → Advisor 1 (pre-processing)
       → Advisor 2 (pre-processing)
       → ... (final advisor sends to ChatModel)
       → ChatModel response
       → Advisor N (post-processing)
       → ... (reverse order)
       → Advisor 1 (post-processing)
       → ChatClientResponse → Client
```

1. Framework creates `ChatClientRequest` from user's `Prompt` with empty advisor `context`
2. Each advisor processes the request, may modify it, or block by not calling `next`
3. Final advisor (framework-provided) sends to ChatModel
4. Response passes back through the chain in reverse order
5. Final `ChatClientResponse` returned to client

### Advisor Order (Stack Semantics)

The chain operates as a stack: advisors with **lower `getOrder()` values execute first** on the request path and **last** on the response path.

| Order Value | Request Path | Response Path |
|---|---|---|
| `HIGHEST_PRECEDENCE` (Integer.MIN_VALUE) | First | Last |
| `LOWEST_PRECEDENCE` (Integer.MAX_VALUE) | Last | First |

```java
public interface Ordered {
    int HIGHEST_PRECEDENCE = Integer.MIN_VALUE;
    int LOWEST_PRECEDENCE = Integer.MAX_VALUE;
    int getOrder();  // Higher values = lower priority
}
```

**Rule of thumb:** If you need to be first on both request AND response, use two separate advisors with different order values and share state via the `advise-context`.

## Configuring Advisors in ChatClient

### At Build Time (Recommended)

Register advisors once at ChatClient build time using `defaultAdvisors()`:

```java
ChatMemory chatMemory = MessageWindowChatMemory.builder().maxMessages(20).build();
VectorStore vectorStore = ...;

ChatClient chatClient = ChatClient.builder(chatModel)
    .defaultAdvisors(
        MessageChatMemoryAdvisor.builder(chatMemory).build(),
        QuestionAnswerAdvisor.builder(vectorStore).build(),
        new SimpleLoggerAdvisor()
    )
    .build();
```

### At Request Time (Runtime Parameters)

Pass per-request parameters to advisors:

```java
String response = chatClient.prompt()
    .advisors(advisor -> advisor
        .param(ChatMemory.CONVERSATION_ID, conversationId)
        .param("custom_param", "value"))
    .user(userText)
    .call()
    .content();
```

### Enable Native Structured Output

```java
ActorFilms result = chatClient.prompt()
    .advisors(AdvisorParams.ENABLE_NATIVE_STRUCTURED_OUTPUT)
    .user("Generate filmography for a random actor.")
    .call()
    .entity(ActorFilms.class);
```

## Built-in Advisors

### Chat Memory Advisors

Manage conversation history across turns.

#### MessageChatMemoryAdvisor

Retrieves memory and adds it as a collection of messages to the prompt. Maintains the structure of the conversation history. **Not all AI models support this.**

```java
MessageChatMemoryAdvisor advisor = MessageChatMemoryAdvisor.builder(chatMemory)
    .chatMemory(chatMemory)
    .build();

// Required param on every call:
// .param(ChatMemory.CONVERSATION_ID, conversationId)
```

#### PromptChatMemoryAdvisor

Retrieves memory and incorporates it into the prompt's **system text**.

```java
PromptChatMemoryAdvisor advisor = PromptChatMemoryAdvisor.builder(chatMemory)
    .build();

// Same CONVERSATION_ID param required
```

#### VectorStoreChatMemoryAdvisor

Retrieves memory from a `VectorStore` and adds it to the prompt's system text. Useful for searching large datasets efficiently.

```java
VectorStoreChatMemoryAdvisor advisor = VectorStoreChatMemoryAdvisor.builder(vectorStore)
    .build();
```

### Question Answering Advisors

#### QuestionAnswerAdvisor

Naive RAG (Retrieval-Augmented Generation). Takes the user's question, searches the vector store, and augments the prompt with relevant context.

```java
QuestionAnswerAdvisor advisor = QuestionAnswerAdvisor.builder(vectorStore)
    .withThrowsOnEmpty(true)      // throw if no documents found
    .withOrder(Ordered.LOWEST_PRECEDENCE)  // run last (closest to LLM)
    .build();
```

#### RetrievalAugmentationAdvisor

Modular RAG flows using building blocks from `org.springframework.ai.rag` package.

```java
RetrievalAugmentationAdvisor advisor = RetrievalAugmentationAdvisor.builder()
    .queryTransformer(...)       // e.g. QueryExpander, QueryTranslator
    .documentRetriever(...)      // e.g. VectorStoreDocumentRetriever
    .queryAugmentor(...)         // e.g. ContextualQueryAugmentor
    .build();
```

### Reasoning Advisor

#### ReReadingAdvisor (RE2)

Implements the "Re-Reading Improves Reasoning in LLMs" technique. Augments the input prompt with a second reading instruction.

```java
ReReadingAdvisor advisor = new ReReadingAdvisor();
// or with custom template:
ReReadingAdvisor advisor = new ReReadingAdvisor("""
    {re2_input_query}
    Read the question again: {re2_input_query}
    """);
```

### Content Safety Advisor

#### SafeGuardAdvisor

Prevents the model from generating harmful or inappropriate content.

```java
SafeGuardAdvisor advisor = SafeGuardAdvisor.builder().build();
```

## Custom Advisor Implementation

### Pattern 1: Logging Advisor (Observing Only)

Implements both `CallAdvisor` and `StreamAdvisor` for maximum flexibility.

```java
public class SimpleLoggerAdvisor implements CallAdvisor, StreamAdvisor {

    private static final Logger logger = LoggerFactory.getLogger(SimpleLoggerAdvisor.class);

    @Override
    public String getName() {
        return this.getClass().getSimpleName();
    }

    @Override
    public int getOrder() {
        return 0;
    }

    @Override
    public ChatClientResponse adviseCall(ChatClientRequest request, CallAdvisorChain chain) {
        logRequest(request);
        ChatClientResponse response = chain.nextCall(request);
        logResponse(response);
        return response;
    }

    @Override
    public Flux<ChatClientResponse> adviseStream(ChatClientRequest request,
            StreamAdvisorChain chain) {
        logRequest(request);
        Flux<ChatClientResponse> responses = chain.nextStream(request);
        return new ChatClientMessageAggregator()
            .aggregateChatClientResponse(responses, this::logResponse);
    }

    private void logRequest(ChatClientRequest request) {
        logger.debug("request: {}", request);
    }

    private void logResponse(ChatClientResponse response) {
        logger.debug("response: {}", response);
    }
}
```

**Note on streaming:** The `ChatClientMessageAggregator` aggregates Flux responses into a single `ChatClientResponse`. This is read-only — you cannot alter the response in the aggregator.

### Pattern 2: Re-Reading Advisor (Modifying Request)

Augments the user's input before passing it down the chain.

```java
public class ReReadingAdvisor implements BaseAdvisor {

    private static final String DEFAULT_RE2_ADVISE_TEMPLATE = """
        {re2_input_query}
        Read the question again: {re2_input_query}
        """;

    private final String re2AdviseTemplate;
    private int order = 0;

    public ReReadingAdvisor() {
        this(DEFAULT_RE2_ADVISE_TEMPLATE);
    }

    public ReReadingAdvisor(String re2AdviseTemplate) {
        this.re2AdviseTemplate = re2AdviseTemplate;
    }

    @Override
    public ChatClientRequest before(ChatClientRequest request, AdvisorChain chain) {
        String augmentedText = PromptTemplate.builder()
            .template(this.re2AdviseTemplate)
            .variables(Map.of("re2_input_query",
                request.prompt().getUserMessage().getText()))
            .build()
            .render();

        return request.mutate()
            .prompt(request.prompt().augmentUserMessage(augmentedText))
            .build();
    }

    @Override
    public ChatClientResponse after(ChatClientResponse response, AdvisorChain chain) {
        return response;
    }

    @Override
    public int getOrder() {
        return this.order;
    }

    public ReReadingAdvisor withOrder(int order) {
        this.order = order;
        return this;
    }
}
```

### Pattern 3: Streaming Advisor (Reactive)

```java
@Override
public Flux<ChatClientResponse> adviseStream(ChatClientRequest request,
        StreamAdvisorChain chain) {
    return Mono.just(request)
        .publishOn(Schedulers.boundedElastic())
        .map(req -> {
            // pre-processing (can be blocking)
            return req;
        })
        .flatMapMany(req -> chain.nextStream(req))
        .map(response -> {
            // post-processing
            return response;
        });
}
```

### Pattern 4: Blocking/Short-Circuiting

An advisor can block the request by not calling `chain.next()`. It must fill the response itself.

```java
@Override
public ChatClientResponse adviseCall(ChatClientRequest request, CallAdvisorChain chain) {
    if (shouldBlock(request)) {
        return ChatClientResponse.builder()
            .withContent("Request blocked by safety advisor")
            .build();
    }
    return chain.nextCall(request);
}
```

## Advisor Context (advise-context)

The `advise-context` is a mutable map shared across the entire advisor chain. Use it to pass state between advisors.

```java
// Setting context in an advisor
@Override
public ChatClientResponse adviseCall(ChatClientRequest request, CallAdvisorChain chain) {
    ChatClientRequest modified = request.mutate()
        .updateContext(ctx -> ctx.put("key", "value"))
        .build();
    return chain.nextCall(modified);
}

// Reading context in another advisor
String value = (String) request.adviseContext().get("key");
```

## Best Practices

1. **Keep advisors focused** — single responsibility per advisor for better modularity
2. **Register at build time** — use `defaultAdvisors()` in ChatClient builder
3. **Use adviseContext for state sharing** — between advisors that need to communicate
4. **Implement both CallAdvisor and StreamAdvisor** — for maximum flexibility
5. **Carefully choose order** — understand stack semantics for request/response processing
6. **Use `@Order` annotation** — or implement `getOrder()` consistently
7. **Don't alter streaming responses** — `ChatClientMessageAggregator` is read-only for aggregation
8. **Prefer `BaseAdvisor` for simple before/after** — when you don't need direct chain access

## Advisor Chain Summary Table

| Advisor | Interface | Purpose | Order Hint |
|---|---|---|---|
| `MessageChatMemoryAdvisor` | CallAdvisor, StreamAdvisor | Conversation history as messages | Early |
| `PromptChatMemoryAdvisor` | CallAdvisor, StreamAdvisor | Conversation history in system text | Early |
| `VectorStoreChatMemoryAdvisor` | CallAdvisor, StreamAdvisor | Vector store memory retrieval | Early |
| `SafeGuardAdvisor` | CallAdvisor, StreamAdvisor | Content safety | Early (block) |
| `ReReadingAdvisor` | BaseAdvisor | RE2 reasoning enhancement | Early |
| `QuestionAnswerAdvisor` | CallAdvisor, StreamAdvisor | Naive RAG | Late (closest to LLM) |
| `RetrievalAugmentationAdvisor` | CallAdvisor, StreamAdvisor | Modular RAG | Late |
| `SimpleLoggerAdvisor` (custom) | CallAdvisor, StreamAdvisor | Observability | Middle |
