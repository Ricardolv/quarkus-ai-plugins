# Structural Verification Reference

Reference: Spring Modulith 2.0.6 — Verifying Application Module Structure
Source: https://docs.spring.io/spring-modulith/reference/verification.html

## Basic Verification

```java
ApplicationModules.of(Application.class).verify();
```

This validates:
1. **No cycles on the module level** — dependencies must form a DAG
2. **API-only access** — references to internal packages are rejected
3. **Explicit dependency rules** — if `allowedDependencies` is set, only those are permitted

## Detecting Without Throwing

```java
ApplicationModules.of(Application.class)
    .detectViolations()
    .filter(violation -> !violation.getMessage().contains("internal"))
    .throwIfPresent();
```

## Verification Options

### Custom Verifications

```java
var hexagonal = JMoleculesArchitectureRules.ensureHexagonal(VerificationDepth.STRICT);
var options = VerificationOptions.defaults()
    .withAdditionalVerifications(hexagonal);

ApplicationModules.of(Application.class).verify(options);
```

### Disabling Default Verifications

```java
var options = VerificationOptions.defaults()
    .withoutCycleCheck()           // skip cycle detection
    .withoutAccessRestrictions();  // skip API-only access check

ApplicationModules.of(Application.class).verify(options);
```

## Rules Verified

### 1. Module-Level Cycle Detection

```
Cycle detected: inventory → order → payment → inventory
```

Modules must form a directed acyclic graph. Cycles indicate tight coupling that should be broken using events.

### 2. Efferent Access via API Packages Only

```
ILLEGAL DEPENDENCY: inventory.OrderManagement
  → order.internal.SomethingOrderInternal
```

Only types in the module's base package (or named interface packages) may be referenced by other modules.

### 3. Explicit Dependency Boundaries

```java
@ApplicationModule(allowedDependencies = "order")
package example.inventory;
```

If set, inventory may ONLY depend on `order`. Dependencies to `payment` or `shipping` will be rejected.

## jMolecules Architecture Rules

If jMolecules ArchUnit is on the classpath (automatic when `spring-modulith-core` is present with jMolecules), additional rules are verified:

| Rule | What It Checks |
|---|---|
| DDD Building Blocks | Entities, value objects, aggregates, repositories are annotated correctly |
| Hexagonal Architecture | No infrastructure code in domain packages |
| Layered Architecture | Proper layer dependencies (UI → Service → Repository) |

### Verification Depth

```java
// STRICT — all rules enforced
JMoleculesArchitectureRules.ensureHexagonal(VerificationDepth.STRICT)

// REGULAR — standard rules (default)
JMoleculesArchitectureRules.ensureLayered(VerificationDepth.REGULAR)
```

## Handling Violations

### Ignoring Specific Violations

```java
ApplicationModules.of(Application.class)
    .detectViolations()
    .filter(violation -> !violation.getDescription().contains("legacy"))
    .throwIfPresent();
```

### Reporting Violations

```java
var violations = ApplicationModules.of(Application.class).detectViolations();
violations.forEach(violation -> log.warn("Architecture violation: {}", violation));
```

## Testing Verification

Place verification in a test to catch regressions:

```java
class ArchitectureTests {

    @Test
    void verifyModuleStructure() {
        ApplicationModules.of(Application.class).verify();
    }

    @Test
    void verifyHexagonalArchitecture() {
        var options = VerificationOptions.defaults()
            .withAdditionalVerifications(
                JMoleculesArchitectureRules.ensureHexagonal(VerificationDepth.REGULAR));
        ApplicationModules.of(Application.class).verify(options);
    }
}
```

## Verification at Startup

When the `spring-modulith-runtime` JAR is on the classpath, enable startup verification:

```properties
spring.modulith.runtime.verification-enabled=true
```

This aborts application startup if architectural violations are detected. Recommended for dev/test environments.

## Common Violations and Fixes

| Violation | Cause | Fix |
|---|---|---|
| Module cycle A → B → A | Bidirectional bean dependency | Introduce an event; make one dependency event-driven |
| Access to internal type X | Class in sub-package referenced externally | Move class to base package or create a named interface |
| Dependency on Y not in allowedDependencies | Missing entry in `allowedDependencies` | Add to allowed list or redesign dependency |
| Illegal DDD access (Hexagonal) | Domain layer imports infrastructure | Move infrastructure logic to adapter package |
