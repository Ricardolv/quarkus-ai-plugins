# Getting Started — Quarkus LangChain4j

## Extension Setup

Add the BOM and one provider extension:

```xml
<!-- pom.xml -->
<dependencyManagement>
  <dependencies>
    <dependency>
      <groupId>io.quarkiverse.langchain4j</groupId>
      <artifactId>quarkus-langchain4j-bom</artifactId>
      <version>0.22.0</version>
      <type>pom</type>
      <scope>import</scope>
    </dependency>
  </dependencies>
</dependencyManagement>

<dependencies>
  <!-- Choose ONE chat provider -->
  <dependency>
    <groupId>io.quarkiverse.langchain4j</groupId>
    <artifactId>quarkus-langchain4j-openai</artifactId>
  </dependency>
  <!-- alternatives:
    quarkus-langchain4j-anthropic
    quarkus-langchain4j-ollama
    quarkus-langchain4j-mistral-ai
    quarkus-langchain4j-hugging-face
    quarkus-langchain4j-bedrock
    quarkus-langchain4j-vertex-ai-gemini
  -->
</dependencies>
```

## Provider Configuration

### OpenAI

```properties
quarkus.langchain4j.openai.api-key=${OPENAI_API_KEY}
quarkus.langchain4j.openai.chat-model.model-name=gpt-4o-mini
quarkus.langchain4j.openai.chat-model.temperature=0.7
quarkus.langchain4j.openai.chat-model.max-tokens=1024
quarkus.langchain4j.openai.timeout=30s
quarkus.langchain4j.openai.log-requests=true
quarkus.langchain4j.openai.log-responses=true
```

### Anthropic

```properties
quarkus.langchain4j.anthropic.api-key=${ANTHROPIC_API_KEY}
quarkus.langchain4j.anthropic.chat-model.model-name=claude-sonnet-4-6
quarkus.langchain4j.anthropic.chat-model.max-tokens=2048
quarkus.langchain4j.anthropic.timeout=60s
```

### Ollama (local / self-hosted)

```properties
quarkus.langchain4j.ollama.base-url=http://localhost:11434
quarkus.langchain4j.ollama.chat-model.model-name=llama3.2
quarkus.langchain4j.ollama.chat-model.temperature=0.8
# Dev Services: starts an Ollama container automatically in dev/test
quarkus.langchain4j.ollama.devservices.enabled=true
quarkus.langchain4j.ollama.devservices.model-name=llama3.2
```

## Basic AI Service

```java
import io.quarkiverse.langchain4j.RegisterAiService;
import dev.langchain4j.service.SystemMessage;
import dev.langchain4j.service.UserMessage;
import jakarta.enterprise.context.ApplicationScoped;

@RegisterAiService          // marks this interface as an AI service CDI bean
@ApplicationScoped
public interface AssistantService {

    @SystemMessage("You are a helpful assistant. Answer concisely.")
    @UserMessage("Answer the following question: {question}")
    String answer(String question);
}
```

```java
// Injection and usage
@ApplicationScoped
public class CustomerSupportBean {

    @Inject
    AssistantService assistant;

    public String handleQuery(String userQuestion) {
        return assistant.answer(userQuestion);
    }
}
```

## Multiple Model Configuration

When using more than one provider, name each model:

```properties
# Named model: "writer"
quarkus.langchain4j.openai."writer".api-key=${OPENAI_API_KEY}
quarkus.langchain4j.openai."writer".chat-model.model-name=gpt-4o

# Named model: "classifier"
quarkus.langchain4j.openai."classifier".api-key=${OPENAI_API_KEY}
quarkus.langchain4j.openai."classifier".chat-model.model-name=gpt-4o-mini
```

```java
import io.quarkiverse.langchain4j.ModelName;

@RegisterAiService(modelName = "writer")
@ApplicationScoped
public interface WriterService {
    String write(@UserMessage String prompt);
}

@RegisterAiService(modelName = "classifier")
@ApplicationScoped
public interface ClassifierService {
    String classify(@UserMessage String text);
}
```

## Supported Providers Summary

| Extension artifact | Provider |
|---|---|
| `quarkus-langchain4j-openai` | OpenAI (GPT-4o, GPT-4o-mini…) |
| `quarkus-langchain4j-anthropic` | Anthropic (Claude 3.x, 4.x) |
| `quarkus-langchain4j-ollama` | Ollama (Llama, Mistral, Gemma…) |
| `quarkus-langchain4j-mistral-ai` | Mistral AI |
| `quarkus-langchain4j-hugging-face` | Hugging Face Inference API |
| `quarkus-langchain4j-bedrock` | AWS Bedrock |
| `quarkus-langchain4j-vertex-ai-gemini` | Google Vertex AI / Gemini |
| `quarkus-langchain4j-watsonx` | IBM WatsonX |

## Dev Services

When `quarkus-langchain4j-ollama` is present and no `base-url` is set, Dev Services automatically starts an Ollama container in dev and test mode. No manual Docker setup required.

```properties
# Disable Dev Services if you have a real Ollama instance
quarkus.langchain4j.ollama.devservices.enabled=false
```

## Common Pitfalls

- **`@RegisterAiService` on a class instead of interface** — only interfaces are supported; the extension generates the implementation at build time
- **Missing provider extension** — adding `quarkus-langchain4j-core` alone is not enough; a provider artifact is required
- **Hardcoded API key** — use `${ENV_VAR}` expression; never commit credentials to source control
- **No model name set** — always specify `chat-model.model-name`; defaults change between provider versions
