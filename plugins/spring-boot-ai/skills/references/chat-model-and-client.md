# Chat Model and Chat Client API

Reference: Spring AI 1.1.7
Source: https://docs.spring.io/spring-ai/reference/api/chatmodel.html

## ChatModel Interface

```java
public interface ChatModel extends Model<Prompt, ChatResponse>, StreamingChatModel {
    default String call(String message) { ... }
    ChatResponse call(Prompt prompt);
}
```

```java
public interface StreamingChatModel extends StreamingModel<Prompt, ChatResponse> {
    default Flux<String> stream(String message) { ... }
    Flux<ChatResponse> stream(Prompt prompt);
}
```

## Prompt and Message

```java
public class Prompt implements ModelRequest<List<Message>> {
    private final List<Message> messages;
    private ChatOptions modelOptions;
}
```

Message types: `UserMessage`, `SystemMessage`, `AssistantMessage`, `ToolResponseMessage`. Multimodal messages implement `MediaContent`.

## Chat Options

```java
public interface ChatOptions extends ModelOptions {
    String getModel();
    Float getFrequencyPenalty();
    Integer getMaxTokens();
    Float getPresencePenalty();
    List<String> getStopSequences();
    Float getTemperature();
    Integer getTopK();
    Float getTopP();
    ChatOptions copy();
}
```

Model-specific options (e.g., `OpenAiChatOptions`) provide additional properties. Startup options merge with per-request options, with runtime options taking precedence.

## ChatResponse

```java
public class ChatResponse implements ModelResponse<Generation> {
    ChatResponseMetadata getMetadata();
    List<Generation> getResults();
}
```

`Generation` wraps `AssistantMessage` and `ChatGenerationMetadata` (including `finishReason`).

## ChatClient Fluent API

### Creating a ChatClient

```java
// Simple create
ChatClient chatClient = ChatClient.create(chatModel);

// With builder
ChatClient chatClient = ChatClient.builder(chatModel)
    .defaultSystem("You are a helpful assistant")
    .build();
```

### Basic Usage

```java
String response = chatClient.prompt()
    .user("Tell me a joke")
    .call()
    .content();
```

### Response Types

```java
// String content
String content = chatClient.prompt().user("Hi").call().content();

// ChatResponse with metadata
ChatResponse response = chatClient.prompt().user("Hi").call().chatResponse();

// Entity (POJO mapping)
record ActorFilms(String actor, List<String> movies) {}
ActorFilms actorFilms = chatClient.prompt()
    .user("Generate filmography for a random actor")
    .call()
    .entity(ActorFilms.class);

// ParameterizedTypeReference for collections
List<ActorFilms> films = chatClient.prompt()
    .user("Generate filmography of 5 movies for Tom Hanks")
    .call()
    .entity(new ParameterizedTypeReference<List<ActorFilms>>() {});

// ResponseEntity for both ChatResponse and entity
ResponseEntity<ActorFilms> re = chatClient.prompt()
    .user("Generate filmography for a random actor")
    .call()
    .responseEntity(ActorFilms.class);
```

### Streaming

```java
// Stream String content
Flux<String> output = chatClient.prompt()
    .user("Tell me a joke")
    .stream()
    .content();

// Stream ChatResponse
Flux<ChatResponse> responses = chatClient.prompt()
    .user("Tell me a joke")
    .stream()
    .chatResponse();
```

### Native Structured Output

```java
ActorFilms actorFilms = chatClient.prompt()
    .advisors(AdvisorParams.ENABLE_NATIVE_STRUCTURED_OUTPUT)
    .user("Generate the filmography for a random actor.")
    .call()
    .entity(ActorFilms.class);
```

### Prompt Templates with Parameters

```java
String answer = chatClient.prompt()
    .user(u -> u
        .text("Tell me the names of 5 movies whose soundtrack was composed by {composer}")
        .param("composer", "John Williams"))
    .call()
    .content();
```

### Custom Template Delimiters

```java
String answer = chatClient.prompt()
    .user(u -> u
        .text("Tell me the names of 5 movies soundtracked by <composer>")
        .param("composer", "John Williams"))
    .templateRenderer(StTemplateRenderer.builder()
        .startDelimiterToken('<').endDelimiterToken('>').build())
    .call()
    .content();
```

## Defaults with ChatClient.Builder

### Default System Text

```java
@Configuration
class Config {
    @Bean
    ChatClient chatClient(ChatClient.Builder builder) {
        return builder
            .defaultSystem("You are a friendly chat bot that answers in the voice of a {voice}")
            .build();
    }
}
```

```java
@RestController
class AIController {
    @GetMapping("/ai")
    Map<String, String> completion(@RequestParam String message, String voice) {
        return Map.of("completion",
            chatClient.prompt()
                .system(sp -> sp.param("voice", voice))
                .user(message)
                .call()
                .content());
    }
}
```

### Other Defaults

```java
ChatClient chatClient = ChatClient.builder(chatModel)
    .defaultOptions(ChatOptions.builder().temperature(0.5).build())
    .defaultSystem("You are a helpful assistant")
    .defaultFunctions("currentWeather")
    .defaultAdvisors(QuestionAnswerAdvisor.builder(vectorStore).build())
    .build();
```

## Message Metadata

```java
String response = chatClient.prompt()
    .user(u -> u.text("What's the weather like?")
        .metadata("messageId", "msg-123")
        .metadata("userId", "user-456"))
    .call()
    .content();
```

## Implementation Notes

- Non-streaming uses Servlet stack, streaming uses Reactive stack
- `spring-boot-starter-webflux` required for streaming
- Tool calling is imperative (blocking)
- Due to Spring Boot 3.4 bug, set `spring.http.client.factory=jdk` when using ImageModel
