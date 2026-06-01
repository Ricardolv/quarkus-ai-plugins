# Testing — Quarkus MongoDB

## Dev Services MongoDB (recommended)

In **dev** and **test** mode, Quarkus can start MongoDB automatically via Dev Services if you do **not** configure:
- `quarkus.mongodb.connection-string`
- `quarkus.mongodb.hosts`

For production settings, use `%prod.` so Dev Services remains available in dev/test:

```properties
%prod.quarkus.mongodb.connection-string=mongodb://user:pass@mongo:27017/mydb
%prod.quarkus.mongodb.database=mydb
```

## @QuarkusTest Basics

Imperative Panache:

```java
import io.quarkus.test.junit.QuarkusTest;
import org.junit.jupiter.api.Test;

import static org.assertj.core.api.Assertions.assertThat;

@QuarkusTest
class PersonRepositoryTest {

    @Test
    void persistAndQuery() {
        Person p = new Person();
        p.name = "Ana";
        p.status = "Alive";
        p.persist();

        assertThat(Person.find("name", "Ana").count()).isEqualTo(1);
    }
}
```

Reactive Panache:

```java
import io.quarkus.test.junit.QuarkusTest;
import org.junit.jupiter.api.Test;

import static org.assertj.core.api.Assertions.assertThat;

@QuarkusTest
class ReactivePersonTest {

    @Test
    void persistReactive() {
        ReactivePerson p = new ReactivePerson();
        p.name = "Ana";
        p.status = "Alive";

        ReactivePerson persisted = p.persist().await().indefinitely();
        assertThat(persisted.id).isNotNull();
    }
}
```

## Test Data Setup Strategies

- Keep test datasets small and explicit (insert a few documents per test).
- Prefer creating documents through the same repository/entity APIs you test.
- For larger datasets, prepare a helper method and reuse it across tests.

## Testcontainers (when you need a pinned MongoDB version)

If you need a specific MongoDB version or custom container config, use Testcontainers and override Quarkus config for tests.

Common pattern:
- implement `QuarkusTestResourceLifecycleManager`
- start `MongoDBContainer`
- return `quarkus.mongodb.connection-string` + `quarkus.mongodb.database`

Note: setting the connection string explicitly will disable Dev Services, which is expected in this setup.

## Flapdoodle Embedded Mongo (fallback)

If containers are not available (restricted CI environments), some teams use embedded Mongo solutions like Flapdoodle.

Prefer Dev Services/Testcontainers when possible; embedded approaches may lag behind MongoDB features and production parity.

## Common Pitfalls

- Setting `quarkus.mongodb.connection-string` (without `%prod.`) in `application.properties` → disables Dev Services in tests.
- Mixing imperative and reactive persistence APIs inside the same test without clear boundaries.
