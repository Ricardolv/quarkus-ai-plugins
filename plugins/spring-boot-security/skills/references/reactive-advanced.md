# Reactive Security & Advanced Topics

## Overview

Spring Security provides first-class support for reactive (WebFlux) applications through a parallel security architecture. This reference also covers testing, observability, integrations, and GraalVM native image support.

## Reactive (WebFlux) Security

### Dependencies

```xml
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-webflux</artifactId>
</dependency>
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-security</artifactId>
</dependency>
```

### Core Architecture

```
Request → WebFilterChainProxy → SecurityWebFilterChain → WebFilter chain → WebHandler
```

Instead of `SecurityFilterChain` + `HttpSecurity`, reactive uses:
- `SecurityWebFilterChain` + `ServerHttpSecurity`
- `@EnableWebFluxSecurity` instead of `@EnableWebSecurity`

### Basic SecurityWebFilterChain

```java
@Configuration
@EnableWebFluxSecurity
public class ReactiveSecurityConfig {

    @Bean
    public SecurityWebFilterChain springSecurityFilterChain(ServerHttpSecurity http) {
        http
            .authorizeExchange(exchanges -> exchanges
                .pathMatchers("/public/**").permitAll()
                .pathMatchers("/admin/**").hasRole("ADMIN")
                .anyExchange().authenticated()
            )
            .formLogin(Customizer.withDefaults());
        return http.build();
    }
}
```

### Reactive Authentication

```java
import org.springframework.security.core.Authentication;
import reactor.core.publisher.Mono;

@Service
public class ReactiveService {

    public Mono<String> currentUser() {
        return ReactiveSecurityContextHolder.getContext()
            .map(SecurityContext::getAuthentication)
            .map(Authentication::getName);
    }
}
```

### Reactive UserDetailsService

```java
@Service
public class ReactiveUserDetailsService implements ReactiveUserDetailsService {

    private final UserRepository userRepository;

    @Override
    public Mono<UserDetails> findByUsername(String username) {
        return userRepository.findByUsername(username)
            .map(user -> org.springframework.security.core.userdetails.User.builder()
                .username(user.getUsername())
                .password(user.getPassword())
                .roles(user.getRoles().toArray(String[]::new))
                .build()
            );
    }
}
```

### Reactive PasswordEncoder

```java
@Bean
public ReactivePasswordEncoder reactivePasswordEncoder() {
    return new BCryptPasswordEncoder(12);
}
```

### Reactive OAuth2 Resource Server

```java
@Bean
public SecurityWebFilterChain springSecurityFilterChain(ServerHttpSecurity http) {
    http
        .authorizeExchange(exchanges -> exchanges
            .anyExchange().authenticated()
        )
        .oauth2ResourceServer(oauth2 -> oauth2
            .jwt(jwt -> jwt
                .jwtAuthenticationConverter(reactiveJwtAuthenticationConverter())
            )
        );
    return http.build();
}

private Converter<Jwt, Mono<AbstractAuthenticationToken>> reactiveJwtAuthenticationConverter() {
    JwtGrantedAuthoritiesConverter grantedAuthorities = new JwtGrantedAuthoritiesConverter();
    grantedAuthorities.setAuthorityPrefix("SCOPE_");

    JwtAuthenticationConverter converter = new JwtAuthenticationConverter();
    converter.setJwtGrantedAuthoritiesConverter(grantedAuthorities);

    return new ReactiveJwtAuthenticationConverterAdapter(converter);
}
```

### Reactive OAuth2 Client

```properties
spring.security.oauth2.client.registration.github.client-id=xxx
spring.security.oauth2.client.registration.github.client-secret=yyy
```

```java
http
    .oauth2Login(Customizer.withDefaults());
```

### Reactive CSRF

```java
http
    .csrf(csrf -> csrf
        .csrfTokenRepository(new WebSessionServerCsrfTokenRepository())
    );
```

Disable CSRF for reactive APIs:

```java
http
    .csrf(ServerHttpSecurity.CsrfSpec::disable);
```

### Reactive CORS

```java
http
    .cors(cors -> cors.configurationSource(request -> {
        CorsConfiguration config = new CorsConfiguration();
        config.setAllowedOrigins(List.of("https://app.example.com"));
        config.setAllowedMethods(List.of("*"));
        config.setAllowedHeaders(List.of("*"));
        return config;
    }));
```

### Reactive Security Headers

```java
http
    .headers(headers -> headers
        .contentSecurityPolicy(csp -> csp
            .policyDirectives("default-src 'self'")
        )
        .frameOptions(ServerHttpSecurity.HeaderSpec.FrameOptionsSpec::sameOrigin)
    );
```

### Reactive RSocket Security

```java
@Configuration
@EnableRSocketSecurity
public class RSocketSecurityConfig {

    @Bean
    public PayloadInterceptor rsocketInterceptor(RSocketSecurity rsocket) {
        rsocket
            .authorizePayload(authorize -> authorize
                .anyRequest().authenticated()
                .anyExchange().permitAll()
            )
            .simpleAuthentication(Customizer.withDefaults());
        return rsocket.build();
    }
}
```

### Reactive HTTP Firewall

```java
@Bean
public ServerWebExchangeFirewall serverWebExchangeFirewall() {
    StrictServerWebExchangeFirewall firewall = new StrictServerWebExchangeFirewall();
    return firewall;
}
```

## Testing

### MockMvc Testing (Servlet)

```java
@SpringBootTest
@AutoConfigureMockMvc
class SecuredControllerTest {

    @Autowired
    private MockMvc mockMvc;

    @Test
    @WithMockUser(roles = "USER")
    void userCanAccessUserEndpoint() throws Exception {
        mockMvc.perform(get("/api/user"))
            .andExpect(status().isOk());
    }

    @Test
    @WithMockUser(roles = "USER")
    void userCannotAccessAdminEndpoint() throws Exception {
        mockMvc.perform(get("/api/admin"))
            .andExpect(status().isForbidden());
    }

    @Test
    @WithAnonymousUser
    void anonymousCannotAccessSecured() throws Exception {
        mockMvc.perform(get("/api/user"))
            .andExpect(status().is3xxRedirection());  // Redirect to login
    }

    @Test
    @WithUserDetails("admin")
    void customUserDetails() throws Exception {
        mockMvc.perform(get("/api/admin"))
            .andExpect(status().isOk());
    }

    @Test
    void csrfProtection() throws Exception {
        mockMvc.perform(post("/logout")
                .with(csrf()))
            .andExpect(status().is3xxRedirection());
    }

    @Test
    void missingCsrfReturns403() throws Exception {
        mockMvc.perform(post("/logout"))
            .andExpect(status().isForbidden());
    }
}
```

### @WithMockUser

```java
@Retention(RetentionPolicy.RUNTIME)
@WithSecurityContext(factory = WithMockCustomUserSecurityContextFactory.class)
public @interface WithMockCustomUser {
    String username() default "test";
    String role() default "USER";
}
```

### Mocking OAuth2 in Tests

```java
// OAuth2 login
mockMvc.perform(get("/api/user")
        .with(oauth2Login()
            .attributes(attrs -> attrs.put("email", "user@example.com"))
        ))
    .andExpect(status().isOk());

// OAuth2 client
mockMvc.perform(get("/api/external")
        .with(oauth2Client("github"))
    )
    .andExpect(status().isOk());

// JWT bearer token
mockMvc.perform(get("/api/resource")
        .with(jwt().jwt(jwt -> jwt
            .claim("scope", "message:read")
        ))
    )
    .andExpect(status().isOk());

// Anonymous
mockMvc.perform(get("/api/public")
        .with(anonymous())
    )
    .andExpect(status().isOk());
```

### SecurityResultMatchers

```java
mockMvc.perform(get("/api/admin").with(user("admin").roles("ADMIN")))
    .andExpect(status().isOk())
    .andExpect(authenticated().withUsername("admin"))
    .andExpect(authenticated().withRoles("ADMIN"));
```

### WebTestClient Testing (Reactive)

```java
@SpringBootTest(webEnvironment = SpringBootTest.WebEnvironment.RANDOM_PORT)
class ReactiveSecurityTest {

    @Autowired
    private WebTestClient webTestClient;

    @Test
    void authenticatedAccess() {
        webTestClient
            .mutateWith(mockUser().roles("USER"))
            .get().uri("/api/user")
            .exchange()
            .expectStatus().isOk();
    }

    @Test
    void oauth2ResourceServerWithJwt() {
        webTestClient
            .mutateWith(mockJwt().jwt(jwt -> jwt
                .claim("scope", "api:read")
            ))
            .get().uri("/api/resource")
            .exchange()
            .expectStatus().isOk();
    }

    @Test
    void csrfWithWebTestClient() {
        webTestClient
            .mutateWith(csrf())
            .post().uri("/logout")
            .exchange()
            .expectStatus().is3xxRedirection();
    }
}
```

### Testing Method Security

```java
@SpringBootTest
@EnableMethodSecurity
class MethodSecurityTest {

    @Autowired
    private DocumentService documentService;

    @Test
    @WithMockUser(roles = "ADMIN")
    void adminCanDelete() {
        assertDoesNotThrow(() -> documentService.deleteDocument(1L));
    }

    @Test
    @WithMockUser(roles = "USER")
    void userCannotDelete() {
        assertThrows(AccessDeniedException.class,
            () -> documentService.deleteDocument(1L));
    }

    @Test
    @WithAnonymousUser
    void anonymousCannotDelete() {
        assertThrows(AuthenticationException.class,
            () -> documentService.deleteDocument(1L));
    }
}
```

## Observability

### Micrometer Metrics

Spring Security 7.0 integrates with Micrometer to provide security-related metrics:

```properties
# Enabled by default when Micrometer is on classpath
management.endpoints.web.exposure.include=security
```

Observed metrics:
- Authentication success/failure counts
- Authorization granted/denied counts
- Active sessions

### Security Events Publication

```java
@Component
public class SecurityMetricsListener {

    private final MeterRegistry meterRegistry;

    public SecurityMetricsListener(MeterRegistry meterRegistry) {
        this.meterRegistry = meterRegistry;
    }

    @EventListener
    public void onAuthenticationSuccess(AuthenticationSuccessEvent event) {
        meterRegistry.counter("security.authentication.success",
            "type", event.getAuthentication().getClass().getSimpleName()
        ).increment();
    }

    @EventListener
    public void onAuthenticationFailure(AbstractAuthenticationFailureEvent event) {
        meterRegistry.counter("security.authentication.failure",
            "error", event.getException().getClass().getSimpleName()
        ).increment();
    }

    @EventListener
    public void onAuthorizationDenied(AuthorizationDeniedEvent<?> event) {
        meterRegistry.counter("security.authorization.denied").increment();
    }
}
```

### Distributed Tracing

```properties
# Spring Boot 4 Actuator tracing
management.tracing.sampling.probability=1.0

# Security spans are automatically created for authentication/authorization
```

## Integrations

### Spring Data Integration

Spring Security integrates with Spring Data to provide security-aware queries:

```java
public interface DocumentRepository extends Repository<Document, Long> {

    @Query("select d from Document d where d.owner = ?#{authentication.name}")
    List<Document> findOwnedDocuments();

    // Equivalent with SpEL:
    @PostFilter("filterObject.owner == authentication.name")
    List<Document> findAll();
}
```

### WebSocket Security

```java
@Configuration
public class WebSocketSecurityConfig
        extends AbstractSecurityWebSocketMessageBrokerConfigurer {

    @Override
    protected void configureInbound(MessageSecurityMetadataSourceRegistry messages) {
        messages
            .simpDestMatchers("/app/admin/**").hasRole("ADMIN")
            .simpDestMatchers("/app/**").authenticated()
            .simpSubscribeDestMatchers("/topic/admin/**").hasRole("ADMIN")
            .simpSubscribeDestMatchers("/topic/**").authenticated()
            .anyMessage().denyAll();
    }

    @Override
    protected boolean sameOriginDisabled() {
        return true;  // Allow cross-origin WebSocket (use with caution)
    }
}
```

### Concurrency

```java
// Propagate SecurityContext to @Async methods
@Configuration
@EnableAsync
public class AsyncConfig extends AsyncConfigurerSupport {

    @Override
    public Executor getAsyncExecutor() {
        ThreadPoolTaskExecutor executor = new ThreadPoolTaskExecutor();
        executor.setTaskDecorator(new SecurityContextTaskDecorator());  // Spring Security's decorator
        executor.initialize();
        return executor;
    }
}
```

### CORS (Spring MVC)

```java
@CrossOrigin(origins = "https://app.example.com")
@RestController
@RequestMapping("/api")
public class SecuredController {
    @GetMapping("/data")
    public String getData() {
        return "secured data";
    }
}
```

Combined with Spring Security CORS:

```java
http.cors(Customizer.withDefaults());
```

## GraalVM Native Image

### Method Security in Native Image

Spring Security supports method security in native image builds:

```java
@Configuration
@EnableMethodSecurity
public class NativeSecurityConfig {
    // GraalVM reflection hints are auto-configured by Spring
}
```

### @Configuration with @EnableWebSecurity

```java
@Configuration
@EnableWebSecurity
public class NativeAwareConfig {

    @Bean
    SecurityFilterChain filterChain(HttpSecurity http) throws Exception {
        http.authorizeHttpRequests(auth -> auth.anyRequest().authenticated());
        return http.build();
    }
}
```

### Build Hints

```xml
<!-- Maven: spring-boot-maven-plugin includes native hints -->
<plugin>
    <groupId>org.graalvm.buildtools</groupId>
    <artifactId>native-maven-plugin</artifactId>
</plugin>
```
