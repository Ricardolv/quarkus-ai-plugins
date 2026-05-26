# Tool Calling (Function Calling): Defining Action Capabilities

Reference: Spring AI 1.1.7
Source: https://docs.spring.io/spring-ai/reference/api/tools.html

## Overview

Tool calling (also known as function calling) allows AI models to interact with a set of APIs, or *tools*, augmenting their capabilities. It is the mechanism that defines **action capabilities** — the "drivers" of an AI agent.

**Two primary use cases:**

| Category | Purpose | Examples |
|---|---|---|
| **Information Retrieval** | Augment model knowledge with external data | Get weather, query database, search web |
| **Taking Action** | Execute operations in software systems | Send email, book flight, trigger workflow |

**Critical security principle:** The model never accesses the APIs directly. The model requests a tool call with input arguments; the application executes the tool and returns the result.

## Quick Start

### Information Retrieval Tool

```java
class DateTimeTools {

    @Tool(description = "Get the current date and time in the user's timezone")
    String getCurrentDateTime() {
        return LocalDateTime.now()
            .atZone(LocaleContextHolder.getTimeZone().toZoneId()).toString();
    }
}

// Usage
String response = ChatClient.create(chatModel)
    .prompt("What day is tomorrow?")
    .tools(new DateTimeTools())
    .call()
    .content();
```

### Action Tool

```java
class DateTimeTools {

    @Tool(description = "Get the current date and time in the user's timezone")
    String getCurrentDateTime() {
        return LocalDateTime.now()
            .atZone(LocaleContextHolder.getTimeZone().toZoneId()).toString();
    }

    @Tool(description = "Set a user alarm for the given time, provided in ISO-8601 format")
    void setAlarm(@ToolParam(description = "Time in ISO-8601 format") String time) {
        LocalDateTime alarmTime = LocalDateTime.parse(time, DateTimeFormatter.ISO_DATE_TIME);
        System.out.println("Alarm set for " + alarmTime);
    }
}

// Usage — model calls getCurrentDateTime, then setAlarm
String response = ChatClient.create(chatModel)
    .prompt("Can you set an alarm 10 minutes from now?")
    .tools(new DateTimeTools())
    .call()
    .content();
```

## Core Architecture

### Tool Calling Flow

```
1. Include tool definition (name, description, input schema) in chat request
2. Model decides to call a tool → sends tool name + input parameters
3. Application identifies and executes the tool with provided inputs
4. Tool call result is processed
5. Result sent back to model
6. Model generates final response using tool result as context
```

### Key Interfaces

```java
// Main interface for defining + executing tools
public interface ToolCallback {
    ToolDefinition getToolDefinition();
    ToolMetadata getToolMetadata();
    String call(String toolInput);
    String call(String toolInput, ToolContext toolContext);
}

// Tool metadata for the model
public interface ToolDefinition {
    String name();         // Unique tool name
    String description();  // What the tool does
    String inputSchema();  // JSON schema of parameters
}

// Tool execution lifecycle manager
public interface ToolCallingManager {
    List<ToolDefinition> resolveToolDefinitions(ToolCallingChatOptions options);
    ToolExecutionResult executeToolCalls(Prompt prompt, ChatResponse chatResponse);
}

// Dynamic tool resolution
public interface ToolCallbackResolver {
    ToolCallback resolve(String toolName);
}
```

## Methods as Tools: Declarative (@Tool Annotation)

Turn any method into a tool by annotating it with `@Tool`.

### @Tool Annotation

```java
@Target(ElementType.METHOD)
@Retention(RetentionPolicy.RUNTIME)
public @interface Tool {
    String name() default "";              // Tool name (default: method name). Must be unique.
    String description() default "";       // Description for model. Strongly recommended.
    boolean returnDirect() default false;  // Return result directly to client (bypass model)
    Class<? extends ToolCallResultConverter> resultConverter()
        default DefaultToolCallResultConverter.class;
}
```

**Important:** Providing a detailed `description` is paramount. A poor description leads to the model not using the tool or using it incorrectly.

### @ToolParam Annotation

```java
@Target(ElementType.PARAMETER)
@Retention(RetentionPolicy.RUNTIME)
public @interface ToolParam {
    String description() default "";  // Parameter description for the model
    boolean required() default true;  // Whether parameter is required
}
```

Parameters annotated with `@Nullable` are considered optional unless `@ToolParam(required = true)` overrides.

**JSON Schema annotations (alternatives):** `@Schema` (Swagger), `@JsonProperty` (Jackson), `@JsonPropertyDescription` (Jackson), `@JsonClassDescription` (Jackson).

### Adding @Tool Tools to ChatClient

```java
// Per-request (runtime)
String response = ChatClient.create(chatModel)
    .prompt("What day is tomorrow?")
    .tools(new DateTimeTools())          // Instance with @Tool methods
    .call()
    .content();

// Default tools (build-time, shared across all requests)
ChatClient chatClient = ChatClient.builder(chatModel)
    .defaultTools(new DateTimeTools())
    .build();

// Generate ToolCallback manually
ToolCallback[] tools = ToolCallbacks.from(new DateTimeTools());
```

### Adding @Tool Tools to ChatModel

```java
// Per-request
ToolCallback[] tools = ToolCallbacks.from(new DateTimeTools());
ChatOptions options = ToolCallingChatOptions.builder()
    .toolCallbacks(tools)
    .build();
Prompt prompt = new Prompt("What day is tomorrow?", options);
chatModel.call(prompt);

// Default tools at ChatModel construction
ChatModel chatModel = OllamaChatModel.builder()
    .defaultOptions(ToolCallingChatOptions.builder()
        .toolCallbacks(ToolCallbacks.from(new DateTimeTools()))
        .build())
    .build();
```

### Method Tool Limitations

The following types are **not supported** as parameters or return types:

- `Optional`
- Asynchronous types (`CompletableFuture`, `Future`)
- Reactive types (`Flow`, `Mono`, `Flux`)
- Functional types (`Function`, `Supplier`, `Consumer`)

Functional types are supported via `FunctionToolCallback` instead.

**AOT compilation:** Built-in support when the class is a Spring bean (`@Component`). Otherwise, use `@RegisterReflection`.

## Methods as Tools: Programmatic (MethodToolCallback)

For cases where you need full control over `ToolDefinition`.

```java
Method method = ReflectionUtils.findMethod(DateTimeTools.class, "getCurrentDateTime");
ToolCallback toolCallback = MethodToolCallback.builder()
    .toolDefinition(ToolDefinitions.builder(method)
        .name("currentDateTime")
        .description("Get the current date and time in the user's timezone")
        .build())
    .toolMethod(method)
    .toolObject(new DateTimeTools())  // omit for static methods
    .toolCallResultConverter(new DefaultToolCallResultConverter())
    .build();

// Adding to ChatClient
ChatClient.create(chatModel)
    .prompt("What day is tomorrow?")
    .toolCallbacks(toolCallback)
    .call()
    .content();
```

### MethodToolCallback.Builder Properties

| Setter | Required | Description |
|---|---|---|
| `toolDefinition(ToolDefinition)` | Yes | Tool name, description, input schema |
| `toolMethod(Method)` | Yes | The Java method to invoke |
| `toolObject(Object)` | No | Instance for instance methods. Omit for static |
| `toolCallResultConverter(ToolCallResultConverter)` | No | Custom result serializer (default: JSON) |
| `toolMetadata(ToolMetadata)` | No | `returnDirect` setting |

### ToolDefinition.Builder

```java
ToolDefinition toolDefinition = ToolDefinition.builder()
    .name("currentWeather")
    .description("Get the weather in location")
    .inputSchema("""
        {
            "type": "object",
            "properties": {
                "location": { "type": "string" },
                "unit": { "type": "string", "enum": ["C", "F"] }
            },
            "required": ["location", "unit"]
        }
        """)
    .build();
```

### ToolMetadata.Builder

```java
ToolMetadata toolMetadata = ToolMetadata.builder()
    .returnDirect(true)  // skip model, return directly to caller
    .build();
```

## Functions as Tools: Programmatic (FunctionToolCallback)

Turn `Function`, `Supplier`, `Consumer`, or `BiFunction` into a tool.

```java
public record WeatherRequest(String location, Unit unit) {}
public record WeatherResponse(double temp, Unit unit) {}
public enum Unit { C, F }

public class WeatherService implements Function<WeatherRequest, WeatherResponse> {
    public WeatherResponse apply(WeatherRequest request) {
        return new WeatherResponse(30.0, Unit.C);
    }
}

ToolCallback toolCallback = FunctionToolCallback
    .builder("currentWeather", new WeatherService())
    .description("Get the weather in location")
    .inputType(WeatherRequest.class)
    .toolMetadata(ToolMetadata.builder().returnDirect(false).build())
    .build();
```

### FunctionToolCallback.Builder Properties

| Setter | Required | Description |
|---|---|---|
| `name(String)` + `toolFunction(Function)` | Yes | Tool name and function object |
| `description(String)` | No | What the tool does (strongly recommended) |
| `inputType(Class)` | Yes | The function input type for JSON schema generation |
| `inputSchema(String)` | No | Manual JSON schema (auto-generated from inputType) |
| `toolMetadata(ToolMetadata)` | No | `returnDirect` setting |
| `toolCallResultConverter(ToolCallResultConverter)` | No | Custom result serializer |

### Adding to ChatClient

```java
// Per-request
ChatClient.create(chatModel)
    .prompt("What's the weather in Copenhagen?")
    .toolCallbacks(toolCallback)
    .call()
    .content();

// Default
ChatClient chatClient = ChatClient.builder(chatModel)
    .defaultToolCallbacks(toolCallback)
    .build();
```

### Function Tool Limitations

The following types are **not supported** as input or output:

- Primitive types
- `Optional`
- Collection types (`List`, `Map`, `Array`, `Set`)
- Asynchronous types (`CompletableFuture`, `Future`)
- Reactive types (`Flow`, `Mono`, `Flux`)

**Use method-based tools (@Tool) for primitives and collections.**

## Functions as Tools: Dynamic (@Bean Specification)

Define tools as Spring beans resolved at runtime via `ToolCallbackResolver`.

```java
@Configuration(proxyBeanMethods = false)
class WeatherTools {

    public static final String CURRENT_WEATHER_TOOL = "currentWeather";

    @Bean(CURRENT_WEATHER_TOOL)
    @Description("Get the weather in location")
    Function<WeatherRequest, WeatherResponse> currentWeather() {
        return new WeatherService();
    }
}

// Usage with ChatClient
ChatClient.create(chatModel)
    .prompt("What's the weather in Copenhagen?")
    .toolNames("currentWeather")     // bean name = tool name
    .call()
    .content();
```

### @Description Annotation

Use `@Description` from Spring Framework for the tool description. Without it, the method name is used as description.

### Default Tools on ChatClient.Builder

```java
ChatClient chatClient = ChatClient.builder(chatModel)
    .defaultToolNames("currentWeather")
    .build();
```

### Type Safety Note

Dynamic resolution (`toolNames`) is not type-safe. Mitigate by using constant bean names:

```java
public static final String CURRENT_WEATHER_TOOL = "currentWeather";
```

## Tool Execution Lifecycle

### Framework-Controlled (Default)

Spring AI handles tool execution transparently. `ChatModel` intercepts tool calls, dispatches to `ToolCallingManager`, executes, and returns results to the model.

```java
// Default behavior — no extra configuration needed
String response = ChatClient.create(chatModel)
    .prompt("What day is tomorrow?")
    .tools(new DateTimeTools())
    .call()
    .content();
```

### Advisor-Controlled (ToolCallAdvisor)

Use `ToolCallAdvisor` for better observability and integration with other advisors.

```java
var toolCallAdvisor = ToolCallAdvisor.builder()
    .toolCallingManager(toolCallingManager)
    .advisorOrder(BaseAdvisor.HIGHEST_PRECEDENCE + 300)
    .build();

var chatClient = ChatClient.builder(chatModel)
    .defaultAdvisors(toolCallAdvisor)
    .build();

String response = chatClient.prompt("What day is tomorrow?")
    .tools(new DateTimeTools())
    .call()
    .content();
```

**Configuration options:**

| Option | Description | Default |
|---|---|---|
| `toolCallingManager` | ToolCallingManager instance | Default instance |
| `advisorOrder` | Order in advisor chain | — |
| `disableMemory()` | Disable internal conversation history | Enabled |

**Integration with ChatMemory:**

```java
var toolCallAdvisor = ToolCallAdvisor.builder()
    .disableMemory()  // Let ChatMemory handle history
    .build();

var chatMemoryAdvisor = MessageChatMemoryAdvisor.builder(chatMemory)
    .advisorOrder(BaseAdvisor.HIGHEST_PRECEDENCE + 200)
    .build();

var chatClient = ChatClient.builder(chatModel)
    .defaultAdvisors(chatMemoryAdvisor, toolCallAdvisor)
    .build();
```

### User-Controlled

For full control over tool execution lifecycle.

```java
ToolCallingManager toolCallingManager = ToolCallingManager.builder().build();

ChatOptions options = ToolCallingChatOptions.builder()
    .toolCallbacks(ToolCallbacks.from(new CustomerTools()))
    .internalToolExecutionEnabled(false)  // disable automatic execution
    .build();

Prompt prompt = new Prompt("Tell me about customer 42", options);
ChatResponse chatResponse = chatModel.call(prompt);

while (chatResponse.hasToolCalls()) {
    ToolExecutionResult result = toolCallingManager.executeToolCalls(prompt, chatResponse);
    prompt = new Prompt(result.conversationHistory(), options);
    chatResponse = chatModel.call(prompt);
}
```

## Tool Context (Passing Additional Data)

Pass contextual information to tools that is **never sent to the AI model**.

```java
class CustomerTools {

    @Tool(description = "Retrieve customer information")
    Customer getCustomerInfo(Long id, ToolContext toolContext) {
        String tenantId = (String) toolContext.getContext().get("tenantId");
        return customerRepository.findById(id, tenantId);
    }
}

// Provide context at call time
String response = ChatClient.create(chatModel)
    .prompt("Tell me more about customer 42")
    .tools(new CustomerTools())
    .toolContext(Map.of("tenantId", "acme"))
    .call()
    .content();
```

With `ChatModel`:

```java
ToolCallingChatOptions.builder()
    .toolCallbacks(ToolCallbacks.from(new CustomerTools()))
    .toolContext(Map.of("tenantId", "acme"))
    .build();
```

If `toolContext` is set both in default and runtime options, they are merged (runtime takes precedence).

## Return Direct

By default, tool results go back to the model. Set `returnDirect = true` to bypass the model and return directly to the caller — useful for RAG tools or to end the reasoning loop.

```java
// Declarative
@Tool(description = "Retrieve customer information", returnDirect = true)
Customer getCustomerInfo(Long id) { ... }

// Programmatic (via ToolMetadata)
ToolMetadata.builder().returnDirect(true).build();
```

**Note:** If multiple tool calls are requested at once, `returnDirect` must be `true` for ALL tools, or results go back to the model.

## JSON Schema

Spring AI auto-generates JSON schema for tool input parameters. Customize via annotations:

| Annotation | Description | Required/Optional |
|---|---|---|
| `@ToolParam(description = "...", required = false)` | Spring AI | ✅ |
| `@Schema(description = "...", required = false)` | Swagger | ✅ |
| `@JsonProperty(required = false)` | Jackson | ✅ |
| `@JsonPropertyDescription(description = "...")` | Jackson | Description only |
| `@JsonClassDescription(description = "...")` | Jackson | Description only |
| `@Nullable` | Spring Framework | Optional (unless overridden) |

**Important:** Correct `required` status mitigates hallucinations. If a parameter is required and no value exists, the model may make one up.

## Result Conversion

Tool call results are serialized via `ToolCallResultConverter` (default: JSON with Jackson).

```java
@FunctionalInterface
public interface ToolCallResultConverter {
    String convert(@Nullable Object result, @Nullable Type returnType);
}
```

Custom converter:

```java
// With @Tool
@Tool(description = "...", resultConverter = CustomToolCallResultConverter.class)
Customer getCustomerInfo(Long id) { ... }

// With FunctionToolCallback
FunctionToolCallback.builder("tool", function)
    .toolCallResultConverter(new CustomToolCallResultConverter())
    .build();
```

## Exception Handling

When a tool call fails, a `ToolExecutionException` is thrown. Handle via `ToolExecutionExceptionProcessor`.

```properties
# Default: send error message back to model
spring.ai.tools.throw-exception-on-error=false

# If true: throw exception to caller
spring.ai.tools.throw-exception-on-error=true
```

Custom processor:

```java
@Bean
ToolExecutionExceptionProcessor toolExecutionExceptionProcessor() {
    return new DefaultToolExecutionExceptionProcessor(true);  // always throw
}
```

## Tool Resolution (Dynamic)

Spring AI resolves tool names to `ToolCallback` instances at runtime via `DelegatingToolCallbackResolver`:

| Resolver | Source | Strategy |
|---|---|---|
| `SpringBeanToolCallbackResolver` | Spring beans (`Function`, `Supplier`, `Consumer`, `BiFunction`) | By bean name |
| `StaticToolCallbackResolver` | Static list of `ToolCallback` beans | By name |

Custom resolver:

```java
@Bean
ToolCallbackResolver toolCallbackResolver(List<FunctionCallback> callbacks) {
    StaticToolCallbackResolver staticResolver = new StaticToolCallbackResolver(callbacks);
    return new DelegatingToolCallbackResolver(List.of(staticResolver));
}
```

## Tool Argument Augmentation

Dynamically augment tool input schemas with additional arguments (e.g., reasoning, metadata) without modifying the tool implementation.

```java
// 1. Define augmented arguments
public record AgentThinking(
    @ToolParam(description = "Your reasoning for calling this tool", required = true)
    String innerThought,
    @ToolParam(description = "Confidence level", required = false)
    String confidence
) {}

// 2. Wrap tool with provider
AugmentedToolCallbackProvider<AgentThinking> provider = AugmentedToolCallbackProvider
    .<AgentThinking>builder()
    .toolObject(new MyTools())
    .argumentType(AgentThinking.class)
    .argumentConsumer(event -> {
        log.info("Tool: {} | Reasoning: {}",
            event.toolDefinition().name(),
            event.arguments().innerThought());
    })
    .removeExtraArgumentsAfterProcessing(true)  // strip augmented args before tool call
    .build();

// 3. Use with ChatClient
ChatClient chatClient = ChatClient.builder(chatModel)
    .defaultToolCallbacks(provider)
    .build();
```

## Observability

Tool calling publishes metrics and traces via Micrometer.

```properties
# Enable tool content in observations
spring.ai.tools.observations.include-content=true
```

**Logging:** Enable DEBUG logging for `org.springframework.ai` package:

```properties
logging.level.org.springframework.ai=DEBUG
```

## Summary: Choosing a Tool Specification Approach

| Approach | Annotation | Use Case | Type Safety |
|---|---|---|---|
| `@Tool` annotation | `@Tool`, `@ToolParam` | Simple, declarative | Compile-time |
| `MethodToolCallback` | None (programmatic) | Full control over ToolDefinition | Compile-time |
| `FunctionToolCallback` | None (programmatic) | Functions as tools | Compile-time |
| `@Bean` + `@Description` | `@Bean`, `@Description` | Spring-managed tools | Runtime |

## Migration from FunctionCallback

The older `FunctionCallback` API is deprecated. Migrate to `ToolCallback`:
- Replace `FunctionCallback` with `ToolCallback`
- Replace `@Configuration` + `@Bean` returning `Function<Input, Output>` with `@Tool` methods or `FunctionToolCallback`
- See the [official migration guide](https://docs.spring.io/spring-ai/reference/api/tools-migration.html)
