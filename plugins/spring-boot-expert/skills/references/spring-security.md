# Spring Security Reference

Reference: Spring Boot 4.0.6 — Spring Security 7.0
Source: https://docs.spring.io/spring-boot/reference/web/spring-security.html
Source: https://docs.spring.io/spring-security/reference/

## Security Filter Chain

```java
@Configuration
@EnableWebSecurity
public class SecurityConfig {

    @Bean
    SecurityFilterChain filterChain(HttpSecurity http) throws Exception {
        return http
            .authorizeHttpRequests(authorize -> authorize
                .requestMatchers("/api/public/**").permitAll()
                .requestMatchers("/api/admin/**").hasRole("ADMIN")
                .requestMatchers("/api/v1/users/**").authenticated()
                .anyRequest().authenticated()
            )
            .oauth2ResourceServer(OAuth2ResourceServerConfigurer::jwt)
            .sessionManagement(session ->
                session.sessionCreationPolicy(SessionCreationPolicy.STATELESS))
            .cors(Customizer.withDefaults())
            .csrf(AbstractHttpConfigurer::disable)
            .build();
    }
}
```

### Filter Chain Order

```properties
spring.security.filter.order=100
```

To add additional filter chains:

```java
@Bean
@Order(1)
SecurityFilterChain actuatorFilterChain(HttpSecurity http) throws Exception {
    return http
        .securityMatcher("/actuator/**")
        .authorizeHttpRequests(authorize -> authorize
            .requestMatchers("/actuator/health").permitAll()
            .anyRequest().hasRole("ADMIN")
        )
        .build();
}
```

## Authentication

### In-Memory User Details

```java
@Bean
UserDetailsService userDetailsService() {
    var user = User.withDefaultPasswordEncoder()
            .username("user")
            .password("password")
            .roles("USER")
            .build();
    var admin = User.withDefaultPasswordEncoder()
            .username("admin")
            .password("admin")
            .roles("ADMIN")
            .build();
    return new InMemoryUserDetailsManager(user, admin);
}
```

### JDBC User Details

```java
@Bean
UserDetailsService userDetailsService(DataSource dataSource) {
    return new JdbcUserDetailsManager(dataSource);
}
```

```properties
spring.security.user.name=admin
spring.security.user.password=admin
spring.security.user.roles=ADMIN
```

### Custom UserDetailsService

```java
@Service
public class CustomUserDetailsService implements UserDetailsService {

    private final UserRepository userRepository;

    public CustomUserDetailsService(UserRepository userRepository) {
        this.userRepository = userRepository;
    }

    @Override
    public UserDetails loadUserByUsername(String username) {
        return userRepository.findByEmail(username)
                .map(user -> User.builder()
                        .username(user.getEmail())
                        .password(user.getPassword())
                        .roles(user.getRole().name())
                        .disabled(!user.isActive())
                        .build())
                .orElseThrow(() -> new UsernameNotFoundException("User not found"));
    }
}
```

## Password Encoding

```java
@Bean
PasswordEncoder passwordEncoder() {
    return new BCryptPasswordEncoder();
}
```

```java
// Encoding a password
String encoded = passwordEncoder.encode("plaintext");
// Checking
boolean matches = passwordEncoder.matches("plaintext", encodedHash);
```

### DelegatingPasswordEncoder

```properties
spring.security.password.encoding.format=bcrypt
```

```java
@Bean
PasswordEncoder passwordEncoder() {
    return PasswordEncoderFactories.createDelegatingPasswordEncoder();
}
// Stores as {bcrypt}$2a$...
```

## JWT Authentication

### Dependencies

```groovy
implementation 'org.springframework.boot:spring-boot-starter-oauth2-resource-server'
```

### Resource Server JWT

```java
@Configuration
@EnableWebSecurity
public class SecurityConfig {

    @Bean
    SecurityFilterChain filterChain(HttpSecurity http) throws Exception {
        return http
            .authorizeHttpRequests(authorize -> authorize
                .requestMatchers("/api/public/**").permitAll()
                .anyRequest().authenticated()
            )
            .oauth2ResourceServer(oauth2 -> oauth2
                .jwt(jwt -> jwt
                    .jwtAuthenticationConverter(jwtAuthenticationConverter())))
            .build();
    }

    @Bean
    JwtDecoder jwtDecoder() {
        return NimbusJwtDecoder
                .withJwkSetUri("https://auth.example.com/.well-known/jwks.json")
                .build();
    }
}
```

### Custom JWT Authentication Converter

```java
@Component
public class JwtAuthenticationConverter {

    private final JwtGrantedAuthoritiesConverter grantedAuthorities = new JwtGrantedAuthoritiesConverter();

    public JwtAuthenticationConverter() {
        grantedAuthorities.setAuthorityPrefix("ROLE_");
        grantedAuthorities.setAuthoritiesClaimName("roles");
    }

    public AbstractAuthenticationToken convert(Jwt jwt) {
        var authorities = grantedAuthorities.convert(jwt);
        String principal = jwt.getSubject();
        return new JwtAuthenticationToken(jwt, authorities, principal);
    }
}
```

### JWT Custom Claims

```java
@Component
public class CustomJwtDecoder {

    private final JwtDecoder jwtDecoder;

    public CustomJwtDecoder() {
        var secretKey = new SecretKeySpec(
            "your-256-bit-secret".getBytes(), "HmacSHA256");
        this.jwtDecoder = NimbusJwtDecoder.withSecretKey(secretKey).build();
    }

    public Jwt decode(String token) {
        Jwt jwt = jwtDecoder.decode(token);
        // validate custom claims
        return jwt;
    }
}
```

## Method-Level Security

```java
@Configuration
@EnableMethodSecurity // replaces @EnableGlobalMethodSecurity
public class MethodSecurityConfig {}
```

```java
@RestController
public class AdminController {

    @GetMapping("/api/admin/users")
    @PreAuthorize("hasRole('ADMIN')")
    public List<UserDTO> listAllUsers() { /* ... */ }

    @PostMapping("/api/v1/users")
    @PreAuthorize("hasAuthority('user:write')")
    public UserDTO createUser(@Valid @RequestBody CreateUserRequest request) {
        /* ... */
    }

    @GetMapping("/api/v1/users/{id}")
    @PreAuthorize("authentication.name == #id || hasRole('ADMIN')")
    public UserDTO findById(@PathVariable UUID id) { /* ... */ }
}
```

### Method Security Annotations

| Annotation | Behavior |
|---|---|
| `@PreAuthorize` | Check before method invocation |
| `@PostAuthorize` | Check after method invocation (access return value) |
| `@PreFilter` | Filter collection arguments |
| `@PostFilter` | Filter collection return value |
| `@Secured` | Simple role check (no SpEL) |

### SpEL Expressions

| Expression | Description |
|---|---|
| `hasRole('ADMIN')` | Check role (adds ROLE_ prefix) |
| `hasAuthority('scope')` | Check authority |
| `hasAnyRole('A', 'B')` | Multiple roles |
| `hasAnyAuthority('a', 'b')` | Multiple authorities |
| `isAuthenticated()` | Any authenticated user |
| `isAnonymous()` | Anonymous user |
| `permitAll()` | Always true |
| `denyAll()` | Always false |
| `#param` | Reference method parameter |
| `returnObject` | Reference return value |

## OAuth2 Resource Server

```properties
spring.security.oauth2.resourceserver.jwt.issuer-uri=https://auth.example.com
spring.security.oauth2.resourceserver.jwt.jwk-set-uri=https://auth.example.com/.well-known/jwks.json
```

### OAuth2 Login

```groovy
implementation 'org.springframework.boot:spring-boot-starter-oauth2-client'
```

```java
@Configuration
@EnableWebSecurity
public class OAuth2LoginConfig {

    @Bean
    SecurityFilterChain filterChain(HttpSecurity http) throws Exception {
        return http
            .oauth2Login(Customizer.withDefaults())
            .authorizeHttpRequests(authorize -> authorize
                .anyRequest().authenticated()
            )
            .build();
    }
}
```

```properties
spring.security.oauth2.client.registration.google.client-id=xxx
spring.security.oauth2.client.registration.google.client-secret=xxx
spring.security.oauth2.client.registration.github.client-id=xxx
spring.security.oauth2.client.registration.github.client-secret=xxx
```

## CORS Configuration (Security-Level)

```java
@Bean
SecurityFilterChain filterChain(HttpSecurity http) throws Exception {
    return http
        .cors(cors -> cors.configurationSource(corsConfigurationSource()))
        .build();
}

@Bean
CorsConfigurationSource corsConfigurationSource() {
    var config = new CorsConfiguration();
    config.setAllowedOrigins(List.of("https://myapp.com"));
    config.setAllowedMethods(List.of("GET", "POST", "PUT", "DELETE", "OPTIONS"));
    config.setAllowedHeaders(List.of("*"));
    config.setAllowCredentials(true);
    config.setMaxAge(3600L);

    var source = new UrlBasedCorsConfigurationSource();
    source.registerCorsConfiguration("/api/**", config);
    return source;
}
```

## CSRF

```java
// Disable for stateless APIs
.csrf(AbstractHttpConfigurer::disable)

// Enable for stateful (cookie-based) apps
@Bean
SecurityFilterChain filterChain(HttpSecurity http) throws Exception {
    return http
        .csrf(csrf -> csrf
            .csrfTokenRepository(CookieCsrfTokenRepository.withHttpOnlyFalse())
            .csrfTokenRequestHandler(new CsrfTokenRequestAttributeHandler()))
        .build();
}
```

## Security Headers

Default headers set by Spring Security:

| Header | Default |
|---|---|
| `Cache-Control` | no-cache, no-store, max-age=0, must-revalidate |
| `Pragma` | no-cache |
| `Expires` | 0 |
| `X-Content-Type-Options` | nosniff |
| `Strict-Transport-Security` | max-age=31536000 ; includeSubDomains |
| `X-Frame-Options` | DENY |
| `X-XSS-Protection` | 0 |

Customize:

```java
@Bean
SecurityFilterChain filterChain(HttpSecurity http) throws Exception {
    return http
        .headers(headers -> headers
            .contentSecurityPolicy(csp -> csp
                .policyDirectives("default-src 'self'"))
            .frameOptions(frame -> frame.sameOrigin())
            .httpStrictTransportSecurity(hsts -> hsts
                .maxAgeInSeconds(31536000)
                .includeSubDomains(true)))
        .build();
}
```

## Exception Handling

```java
@Bean
SecurityFilterChain filterChain(HttpSecurity http) throws Exception {
    return http
        .exceptionHandling(exceptions -> exceptions
            .authenticationEntryPoint((request, response, authException) -> {
                response.setStatus(HttpStatus.UNAUTHORIZED.value());
                response.setContentType(MediaType.APPLICATION_JSON_VALUE);
                response.getWriter().write("""
                    {"error":"UNAUTHORIZED","message":"Authentication required"}
                    """);
            })
            .accessDeniedHandler((request, response, accessDeniedException) -> {
                response.setStatus(HttpStatus.FORBIDDEN.value());
                response.setContentType(MediaType.APPLICATION_JSON_VALUE);
                response.getWriter().write("""
                    {"error":"FORBIDDEN","message":"Insufficient permissions"}
                    """);
            }))
        .build();
}
```

## Testing Security

```java
@WebMvcTest(UserController.class)
class UserControllerTest {

    @Autowired
    private MockMvc mockMvc;

    @Test
    @WithMockUser(roles = "ADMIN")
    void shouldReturnUsersForAdmin() throws Exception {
        mockMvc.perform(get("/api/v1/users"))
                .andExpect(status().isOk());
    }

    @Test
    @WithAnonymousUser
    void shouldReturnUnauthorizedForAnonymous() throws Exception {
        mockMvc.perform(get("/api/v1/users"))
                .andExpect(status().isUnauthorized());
    }
}
```

For OAuth2 testing:

```java
@Test
@WithMockJwtAuth(authorities = {"ROLE_ADMIN"})
void shouldReturnUsers() throws Exception {
    mockMvc.perform(get("/api/v1/users"))
            .andExpect(status().isOk());
}
```

```java
@Retention(RetentionPolicy.RUNTIME)
@WithSecurityContext(factory = MockJwtAuthSecurityContextFactory.class)
public @interface WithMockJwtAuth {
    String[] authorities() default {};
}
```
