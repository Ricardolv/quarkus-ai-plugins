---
name: spring-boot-ai
description: Expert guidance for Spring AI 1.1.7 integration with Spring Boot. Use when setting up AI model connections (OpenAI, Anthropic, Ollama, etc.); implementing ChatClient fluent API for LLM interactions; using Tool Calling for function execution; building RAG pipelines with VectorStore and Document ETL; configuring Advisors for chat memory, question-answering, and cross-cutting concerns; using MCP for Model Context Protocol; enabling observability with Micrometer; or working with embedding/image/audio models. Follows Spring AI conventions.
---

# Spring Boot AI

## Overview

Expert guidance for integrating AI capabilities with **Spring Boot 4** and **Spring AI 1.1.7**. Covers the full AI integration lifecycle: model connectivity, chat client API, tool calling, retrieval augmented generation, vector stores, advisors, MCP, and production observability.

**Key Capabilities:**
- ChatModel/StreamingChatModel abstraction across 20+ AI providers
- ChatClient fluent API for synchronous and streaming interactions
- Tool Calling with @Tool annotation and function-based tools
- RAG pipelines with VectorStore, Document ETL, and Query Augmentation
- Advisor API for chat memory, Q&A, and cross-cutting concerns
- VectorStore abstraction over 20+ vector database providers
- Model Context Protocol (MCP) client/server support
- Observability with Micrometer metrics and distributed tracing
- Image, Audio, and Embedding model support
- Structured Output conversion to POJOs

## When to Use

**Setup & Configuration:**
- "Configure Spring AI with OpenAI/Anthropic/Ollama"
- "Set up multiple AI model providers in one application"
- "Configure chat model options (temperature, max tokens)"

**Chat Client API:**
- "Use ChatClient fluent API for LLM interactions"
- "Implement streaming chat responses"
- "Convert AI output to Java records/POJOs with entity()"

**Tool Calling:**
- "Define tools with @Tool annotation for AI function calling"
- "Create weather/database lookup tools for LLM"
- "Use FunctionToolCallback for programmatic tool definition"

**RAG & Vector Stores:**
- "Build a RAG pipeline with QuestionAnswerAdvisor"
- "Load documents into a vector store for similarity search"
- "Implement dynamic filter expressions for vector search"

**Advisors:**
- "Add chat conversation memory with MessageChatMemoryAdvisor"
- "Implement content safety with SafeGuardAdvisor"
- "Build custom advisors for logging or prompt transformation"

**MCP:**
- "Set up MCP client to connect to external tools"
- "Create MCP server with Spring Boot"

**Observability:**
- "Enable Micrometer metrics for AI operations"
- "Trace chat model and vector store interactions"

## Instructions

### 1. Analyze the Request

Identify the task type: model setup, ChatClient usage, tool calling, RAG, vector store, advisor configuration, MCP, or observability.

### 2. Load Relevant Reference Documentation

- **Setup and configuration** → `references/getting-started.md`
- **Chat Model and Chat Client API** → `references/chat-model-and-client.md`
- **Tool Calling (function calling, action capabilities, tool execution)** → `references/tool-calling.md`
- **RAG (retrieval augmented generation, ETL pipeline)** → `references/tools-and-rag.md`
- **Vector Stores** → `references/vector-stores.md`
- **Advisors API (guardrails, pre/post-processing, memory, safety)** → `references/advisors.md`
- **Evaluation Testing (quality sensors, relevancy, fact-checking, LLM-as-a-Judge)** → `references/evaluation.md`
- **Advanced topics (MCP, Observability, Chat Memory, Image/Audio models)** → `references/advanced-topics.md`

### 3. Implement Following Best Practices

- Use ChatClient over ChatModel directly for cleaner fluent API
- Prefer `@Tool` annotation for simple tool definitions; use `FunctionToolCallback` for complex cases
- Enable system text defaults at build time, not per-request
- Use `QuestionAnswerAdvisor` with `VectorStore` for RAG
- Configure `spring.ai.chat.client.enabled=false` when using multiple models
- Add `spring-boot-starter-webflux` dependency for streaming support
- Enable observability with `spring-boot-starter-actuator`
- Use `SearchRequest` with `filterExpression` for precise vector search
- Register advisors with `defaultAdvisors()` at ChatClient build time
- Always supply `ChatMemory.CONVERSATION_ID` param when using memory advisors

### 4. Validate

- Verify ChatClient builder config matches target AI provider
- Check ToolCallback definitions have unique names and clear descriptions
- Ensure streaming endpoints have webflux dependency
- Validate RAG pipeline: document loading → embedding → similarity search → response generation
- Confirm advisor chain order matches intended execution flow
- Verify MCP client/server configurations match transport protocol
- Check Micrometer metrics are exported for `gen_ai_client_operation` and `db_vector_client_operation`

## Bundled Resources

**`references/getting-started.md`** - Project setup, dependency configuration, Spring Boot auto-configuration for AI models and vector stores, BOM and starter dependencies, connection properties, multiple model configuration, and basic ChatClient hello world.

**`references/chat-model-and-client.md`** - ChatModel/StreamingChatModel interfaces, ChatClient fluent API (call/stream, content/entity/chatResponse), Prompt and Message types, ChatOptions, structured output conversion, prompt templates, default system text, streaming responses, and model-specific options.

**`references/tool-calling.md`** - Tool Calling API deep-dive: overview and quick start (information retrieval, taking action), core architecture (ToolCallback, ToolCallingManager, ToolCallbackResolver), declarative specification with @Tool/@ToolParam, programmatic specification with MethodToolCallback and FunctionToolCallback, dynamic @Bean specification, ToolDefinition and JSON Schema customization, result conversion, ToolContext for passing extra data, Return Direct, framework/advisor/user-controlled tool execution, ToolCallAdvisor integration, exception handling with ToolExecutionExceptionProcessor, tool argument augmentation for reasoning/metadata, and observability.

**`references/tools-and-rag.md`** - RAG with QuestionAnswerAdvisor and RetrievalAugmentationAdvisor, Modular RAG architecture (query transformation, document retrieval, query expansion), ETL pipeline, and tool calling quick reference.

**`references/vector-stores.md`** - VectorStore and VectorStoreRetriever interfaces, SearchRequest builder, similarity search with filters, metadata filter expressions (Filter.Expression), batch strategy (TokenCountBatchingStrategy), schema initialization, document deletion, and supported vector store implementations.

**`references/advisors.md`** - Advisors API deep-dive: core components (CallAdvisor, StreamAdvisor, AdvisorChain), execution flow with stack semantics, advisor ordering, configuration in ChatClient (build-time defaultAdvisors, runtime params), built-in advisors (MessageChatMemoryAdvisor, PromptChatMemoryAdvisor, VectorStoreChatMemoryAdvisor, QuestionAnswerAdvisor, RetrievalAugmentationAdvisor, ReReadingAdvisor, SafeGuardAdvisor), custom advisor patterns (logging, RE2, reactive, blocking), advise-context for state sharing, and best practices.

**`references/evaluation.md`** - Evaluation Testing: Evaluator API (Evaluator interface, EvaluationRequest, EvaluationResponse), RelevancyEvaluator for RAG quality validation (default and custom prompt templates), FactCheckingEvaluator for hallucination detection (Bespoke-Minicheck), LLM-as-a-Judge pattern (direct assessment, pairwise comparison), SelfRefineEvaluationAdvisor using recursive advisors for self-refining evaluation loops with feedback-driven retry, best practices for bias mitigation and judge model selection.

**`references/advanced-topics.md`** - MCP client/server boot starters, observability with Micrometer (ChatClient, ChatModel, VectorStore metrics), Chat Memory (MessageWindowChatMemory, ChatMemoryRepository), Image/Audio/Embedding models, and supported AI providers.
