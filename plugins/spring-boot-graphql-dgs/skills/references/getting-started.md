# Getting Started with DGS Framework

Reference: Netflix DGS Framework — Spring Boot 4
Source: https://netflix.github.io/dgs/

## Dependency Management (BOM)

```xml
<dependencyManagement>
    <dependencies>
        <dependency>
            <groupId>com.netflix.graphql.dgs</groupId>
            <artifactId>graphql-dgs-platform-dependencies</artifactId>
            <version>LATEST_DGS_VERSION</version>
            <type>pom</type>
            <scope>import</scope>
        </dependency>
    </dependencies>
</dependencyManagement>
```

## Starter Dependencies

### Core DGS Starter (uses Spring for GraphQL)

```xml
<dependency>
    <groupId>com.netflix.graphql.dgs</groupId>
    <artifactId>dgs-starter</artifactId>
</dependency>
```

### Web Starter (choose one)

```xml
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-web</artifactId>
</dependency>
```

Or for reactive:

```xml
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-webflux</artifactId>
</dependency>
```

### Test Starter

```xml
<dependency>
    <groupId>com.netflix.graphql.dgs</groupId>
    <artifactId>dgs-starter-test</artifactId>
    <scope>test</scope>
</dependency>
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-test</artifactId>
    <scope>test</scope>
</dependency>
```

### Extended Scalars

```xml
<dependency>
    <groupId>com.netflix.graphql.dgs</groupId>
    <artifactId>graphql-dgs-extended-scalars</artifactId>
</dependency>
```

## Creating a Schema

Place schema files in `src/main/resources/schema/`:

```graphql
# src/main/resources/schema/schema.graphqls
type Query {
    shows(titleFilter: String): [Show]
}

type Show {
    id: ID
    title: String
    releaseYear: Int
}
```

## Implementing a Data Fetcher

```java
import com.netflix.graphql.dgs.*;
import java.util.List;
import java.util.stream.Collectors;

@DgsComponent
public class ShowsDataFetcher {

    private final List<Show> shows = List.of(
        new Show("1", "Stranger Things", 2016),
        new Show("2", "Ozark", 2017),
        new Show("3", "The Crown", 2016)
    );

    @DgsQuery
    public List<Show> shows(@InputArgument String titleFilter) {
        if (titleFilter == null) {
            return shows;
        }
        return shows.stream()
            .filter(s -> s.title().contains(titleFilter))
            .collect(Collectors.toList());
    }
}

record Show(String id, String title, int releaseYear) {}
```

## Testing

```java
@SpringBootTest(classes = {ShowsDataFetcher.class})
@EnableDgsTest
class ShowsDataFetcherTest {

    @Autowired
    DgsQueryExecutor dgsQueryExecutor;

    @Test
    void shows() {
        List<String> titles = dgsQueryExecutor.executeAndExtractJsonPath(
            "{ shows { title releaseYear }}",
            "data.shows[*].title");
        assertThat(titles).contains("Ozark");
    }
}
```

## Mutations

```graphql
type Mutation {
    addRating(title: String, stars: Int): Rating
}

type Rating {
    avgStars: Float
}
```

```java
@DgsComponent
public class RatingMutation {

    @DgsMutation
    public Rating addRating(@InputArgument String title, @InputArgument int stars) {
        System.out.println("Rated " + title + " with " + stars + " stars");
        return new Rating(stars);
    }
}
```

### Input Types

```graphql
input RatingInput {
    title: String
    stars: Int
}

type Mutation {
    addRating(input: RatingInput): Rating
}
```

```java
@DgsMutation
public Rating addRating(@InputArgument("input") RatingInput input) {
    return new Rating(input.getStars());
}
```

## Configuration Properties

| Property | Type | Default | Description |
|---|---|---|---|
| `dgs.graphql.path` | String | `/graphql` | GraphQL endpoint path |
| `dgs.graphql.graphiql.enabled` | Boolean | `true` | Enable GraphiQL |
| `dgs.graphql.graphiql.path` | String | `/graphiql` | GraphiQL path |
| `dgs.graphql.introspection.enabled` | Boolean | `true` | Enable introspection |
| `dgs.graphql.schema-locations` | List | `classpath*:schema/**/*.graphql*` | Schema file locations |
| `dgs.graphql.dataloader.ticker-mode-enabled` | Boolean | `false` | Enable scheduled dispatch |
| `dgs.graphql.dataloader.schedule-duration` | Duration | `10ms` | Dispatch check interval |
| `dgs.graphql.preparsed-document-provider.enabled` | Boolean | `false` | Enable operation caching |
| `dgs.graphql.extensions.scalars.enabled` | Boolean | `true` | Register extended scalars |
| `dgs.graphql.extensions.validation.enabled` | Boolean | `true` | Register validation directives |
| `dgs.graphql.schema-json.enabled` | Boolean | `true` | Enable schema.json endpoint |

Requirements: Spring Boot 3+, JDK 17+. DGS 5.x supports Spring Boot 2/JDK 8 but is no longer maintained.
