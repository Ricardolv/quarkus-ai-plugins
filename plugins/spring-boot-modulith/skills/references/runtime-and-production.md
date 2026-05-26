# Runtime and Production Features Reference

Reference: Spring Modulith 2.0.6 — Runtime Support, Production-ready Features
Source: https://docs.spring.io/spring-modulith/reference/runtime.html
Source: https://docs.spring.io/spring-modulith/reference/production-ready.html

## Runtime Support Setup

```xml
<dependency>
  <groupId>org.springframework.modulith</groupId>
  <artifactId>spring-modulith-runtime</artifactId>
  <scope>runtime</scope>
</dependency>
```

This activates:
- `ApplicationModulesRuntime` bean to access `ApplicationModules`
- `SpringBootApplicationRuntime` to detect the main class
- Verification on startup (if enabled)
- `ApplicationModuleInitializer` invocation on `ApplicationStartedEvent`

## ApplicationModuleInitializer

Run module-specific startup code in dependency order:

```java
@Component
class InventoryInitializer implements ApplicationModuleInitializer {

    @Override
    public void initialize() {
        // runs after Inventory's dependencies have initialized
        // runs before modules that depend on Inventory
    }
}
```

Execution order follows the module dependency graph automatically — no need for `@Order`.

## Startup Verification

```properties
spring.modulith.runtime.verification-enabled=true
```

Aborts startup if architectural violations are detected. Recommended for dev/test.

## Module-Aware Flyway Migrations

```properties
spring.modulith.runtime.flyway-enabled=true
```

With this enabled:

| Location | Tracking Table | Scope |
|---|---|---|
| `db/migration/__root` | `flyway_schema_history` | Always runs |
| `db/migration/inventory` | `flyway_schema_history_inventory` | Only when inventory module is included |
| `db/migration/order` | `flyway_schema_history_order` | Only when order module is included |

- Version numbers are scoped per module (no global ordering needed)
- Application module integration tests include root migrations + their module's migrations
- Migration locations ending in a wildcard are NOT customized

### Directory Structure

```
src/main/resources/db/migration/
├── __root/
│   ├── V1__create_schema.sql
│   └── V2__initial_data.sql
├── inventory/
│   ├── V1__create_inventory_tables.sql
│   └── V2__add_stock_column.sql
└── order/
    ├── V1__create_order_tables.sql
    └── V2__add_shipping_address.sql
```

## Modulith Actuator

### Dependencies

```xml
<dependency>
  <groupId>org.springframework.modulith</groupId>
  <artifactId>spring-modulith-actuator</artifactId>
  <scope>runtime</scope>
</dependency>
<dependency>
  <groupId>org.springframework.boot</groupId>
  <artifactId>spring-boot-starter-actuator</artifactId>
</dependency>
```

### Endpoint

```
GET /actuator/modulith
```

Response structure:

```json
{
  "inventory": {
    "basePackage": "example.inventory",
    "displayName": "Inventory",
    "dependencies": [],
    "nested": ["warehouse"]
  },
  "order": {
    "basePackage": "example.order",
    "displayName": "Order",
    "dependencies": [
      {
        "target": "inventory",
        "types": ["EVENT_LISTENER", "USES_COMPONENT"]
      }
    ]
  }
}
```

| JSONPath | Description |
|---|---|
| `$.{moduleName}` | Technical module name |
| `$.{moduleName}.displayName` | Human-readable name |
| `$.{moduleName}.basePackage` | Module's base package |
| `$.{moduleName}.parent` | (optional) Parent module name |
| `$.{moduleName}.nested` | Names of nested modules |
| `$.{moduleName}.dependencies[].target` | Target module name |
| `$.{moduleName}.dependencies[].types[]` | `DEFAULT`, `USES_COMPONENT`, or `EVENT_LISTENER` |

## Observability

### Dependencies

```xml
<dependency>
  <groupId>org.springframework.modulith</groupId>
  <artifactId>spring-modulith-observability</artifactId>
  <scope>runtime</scope>
</dependency>
```

Add tracing infrastructure (choose one):

```xml
<!-- OpenTelemetry -->
<dependency>
  <groupId>io.micrometer</groupId>
  <artifactId>micrometer-tracing-bridge-otel</artifactId>
</dependency>

<!-- Brave -->
<dependency>
  <groupId>io.micrometer</groupId>
  <artifactId>micrometer-tracing-bridge-brave</artifactId>
</dependency>
```

### How It Works

- All API Spring beans are decorated with an aspect that creates Micrometer spans
- Each cross-module invocation is captured in a trace
- Visualize in Zipkin, Jaeger, or Grafana Tempo

### Insight Starter (recommended for production)

```xml
<dependency>
  <groupId>org.springframework.modulith</groupId>
  <artifactId>spring-modulith-starter-insight</artifactId>
  <scope>runtime</scope>
</dependency>
```

Includes actuator + observability + Spring Boot's actuator starter.

### Sample Trace

A trace from triggering a payment through the system:

```
HTTP POST /orders/{id}/pay
  └─ OrderManagement.pay()
      ├─ [span] OrderManagement.pay() — state change
      ├─ [event] OrderCompleted published
      └─ [async] Engine.on(OrderCompleted)
           └─ [span] Engine.process() — works for seconds
                └─ [span] Order.state = COMPLETED
```

## Full Production Configuration

```yaml
spring:
  modulith:
    runtime:
      verification-enabled: true
      flyway-enabled: true
    events:
      completion-mode: ARCHIVE
      republish-outstanding-events-on-restart: true
      staleness:
        published: 5m
        processing: 1m
        resubmitted: 10m

management:
  endpoints:
    web:
      exposure:
        include: health,info,modulith,metrics,prometheus
```

## Production Checklist

- [ ] `spring-modulith-starter-insight` or actuator + observability added as runtime dependency
- [ ] Modulith Actuator endpoint exposed (behind authentication)
- [ ] Event publication registry starter added (JPA/JDBC/MongoDB)
- [ ] Completion mode configured (DELETE or ARCHIVE preferred for production)
- [ ] Staleness monitor configured (for automatic failed marking)
- [ ] `spring.modulith.runtime.flyway-enabled` if using module-specific migrations
- [ ] Verification disabled in production (can fail startup unnecessarily)
- [ ] Observability backend configured (Zipkin, Jaeger, etc.)
- [ ] Scheduled task for purging completed event publications (if using UPDATE mode)
- [ ] Resubmission strategy for failed events implemented
