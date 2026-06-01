# Advanced Topics — Quarkus LangChain4j

## Chat Memory Persistence

By default, `MessageWindowChatMemory` stores messages in-memory. For persistence across restarts, use a backend-backed store.

### Redis-Backed Memory

```xml
<dependency>
  <groupId>io.quarkiverse.langchain4j</groupId>
  <artifactId>quarkus-langchain4j-redis</artifactId>
</dependency>
```

```properties
quarkus.redis.hosts=redis://localhost:6379
quarkus.langchain4j.chat-memory.redis.ttl=86400   # 24h TTL in seconds
```

### Custom ChatMemoryStore

```java
import dev.langchain4j.store.memory.chat.ChatMemoryStore;
import dev.langchain4j.data.message.ChatMessage;
import jakarta.enterprise.context.ApplicationScoped;
import jakarta.inject.Inject;
import java.util.List;

@ApplicationScoped
public class PostgresChatMemoryStore implements ChatMemoryStore {

    @Inject ChatMessageRepository repo;

    @Override
    public List<ChatMessage> getMessages(Object memoryId) {
        return repo.findBySessionId(memoryId.toString());
    }

    @Override
    public void updateMessages(Object memoryId, List<ChatMessage> messages) {
        repo.saveAll(memoryId.toString(), messages);
    }

    @Override
    public void deleteMessages(Object memoryId) {
        repo.deleteBySessionId(memoryId.toString());
    }
}
```

## Observability — Micrometer Metrics

Add the Micrometer extension:

```xml
<dependency>
  <groupId>io.quarkus</groupId>
  <artifactId>quarkus-micrometer-registry-prometheus</artifactId>
</dependency>
```

Quarkus LangChain4j automatically registers metrics when Micrometer is present:

| Metric | Description |
|---|---|
| `langchain4j.aiservice.duration` | Timer per AI service method |
| `langchain4j.aiservice.calls` | Counter of AI calls |
| `langchain4j.model.input.tokens` | Input token count histogram |
| `langchain4j.model.output.tokens` | Output token count histogram |

Define the AI service as normal — metrics are injected automatically:

```java
@RegisterAiService
@ApplicationScoped
public interface PoemAiService {

    @SystemMessage("You are a professional poet")
    @UserMessage("Write a poem about {topic}. The poem should be {lines} lines long")
    String writeAPoem(String topic, int lines);
}
```

Access metrics at `GET /q/metrics`.

## Observability — OpenTelemetry Tracing

```xml
<dependency>
  <groupId>io.quarkus</groupId>
  <artifactId>quarkus-opentelemetry</artifactId>
</dependency>
```

```properties
quarkus.otel.exporter.otlp.endpoint=http://localhost:4317
quarkus.otel.service.name=my-ai-service
```

LangChain4j AI service calls, tool invocations, and embedding operations are automatically traced as spans. No code changes required.

## MCP — Model Context Protocol Client

Connect to external MCP servers (tools exposed by third-party services):

```xml
<dependency>
  <groupId>io.quarkiverse.langchain4j</groupId>
  <artifactId>quarkus-langchain4j-mcp</artifactId>
</dependency>
```

```properties
# HTTP SSE transport
quarkus.langchain4j.mcp.my-server.transport-type=http
quarkus.langchain4j.mcp.my-server.url=http://mcp-server:8080/sse

# stdio transport (local process)
quarkus.langchain4j.mcp.local-tool.transport-type=stdio
quarkus.langchain4j.mcp.local-tool.command=python,/path/to/mcp_server.py
```

```java
import io.quarkiverse.langchain4j.mcp.runtime.McpToolBox;

@RegisterAiService
@ApplicationScoped
public interface McpAgent {

    @SystemMessage("You can use external tools to answer questions.")
    @McpToolBox("my-server")        // references the configured MCP server name
    String answer(@UserMessage String question);
}
```

## Guard Rails — Input/Output Validation

### Custom Input Guard

```java
import io.quarkiverse.langchain4j.guardrails.InputGuardrail;
import io.quarkiverse.langchain4j.guardrails.InputGuardrailResult;
import jakarta.enterprise.context.ApplicationScoped;

@ApplicationScoped
public class ProfanityGuard implements InputGuardrail {

    private static final List<String> BLOCKED = List.of("badword1", "badword2");

    @Override
    public InputGuardrailResult validate(dev.langchain4j.data.message.UserMessage userMessage) {
        String text = userMessage.singleText();
        boolean hasProfanity = BLOCKED.stream().anyMatch(text::containsIgnoringCase);
        return hasProfanity
            ? InputGuardrailResult.failure("Inappropriate content detected")
            : InputGuardrailResult.success();
    }
}
```

```java
import io.quarkiverse.langchain4j.guardrails.InputGuardrails;

@RegisterAiService
@ApplicationScoped
public interface SafeAssistant {

    @InputGuardrails(ProfanityGuard.class)
    @SystemMessage("You are a helpful assistant.")
    String chat(@UserMessage String userMessage);
}
```

### Output Guard (Hallucination Detection)

```java
import io.quarkiverse.langchain4j.guardrails.OutputGuardrail;
import io.quarkiverse.langchain4j.guardrails.OutputGuardrailResult;

@ApplicationScoped
public class FactCheckGuard implements OutputGuardrail {

    @Override
    public OutputGuardrailResult validate(dev.langchain4j.service.output.OutputGuardrailParams params) {
        String response = params.responseAsString();
        if (response.contains("I don't know") || response.length() < 10) {
            return OutputGuardrailResult.fatal("Response quality too low");
        }
        return OutputGuardrailResult.success();
    }
}
```

## Content Moderation

Use a dedicated moderation model to screen inputs/outputs:

```xml
<dependency>
  <groupId>io.quarkiverse.langchain4j</groupId>
  <artifactId>quarkus-langchain4j-openai</artifactId>
</dependency>
```

```properties
quarkus.langchain4j.openai.moderation-model.enabled=true
```

```java
import io.quarkiverse.langchain4j.guardrails.InputGuardrails;
import io.quarkiverse.langchain4j.openai.guardrails.OpenAiModerationGuardrail;

@RegisterAiService
@ApplicationScoped
public interface ModeratedService {

    @InputGuardrails(OpenAiModerationGuardrail.class)
    @SystemMessage("You are a helpful assistant.")
    String chat(@UserMessage String message);
}
```

## Logging AI Requests and Responses

```properties
# Log raw HTTP request/response (dev/debug only — sensitive data)
quarkus.langchain4j.openai.log-requests=true
quarkus.langchain4j.openai.log-responses=true

# Structured audit logging via CDI observer
```

```java
import io.quarkiverse.langchain4j.events.ChatCompletionRequestCreatedEvent;
import jakarta.enterprise.event.Observes;
import jakarta.enterprise.context.ApplicationScoped;

@ApplicationScoped
public class AuditLogger {

    void onRequest(@Observes ChatCompletionRequestCreatedEvent event) {
        log.info("AI call model={} tokens_estimate={}",
            event.request().model(), event.request().messages().size());
    }
}
```

## Common Pitfalls

- **Metrics not appearing** — ensure `quarkus-micrometer-registry-prometheus` (or another registry) is in the classpath; LangChain4j only registers metrics when a MeterRegistry CDI bean is present
- **MCP server unreachable at startup** — set `quarkus.langchain4j.mcp.<name>.fail-if-not-connected=false` to allow graceful degradation
- **Guard rail blocking all responses** — test guards in isolation with unit tests before wiring to the AI service; a buggy guard can silently reject all responses
- **Memory leak with `@ApplicationScoped` + `@MemorySessionId`** — application-scoped memory grows unboundedly; always set a `max-messages` window or use a TTL-backed store (Redis)
