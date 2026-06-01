## Testing Migration (Spring Test → Quarkus Test)

This reference maps common Spring testing patterns to Quarkus equivalents.

### 1) Annotation mapping table

| Spring | Quarkus equivalent | Notes |
|---|---|---|
| `@SpringBootTest` | `@QuarkusTest` | Boots Quarkus test runtime; prefers integration-style tests |
| `@ActiveProfiles("test")` | `@TestProfile` or `%test` config | Quarkus uses config profiles; `@TestProfile` can override config per test class |
| `@TestPropertySource` | `%test` properties / `@TestProfile` overrides | Prefer profile-based config |
| `@MockBean` | `@InjectMock` | Requires `quarkus-junit5-mockito` |
| `@DirtiesContext` | Usually avoid; restart Quarkus test runtime only if needed | Tests should be isolated via DB cleanup or transactions |
| `MockMvc` | RestAssured | `io.rest-assured:rest-assured` is commonly used in Quarkus tests |
| `WebTestClient` | RestAssured or Vert.x WebClient test utilities | Choose based on stack; Quarkus REST is reactive-first |

### 2) Mocking

Spring:
- `@MockBean MyService service;`

Quarkus:
- `@InjectMock MyService service;`

Ensure you have the Mockito integration:

- `io.quarkus:quarkus-junit5-mockito` (test scope)

### 3) Database tests (JPA)

Spring often uses `@DataJpaTest` and transactional rollback semantics.

In Quarkus, the common approach is:

- `@QuarkusTest` + real persistence layer
- use **Dev Services** in dev/test to automatically start the database container
- optionally use transaction helpers (e.g., test transactions) depending on your setup

Migration checklist:

- Remove Spring slice annotations (`@DataJpaTest`, `@WebMvcTest`) and replace with focused integration tests.
- Use `%test` config to point to a test DB, or rely on Dev Services.

### 4) Testcontainers vs Dev Services

Spring projects often explicitly manage Testcontainers in tests.

In Quarkus:

- **Dev Services** can start containers automatically for many dependencies in **dev/test**.
- If you need explicit control (custom images, init scripts, reusable containers), you can:
  - keep using Testcontainers, and/or
  - use `@QuarkusTestResource` to manage lifecycle.

Rule of thumb:

- Prefer **Dev Services** when defaults are good.
- Use **Testcontainers** when you need precise environment control.

### 5) HTTP/API testing

Spring:
- `MockMvc` request DSL

Quarkus:
- RestAssured (most common)
- direct method calls for unit tests of pure services

### 6) Migration pitfalls

- Trying to reproduce Spring "slice tests" exactly — Quarkus encourages fewer, more realistic integration tests.
- Assuming application context refresh patterns (`@DirtiesContext`) are cheap — they are usually not.
- Mixing mocking patterns with CDI lifecycle incorrectly (prefer `@InjectMock` over manual mocking).
