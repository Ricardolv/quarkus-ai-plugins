# Tool Calling — Quarkus LangChain4j

## Overview

Tools (function calls) allow the LLM to invoke application logic during reasoning. Quarkus LangChain4j resolves tools from CDI beans annotated with `@Tool`.

## Defining Tools

```java
import dev.langchain4j.agent.tool.Tool;
import jakarta.enterprise.context.ApplicationScoped;
import jakarta.inject.Inject;

@ApplicationScoped
public class WeatherTools {

    @Tool("Get the current weather for a given location")
    public String getWeather(String location) {
        // real implementation: call a weather API
        return switch (location.toLowerCase()) {
            case "paris"     -> "Rainy, 14°C";
            case "barcelona" -> "Sunny, 26°C";
            default          -> "Weather data unavailable for " + location;
        };
    }

    @Tool("Get recommended activities based on weather")
    public String getActivities(String weatherCondition) {
        return switch (weatherCondition.toLowerCase()) {
            case "rainy"  -> "Visit a museum or café";
            case "sunny"  -> "Go to the beach or park";
            default       -> "Stay flexible and explore indoors";
        };
    }
}
```

**Rules for `@Tool` methods:**
- Must be in an `@ApplicationScoped` CDI bean (or any normal-scoped CDI bean)
- Can be `public` instance methods — static methods are not supported
- Parameter types must be serializable to JSON (primitives, String, records, POJOs)
- Return type must be serializable to String or JSON

## Registering Tools with AI Service

### Option A: Via `@RegisterAiService(tools = ...)`

All listed tools are always available to every method:

```java
@RegisterAiService(tools = { WeatherTools.class, CalendarTools.class })
@ApplicationScoped
public interface TravelPlanner {

    @SystemMessage("""
        You are a smart travel planner.
        Use weather and calendar tools to help users plan trips.
        Always reason about tool results before answering.
        """)
    @UserMessage("Plan a trip to {destination} for {duration} days.")
    String plan(String destination, int duration);
}
```

### Option B: Via `@ToolBox` — Method-Level Scoping

Different methods can have different tools:

```java
@RegisterAiService
@ApplicationScoped
@SystemMessage("You are a smart travel planner.")
public interface TravelPlanner {

    @UserMessage("I want to go to {destination}. What should I do?")
    @ToolBox(TripTools.class)                     // only these tools for this method
    String plan(String destination);

    @UserMessage("Book a flight to {destination} on {date}.")
    @ToolBox({ FlightTools.class, PaymentTools.class })
    String bookFlight(String destination, String date);
}
```

## Tool with @P Parameter Description

Use `@P` to provide descriptions for individual parameters, which helps the LLM call the tool correctly:

```java
import dev.langchain4j.agent.tool.Tool;
import dev.langchain4j.agent.tool.P;

@ApplicationScoped
public class DatabaseTools {

    @Tool("Query the product catalogue by category and maximum price")
    public List<Product> searchProducts(
        @P("Product category, e.g. electronics, clothing, food") String category,
        @P("Maximum price in EUR, inclusive") double maxPrice) {
        return productRepo.findByCategoryAndMaxPrice(category, maxPrice);
    }
}
```

## Tool with Complex Return Type

Return a record or POJO — LangChain4j serializes it to JSON for the LLM:

```java
public record OrderStatus(String orderId, String status, String estimatedDelivery) {}

@ApplicationScoped
public class OrderTools {

    @Inject OrderRepository orderRepo;

    @Tool("Check the current status of an order by order ID")
    public OrderStatus getOrderStatus(String orderId) {
        Order order = orderRepo.findById(orderId)
            .orElseThrow(() -> new IllegalArgumentException("Order not found: " + orderId));
        return new OrderStatus(order.id(), order.status(), order.estimatedDelivery());
    }
}
```

## Hallucinated Tool Call Strategy

Configure what happens when the LLM invents a tool name that doesn't exist:

```java
import io.quarkiverse.langchain4j.RegisterAiService;
import io.quarkiverse.langchain4j.RegisterAiService.HallucinatedToolNameStrategy;

@RegisterAiService(
    tools = { WeatherTools.class },
    hallucinatedToolNameStrategy = HallucinatedToolNameStrategy.THROW_EXCEPTION
)
@ApplicationScoped
public interface SafePlanner { ... }
```

Strategies:
| Strategy | Behaviour |
|---|---|
| `THROW_EXCEPTION` | Throws `ToolNotFoundException` (recommended for production) |
| `RETURN_ERROR_MESSAGE` | Returns an error string to the LLM for self-correction |
| `IGNORE` | Silently skips the hallucinated call |

## Combining Tools with RAG

```java
@RegisterAiService(
    tools      = { InventoryTools.class, PricingTools.class },
    retrievalAugmentor = ProductKnowledgeAugmentor.class
)
@ApplicationScoped
public interface ProductAdvisor {

    @SystemMessage("""
        You are a product advisor.
        Use the knowledge base for product documentation.
        Use tools to check live inventory and pricing.
        """)
    String advise(@UserMessage String customerQuestion);
}
```

## Testing Tool Calls

```java
@QuarkusTest
class TravelPlannerTest {

    @Inject TravelPlanner planner;

    @InjectMock WeatherTools weatherTools;   // mock the tool CDI bean

    @Test
    void testPlanWithMockedWeather() {
        when(weatherTools.getWeather("Paris")).thenReturn("Sunny, 22°C");

        String plan = planner.plan("Paris");

        assertThat(plan).containsIgnoringCase("Paris");
        verify(weatherTools).getWeather("Paris");
    }
}
```

## Common Pitfalls

- **Static `@Tool` method** — LangChain4j cannot call static methods; make the method an instance method on a CDI bean
- **Tool return type not serializable** — ensure return type converts cleanly to a JSON string the LLM can interpret
- **Too many tools per request** — each tool counts toward the context window; keep the active tool set under 10 per call
- **Missing tool description** — an empty `@Tool("")` or vague description leads to the LLM not calling the tool; be descriptive
- **Tool throws unchecked exception** — unhandled exceptions bubble up as `ToolExecutionException`; catch domain errors inside the tool and return an error message string instead
