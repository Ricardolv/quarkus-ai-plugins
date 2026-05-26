# Getting Started with Spring AI

Reference: Spring AI 1.1.7 — Spring Boot 4.0.6
Source: https://docs.spring.io/spring-ai/reference/getting-started.html

## Dependency Management (BOM)

```xml
<dependencyManagement>
    <dependencies>
        <dependency>
            <groupId>org.springframework.ai</groupId>
            <artifactId>spring-ai-bom</artifactId>
            <version>1.1.7</version>
            <type>pom</type>
            <scope>import</scope>
        </dependency>
    </dependencies>
</dependencyManagement>
```

```groovy
dependencies {
  implementation platform("org.springframework.ai:spring-ai-bom:1.1.7")
}
```

Spring AI 1.1.7 supports Spring Boot 3.4.x and 3.5.x. Artifacts are available on Maven Central for releases. For snapshots, add Spring snapshot repositories.

## Starter Dependencies

### Chat Models

```xml
<dependency>
    <groupId>org.springframework.ai</groupId>
    <artifactId>spring-ai-starter-model-openai</artifactId>
</dependency>
```

Other starters: `spring-ai-starter-model-anthropic`, `spring-ai-starter-model-ollama`, `spring-ai-starter-model-azure-openai`, `spring-ai-starter-model-vertex-ai-gemini`, `spring-ai-starter-model-mistral-ai`, `spring-ai-starter-model-bedrock-converse`.

### Vector Stores

```xml
<dependency>
    <groupId>org.springframework.ai</groupId>
    <artifactId>spring-ai-starter-vector-store-pgvector</artifactId>
</dependency>
```

Other starters: `spring-ai-starter-vector-store-redis`, `spring-ai-starter-vector-store-chroma`, `spring-ai-starter-vector-store-qdrant`, `spring-ai-starter-vector-store-pinecone`, `spring-ai-starter-vector-store-mongodb-atlas`.

### RAG / Advisors

```xml
<dependency>
   <groupId>org.springframework.ai</groupId>
   <artifactId>spring-ai-advisors-vector-store</artifactId>
</dependency>
```

For Modular RAG:
```xml
<dependency>
   <groupId>org.springframework.ai</groupId>
   <artifactId>spring-ai-rag</artifactId>
</dependency>
```

## Spring Boot Auto-Configuration

### OpenAI

```yaml
spring:
  ai:
    openai:
      api-key: ${OPENAI_API_KEY}
      chat:
        options:
          model: gpt-4o
          temperature: 0.7
```

### Anthropic

```yaml
spring:
  ai:
    anthropic:
      api-key: ${ANTHROPIC_API_KEY}
      chat:
        options:
          model: claude-3-5-sonnet-20241022
```

### Ollama

```yaml
spring:
  ai:
    ollama:
      base-url: http://localhost:11434
      chat:
        options:
          model: llama3.2
```

### PGVector

```yaml
spring:
  ai:
    vectorstore:
      pgvector:
        initialize-schema: true
        index-type: HNSW
        distance-type: COSINE_DISTANCE
        dimensions: 1536
```

## Multiple Chat Models

Disable auto-configuration for ChatClient.Builder:

```yaml
spring:
  ai:
    chat:
      client:
        enabled: false
```

Then define beans manually:

```java
@Configuration
public class ChatClientConfig {

    @Bean
    public ChatClient openAiChatClient(OpenAiChatModel chatModel) {
        return ChatClient.create(chatModel);
    }

    @Bean
    public ChatClient anthropicChatClient(AnthropicChatModel chatModel) {
        return ChatClient.create(chatModel);
    }
}
```

## Hello World

```java
@RestController
class AIController {

    private final ChatClient chatClient;

    AIController(ChatClient.Builder builder) {
        this.chatClient = builder.build();
    }

    @GetMapping("/ai")
    String generate(@RequestParam(defaultValue = "Tell me a joke") String message) {
        return chatClient.prompt()
            .user(message)
            .call()
            .content();
    }
}
```

## Key Properties

| Property | Default | Description |
|---|---|---|
| `spring.ai.openai.api-key` | — | OpenAI API key |
| `spring.ai.openai.chat.options.model` | gpt-4o | Model name |
| `spring.ai.openai.chat.options.temperature` | 0.7 | Response creativity |
| `spring.ai.anthropic.api-key` | — | Anthropic API key |
| `spring.ai.anthropic.chat.options.model` | claude-3-5-sonnet-20241022 | Model name |
| `spring.ai.ollama.base-url` | http://localhost:11434 | Ollama server URL |
| `spring.ai.ollama.chat.options.model` | llama3.2 | Model name |
| `spring.ai.vectorstore.pgvector.initialize-schema` | false | Auto-create schema |
| `spring.ai.vectorstore.pgvector.dimensions` | 1536 | Vector dimensions |
| `spring.ai.chat.client.enabled` | true | Auto-configure ChatClient.Builder |
| `spring.ai.chat.observations.log-prompt` | false | Log prompt content |
| `spring.ai.chat.observations.log-completion` | false | Log completion content |
