# Security Best Practices

Reference: Spring Boot 4.0.6 — Security Best Practices
Source: https://docs.spring.io/spring-boot/reference/web/spring-security.html
Source: https://docs.spring.io/spring-security/reference/

> **Note:** For detailed Spring Security configuration, also see `references/spring-security.md`.

## CSRF Protection

### When to enable
- **Enable** for cookie-based (stateful) authentication in browser apps
- **Disable** for stateless APIs (JWT, OAuth2 bearer tokens)

```java
// Disable for stateless APIs:
.csrf(AbstractHttpConfigurer::disable)

// Enable for stateful apps:
@Bean
SecurityFilterChain filterChain(HttpSecurity http) throws Exception {
    return http
        .csrf(csrf -> csrf
            .csrfTokenRepository(CookieCsrfTokenRepository.withHttpOnlyFalse())
            .csrfTokenRequestHandler(new CsrfTokenRequestAttributeHandler()))
        .build();
}
```

## CORS

### Common Pitfalls
- Allowing `Access-Control-Allow-Origin: *` with credentials → browser rejects it
- Missing `OPTIONS` preflight handling

### Recommended CORS configuration

```java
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

### Allowed Origins Patterns

```java
config.setAllowedOriginPatterns(List.of("https://*.myapp.com"));
```

## SQL Injection Prevention

Spring Data JPA with parameter binding prevents SQL injection automatically. **Avoid:**

```java
// BAD — concatenated query:
@Query(value = "SELECT * FROM users WHERE name = '" + name + "'", nativeQuery = true)

// GOOD — parameterized:
@Query("SELECT u FROM User u WHERE u.name = :name")
List<User> findByName(@Param("name") String name);
```

### Additional protections
- Use `@Param` with JPQL queries
- Use Specification/Criteria API for dynamic queries
- Validate inputs with Bean Validation
- Use `StringEscapeUtils` if building dynamic SQL (rare)

## XSS Prevention

Spring Boot's defaults help prevent XSS:
- Template engines (Thymeleaf, Freemarker) auto-escape by default
- `@ResponseBody` with Jackson serializes JSON safely

### Additional measures
- Set `X-XSS-Protection` header (Spring Security sets it to `0` — modern browsers use CSP instead)
- Use Content Security Policy (CSP)
- Validate and sanitize user input on the backend

```java
.headers(headers -> headers
    .contentSecurityPolicy(csp -> csp
        .policyDirectives("default-src 'self'; script-src 'self'"))
    .frameOptions(frame -> frame.sameOrigin()))
```

## Secure Headers Checklist

| Header | Recommended Value |
|---|---|
| `X-Content-Type-Options` | `nosniff` |
| `Strict-Transport-Security` | `max-age=31536000; includeSubDomains` |
| `X-Frame-Options` | `DENY` (or `SAMEORIGIN` if iframes needed) |
| `Content-Security-Policy` | `default-src 'self'` |
| `Cache-Control` | `no-cache, no-store, must-revalidate` |
| `Referrer-Policy` | `strict-origin-when-cross-origin` |

## Authentication Patterns

### Which pattern to use

| Scenario | Recommended |
|---|---|
| Server-side rendered app | Session-based auth (Spring Security form login) |
| Single-page application | OAuth2 + PKCE or JWT bearer |
| Mobile app | OAuth2 + PKCE |
| Machine-to-machine | Client credentials grant (OAuth2) |
| Simple internal API | Basic auth over HTTPS or JWT |

### Password Storage

```java
@Bean
PasswordEncoder passwordEncoder() {
    return new BCryptPasswordEncoder();
}
```

- Never store plain-text passwords
- Use BCrypt (minimum strength 10+)
- Consider algorithm migration with `DelegatingPasswordEncoder`

```java
@Bean
PasswordEncoder passwordEncoder() {
    return PasswordEncoderFactories.createDelegatingPasswordEncoder();
}
```

## Secret Management

### Don't hardcode secrets
```properties
# BAD:
jwt.secret=my-hardcoded-secret-key-12345

# GOOD (use environment variable):
jwt.secret=${JWT_SECRET}
```

### Recommended approaches
1. **Environment variables** — `${VAR_NAME}` in `application.properties`
2. **Spring Cloud Config** — centralized encrypted config
3. **HashiCorp Vault** — Spring Vault integration
4. **Kubernetes Secrets** — mounted as volumes or env vars
5. **AWS Secrets Manager / Parameter Store**

### @ConfigurationProperties with secrets

```java
@ConfigurationProperties("app.security")
public class SecurityProperties {
    private String jwtSecret;
    private String apiKey;
    // getters/setters
}
```

```properties
app.security.jwt-secret=${JWT_SECRET}
app.security.api-key=${API_KEY}
```

## Input Validation

```java
public record CreateUserRequest(
    @NotBlank @Email String email,
    @NotBlank @Size(min = 8, max = 100) String password,
    @NotBlank @Size(max = 100) String fullName,
    @Min(18) @Max(150) Integer age
) {}
```

### Additional Validation Rules

| Rule | Annotation |
|---|---|
| Not null | `@NotNull` |
| Not blank | `@NotBlank` |
| Length | `@Size` |
| Range | `@Min` / `@Max` |
| Pattern | `@Pattern(regexp)` |
| Email | `@Email` |
| Past/Future date | `@Past` / `@Future` |
| Positive | `@Positive` |

## Rate Limiting

Spring Boot doesn't include built-in rate limiting. Options:

### Bucket4j

```groovy
implementation 'com.bucket4j:bucket4j-core:8.7.0'
```

```java
@Component
public class RateLimitInterceptor implements HandlerInterceptor {

    private final Bucket bucket = Bucket.builder()
            .addLimit(Bandwidth.classic(100, Refill.greedy(100, Duration.ofMinutes(1))))
            .build();

    @Override
    public boolean preHandle(HttpServletRequest request,
                             HttpServletResponse response, Object handler) {
        if (bucket.tryConsume(1)) {
            return true;
        }
        response.setStatus(429);
        return false;
    }
}
```

### Spring Cloud Gateway

```yaml
spring:
  cloud:
    gateway:
      routes:
        - id: rate-limited-api
          uri: http://localhost:8080
          filters:
            - name: RequestRateLimiter
              args:
                redis-rate-limiter.replenishRate: 100
                redis-rate-limiter.burstCapacity: 200
```

## Audit Logging

```java
@Component
public class SecurityAuditorAware implements AuditorAware<String> {

    private final SecurityContextHolderStrategy securityContextHolder;

    public SecurityAuditorAware(
            SecurityContextHolderStrategy securityContextHolder) {
        this.securityContextHolder = securityContextHolder;
    }

    @Override
    public Optional<String> getCurrentAuditor() {
        return Optional.ofNullable(securityContextHolder.getContext()
                .getAuthentication())
                .map(Authentication::getName);
    }
}
```

## SSL/TLS

```properties
server.ssl.enabled=true
server.ssl.key-store=classpath:keystore.p12
server.ssl.key-store-type=PKCS12
server.ssl.key-store-password=${KEYSTORE_PASSWORD}
server.ssl.key-alias=myapp
```

### HTTP/2

```properties
server.http2.enabled=true
```

## Security Checklist

### Pre-deployment

- [ ] TLS enabled (HTTPS-only)
- [ ] CSRF configured correctly for app type
- [ ] CORS origins restricted to known domains
- [ ] Default credentials changed
- [ ] Actuator endpoints secured
- [ ] Secrets externalized (env vars/vault)
- [ ] Input validation on all endpoints
- [ ] Authentication on all non-public endpoints
- [ ] `@PreAuthorize` on sensitive operations
- [ ] Logging sanitized (no passwords/tokens in logs)
- [ ] Dependencies scanned for CVEs
- [ ] `spring.jpa.hibernate.ddl-auto=validate` in production
