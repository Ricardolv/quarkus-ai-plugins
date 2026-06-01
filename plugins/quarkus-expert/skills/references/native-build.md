# Native Build — Quarkus Expert

## Overview

Quarkus supports compiling Java applications to **native executables** using **GraalVM Native Image**. Native executables start in milliseconds, use a fraction of the JVM memory footprint, and are ideal for serverless and container-based workloads.

**Trade-off:** Longer build time (minutes vs seconds) and ahead-of-time compilation restrictions (no dynamic class loading, limited reflection).

## Build Commands

### Option 1: Local GraalVM Installation

```bash
# Requires GraalVM with native-image installed locally
./mvnw package -Dnative

# Run the native binary
./target/*-runner
```

### Option 2: Container Build (Recommended — no local GraalVM needed)

```bash
# Uses a GraalVM build container; requires Docker
./mvnw package -Dnative -Dquarkus.native.container-build=true

# Run the resulting Linux binary
./target/*-runner
```

### Build and Create a Container Image in One Step

```bash
./mvnw package -Dnative \
  -Dquarkus.native.container-build=true \
  -Dquarkus.container-image.build=true \
  -Dquarkus.container-image.group=myorg \
  -Dquarkus.container-image.name=my-app

docker run -p 8080:8080 myorg/my-app:1.0.0
```

### Native Profile in pom.xml

```xml
<profiles>
  <profile>
    <id>native</id>
    <activation>
      <property>
        <name>native</name>
      </property>
    </activation>
    <properties>
      <quarkus.native.enabled>true</quarkus.native.enabled>
    </properties>
  </profile>
</profiles>
```

## @RegisterForReflection

GraalVM removes all unreachable code at build time. Classes accessed via reflection (e.g., Jackson deserialization, annotation processors, service loaders) must be explicitly registered.

### Annotate the Class Directly

```java
import io.quarkus.runtime.annotations.RegisterForReflection;

@RegisterForReflection  // registers this class + all its fields and methods
public class ProductDto {
    public String name;
    public BigDecimal price;
    // no-arg constructor required for Jackson deserialization
}
```

### Register Third-Party Classes (No Source Access)

Place `@RegisterForReflection` on any source class in your project and use the `targets` attribute:

```java
import io.quarkus.runtime.annotations.RegisterForReflection;
import com.example.thirdparty.SomeLibraryClass;
import com.example.thirdparty.AnotherClass;

@RegisterForReflection(targets = {SomeLibraryClass.class, AnotherClass.class})
public class ReflectionConfig {
    // empty class — exists only to carry the annotation
}
```

### Register All Classes in a Package

```java
@RegisterForReflection(
    targets = {},
    classNames = {
        "com.example.thirdparty.dto.OrderResponse",
        "com.example.thirdparty.dto.LineItem"
    }
)
public class ReflectionConfig {}
```

### Control What Gets Registered

```java
@RegisterForReflection(
    fields = true,            // register fields (default: true)
    methods = true,           // register methods (default: true)
    serialization = false,    // register for Java serialization
    ignoreNested = false      // also register nested classes
)
public class MyDto {}
```

## Including Resources in the Native Image

Resources (JSON files, templates, certificates) are not automatically included. Register them explicitly:

### Via application.properties

```properties
# Glob patterns — include all JSON files and all .pem certificates
quarkus.native.resources.includes=**/*.json,**/*.pem

# Exclude specific files from the above includes
quarkus.native.resources.excludes=test-data/**
```

### Via @RegisterForReflection (for classes that load resources)

```java
// Ensure the class that loads the resource is registered
@RegisterForReflection
public class SchemaLoader {
    public JsonSchema load() {
        InputStream is = getClass().getResourceAsStream("/schemas/order.json");
        // ...
    }
}
```

## @RegisterForProxy — Dynamic Proxies

If a library or framework creates JDK dynamic proxies (`Proxy.newProxyInstance`), register the interfaces:

```java
import io.quarkus.runtime.annotations.RegisterForProxy;

@RegisterForProxy(targets = {PaymentGateway.class, FraudDetector.class})
public class ProxyConfig {}
```

## Serialization in Native Mode

Java serialization (`ObjectOutputStream` / `ObjectInputStream`) requires explicit registration:

```java
@RegisterForReflection(serialization = true)
public class SerializableSession implements Serializable {
    // ...
}
```

Prefer JSON/Protobuf over Java serialization in native applications.

## Native Tests with @QuarkusIntegrationTest

`@QuarkusIntegrationTest` runs tests **against the packaged artifact** (native binary or uber-jar). Run it after `mvn package -Dnative`.

```java
import io.quarkus.test.junit.QuarkusIntegrationTest;
import io.restassured.RestAssured;
import org.junit.jupiter.api.Test;

import static io.restassured.RestAssured.given;
import static org.hamcrest.Matchers.equalTo;

@QuarkusIntegrationTest   // does NOT start a Quarkus app — connects to the running binary
class ProductResourceIT {

    @Test
    void listProductsReturns200() {
        given()
            .when().get("/products")
            .then()
                .statusCode(200);
    }

    @Test
    void createProduct() {
        given()
            .contentType("application/json")
            .body("""
                {"name": "Widget", "price": 9.99}
                """)
            .when().post("/products")
            .then()
                .statusCode(201)
                .body("name", equalTo("Widget"));
    }
}
```

`@QuarkusIntegrationTest` works for both native and JVM packaged tests. Run with:

```bash
# Test the native binary
./mvnw verify -Dnative

# Test the uber-jar
./mvnw verify -Dquarkus.package.type=uber-jar
```

## Native-Specific Configuration

```properties
# application.properties

# Native-specific properties (only active when packaging type is native)
%native.quarkus.log.level=WARN
%native.quarkus.datasource.jdbc.initial-size=2

# Build-time properties for native
quarkus.native.additional-build-args=-H:+ReportExceptionStackTraces
quarkus.native.enable-https-url-handler=true

# Memory settings for the native build process
quarkus.native.native-image-xmx=6g
```

## GraalVM Substitutions (Advanced)

For deep framework incompatibilities, implement a `@Substitute` class:

```java
import com.oracle.svm.core.annotate.Alias;
import com.oracle.svm.core.annotate.Substitute;
import com.oracle.svm.core.annotate.TargetClass;

@TargetClass(className = "com.example.UnsupportedClass")
final class UnsupportedClassSubstitution {

    @Substitute
    public static String unsupportedMethod() {
        return "native-safe-alternative";
    }
}
```

## Build Time vs Runtime Performance Tradeoffs

| Aspect | JVM Mode | Native Mode |
|---|---|---|
| Build time | ~10–30s | 2–10 min |
| Startup time | 1–5s | 10–100ms |
| Memory (RSS) | 200–500 MB | 20–100 MB |
| Peak throughput | Higher (JIT) | Slightly lower |
| Dynamic class loading | Full support | Not supported |
| Reflection | Full support | Requires registration |
| Debugging | Full tools | Limited (DWARF) |

Use native for **serverless**, **CLI tools**, and **short-lived containers**. Use JVM for **long-running services** where peak throughput matters.

## Common Pitfalls

- **`ClassNotFoundException` at native runtime** — a class is accessed via reflection but not registered. Add `@RegisterForReflection(targets = {TheMissingClass.class})` to any source class.
- **Resource not found in native binary** — classpath resources must be explicitly included via `quarkus.native.resources.includes`. Glob patterns follow Ant-style matching.
- **`NoSuchMethodException` for constructors** — Jackson and other frameworks need a no-arg constructor. Ensure DTOs have one, and annotate with `@RegisterForReflection`.
- **Proxy class not available** — JDK dynamic proxies require `@RegisterForProxy` with the interface list.
- **`OutOfMemoryError` during native build** — the native build process is memory-hungry. Increase with `quarkus.native.native-image-xmx=8g` or allocate more Docker memory.
- **Container build fails on Apple Silicon** — the container build image targets `linux/amd64` by default. For ARM-native images add `-Dquarkus.native.container-runtime-options=--platform=linux/arm64`.
- **`@InjectMock` not available in `@QuarkusIntegrationTest`** — integration tests run against a packaged binary; CDI mocking is not possible. Use Wiremock or a test double service instead.
