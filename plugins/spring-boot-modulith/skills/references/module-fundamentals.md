# Module Fundamentals Reference

Reference: Spring Modulith 2.0.6 — Application Modules
Source: https://docs.spring.io/spring-modulith/reference/fundamentals.html

## Application Modules

An application module is a unit of functionality with three parts:

- **Provided interface** — API exposed to other modules (public Spring beans, published events)
- **Internal implementation** — Code hidden from other modules (package-private types, internal sub-packages)
- **Required interface** — Dependencies on other modules' API

### Simple Application Modules

The application's *main package* is where the `@SpringBootApplication` class resides. Each direct sub-package is a module:

```
com.example
 ├─ Application.java
 ├─ inventory/
 │  ├─ InventoryManagement.java   (public — API)
 │  └─ SomethingInternal.java     (package-private — hidden from other modules)
 └─ order/
    └─ OrderManagement.java
```

- Public types in the base package = module API
- Package-private types = hidden from other modules

### Advanced Application Modules (with sub-packages)

```
com.example
 ├─ Application.java
 ├─ inventory/
 │  ├─ InventoryManagement.java
 │  └─ SomethingInventoryInternal.java
 ├─ order/
 │  ├─ OrderManagement.java
 │  └─ internal/
 │      └─ SomethingOrderInternal.java (public, but internal to the module)
 └─ shipping/
    └─ ShippingService.java
```

- The module's base package (`order`) is the API package
- Sub-packages (`order.internal`) are internal — other modules must NOT reference them
- Java compiler won't prevent access to public internal types → Spring Modulith verification catches this

### Nested Application Modules (since 1.3)

Annotate a sub-package with `@ApplicationModule` to create a nested module:

```java
// package-info.java in example.inventory.nested
@org.springframework.modulith.ApplicationModule
package example.inventory.nested;
```

```
example.inventory                  (top-level module)
 ├─ InventoryManagement.java
 ├─ SomethingInventoryInternal.java
 ├─ nested/                        (@ApplicationModule — nested module)
 │  ├─ NestedApi.java
 │  ├─ package-info.java
 │  └─ internal/
 │      └─ NestedInternal.java
 └─ internal/
    └─ SomethingInventoryInternal.java
```
**Access rules:**
- Nested module code can access parent module internals
- Nested module is only visible from the parent module
- Nested modules can access other top-level modules' exposed types

### Open Application Modules

For migrating legacy applications, make a module open:

```java
// package-info.java
@org.springframework.modulith.ApplicationModule(
  type = org.springframework.modulith.ApplicationModule.Type.OPEN
)
package example.inventory;
```

- Access to internals from other modules is allowed
- All types (including sub-packages) are added to the unnamed named interface
- **Intended as migration aid only** — permanent open modules indicate poor modularization

## Named Interfaces

Expose additional packages beyond the base package as API:

```java
// package-info.java in example.order.spi
@org.springframework.modulith.NamedInterface("spi")
package example.order.spi;
```

### Referencing Named Interfaces in Dependencies

```java
// package-info.java in example.inventory
@org.springframework.modulith.ApplicationModule(
  allowedDependencies = "order :: spi"
)
package example.inventory;
```

- `order :: spi` — only SPI interface of order module is accessible
- `order :: *` — all named interfaces of order module are accessible
- Without explicit `allowedDependencies`, all named interfaces (including the unnamed base package) are accessible

## Explicit Module Dependencies

Declare allowed dependencies via `@ApplicationModule` on `package-info.java`:

```java
// Java
@org.springframework.modulith.ApplicationModule(
  allowedDependencies = "order"
)
package example.inventory;

// Kotlin (use a type annotation instead of package-info.java)
@ApplicationModule(allowedDependencies = ["order"])
class ModuleMetadata
```

If `allowedDependencies` is set, dependencies to other modules NOT in the list will be rejected during verification.

## Customizing Module Arrangement with @Modulithic

```java
@Modulithic(
  systemName = "My E-Commerce System",
  sharedModules = {"inventory", "payment"},
  additionalPackages = {"com.acme.external"}
)
@SpringBootApplication
public class MyApplication { }
```

| Attribute | Description |
|---|---|
| `systemName` | Human-readable name for documentation |
| `sharedModules` | Modules always included in integration tests |
| `additionalPackages` | Extra root packages for module detection |

## Custom Module Detection Strategies

### Explicitly Annotated Detection

```properties
spring.modulith.detection-strategy=explicitly-annotated
```

Only packages annotated with `@ApplicationModule` (or jMolecules `@Module`) are detected as modules.

### Custom ApplicationModuleDetectionStrategy

```java
public class CustomStrategy implements ApplicationModuleDetectionStrategy {

  @Override
  public Stream<JavaPackage> getModuleBasePackages(JavaPackage basePackage) {
    return basePackage.getSubPackages().stream()
        .filter(pkg -> pkg.getName().endsWith(".module"));
  }

  @Override
  NamedInterfaces detectNamedInterfaces(JavaPackage basePackage,
                                         ApplicationModuleInformation information) {
    return NamedInterfaces.builder()
        .recursive()
        .matching("api")
        .build();
  }
}
```

Register in `application.properties`:

```properties
spring.modulith.detection-strategy=com.example.CustomStrategy
```

### External Module Contributions via spring.factories

```java
// META-INF/spring.factories
org.springframework.modulith.core.ApplicationModuleSourceFactory=\
  com.example.CustomApplicationModuleSourceFactory
```

```java
public class CustomApplicationModuleSourceFactory implements ApplicationModuleSourceFactory {

  @Override
  public List<String> getRootPackages() {
    return List.of("com.acme.toscan");
  }

  @Override
  public List<String> getModuleBasePackages() {
    return List.of("com.acme.module");
  }
}
```

## Excluding Packages from Inspection

```java
ApplicationModules.of(Application.class,
    JavaClass.Predicates.resideInAPackage("com.example.db..")).verify();
```

Pattern examples:
- `com.example.db` — matches only that package
- `com.example.db..` — matches package and all sub-packages
- `..example..` — matches any package containing "example"

## The ApplicationModules Type

```java
var modules = ApplicationModules.of(Application.class);
modules.forEach(System.out::println);

// Access specific modules
modules.getModuleByName("inventory")
    .ifPresent(mod -> {
        // mod.getBasePackage()
        // mod.getDependencies()
        // mod.getNamedInterfaces()
    });
```

Output:
```
## example.inventory ##
> Logical name: inventory
> Base package: example.inventory
> Spring beans:
  + ….InventoryManagement
  o ….SomeInternalComponent

## example.order ##
> Logical name: order
> Base package: example.order
> Spring beans:
  + ….OrderManagement
  + ….internal.SomeInternalComponent
```

## Dependencies

### BOM

```xml
<dependencyManagement>
  <dependencies>
    <dependency>
      <groupId>org.springframework.modulith</groupId>
      <artifactId>spring-modulith-bom</artifactId>
      <version>2.0.6</version>
      <scope>import</scope>
      <type>pom</type>
    </dependency>
  </dependencies>
</dependencyManagement>
```

```groovy
dependencyManagement {
  imports {
    mavenBom 'org.springframework.modulith:spring-modulith-bom:2.0.6'
  }
}
```

### Core

```xml
<dependency>
  <groupId>org.springframework.modulith</groupId>
  <artifactId>spring-modulith-core</artifactId>
</dependency>
```

Required for `ApplicationModules`, verification, and documentation features. Add as `test` scope if only used in tests.
