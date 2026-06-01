---
name: quarkus-ai
description: >
  Expert guidance for AI integration in Quarkus 3.36.0 using Quarkus LangChain4j.
  Use when defining AI service interfaces with @RegisterAiService; configuring LLM
  providers (OpenAI, Anthropic, Ollama, Mistral); implementing tool calling with @Tool
  and @ToolBox; building RAG pipelines with EmbeddingStore and EmbeddingStoreContentRetriever;
  managing conversation memory with MessageWindowChatMemory; enabling streaming responses;
  adding observability with Micrometer and OpenTelemetry; or connecting to vector stores
  (pgvector, Redis, Chroma, MongoDB Atlas). Follows Quarkus LangChain4j conventions.
---

# Quarkus AI — LangChain4j Integration

## Overview

Expert guidance for integrating Large Language Models into **Quarkus 3.36.0** applications using **Quarkus LangChain4j**. Provides declarative AI services via `@RegisterAiService`, tool calling, RAG pipelines, chat memory, streaming, and production observability.

**Key Capabilities:**
- Declarative AI service interfaces with `@RegisterAiService`
- `@SystemMessage` and `@UserMessage` for prompt engineering
- Tool calling with `@Tool`-annotated CDI beans and `@ToolBox`
- RAG with `EmbeddingStore`, `EmbeddingStoreContentRetriever`, `RetrievalAugmentor`
- Chat memory with `MessageWindowChatMemory` and `@MemorySessionId`
- Streaming responses with `Multi<String>`
- Structured output (JSON to POJO mapping)
- 20+ supported LLM providers (OpenAI, Anthropic, Ollama, Mistral, Bedrock…)
- Vector stores: pgvector, Redis, Chroma, MongoDB Atlas, Pinecone, Qdrant
- Observability: Micrometer metrics + OpenTelemetry tracing
- MCP (Model Context Protocol) client support
- Guard rails and content moderation

## When to Use

**AI Service Setup:**
- "Connect my Quarkus app to OpenAI / Anthropic / Ollama"
- "Create a declarative AI service interface"
- "Configure temperature and max tokens for my LLM"

**Tool Calling:**
- "Let the LLM call my database query method"
- "Define tools so the AI can check the weather or run calculations"

**RAG:**
- "Build a document Q&A pipeline"
- "Index PDFs into a vector store and retrieve relevant chunks"
- "Connect my AI service to a pgvector database"

**Chat Memory:**
- "Keep conversation history per user session"
- "Limit memory to the last 10 messages"

**Streaming:**
- "Stream the LLM response token by token to the browser"

**Observability:**
- "Track AI call latency and token usage with Micrometer"
- "Trace AI requests with OpenTelemetry"

## Getting Started

```xml
<!-- pom.xml — choose one provider -->
<dependency>
  <groupId>io.quarkiverse.langchain4j</groupId>
  <artifactId>quarkus-langchain4j-openai</artifactId>
  <version>0.22.0</version>
</dependency>
<!-- or: quarkus-langchain4j-anthropic, quarkus-langchain4j-ollama -->
```

```java
import io.quarkiverse.langchain4j.RegisterAiService;
import dev.langchain4j.service.SystemMessage;
import dev.langchain4j.service.UserMessage;
import jakarta.enterprise.context.ApplicationScoped;

@RegisterAiService
@ApplicationScoped
public interface AssistantService {

    @SystemMessage("You are a helpful assistant. Be concise.")
    @UserMessage("Answer this question: {question}")
    String answer(String question);
}
```

```properties
# application.properties
quarkus.langchain4j.openai.api-key=${OPENAI_API_KEY}
quarkus.langchain4j.openai.chat-model.model-name=gpt-4o-mini
quarkus.langchain4j.openai.chat-model.temperature=0.7
```

## Instructions

### 1. Classify the Request

- **AI service setup** — provider config, @RegisterAiService, prompt templates
- **Tool calling** — @Tool, @ToolBox, tool CDI beans, result handling
- **RAG** — embedding store config, document ingestion, retriever, augmentor
- **Chat memory** — MessageWindowChatMemory, @MemorySessionId, session scoping
- **Streaming** — Multi<String> return type, SSE endpoint
- **Structured output** — JSON-mode, POJO response type
- **Observability** — Micrometer metrics, OpenTelemetry tracing

### 2. Load Relevant Reference Files

- **Provider setup & basic AI service** → `references/getting-started.md`
- **AI service prompts, memory, streaming, structured output** → `references/ai-service.md`
- **Tool calling with @Tool / @ToolBox** → `references/tool-calling.md`
- **RAG pipelines and vector stores** → `references/rag-and-vector-stores.md`
- **Chat memory, MCP, observability, guard rails** → `references/advanced-topics.md`

### 3. Apply Quarkus LangChain4j Best Practices

- Use `@RegisterAiService` on an interface — never implement the interface yourself
- Annotate AI service interfaces with `@ApplicationScoped` (or `@SessionScoped` for per-session memory)
- Place `@SystemMessage` at the interface level for role instructions; `@UserMessage` on each method
- Use `@ToolBox(MyTools.class)` on the method (not the interface) to scope tools per operation
- Keep `@Tool`-annotated beans `@ApplicationScoped` and stateless; inject repositories as needed
- For RAG, configure `EmbeddingStoreContentRetriever` as a CDI bean and reference it in `@RegisterAiService(retrievalAugmentor = ...)`
- Use `@MemorySessionId` parameter to isolate memory per user/session
- For streaming, return `Multi<String>` and expose via SSE (`@Produces(MediaType.SERVER_SENT_EVENTS)`)
- Always set `quarkus.langchain4j.<provider>.chat-model.model-name` explicitly — no implicit defaults in production

### 4. Validate Before Returning

- Check that `@RegisterAiService` is on an **interface**, not a class
- Verify the provider extension (`quarkus-langchain4j-openai` etc.) is in pom.xml
- Confirm API key is injected via environment variable expression (`${OPENAI_API_KEY}`), not hardcoded
- Ensure `@Tool` methods are in `@ApplicationScoped` CDI beans (not static methods)
- For RAG, verify embedding model and chat model providers are both configured

## References

- **[getting-started.md](./references/getting-started.md)** — Extension setup, provider configuration, basic @RegisterAiService, application.properties keys
- **[ai-service.md](./references/ai-service.md)** — @UserMessage/@SystemMessage, @MemorySessionId, Multi<String> streaming, structured output, multiple model config
- **[tool-calling.md](./references/tool-calling.md)** — @Tool annotation, @ToolBox, tool CDI beans, result handling, hallucinated tool call strategy
- **[rag-and-vector-stores.md](./references/rag-and-vector-stores.md)** — EmbeddingStore, document ingestion ETL, EmbeddingStoreContentRetriever, RetrievalAugmentor, pgvector/Redis/Chroma setup
- **[advanced-topics.md](./references/advanced-topics.md)** — Chat memory persistence, MCP client, Micrometer metrics, OpenTelemetry tracing, guard rails, content moderation

## Related Skills

- **quarkus-rest** — Exposing AI services via REST endpoints
- **quarkus-redis** — Using Redis as a vector store or chat memory backend
- **quarkus-mongodb** — Using MongoDB Atlas as a vector store
