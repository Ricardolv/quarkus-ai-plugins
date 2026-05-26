# Aggregation Framework

Reference: Spring Data MongoDB 5.0.5 — Spring Boot 4.0.6
Source: https://docs.spring.io/spring-data/mongodb/reference/mongodb/aggregation-framework.html

## Basic Concepts

```java
Aggregation agg = newAggregation(
    project("tags"),
    unwind("tags"),
    group("tags").count().as("n"),
    project("n").and("tag").previousOperation(),
    sort(DESC, "n")
);

AggregationResults<TagCount> results = mongoTemplate.aggregate(agg, "tags", TagCount.class);
List<TagCount> tagCount = results.getMappedResults();
```

## Supported Pipeline Stages

| Stage | Operation | Description |
|---|---|---|
| `$match` | `match(Criteria)` | Filter documents |
| `$project` | `project(String...)` | Reshape documents |
| `$group` | `group(String...)` | Group documents |
| `$sort` | `sort(Sort)` | Sort documents |
| `$limit` | `limit(long)` | Limit documents |
| `$skip` | `skip(long)` | Skip documents |
| `$unwind` | `unwind(String)` | Unwind arrays |
| `$lookup` | `lookup(String, String, String, String)` | Join collections |
| `$bucket` | `bucket(String)` | Categorize into buckets |
| `$bucketAuto` | `bucketAuto(String, int)` | Auto bucket |
| `$facet` | `facet(Aggregation...)` | Multi-faceted aggregation |
| `$count` | `count()` | Count results |
| `$addFields` | `addFields()` | Add new fields |
| `$sample` | `sample(int)` | Random sample |
| `$replaceRoot` | `replaceRoot(String)` | Replace root document |
| `$set` | `set()` | Alias for $addFields |
| `$unset` | `unset(String...)` | Remove fields |
| `$sortByCount` | `sortByCount(String)` | Sort by count |
| `$merge` | `merge()` | Merge results into collection |
| `$unionWith` | `unionWith(String, Aggregation...)` | Union with another collection |
| `$densify` | `densify()` | Fill gaps in time series |
| `$setWindowFields` | `setWindowFields()` | Window operations |
| `$geoNear` | `geoNear(NearQuery, String)` | Geo-spatial |
| `$graphLookup` | `graphLookup(String)` | Graph traversal |
| `$redact` | `redact()` | Restrict document content |

## Group Operations

```java
// Basic group
group("state")
    .sum("population").as("totalPop")
    .avg("population").as("avgPop")
    .count().as("count")
    .first("city").as("firstCity")
    .last("city").as("lastCity")
    .push("city").as("cities")
    .addToSet("city").as("uniqueCities");

// Multi-field group
group("state", "city")
    .sum("population").as("pop");

// Null group (aggregate all)
group().sum("population").as("totalPop");
```

## Accumulator Operators

| Operator | Description |
|---|---|
| `sum(field)` | $sum |
| `avg(field)` | $avg |
| `count()` | $sum:1 |
| `first(field)` | $first |
| `last(field)` | $last |
| `push(field)` | $push |
| `addToSet(field)` | $addToSet |
| `min(field)` | $min |
| `max(field)` | $max |
| `stdDevPop(field)` | $stdDevPop |
| `stdDevSamp(field)` | $stdDevSamp |
| `bottom(field, sort)` | $bottom |
| `top(field, sort)` | $top |
| `firstN(field, n)` | $firstN |
| `lastN(field, n)` | $lastN |
| `topN(field, sort, n)` | $topN |
| `bottomN(field, sort, n)` | $bottomN |
| `median(field)` | $median |
| `percentile(field, pcts)` | $percentile |
| `covariancePop(f1, f2)` | $covariancePop |
| `covarianceSamp(f1, f2)` | $covarianceSamp |
| `expMovingAvg(input, halfWindow)` | $expMovingAvg |

## Projection Expressions

```java
// Basic projection
project("name", "netPrice")

// With arithmetic
project("name", "netPrice")
    .and("netPrice").plus(1).as("netPricePlus1")
    .and("netPrice").minus(1).as("netPriceMinus1")
    .and("netPrice").multiply(1.19).as("grossPrice")
    .and("netPrice").divide(2).as("netPriceDiv2")
    .and("spaceUnits").mod(2).as("spaceUnitsMod2");

// With SpEL expressions
project("name", "netPrice")
    .andExpression("netPrice + 1").as("netPricePlus1")
    .andExpression("(netPrice * 0.8 + 1.2) * 1.19").as("salesPrice");

// With external parameters
project("name", "netPrice")
    .andExpression("(netPrice * (1-discountRate) + [0]) * (1+taxRate)", shippingCosts)
    .as("salesPrice");

// Conditional projection
project("item").and("discount")
    .applyCondition(ConditionalOperator.newBuilder()
        .when(Criteria.where("qty").gte(250))
        .then(30)
        .otherwise(20))
    .and(ifNull("description", "Unspecified")).as("description");
```

## Lookup (Join)

```java
// Simple lookup
lookup("orders", "id", "customerId", "orders")

// Pipeline lookup (MongoDB 3.6+)
lookup("orders")
    .localField("id")
    .foreignField("customerId")
    .pipeline(
        match(where("status").is("ACTIVE")),
        project("total", "date")
    )
    .as("activeOrders");
```

## Bucket and Facet

```java
// Bucket
bucket("price")
    .withBoundaries(0, 100, 400)
    .withDefault("Other")
    .andOutputCount().as("count")
    .andOutput("title").push().as("titles");

// Bucket Auto
bucketAuto("price", 5)
    .withGranularity(Granularities.E24)
    .andOutput("title").push().as("titles");

// Facet (multi-faceted aggregation)
Aggregation agg = newAggregation(
    facet(
        match(Criteria.where("price").exists(true)),
        bucketAuto("price", 5)
    ).as("categorizedByPrice"),
    facet(
        match(Criteria.where("country").exists(true)),
        sortByCount("country")
    ).as("categorizedByCountry")
);
```

## Example: Tag Count

```java
class TagCount { String tag; int n; }

Aggregation agg = newAggregation(
    project("tags"),
    unwind("tags"),
    group("tags").count().as("n"),
    project("n").and("tag").previousOperation(),
    sort(DESC, "n")
);

AggregationResults<TagCount> results = mongoTemplate.aggregate(agg, "tags", TagCount.class);
```

## Example: State Population Stats

```java
TypedAggregation<ZipInfo> agg = newAggregation(ZipInfo.class,
    group("state").sum("population").as("totalPop"),
    sort(ASC, previousOperation(), "totalPop"),
    match(where("totalPop").gte(10_000_000))
);

AggregationResults<StateStats> result = mongoTemplate.aggregate(agg, StateStats.class);
```

## Example: Nested City Stats

```java
TypedAggregation<ZipInfo> aggregation = newAggregation(ZipInfo.class,
    group("state", "city").sum("population").as("pop"),
    sort(ASC, "pop", "state", "city"),
    group("state")
        .last("city").as("biggestCity")
        .last("pop").as("biggestPop")
        .first("city").as("smallestCity")
        .first("pop").as("smallestPop"),
    project()
        .and("state").previousOperation()
        .and("biggestCity").nested(bind("name", "biggestCity").and("population", "biggestPop"))
        .and("smallestCity").nested(bind("name", "smallestCity").and("population", "smallestPop")),
    sort(ASC, "state")
);

AggregationResults<ZipInfoStats> result = mongoTemplate.aggregate(aggregation, ZipInfoStats.class);
```

## Unsupported Stages

```java
// Use Aggregation.stage() for unsupported stages (e.g., $search)
Aggregation.stage("""
    { $search : {
        "near": {
          "path": "released",
          "origin": { "$date": { "$numberLong": "..." } },
          "pivot": 7
        }
    }}
""");
```

## Reactive Aggregation

```java
Mono<AggregationResults<TagCount>> results = reactiveTemplate.aggregate(agg, "tags", TagCount.class);
```

## SpEL to MongoDB Mapping

| SpEL | MongoDB |
|---|---|
| `a == b` | `{$eq : [$a, $b]}` |
| `a != b` | `{$ne : [$a, $b]}` |
| `a + b` | `{$add : [$a, $b]}` |
| `a - b` | `{$subtract : [$a, $b]}` |
| `a * b` | `{$multiply : [$a, $b]}` |
| `a / b` | `{$divide : [$a, $b]}` |
| `a ^ b` | `{$pow : [$a, $b]}` |
| `a % b` | `{$mod : [$a, $b]}` |
| `a && b` | `{$and : [$a, $b]}` |
| `a \|\| b` | `{$or : [$a, $b]}` |
| `!a` | `{$not : [$a]}` |
