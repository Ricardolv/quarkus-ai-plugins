# Advanced Topics: Advisors, MCP, Observability, Chat Memory

Reference: Spring AI 1.1.7

## Advisors API

**Detailed reference:** `references/advisors.md` — covers core components, execution flow, ordering semantics, built-in and custom advisor implementations, streaming patterns, and best practices.

The Advisor API intercepts, modifies, and enhances AI-driven interactions. It is the primary mechanism for defining guardrails — security, safety, and logic for pre/post-processing around LLM calls.

### Quick Reference

**Configuration:**
```java
ChatClient chatClient = ChatClient.builder(chatModel)
    .defaultAdvisors(
        MessageChatMemoryAdvisor.builder(chatMemory).build(),
        QuestionAnswerAdvisor.builder(vectorStore).build()
    )
    .build();

String response = chatClient.prompt()
    .advisors(a -> a.param(ChatMemory.CONVERSATION_ID, conversationId))
    .user(userText)
    .call()
    .content();
```

**Built-in advisors:** `MessageChatMemoryAdvisor`, `PromptChatMemoryAdvisor`, `VectorStoreChatMemoryAdvisor`, `QuestionAnswerAdvisor`, `RetrievalAugmentationAdvisor`, `ReReadingAdvisor`, `SafeGuardAdvisor`.

**Custom advisors:** Implement `CallAdvisor` and/or `StreamAdvisor`; use `BaseAdvisor` for simple before/after patterns.

## Chat Memory

```java
// Create chat memory with window of 20 messages
ChatMemory chatMemory = MessageWindowChatMemory.builder()
    .maxMessages(20)
    .build();

// Use with advisor
MessageChatMemoryAdvisor advisor = MessageChatMemoryAdvisor.builder(chatMemory)
    .build();
```

`CONVERSATION_ID` is **required** on every call using memory advisors:
```java
.advisors(a -> a.param(ChatMemory.CONVERSATION_ID, conversationId))
```

Backed by `ChatMemoryRepository`: `InMemoryChatMemoryRepository`, `JdbcChatMemoryRepository`, `CassandraChatMemoryRepository`, `Neo4jChatMemoryRepository`.

## Model Context Protocol (MCP)

MCP enables LLMs to interact with external tools through a standardized protocol.

### MCP Client (connecting to external tools)

```xml
<dependency>
    <groupId>org.springframework.ai</groupId>
    <artifactId>spring-ai-mcp-client-spring-boot-starter</artifactId>
</dependency>
```

Supported transports: STDIO, SSE, Streamable-HTTP.

### MCP Server (exposing tools)

```xml
<dependency>
    <groupId>org.springframework.ai</groupId>
    <artifactId>spring-ai-mcp-server-spring-boot-starter</artifactId>
</dependency>
```

Available server starters: STDIO/SSE, Streamable-HTTP, Stateless Streamable-HTTP.

### MCP Annotations

```java
// Client Annotations
@SystemPrompt("You are a helpful assistant")
@UserMessage("What is the weather?")
@ToolArg("location")

// Server Annotations
@Tool("getWeather")
@ToolParam(description = "City name")
```

## Observability

Spring AI provides metrics and tracing via Micrometer. Add `spring-boot-starter-actuator`.

### Metrics

| Metric | Type | Description |
|---|---|---|
| `gen_ai_client_operation_seconds` | Timer | ChatModel/EmbeddingModel operation duration |
| `gen_ai_client_token_usage_total` | Counter | Token consumption (input/output/total) |
| `gen_ai_chat_client_operation_seconds` | Timer | ChatClient operation duration |
| `db_vector_client_operation_seconds` | Timer | Vector store operation duration |

### Observability Configuration

```yaml
spring:
  ai:
    chat:
      client:
        observations:
          log-prompt: true         # Log ChatClient prompt content
          log-completion: true      # Log ChatClient completion content
    chat:
      observations:
        log-prompt: true            # Log chat model prompt content
        log-completion: true        # Log chat model completion content
    tools:
      observations:
        include-content: true       # Include tool call args/results
    vectorstore:
      observations:
        log-query-response: true    # Log vector store response content
```

### High Cardinality Keys (traces only)

- `gen_ai.prompt` / `gen_ai.completion` — Full prompt and response content
- `gen_ai.request.temperature` / `gen_ai.request.max_tokens` — Model request params
- `gen_ai.usage.input_tokens` / `gen_ai.usage.output_tokens` — Token counts
- `spring.ai.chat.client.tool.names` — Tool names
- `spring.ai.chat.client.conversation.id` — Conversation ID
- `db.vector.query.content` / `db.vector.query.filter` — Vector search params

## Image Models

```java
@Autowired
private ImageModel imageModel;

ImageOptions options = ImageOptionsBuilder()
    .withModel("dall-e-3")
    .withHeight(1024)
    .withWidth(1024)
    .build();

ImageResponse response = imageModel.call(
    new ImagePrompt("A cat wearing a hat", options));
```

## Audio Models

```java
// Transcription
@Autowired
private AudioTranscriptionModel transcriptionModel;

// Text-to-Speech
@Autowired
private AudioSpeechModel speechModel;
```

## Embedding Models

```java
@Autowired
private EmbeddingModel embeddingModel;

List<Double> embedding = embeddingModel.embed("Some text");
```

## Supported AI Providers

- OpenAI, Azure OpenAI, Anthropic, Ollama, Google Vertex AI Gemini, Google GenAI
- Amazon Bedrock, Mistral AI, DeepSeek, Groq, Hugging Face
- MiniMax, Moonshot AI, NVIDIA, Perplexity AI, OCI Generative AI
- QianFan, ZhiPu AI, Docker Model Runner, OpenAI SDK (Official)
