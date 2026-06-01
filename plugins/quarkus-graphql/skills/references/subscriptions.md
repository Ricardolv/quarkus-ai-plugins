# Subscriptions — Quarkus GraphQL

## @Subscription — Declaring a Subscription

Methods annotated with `@Subscription` must return `Multi<T>`. SmallRye GraphQL maps each emitted item to a GraphQL subscription event pushed to the client.

```java
import org.eclipse.microprofile.graphql.GraphQLApi;
import org.eclipse.microprofile.graphql.Subscription;
import io.smallrye.mutiny.Multi;

@GraphQLApi
public class PriceApi {

    @Subscription
    public Multi<PriceUpdate> priceUpdates(String symbol) {
        return priceService.streamForSymbol(symbol);
    }
}
```

Schema generated:

```graphql
type Subscription {
  priceUpdates(symbol: String): PriceUpdate
}
```

## WebSocket Transport (Default)

GraphQL subscriptions use WebSocket by default. The endpoint is the same as the HTTP endpoint:

```
ws://localhost:8080/graphql
wss://localhost:8443/graphql  (TLS)
```

The default WebSocket sub-protocol is `graphql-transport-ws` (graphql-ws library protocol).

```properties
# application.properties — list accepted sub-protocols (default shown)
quarkus.smallrye-graphql.websocket.subprotocols=graphql-transport-ws,graphql-ws
```

## SSE (Server-Sent Events) Fallback

Enable SSE transport for clients that cannot use WebSockets:

```properties
quarkus.smallrye-graphql.websocket.subprotocols=graphql-transport-ws,graphql-ws
# SSE is enabled separately:
quarkus.smallrye-graphql.events.enabled=true
```

SSE clients POST the subscription operation to `/graphql` with `Accept: text/event-stream`.

## Push-Based Subscriptions with Multi.createFrom().emitter

Use an emitter when you need imperative control over when items are pushed:

```java
import io.smallrye.mutiny.Multi;
import io.smallrye.mutiny.infrastructure.Infrastructure;

@GraphQLApi
public class CountdownApi {

    @Subscription
    public Multi<Integer> countdown(int from) {
        return Multi.createFrom().emitter(emitter -> {
            for (int i = from; i >= 0; i--) {
                if (emitter.isCancelled()) break;
                emitter.emit(i);
                try { Thread.sleep(1000); } catch (InterruptedException e) { break; }
            }
            emitter.complete();
        }).runSubscriptionOn(Infrastructure.getDefaultWorkerPool());
        // runSubscriptionOn moves blocking sleep to a worker thread
    }
}
```

## BroadcastProcessor — Fan-Out to Multiple Subscribers

`BroadcastProcessor` (from SmallRye Mutiny) allows emitting to multiple concurrent subscribers:

```java
import io.smallrye.mutiny.operators.multi.processors.BroadcastProcessor;
import jakarta.enterprise.context.ApplicationScoped;
import jakarta.inject.Inject;
import io.smallrye.mutiny.Multi;
import org.eclipse.microprofile.graphql.GraphQLApi;
import org.eclipse.microprofile.graphql.Subscription;

@ApplicationScoped
public class PriceBroadcaster {

    private final BroadcastProcessor<PriceUpdate> processor =
        BroadcastProcessor.create();

    public void publish(PriceUpdate update) {
        processor.onNext(update);
    }

    public Multi<PriceUpdate> stream() {
        return processor;
    }
}

@GraphQLApi
public class PriceApi {

    @Inject PriceBroadcaster broadcaster;

    @Subscription
    public Multi<PriceUpdate> priceUpdates() {
        return broadcaster.stream();
    }
}
```

Publish updates from anywhere (e.g., a REST endpoint or a scheduled task):

```java
@Path("/prices")
@ApplicationScoped
public class PriceResource {

    @Inject PriceBroadcaster broadcaster;

    @POST
    public Response publishPrice(PriceUpdate update) {
        broadcaster.publish(update);
        return Response.accepted().build();
    }
}
```

## CDI Event Integration — @Inject Event<T> Pattern

Use CDI `Event<T>` as the source and convert it to a `Multi<T>` via an `@ApplicationScoped` bridge:

```java
import jakarta.enterprise.context.ApplicationScoped;
import jakarta.enterprise.event.Event;
import jakarta.enterprise.event.ObservesAsync;
import jakarta.inject.Inject;
import io.smallrye.mutiny.Multi;
import io.smallrye.mutiny.operators.multi.processors.BroadcastProcessor;

@ApplicationScoped
public class OrderEventBridge {

    private final BroadcastProcessor<OrderCreated> processor =
        BroadcastProcessor.create();

    // Observe async CDI events and forward to the broadcast stream
    public void onOrderCreated(@ObservesAsync OrderCreated event) {
        processor.onNext(event);
    }

    public Multi<OrderCreated> stream() {
        return processor;
    }
}

// Fire from a service or REST resource
@ApplicationScoped
public class OrderService {

    @Inject Event<OrderCreated> orderCreatedEvent;

    public Uni<Order> create(Order order) {
        return repository.persist(order)
            .invoke(saved -> orderCreatedEvent.fireAsync(new OrderCreated(saved.id)));
    }
}

// Subscription in the @GraphQLApi class
@GraphQLApi
public class OrderApi {

    @Inject OrderEventBridge bridge;

    @Subscription
    public Multi<OrderCreated> orderCreated() {
        return bridge.stream();
    }
}
```

## Connection Parameters and Authentication Headers

Authentication context must be established during the WebSocket handshake, not per-message. Pass a token in the `connectionParams` of the `connection_init` message (graphql-transport-ws protocol):

```json
{
  "type": "connection_init",
  "payload": {
    "Authorization": "Bearer <token>"
  }
}
```

On the server side, extract the connection params in a `SmallRyeContextManager` or use Quarkus OIDC WebSocket support if available. For simpler cases, pass the token as a query argument:

```java
@Subscription
public Multi<PriceUpdate> priceUpdates(String symbol, String authToken) {
    authService.validate(authToken);   // validate before returning the stream
    return priceService.streamForSymbol(symbol);
}
```

## Schema Directives Configuration

```properties
# Include directives in the schema introspection output
quarkus.smallrye-graphql.schema-include-directives=true

# Include scalars defined in the schema
quarkus.smallrye-graphql.schema-include-scalars=true
```

## Complete Example — Real-Time Price Updates

```java
package com.example.graphql;

import io.smallrye.mutiny.Multi;
import io.smallrye.mutiny.operators.multi.processors.BroadcastProcessor;
import jakarta.enterprise.context.ApplicationScoped;
import jakarta.inject.Inject;
import jakarta.ws.rs.*;
import jakarta.ws.rs.core.MediaType;
import org.eclipse.microprofile.graphql.*;
import java.math.BigDecimal;
import java.time.Instant;

// --- Domain model ---

public record PriceUpdate(
    String symbol,
    BigDecimal price,
    BigDecimal change,
    Instant timestamp
) {}

// --- Broadcaster (ApplicationScoped CDI bean) ---

@ApplicationScoped
public class MarketDataBroadcaster {

    private final BroadcastProcessor<PriceUpdate> processor =
        BroadcastProcessor.create();

    public void publish(PriceUpdate update) {
        processor.onNext(update);
    }

    public Multi<PriceUpdate> all() {
        return processor;
    }

    public Multi<PriceUpdate> forSymbol(String symbol) {
        return processor.filter(u -> u.symbol().equals(symbol));
    }
}

// --- GraphQL API ---

@GraphQLApi
public class MarketApi {

    @Inject MarketDataBroadcaster broadcaster;
    @Inject MarketDataService marketService;

    @Query("latestPrice")
    public Uni<PriceUpdate> getLatestPrice(String symbol) {
        return marketService.getLatest(symbol);
    }

    @Subscription
    @Description("Subscribe to real-time price updates for a specific symbol")
    public Multi<PriceUpdate> priceUpdates(String symbol) {
        return broadcaster.forSymbol(symbol);
    }

    @Subscription
    @Description("Subscribe to all price updates across all symbols")
    public Multi<PriceUpdate> allPriceUpdates() {
        return broadcaster.all();
    }
}

// --- REST endpoint to inject price updates (e.g., from a market data feed) ---

@Path("/market-data")
@ApplicationScoped
public class MarketDataIngestionResource {

    @Inject MarketDataBroadcaster broadcaster;

    @POST
    @Consumes(MediaType.APPLICATION_JSON)
    public Response ingest(PriceUpdate update) {
        broadcaster.publish(update);
        return Response.accepted().build();
    }
}
```

**GraphQL subscription query (client):**

```graphql
subscription {
  priceUpdates(symbol: "AAPL") {
    symbol
    price
    change
    timestamp
  }
}
```

## Typesafe Client Subscriptions

Use `Multi<T>` as the return type on a `@GraphQLClientApi` interface method for subscriptions (see `graphql-client.md` for full client reference):

```java
@GraphQLClientApi(configKey = "market-service")
public interface MarketClient {

    @Query
    PriceUpdate latestPrice(String symbol);

    @Subscription
    Multi<PriceUpdate> priceUpdates(String symbol);
}
```

## Common Pitfalls

- **`@Subscription` method returns `List<T>` or `Uni<T>` instead of `Multi<T>`** — subscriptions must return `Multi<T>`; returning a non-`Multi` type causes a schema generation error or a runtime failure when the client subscribes
- **Forgetting the WebSocket dependency** — WebSocket support is bundled in `quarkus-smallrye-graphql`, but if you use a standalone Vert.x HTTP server setup, ensure WebSocket upgrade is not blocked by a filter
- **BroadcastProcessor receiving items before any subscriber** — items emitted before the first subscriber connects are dropped; use a `ReplayProcessor` or cache the last N items if late subscribers need recent history
- **Blocking code inside a `Multi` pipeline without `runSubscriptionOn`** — blocking the event loop inside a subscription emitter causes the entire Vert.x event loop to stall; always use `.runSubscriptionOn(Infrastructure.getDefaultWorkerPool())` for blocking emitters
- **Authentication not validated before stream is returned** — once `Multi<T>` is returned the subscription is established; validate auth in the method body before returning the stream, not lazily inside the pipeline
- **Subscription leaks on client disconnect** — ensure that emitter-based `Multi` pipelines respect `emitter.isCancelled()` or use `Multi.createFrom().ticks()` / `Multi.createFrom().range()` which handle cancellation automatically
