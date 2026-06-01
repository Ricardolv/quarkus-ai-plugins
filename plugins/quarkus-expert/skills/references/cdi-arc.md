# CDI Arc — Quarkus Expert

## Overview

Quarkus uses **Arc**, a build-time CDI implementation. Unlike standard CDI, Arc performs bean discovery, proxy generation, and unused-bean removal **at build time** via Jandex. No `beans.xml` is required. The result is faster startup and a smaller memory footprint.

## Extension Setup

Arc is included in every Quarkus application — no extra dependency needed. Enable bean discovery in the default (recommended) mode:

```properties
# application.properties — implicit bean archive (default)
# quarkus.arc.remove-unused-beans=all   # default: prunes unused beans
```

## Scopes

### @ApplicationScoped

Singleton-like — one instance per application, **wrapped in a proxy**. Safe to inject everywhere, including into narrower scopes. Default choice for stateless services.

```java
import jakarta.enterprise.context.ApplicationScoped;

@ApplicationScoped
public class OrderService {
    // one instance for the lifetime of the application
}
```

### @Singleton

One instance per application, **no proxy**. Slightly more efficient than `@ApplicationScoped` but cannot be subclassed for interception, cannot be mocked with `@InjectMock`, and cannot be replaced at build time by `@IfBuildProfile`.

```java
import jakarta.inject.Singleton;

@Singleton
public class CacheManager {
    // use only when you explicitly do NOT want a proxy
}
```

### @RequestScoped

One instance per HTTP request (or per invocation context). Destroyed when the request ends.

```java
import jakarta.enterprise.context.RequestScoped;

@RequestScoped
public class RequestContext {
    private String correlationId;
    // getters/setters
}
```

### @SessionScoped

One instance per HTTP session. Requires a session mechanism (e.g., Undertow HTTP sessions). Rarely used in reactive / REST-only apps.

### @Dependent

New instance created for every injection point. Destroyed when the bean it was injected into is destroyed. Required scope for Jakarta Batch artifacts.

```java
import jakarta.enterprise.context.Dependent;

@Dependent
public class ReportBuilder {
    // fresh instance per injection
}
```

### Scope Comparison Table

| Scope | Proxy | Lifecycle | Mockable |
|---|---|---|---|
| `@ApplicationScoped` | Yes | App lifetime | Yes |
| `@Singleton` | No | App lifetime | No |
| `@RequestScoped` | Yes | Per request | Yes |
| `@SessionScoped` | Yes | Per session | Yes |
| `@Dependent` | No | Per injection point | No |

## @Inject — Constructor and Field Injection

Constructor injection is preferred — it makes dependencies explicit and enables testing without a CDI container.

```java
import jakarta.enterprise.context.ApplicationScoped;
import jakarta.inject.Inject;

@ApplicationScoped
public class NotificationService {

    private final EmailClient emailClient;
    private final SmsClient smsClient;

    // Constructor injection (preferred)
    @Inject
    public NotificationService(EmailClient emailClient, SmsClient smsClient) {
        this.emailClient = emailClient;
        this.smsClient = smsClient;
    }
}
```

```java
// Field injection — concise but harder to test
@ApplicationScoped
public class ReportService {

    @Inject
    ReportRepository repository;

    @Inject
    PdfRenderer renderer;
}
```

## @Produces — Factory Methods

Use `@Produces` to create beans that cannot be annotated directly (third-party classes, conditional instances).

```java
import jakarta.enterprise.context.ApplicationScoped;
import jakarta.enterprise.inject.Produces;
import jakarta.inject.Singleton;

@ApplicationScoped
public class InfrastructureProducer {

    @Produces
    @Singleton
    public ObjectMapper objectMapper() {
        return new ObjectMapper()
            .registerModule(new JavaTimeModule())
            .disable(SerializationFeature.WRITE_DATES_AS_TIMESTAMPS);
    }

    @Produces
    @ApplicationScoped
    public S3Client s3Client(S3Config config) {
        return S3Client.builder()
            .region(Region.of(config.region()))
            .build();
    }
}
```

## @Qualifier — Custom Qualifiers

Disambiguate multiple beans of the same type.

```java
import jakarta.inject.Qualifier;
import java.lang.annotation.*;

// Define the qualifier annotation
@Qualifier
@Retention(RetentionPolicy.RUNTIME)
@Target({ElementType.TYPE, ElementType.FIELD, ElementType.METHOD, ElementType.PARAMETER})
public @interface Primary { }

@Qualifier
@Retention(RetentionPolicy.RUNTIME)
@Target({ElementType.TYPE, ElementType.FIELD, ElementType.METHOD, ElementType.PARAMETER})
public @interface Fallback { }
```

```java
@Primary
@ApplicationScoped
public class PostgresOrderRepository implements OrderRepository { ... }

@Fallback
@ApplicationScoped
public class InMemoryOrderRepository implements OrderRepository { ... }
```

```java
@ApplicationScoped
public class OrderService {

    @Inject
    @Primary
    OrderRepository repository;   // injects PostgresOrderRepository
}
```

### @Named — String-Based Qualifier

```java
import jakarta.inject.Named;

@Named("fast")
@ApplicationScoped
public class FastCache implements Cache { ... }

@Named("persistent")
@ApplicationScoped
public class PersistentCache implements Cache { ... }
```

```java
@Inject @Named("fast") Cache cache;
```

## @Interceptor — Custom Interceptors

```java
import jakarta.interceptor.InterceptorBinding;
import java.lang.annotation.*;

// 1. Define the binding annotation
@InterceptorBinding
@Retention(RetentionPolicy.RUNTIME)
@Target({ElementType.TYPE, ElementType.METHOD})
public @interface Audited { }
```

```java
import jakarta.annotation.Priority;
import jakarta.interceptor.AroundInvoke;
import jakarta.interceptor.Interceptor;
import jakarta.interceptor.InvocationContext;
import org.jboss.logging.Logger;

// 2. Implement the interceptor
@Audited
@Interceptor
@Priority(Interceptor.Priority.APPLICATION)
public class AuditInterceptor {

    private static final Logger LOG = Logger.getLogger(AuditInterceptor.class);

    @AroundInvoke
    public Object audit(InvocationContext ctx) throws Exception {
        LOG.infof("AUDIT: %s.%s called",
            ctx.getTarget().getClass().getSimpleName(),
            ctx.getMethod().getName());
        Object result = ctx.proceed();
        LOG.infof("AUDIT: %s.%s returned",
            ctx.getTarget().getClass().getSimpleName(),
            ctx.getMethod().getName());
        return result;
    }
}
```

```java
// 3. Apply to a bean or method
@ApplicationScoped
public class PaymentService {

    @Audited   // all calls to this method are intercepted
    public void charge(Order order) { ... }
}
```

## @Decorator — Decorator Pattern

```java
import jakarta.annotation.Priority;
import jakarta.decorator.Decorator;
import jakarta.decorator.Delegate;
import jakarta.enterprise.inject.Any;
import jakarta.inject.Inject;

@Decorator
@Priority(Interceptor.Priority.APPLICATION)
public class LoggingOrderRepository implements OrderRepository {

    @Inject
    @Delegate
    @Any
    OrderRepository delegate;

    @Override
    public Order save(Order order) {
        LOG.info("Saving order: " + order.id());
        Order saved = delegate.save(order);
        LOG.info("Saved order with id: " + saved.id());
        return saved;
    }
}
```

## CDI Events — @Observes and Event<T>

```java
import jakarta.enterprise.context.ApplicationScoped;
import jakarta.enterprise.event.Event;
import jakarta.enterprise.event.Observes;
import jakarta.inject.Inject;

// Event payload
public record OrderPlaced(String orderId, String customerId) {}

// Fire an event
@ApplicationScoped
public class OrderService {

    @Inject
    Event<OrderPlaced> orderPlacedEvent;

    public void placeOrder(Order order) {
        // ... business logic ...
        orderPlacedEvent.fire(new OrderPlaced(order.id(), order.customerId()));
    }
}

// Observe the event synchronously
@ApplicationScoped
public class NotificationService {

    void onOrderPlaced(@Observes OrderPlaced event) {
        // called synchronously in the same thread as the fire()
        sendConfirmationEmail(event.customerId(), event.orderId());
    }
}
```

### @ObservesAsync — Asynchronous Events

```java
import jakarta.enterprise.event.ObservesAsync;
import java.util.concurrent.CompletionStage;

// Fire asynchronously
orderPlacedEvent.fireAsync(new OrderPlaced(order.id(), order.customerId()));

// Observe asynchronously (runs on a managed executor)
@ApplicationScoped
public class AuditService {

    void onOrderPlacedAsync(@ObservesAsync OrderPlaced event) {
        auditLog.record(event);
    }
}
```

## Build-Time Optimizations

### @Unremovable — Prevent Bean Removal

Arc removes beans that have no injection points at build time. Annotate a bean with `@Unremovable` to prevent this (e.g., event observers discovered via programmatic lookup, or beans used only via `Instance<T>`).

```java
import io.quarkus.arc.Unremovable;

@Unremovable
@ApplicationScoped
public class StartupVerifier {
    // no injection points — Arc would remove this without @Unremovable
    void onStart(@Observes StartupEvent ev) {
        verify();
    }
}
```

### @IfBuildProfile / @UnlessBuildProfile — Profile-Conditional Beans

```java
import io.quarkus.arc.profile.IfBuildProfile;
import io.quarkus.arc.profile.UnlessBuildProfile;

@IfBuildProfile("dev")
@ApplicationScoped
public class MockPaymentGateway implements PaymentGateway {
    // only active in the dev profile
}

@UnlessBuildProfile("dev")
@ApplicationScoped
public class RealPaymentGateway implements PaymentGateway {
    // active in all profiles except dev
}
```

### @LookupIfProperty — Property-Conditional Beans

```java
import io.quarkus.arc.lookup.LookupIfProperty;

@LookupIfProperty(name = "feature.new-checkout", stringValue = "true")
@ApplicationScoped
public class NewCheckoutService implements CheckoutService {
    // only active when feature.new-checkout=true
}
```

## Instance<T> — Programmatic Bean Lookup

```java
import jakarta.enterprise.inject.Instance;
import jakarta.inject.Inject;

@ApplicationScoped
public class NotificationDispatcher {

    @Inject
    Instance<NotificationChannel> channels;

    public void dispatch(Notification notification) {
        for (NotificationChannel channel : channels) {
            channel.send(notification);
        }
    }
}
```

```java
// Select by qualifier programmatically
@Inject
Instance<Cache> caches;

Cache fast = caches.select(new NamedLiteral("fast")).get();
```

## Differences from Standard CDI

| Feature | Standard CDI | Quarkus Arc |
|---|---|---|
| Bean discovery | Runtime classpath scan | Build-time Jandex index |
| `beans.xml` | Required (or bean-discovery-mode) | Not required |
| Unused bean removal | No | Yes (configurable) |
| Proxy generation | Runtime (cglib/ASM) | Build time |
| `@IfBuildProfile` | Not available | Quarkus extension |
| `@Unremovable` | Not available | Quarkus extension |

## Common Pitfalls

- **`@Singleton` cannot be mocked** — `@InjectMock` in tests only works with proxy-based scopes (`@ApplicationScoped`, `@RequestScoped`). Use `@ApplicationScoped` for beans you may want to mock.
- **Bean removed at build time** — if you see "Unsatisfied dependency" or the bean simply isn't called, Arc may have removed it. Add `@Unremovable` or ensure there is at least one injection point.
- **No `@PostConstruct` on `@Dependent` beans injected into producers** — lifecycle callbacks may not fire as expected. Use `@ApplicationScoped` if you need `@PostConstruct`.
- **Interceptor not applied** — ensure `@Priority` is on the interceptor class; without it, the interceptor is disabled.
- **CDI events not received** — observer method must be non-private and in a CDI-managed bean (`@ApplicationScoped` etc.); static methods are not observers.
- **`Instance<T>` leaking `@Dependent` beans** — call `instance.destroy(bean)` after use to avoid memory leaks when using `Instance<T>.get()` on `@Dependent`-scoped beans.
