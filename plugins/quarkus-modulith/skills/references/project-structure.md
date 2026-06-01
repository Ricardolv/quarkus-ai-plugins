# Project Structure — Multi-module Quarkus “Modulith”

This guide shows practical patterns for modular Quarkus 3.36.0 applications.

## Goals

- **One runnable app** module (the only one that builds an executable)
- Many **library** modules that hold features, organized by bounded context
- Clear **dependency direction** and minimal cross-module coupling
- CDI bean discovery works across modules

## Recommended Module Shape (API vs Implementation)

For each bounded context (example: `orders`):

- `orders-api` (jar)
  - public interfaces, DTOs, domain events, constants (Event Bus addresses, channel names)
  - **no** Quarkus runtime dependency required (keep it portable)
- `orders` (jar)
  - implementation beans (CDI), persistence adapters, internal helpers
  - depends on `orders-api`
- `app` (quarkus application)
  - wires modules together
  - exposes HTTP/gRPC endpoints
  - owns `application.properties`

### Boundary rule of thumb

- Modules **may depend on** other modules’ `*-api`
- Modules **should not depend on** other modules’ implementation modules
- If two modules need each other → extract a shared `common-api` or use events to break cycles

## Maven Layout (Example)

```
root/
  pom.xml                (packaging=pom)
  app/                   (Quarkus runnable module)
  orders-api/
  orders/
  payments-api/
  payments/
```

### BOM in the parent

Keep Quarkus version alignment in the parent `pom.xml` using the platform BOM:

```xml
<dependencyManagement>
  <dependencies>
    <dependency>
      <groupId>io.quarkus.platform</groupId>
      <artifactId>quarkus-bom</artifactId>
      <version>3.36.0</version>
      <type>pom</type>
      <scope>import</scope>
    </dependency>
  </dependencies>
</dependencyManagement>
```

### Quarkus Maven plugin usage

Use the Quarkus Maven plugin primarily in the **runnable** module. Library modules should remain `jar` packaging.

### CDI bean discovery across modules (Jandex)

In multi-module Maven projects, CDI beans in dependent modules should be indexed so Quarkus can discover them.
For library modules, add the Jandex plugin:

```xml
<plugin>
  <groupId>io.smallrye</groupId>
  <artifactId>jandex-maven-plugin</artifactId>
  <version>3.5.3</version>
  <executions>
    <execution>
      <id>make-index</id>
      <goals>
        <goal>jandex</goal>
      </goals>
    </execution>
  </executions>
</plugin>
```

## Gradle Layout (Example)

The same conceptual structure applies:

```
settings.gradle
app/
orders-api/
orders/
...
```

Use the Quarkus plugin in the `app` module; keep other modules as standard Java libraries.

## Configuration Strategy per Module

### 1) Keep `application.properties` in the app module

This is the simplest and most predictable approach.

### 2) Load additional config files explicitly (`quarkus.config.locations`)

Quarkus can load additional `.properties` files via a comma-separated list of URIs:

```properties
# application.properties (app module)
quarkus.config.locations=classpath:orders.properties,classpath:payments.properties
```

You can also pass it at runtime:

```bash
java -jar app-runner.jar -Dquarkus.config.locations=file:/etc/myapp/prod.properties
```

Notes:
- Wildcards and recursive directory scanning are **not** supported.
- Each location must resolve to a valid URI.

### 3) Defaults in library modules (MicroProfile Config)

MicroProfile Config supports `META-INF/microprofile-config.properties` in library jars as config sources (default ordinal 100).
Use this sparingly (defaults only), and keep environment-specific configuration in the app module.

## Enforcing Boundaries in Code

- Put internals under `com.myco.orders.internal.*`
- Expose only `com.myco.orders.api.*`
- In the implementation module, provide a CDI bean implementing a public interface:

```java
@ApplicationScoped
public class OrdersServiceImpl implements OrdersService { ... }
```

Avoid leaking internal types across module boundaries:
- Don’t return internal entities from `*-api` interfaces
- Use DTOs/events defined in `*-api`
