# AI Service — Quarkus LangChain4j

## @RegisterAiService

The central annotation. Marks an interface as an LLM-backed CDI bean:

```java
import io.quarkiverse.langchain4j.RegisterAiService;
import dev.langchain4j.service.SystemMessage;
import dev.langchain4j.service.UserMessage;
import jakarta.enterprise.context.ApplicationScoped;

@RegisterAiService
@ApplicationScoped
public interface PoemService {

    @SystemMessage("You are a professional poet who writes short, beautiful poems.")
    @UserMessage("Write a poem about {topic}. The poem should be {lines} lines long.")
    String writePoem(String topic, int lines);
}
```

**@RegisterAiService attributes:**

| Attribute | Purpose |
|---|---|
| `modelName` | Select a named provider config (multi-model setups) |
| `tools` | List of CDI bean classes whose `@Tool` methods are available |
| `chatMemorySupplier` | Class implementing `Supplier<ChatMemory>` |
| `retrievalAugmentor` | RAG augmentor CDI bean class |
| `moderationModelName` | Named moderation model |

## Prompt Templating

### @SystemMessage — Role Definition

```java
@SystemMessage("""
    You are a customer support agent for Acme Corp.
    Always be polite and professional.
    Do not discuss competitors.
    Today's date is {{current_date}}.
    """)
```

Variable substitution: `{paramName}` matches method parameter names automatically.

### @UserMessage — Per-Call Input

```java
// Simple interpolation
@UserMessage("Summarize the following text in {language}: {text}")
String summarize(String text, String language);

// Multi-line template
@UserMessage("""
    Customer: {customerName}
    Issue: {issueDescription}
    Priority: {priority}
    
    Provide a resolution plan.
    """)
String resolveSupportTicket(String customerName, String issueDescription, String priority);
```

### @UserMessage from File

```java
@UserMessage(fromResource = "prompts/analysis-prompt.txt")
String analyze(String data);
// File lives in src/main/resources/prompts/analysis-prompt.txt
```

## Chat Memory

### Per-Session Memory with @MemorySessionId

```java
@RegisterAiService
@SessionScoped                // CDI scope determines memory lifetime
public interface ChatbotService {

    @SystemMessage("You are a helpful chatbot.")
    String chat(@UserMessage String userMessage,
                @MemorySessionId String sessionId);
}
```

The `@MemorySessionId` parameter is used as the key to isolate memory per user/session. The parameter is NOT sent to the LLM.

### Configuring Memory Window

```properties
# Keep last N messages in memory (default: 10)
quarkus.langchain4j.chat-memory.max-messages=20
```

Custom memory supplier:

```java
import dev.langchain4j.memory.ChatMemory;
import dev.langchain4j.memory.chat.MessageWindowChatMemory;
import jakarta.enterprise.context.ApplicationScoped;
import java.util.function.Supplier;

@ApplicationScoped
public class MemoryConfig implements Supplier<ChatMemory> {

    @Override
    public ChatMemory get() {
        return MessageWindowChatMemory.withMaxMessages(15);
    }
}

@RegisterAiService(chatMemorySupplier = MemoryConfig.class)
@ApplicationScoped
public interface MyService { ... }
```

## Streaming Responses

Return `Multi<String>` to stream tokens as Server-Sent Events:

```java
import io.smallrye.mutiny.Multi;

@RegisterAiService
@ApplicationScoped
public interface StreamingAssistant {

    @SystemMessage("You are a helpful assistant.")
    Multi<String> chat(@UserMessage String message);
}
```

```java
// REST endpoint that streams
@GET
@Path("/stream")
@Produces(MediaType.SERVER_SENT_EVENTS)
public Multi<String> streamChat(@QueryParam("q") String question) {
    return assistant.chat(question);
}
```

## Structured Output (JSON Mode)

Return a Java record or class to get type-safe structured output:

```java
public record SentimentResult(
    String sentiment,       // POSITIVE, NEGATIVE, NEUTRAL
    double confidence,
    String reasoning
) {}

@RegisterAiService
@ApplicationScoped
public interface SentimentAnalyzer {

    @SystemMessage("Analyze the sentiment of the given text. Respond in JSON.")
    @UserMessage("Text: {text}")
    SentimentResult analyze(String text);
}
```

```java
// Usage
SentimentResult result = analyzer.analyze("I love this product!");
System.out.println(result.sentiment());   // POSITIVE
```

## Async / Reactive

Return `Uni<T>` for non-blocking single results:

```java
import io.smallrye.mutiny.Uni;

@RegisterAiService
@ApplicationScoped
public interface AsyncTranslator {

    @SystemMessage("You are a translator. Translate to {targetLanguage}.")
    @UserMessage("{text}")
    Uni<String> translate(String text, String targetLanguage);
}
```

## Multiple AI Services with Different Models

```java
// High-quality model for generation
@RegisterAiService(modelName = "gpt4o")
@ApplicationScoped
public interface ContentGenerator {
    String generate(@UserMessage String prompt);
}

// Fast/cheap model for classification
@RegisterAiService(modelName = "gpt4o-mini")
@ApplicationScoped
public interface ContentClassifier {
    String classify(@UserMessage String text);
}
```

## Common Pitfalls

- **Mismatched `{variable}` name** — parameter name in `@UserMessage` template must match the Java method parameter name exactly (case-sensitive)
- **`@SessionScoped` without `@MemorySessionId`** — memory will be shared across all callers in the same session; always use `@MemorySessionId` for per-user isolation
- **Blocking streaming consumer** — `Multi<String>` must be consumed reactively (e.g., via SSE endpoint); collecting it with `.collect()` defeats the purpose
- **`@RegisterAiService` + `@Singleton`** — use `@ApplicationScoped` instead; `@Singleton` bypasses the CDI proxy used by the extension
