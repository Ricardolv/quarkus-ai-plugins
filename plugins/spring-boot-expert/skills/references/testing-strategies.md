# Testing Strategies Reference

Reference: Spring Boot 4.0.6 — Testing
Source: https://docs.spring.io/spring-boot/reference/testing/index.html
Source: https://docs.spring.io/spring-boot/reference/testing/spring-boot-applications.html

## JUnit 5 Test Structure

### Basic Test

```java
@SpringBootTest
class UserServiceTest {

    @Autowired
    private UserService userService;

    @Test
    void shouldCreateUser() {
        var request = new CreateUserRequest("test@example.com", "Test User");
        var user = userService.create(request);
        assertThat(user.email()).isEqualTo("test@example.com");
        assertThat(user.id()).isNotNull();
    }
}
```

### Test Lifecycle

```java
class LifecycleTest {

    @BeforeAll
    static void initAll() { /* once before all tests */ }

    @BeforeEach
    void init() { /* before each test */ }

    @Test
    void test1() { /* test case */ }

    @Test
    void test2() { /* test case */ }

    @AfterEach
    void tearDown() { /* after each test */ }

    @AfterAll
    static void tearDownAll() { /* once after all tests */ }
}
```

## Test Slice Annotations

| Annotation | Auto-configures | When to use |
|---|---|---|
| `@WebMvcTest` | MVC controllers, MockMvc | Controller-only tests |
| `@DataJpaTest` | JPA repositories, H2 | Repository tests |
| `@JsonTest` | Jackson/Gson serialization | JSON serialization tests |
| `@RestClientTest` | RestClient, mocking | REST client tests |
| `@DataMongoTest` | MongoDB repositories | Data MongoDB tests |
| `@DataRedisTest` | Redis repositories | Data Redis tests |
| `@DataR2dbcTest` | R2DBC repositories | Reactive DB tests |
| `@JdbcTest` | JDBC template | JDBC tests |

### @WebMvcTest

```java
@WebMvcTest(UserController.class)
class UserControllerTest {

    @Autowired
    private MockMvc mockMvc;

    @MockitoBean
    private UserService userService;

    @Test
    void shouldReturnUserList() throws Exception {
        var users = List.of(new UserDTO(UUID.randomUUID(), "test@example.com", "Test"));
        given(userService.findAll(any(Pageable.class)))
                .willReturn(new PageImpl<>(users));

        mockMvc.perform(get("/api/v1/users"))
                .andExpect(status().isOk())
                .andExpect(jsonPath("$.content").isArray());
    }
}
```

### @DataJpaTest

```java
@DataJpaTest
class UserRepositoryTest {

    @Autowired
    private UserRepository userRepository;

    @Autowired
    private TestEntityManager entityManager;

    @Test
    void shouldFindByEmail() {
        entityManager.persist(new User("test@example.com", "Test User"));

        var user = userRepository.findByEmail("test@example.com");

        assertThat(user).isPresent();
        assertThat(user.get().getEmail()).isEqualTo("test@example.com");
    }
}
```

## Testcontainers 2.0

### Dependencies

```groovy
testImplementation 'org.springframework.boot:spring-boot-testcontainers'
testImplementation 'org.testcontainers:postgresql'
testImplementation 'org.testcontainers:junit-jupiter'
```

### Singleton Container

```java
@TestConfiguration(proxyBeanMethods = false)
public class TestcontainersConfig {

    @Bean
    @ServiceConnection
    PostgreSQLContainer<?> postgresContainer() {
        return new PostgreSQLContainer<>("postgres:16-alpine");
    }
}
```

### @ServiceConnection (Boot 4)

Spring Boot 4's `@ServiceConnection` automatically wires the container's connection details to the corresponding `spring.datasource.*` properties.

```java
@SpringBootTest
@Import(TestcontainersConfig.class)
class UserRepositoryIntegrationTest {

    @Autowired
    private UserRepository userRepository;

    @Test
    void shouldSaveAndFindUser() {
        userRepository.save(new User("test@test.com", "Test"));
        var user = userRepository.findByEmail("test@test.com");
        assertThat(user).isPresent();
    }
}
```

### Context Caching

```java
@SpringBootTest(properties = "spring.datasource.url=jdbc:tc:postgresql:16:///testdb")
class UserServiceTest {
    // Testcontainers handles lifecycle automatically
}
```

## Mockito Patterns

### MockitoBean / MockitoSpyBean

```java
@WebMvcTest(UserController.class)
class UserControllerTest {

    @MockitoBean
    private UserService userService;

    @Test
    void shouldReturnUser() throws Exception {
        given(userService.findById(any())).willReturn(new UserDTO(...));

        mockMvc.perform(get("/api/v1/users/{id}", UUID.randomUUID()))
                .andExpect(status().isOk());
    }
}
```

### ArgumentMatchers

```java
given(service.process(any(UUID.class))).willReturn(result);
given(service.process(eq(id))).willReturn(result);
given(service.process(argThat(arg -> arg.size() > 0))).willReturn(result);
```

### Verify

```java
verify(service).process(expectedId);
verify(service, times(2)).process(any());
verify(service, never()).delete(any());
verify(service, timeout(1000)).process(id);
verifyNoInteractions(service);
verifyNoMoreInteractions(service);
```

### Custom Answer

```java
given(repository.save(any()))
    .willAnswer(invocation -> {
        var user = invocation.getArgument(0, User.class);
        user.setId(UUID.randomUUID()); // simulate ID generation
        return user;
    });
```

## MockMvc Patterns

```java
mockMvc.perform(get("/api/v1/users")
        .param("page", "0")
        .param("size", "20")
        .param("sort", "createdAt,desc")
        .accept(MediaType.APPLICATION_JSON))
    .andExpect(status().isOk())
    .andExpect(jsonPath("$.content").isArray())
    .andExpect(jsonPath("$.totalElements").isNumber())
    .andDo(print());
```

### JSON Path Assertions

```java
.andExpect(jsonPath("$.id").value(id.toString()))
.andExpect(jsonPath("$.email").value("test@example.com"))
.andExpect(jsonPath("$.roles").isArray())
.andExpect(jsonPath("$.roles", hasSize(2)))
.andExpect(jsonPath("$.roles[0].name").value("ADMIN"))
.andExpect(jsonPath("$.metadata").doesNotExist())
```

### Response Header Assertions

```java
.andExpect(header().string("Location", containsString("/api/v1/users/")))
.andExpect(header().string(HttpHeaders.CONTENT_TYPE,
    containsString(MediaType.APPLICATION_JSON_VALUE)))
```

## RestTestClient (Spring Boot 4)

Spring Boot 4 introduces `RestTestClient` for testing REST endpoints:

```java
@SpringBootTest(webEnvironment = SpringBootTest.WebEnvironment.RANDOM_PORT)
class UserControllerRestTest {

    @Autowired
    private RestTestClient restTestClient;

    @Test
    void shouldReturnUser() {
        restTestClient.get()
                .uri("/api/v1/users/{id}", UUID.randomUUID())
                .exchange()
                .expectStatus().isOk()
                .expectBody(UserDTO.class)
                .value(UserDTO::email, equalTo("test@example.com"));
    }
}
```

## @SpringBootTest

### Web Environment Options

| `webEnvironment` | Behavior |
|---|---|
| `MOCK` (default) | Mocked servlet environment (no real server) |
| `RANDOM_PORT` | Embedded server on random port |
| `DEFINED_PORT` | Embedded server on configured port |
| `NONE` | No web environment |

### Configuration Overrides

```java
@SpringBootTest(properties = {
    "spring.datasource.url=jdbc:h2:mem:testdb",
    "app.feature-flags.new-payment=false"
})
class PaymentServiceTest { /* ... */ }
```

### @DynamicPropertySource

```java
@SpringBootTest
@Testcontainers
class KafkaIntegrationTest {

    @Container
    static KafkaContainer kafka = new KafkaContainer(DockerImageName.parse("confluentinc/cp-kafka:7.6.0"));

    @DynamicPropertySource
    static void configure(DynamicPropertyRegistry registry) {
        registry.add("spring.kafka.bootstrap-servers", kafka::getBootstrapServers);
    }
}
```

## Testcontainers Module Integrations

```java
// PostgreSQL
PostgreSQLContainer<?> postgres = new PostgreSQLContainer<>("postgres:16-alpine");

// MySQL
MySQLContainer<?> mysql = new MySQLContainer<>("mysql:8.0");

// Kafka
KafkaContainer kafka = new KafkaContainer(
    DockerImageName.parse("confluentinc/cp-kafka:7.6.0"));

// Redis
GenericContainer<?> redis = new GenericContainer<>("redis:7-alpine")
    .withExposedPorts(6379);

// MongoDB
MongoDBContainer mongo = new MongoDBContainer("mongo:7");

// LocalStack (AWS)
LocalStackContainer localstack = new LocalStackContainer(
    DockerImageName.parse("localstack/localstack:3.0"))
    .withServices(S3, SQS, SNS);
```

## Coverage and CI/CD Integration

### JaCoCo

```groovy
plugins {
    id 'jacoco'
}

jacocoTestCoverageVerification {
    violationRules {
        rule {
            limit {
                counter = 'LINE'
                value = 'COVEREDRATIO'
                minimum = 0.80
            }
        }
    }
}

check.dependsOn jacocoTestCoverageVerification
```

### CI Integration

```yaml
# .github/workflows/test.yml
jobs:
  test:
    runs-on: ubuntu-latest
    services:
      postgres:
        image: postgres:16-alpine
        env:
          POSTGRES_DB: testdb
          POSTGRES_USER: test
          POSTGRES_PASSWORD: test
        ports:
          - 5432:5432
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-java@v4
        with:
          java-version: '25'
          distribution: 'temurin'
      - run: ./gradlew test
```

## Testing Async Code

```java
@SpringBootTest
class AsyncServiceTest {

    @Autowired
    private NotificationService notificationService;

    @Test
    void shouldProcessAsync() throws Exception {
        var future = notificationService.sendEmail(1L);
        future.get(5, TimeUnit.SECONDS);
        assertThat(future).isCompletedWithValueMatching(Objects::nonNull);
    }
}
```

## Testing Security

```java
@WebMvcTest(AdminController.class)
class AdminControllerSecurityTest {

    @Autowired
    private MockMvc mockMvc;

    @Test
    @WithMockUser(roles = "ADMIN")
    void shouldAllowAdmin() throws Exception {
        mockMvc.perform(get("/api/admin/users"))
                .andExpect(status().isOk());
    }

    @Test
    @WithMockUser(roles = "USER")
    void shouldDenyNonAdmin() throws Exception {
        mockMvc.perform(get("/api/admin/users"))
                .andExpect(status().isForbidden());
    }

    @Test
    void shouldRequireAuth() throws Exception {
        mockMvc.perform(get("/api/admin/users"))
                .andExpect(status().isUnauthorized());
    }
}
```
