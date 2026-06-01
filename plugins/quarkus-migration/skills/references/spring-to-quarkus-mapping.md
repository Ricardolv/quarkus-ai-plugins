## Spring → Quarkus Mapping (Quick Reference)

This reference maps common **Spring Boot** concepts to their **Quarkus 3.x** equivalents (Jakarta EE 10, CDI/Arc, RESTEasy Reactive, MicroProfile Config).

### General rules of thumb

- **Spring stereotypes** (`@Component`, `@Service`, `@Repository`) become **CDI beans** (usually `@ApplicationScoped`).
- **DI**: `@Autowired` → `@Inject` (prefer **constructor injection** in both frameworks).
- **MVC**: `@RestController` → **JAX-RS** resource (`@Path`) + HTTP method annotations (`@GET`, `@POST`, …).
- **Configuration**: `application.yml`/`application.properties` stays, but keys and profiles change:
  - Spring profiles → Quarkus `%dev`, `%test`, `%prod` prefixes.
  - `@Value` / `@ConfigurationProperties` → `@ConfigProperty` / `@ConfigMapping`.

### Annotation / concept mapping table

| Spring | Quarkus / Jakarta / MicroProfile equivalent | Notes |
|---|---|---|
| `@Component` | `@ApplicationScoped` | CDI bean; default for stateless services |
| `@Service` | `@ApplicationScoped` | Same as above; naming is a convention in Spring only |
| `@Repository` | `@ApplicationScoped` + Panache repository/entity | With Panache, repositories are optional (active record style) |
| `@Configuration` | CDI bean + producers (`@Produces`) | Often replaced by `@ConfigMapping` + CDI injection |
| `@Bean` | `@Produces` | Producer methods/fields in CDI |
| `@Autowired` | `@Inject` | Prefer constructor injection; avoid field injection in new code |
| `@Qualifier` / `@Primary` | CDI qualifiers (`@Qualifier`) / `@Default` + `@Alternative` | CDI has different selection rules |
| `@Scope("request")` / `@RequestScope` | `@RequestScoped` | Use only when you need per-request state |
| `@Scope("singleton")` | `@ApplicationScoped` or `@Singleton` | `@Singleton` has no proxy (slightly less overhead, less flexible for mocking) |
| `@PostConstruct` / `@PreDestroy` | `@PostConstruct` / `@PreDestroy` | Same Jakarta annotations |
| `@Transactional` (Spring) | `jakarta.transaction.Transactional` | Same idea; ensure correct import |
| `@Scheduled` | `io.quarkus.scheduler.Scheduled` | Scheduling is provided by `quarkus-scheduler` |
| `@RestController` | `@Path` + CDI scope | Quarkus REST uses JAX-RS annotations |
| `@RequestMapping` | `@Path` (+ method annotations) | `@Path("/base")` + `@GET @Path("/{id}")` |
| `@GetMapping` | `@GET` | Combine with `@Path` |
| `@PostMapping` | `@POST` | Combine with `@Path` |
| `@PutMapping` | `@PUT` | Combine with `@Path` |
| `@DeleteMapping` | `@DELETE` | Combine with `@Path` |
| `@RequestParam` | `@QueryParam` | JAX-RS |
| `@PathVariable` | `@PathParam` | JAX-RS |
| `@RequestHeader` | `@HeaderParam` | JAX-RS |
| `ResponseEntity<T>` | `RestResponse<T>` | Prefer `org.jboss.resteasy.reactive.RestResponse` |
| `@ControllerAdvice` | `ExceptionMapper<T>` / `@ServerExceptionMapper` | Quarkus REST exception mapping |
| `HandlerInterceptor` | JAX-RS filters (`ContainerRequestFilter`) / `@ServerRequestFilter` | Request/response filters differ from Spring |
| `RestTemplate` | REST Client Reactive | `quarkus-rest-client-reactive` + `@RegisterRestClient` |
| `WebClient` (Spring) | REST Client Reactive or Vert.x WebClient | Prefer REST Client Reactive for typical HTTP clients |
| `application.yml` + profiles | `application.properties`/`application.yml` + `%dev/%test/%prod` | MicroProfile Config; no `@Profile` in the same sense |
| `@Value("${x}")` | `@ConfigProperty(name = "x")` | Or use `@ConfigMapping(prefix="...")` |
| `@ConfigurationProperties(prefix=...)` | `@ConfigMapping(prefix = "...")` | Strongly-typed config interface |
| `SpringApplication.run(...)` | `io.quarkus.runtime.Quarkus.run(...)` (rarely used) | Quarkus apps typically rely on build-time bootstrap |

### Dependency migration mapping (high level)

| Spring Boot starter | Typical Quarkus extension(s) | Notes |
|---|---|---|
| Spring Boot Web starter | `quarkus-rest` (+ `quarkus-rest-jackson`) | Spring MVC → JAX-RS |
| Spring Boot reactive web starter | `quarkus-rest` (reactive) | Quarkus REST is reactive-first |
| Spring Boot Data JPA starter | `quarkus-hibernate-orm-panache` (+ JDBC driver) | Or `quarkus-hibernate-reactive-panache` |
| Spring Boot Security starter | `quarkus-oidc` and/or `quarkus-smallrye-jwt` | Choose OIDC (most common) or JWT-only verification |
| Spring Boot test starter | `quarkus-junit5`, `quarkus-junit5-mockito`, RestAssured | Use Quarkus test ecosystem |

### Compatibility bridge (optional, transitional)

Quarkus offers **Spring compatibility** extensions (commonly `quarkus-spring-di`, `quarkus-spring-web`, `quarkus-spring-data-jpa`) that can help during migration.

- Use them only as a **temporary bridge**.
- Prefer migrating to **native Quarkus** APIs as the target end state.
- Always verify the support/deprecation status for your target Quarkus version in the official guides.
