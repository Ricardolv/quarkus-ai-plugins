# Code Generation

Reference: DGS Framework
Source: https://netflix.github.io/dgs/generating-code-from-schema/

## Overview

The DGS Code Generation plugin generates code during the build process from `.graphqls` schema files. It produces:

- **Data types** — POJOs for types, input types, enums, and interfaces
- **DgsConstants** — Type names and field names as constants
- **Query API** — Type-safe `*GraphQLQuery` and `*ProjectionRoot` classes

## Gradle Setup

```groovy
plugins {
    id "com.netflix.dgs.codegen" version "[LATEST_VERSION]"
}

generateJava {
    schemaPaths = ["${projectDir}/src/main/resources/schema"]
    packageName = "com.example.packagename"
    generateClient = true
}
```

The `generateJava` task runs as part of the build. Generated code goes to `build/generated` and is automatically added to the classpath.

## Using Generated Types

Given this schema:

```graphql
type Query {
    events: [Event]
}

type Event {
    id: ID
    name: String
    location: String
    keywords: [String]
    website: String
    date: Date
}

input EventInput {
    id: ID
    name: String
    location: String
    keywords: [String]
    website: String
    date: Date
}
```

Generated types provide builders and constructors:

```java
@DgsQuery
public List<Event> events() {
    return List.of(
        Event.newBuilder()
            .name("JavaOne")
            .location("Redwood City")
            .build()
    );
}

@DgsMutation
public String update(@InputArgument EventInput event) {
    return "Stored event with id " + event.getId();
}
```

## Sparse Updates

Enable `trackInputFieldSet` to track which input fields were explicitly set:

```groovy
generateJava {
    trackInputFieldSet = true
}
```

```java
@DgsMutation
public String update(@InputArgument EventInput event) {
    if (event.hasName()) { log.info("Update name to: {}", event.getName()); }
    if (event.hasLocation()) { log.info("Update location to: {}", event.getLocation()); }
    return "Updated";
}
```

## JSpecify Null-Safety Annotations

```groovy
generateJava {
    generateJSpecifyAnnotations = true
}
```

Adds `@NullMarked` on classes, `@Nullable` on nullable fields/parameters, and `Objects.requireNonNull()` in builders.

Also recommended: `javaGenerateAllConstructor = true` for direct instantiation.

## Skipping Code Generation

Use `@skipcodegen` directive in schema:

```graphql
type Car @skipcodegen {
    make: String
    model: String
}

type Person {
    name: String
    email: String @skipcodegen  # Skip this field only
}
```

## Type Mappings

Map GraphQL types to existing Java classes:

```groovy
generateJava {
    typeMapping = ["MyGraphQLType": "com.mypackage.MyJavaType"]
}
```

## Client API Generation

```groovy
generateJava {
    generateClient = true  # or generateClientv2 = true
}
```

```java
var query = EventsGraphQLQuery.newRequest()
    .queryName("ExampleQuery")
    .filter(EventFilter.newBuilder().name("JavaOne").build())
    .build();

var projection = new EventsProjectionRoot<>()
    .name(true).parent().location();

var request = new GraphQLQueryRequest(query, projection);
String serialized = request.serialize();
```

### Query Variables

```java
var query = EventsGraphQLQuery.newRequest()
    .queryName("ExampleQuery")
    .filterReference("eventFilter")
    .build();

var projection = new EventsProjectionRoot<>()
    .nameWithVariableReferences("uppercase").parent().location();

var request = new GraphQLQueryRequest(query, projection);
var result = dgsQueryExecutor.execute(request.serialize(),
    Map.of("eventFilter", Map.of("name", "JavaOne"), "uppercase", true));
```

### External Service Client Generation

Create a separate module with:

```groovy
generateJava {
    schemaPaths = ["${projectDir}/composed-schema.graphqls"]
    packageName = "some.other.service"
    generateClientv2 = true
    generateDataTypes = false
    skipEntityQueries = true
    includeQueries = ["hello"]
    includeMutations = [""]
    shortProjectionNames = true
}
```

## Custom Annotations with @annotate

Enable with `generateCustomAnnotations = true`:

```graphql
type Person @annotate(name: "ValidPerson", type: "validator", inputs: {types: [HUSBAND, WIFE]}) {
    name: String @annotate(name: "com.test.anotherValidator.ValidName")
}
```

```groovy
generateJava {
    generateCustomAnnotations = true
    includeImports = ["validator": "com.test.validator"]
    includeEnumImports = ["ValidPerson": ["types": "com.enums"]]
}
```

## Codegen Configuration Reference

| Property | Default | Description |
|---|---|---|
| `packageName` | `com.netflix.dgs.codegen.generated` | Base package name |
| `schemaPaths` | `src/main/resources/schema` | Schema file locations |
| `language` | auto | `java` or `kotlin` |
| `typeMapping` | — | Map of GraphQL type to FQN Java class |
| `generateClient` | `false` | Generate Query API |
| `generateClientv2` | `false` | Generate Query API (v2) |
| `generateDataTypes` | `true` | Generate data types |
| `generateInterfaces` | `false` | Generate interfaces for data classes |
| `generateJSpecifyAnnotations` | `false` | Add @NullMarked/@Nullable |
| `trackInputFieldSet` | `false` | Generate has[FieldName] methods |
| `generateCustomAnnotations` | `false` | Enable @annotate directive |
| `shortProjectionNames` | `false` | Shorten projection class names |
| `snakeCaseConstantNames` | `false` | Use snake_case for constants |
| `addDeprecatedAnnotation` | `false` | Add @Deprecated for deprecated elements |
| `includeQueries` | all | Limit generated queries |
| `includeMutations` | all | Limit generated mutations |
| `skipEntityQueries` | `false` | Skip federation entity queries |
| `javaGenerateAllConstructor` | `true` | Generate all-args constructor |
| `implementSerializable` | `false` | Implement Serializable |
