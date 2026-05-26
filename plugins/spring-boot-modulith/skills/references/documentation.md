# Documentation Generation Reference

Reference: Spring Modulith 2.0.6 — Documenting Application Modules
Source: https://docs.spring.io/spring-modulith/reference/documentation.html

## Overview

The `Documenter` abstraction generates:
1. **C4 / UML component diagrams** — visualize module relationships
2. **Application Module Canvas** — tabular overview per module
3. **Aggregating document** — includes all diagrams and canvases

## Basic Usage

```java
class DocumentationTests {

    ApplicationModules modules = ApplicationModules.of(Application.class);

    @Test
    void writeDocumentationSnippets() {
        new Documenter(modules)
            .writeModulesAsPlantUml()
            .writeIndividualModulesAsPlantUml()
            .writeModuleCanvases();
    }
}
```

Output is written to `target/spring-modulith-docs/` by default.

## Component Diagrams

### C4 Component Diagrams

```java
new Documenter(modules)
    .writeModulesAsPlantUml()
    .writeIndividualModulesAsPlantUml();
```

- `writeModulesAsPlantUml()` — single diagram with all modules
- `writeIndividualModulesAsPlantUml()` — one diagram per module showing its dependencies

### UML Component Diagrams

```java
DiagramOptions.defaults()
    .withStyle(DiagramStyle.UML);

new Documenter(modules)
    .writeModulesAsPlantUml()
    .writeIndividualModulesAsPlantUml();
```

### Customizing Diagram Options

```java
DiagramOptions.defaults()
    .withStyle(DiagramStyle.C4)
    .withExclude(module -> module.getName().equals("legacy"))
    .withColors(Map.of("inventory", "#ff0000"));
```

## Application Module Canvas

```java
new Documenter(modules)
    .writeModuleCanvases();
```

A generated canvas contains:

| Section | Content |
|---|---|
| Base package | Module's root package |
| Spring Components | Services, repositories, event listeners, configuration properties (grouped by stereotype) |
| Aggregate Roots | Entities with repositories or jMolecules aggregate annotations |
| Published Events | Events annotated with jMolecules `@DomainEvent` |
| Listened Events | Events consumed via `@EventListener`, `@TransactionalEventListener`, `@ApplicationModuleListener`, or `ApplicationListener` |
| Properties | Spring Boot `@ConfigurationProperties` metadata |

### Sample Canvas Output

```
Base package          com.acme.commerce.inventory

Spring components
  * Services
    - c.a.c.i.InventoryManagement
  * Repositories
    - c.a.c.i.Inventory
  * Event listeners
    - c.a.c.i.InternalInventoryListeners listening to
      o.s.m.m.DayHasPassed, c.a.c.i.QuantityReduced
    - c.a.c.i.InventoryOrderEventListener listening to
      c.a.c.o.OrderCanceled, c.a.c.o.OrderCompleted
  * Configuration properties
    - c.a.c.i.InventoryProperties

Aggregate roots
  - c.a.c.i.InventoryItem

Published events
  - c.a.c.i.QuantityReduced created by:
    - c.a.c.i.InventoryItem.decreaseQuantity(…)
  - c.a.c.i.StockShort created by:
    - c.a.c.i.InternalInventoryListeners.on(…)

Events listened to
  - c.a.c.o.OrderCompleted
  - c.a.c.o.OrderCanceled

Properties
  - acme.commerce.inventory.restock-threshold
```

## Aggregating Document

```java
new Documenter(modules)
    .writeDocumentation();

// Or manually:
new Documenter(modules)
    .writeAggregatingDocument();
```

Generates `all-docs.adoc` that links all diagrams and canvases. Requires existing snippets; if none exist, no output file is created.

## Custom Output Directory

```java
new Documenter(modules)
    .withOutputFolder(Path.of("docs/modules"))
    .writeDocumentation();
```

## Using jMolecules for Richer Canvases

The canvas auto-detects:
- `@DomainEvent` annotation → Published Events section
- `@Entity`, `@AggregateRoot` → Aggregate Roots section
- `@Repository` → Repositories section
- `@Service` → Services section
- `@ConfigurationProperties` → Properties section

So annotating domain objects with jMolecules enriches the generated documentation.

## Complete Test Class

```java
package example;

import org.junit.jupiter.api.Test;
import org.springframework.modulith.core.ApplicationModules;
import org.springframework.modulith.docs.Documenter;

class ModuleDocumentationTests {

    ApplicationModules modules = ApplicationModules.of(Application.class);

    @Test
    void generateDocumentation() {
        new Documenter(modules)
            .writeModulesAsPlantUml()
            .writeIndividualModulesAsPlantUml()
            .writeModuleCanvases()
            .writeDocumentation();
    }
}
```

## Continuous Documentation

Add the test to CI to regenerate documentation on every build. The output can be published alongside the application's technical documentation.

## PlantUML Integration

Generated `.puml` files can be included in Asciidoc:

```asciidoc
== System Architecture

// C4 component diagram of all modules
include::{modulith-docs}/c4-all-modules.puml[]

// Individual module diagrams
include::{modulith-docs}/c4-individual-modules.puml[]
```

Set the Asciidoc attribute:

```asciidoc
:modulith-docs: target/spring-modulith-docs/
```
