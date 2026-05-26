# Authorization

## Overview

Spring Security supports two main authorization models: **request-based** (via `SecurityFilterChain` and `HttpSecurity`) and **method-based** (via annotations). Both delegate to an `AuthorizationManager`.

## Authorization Architecture

### Core Components

```
Request → AuthorizationFilter
            ↓ calls
         AuthorizationManager.check(Supplier<Authentication>, Object)
            ↓ returns
         AuthorizationDecision (granted=true/false)
```

### AuthorizationManager

Introduced in Spring Security 6.0 (replacing `AccessDecisionManager` / `AccessDecisionVoter`). It is a functional interface:

```java
@FunctionalInterface
public interface AuthorizationManager<T> {
    AuthorizationDecision check(Supplier<Authentication> authentication, T object);

    default void verify(Supplier<Authentication> authentication, T object)
            throws AccessDeniedException {
        AuthorizationDecision decision = check(authentication, object);
        if (!decision.isGranted()) {
            throw new AccessDeniedException("Access Denied");
        }
    }
}
```

Built-in implementations:

| Implementation | Purpose |
|---------------|---------|
| `AuthorityAuthorizationManager` | Check granted authorities (roles, scopes) |
| `AuthenticatedAuthorizationManager` | Check authentication state |
| `RequestMatcherDelegatingAuthorizationManager` | Delegate to managers per request matcher |
| `AuthorityReactiveAuthorizationManager` | Reactive version |

## Request-Based Authorization

### authorizeHttpRequests

Define access rules by URL pattern using `RequestMatcher`:

```java
http
    .authorizeHttpRequests(authorize -> authorize
        // Static resources and public endpoints
        .requestMatchers("/", "/home", "/register", "/error", "/favicon.ico").permitAll()
        .requestMatchers("/css/**", "/js/**", "/images/**").permitAll()
        .requestMatchers("/api/public/**").permitAll()

        // Role-based access
        .requestMatchers("/admin/**").hasRole("ADMIN")
        .requestMatchers("/manager/**").hasAnyRole("ADMIN", "MANAGER")
        .requestMatchers("/api/v1/**").hasAuthority("SCOPE_api:read")

        // Authenticated endpoints
        .requestMatchers(HttpMethod.POST, "/api/orders/**").hasAuthority("SCOPE_orders:write")
        .requestMatchers(HttpMethod.DELETE, "/api/**").hasRole("ADMIN")

        // All other requests
        .anyRequest().authenticated()
    );
```

### RequestMatcher Variants

```java
import org.springframework.security.web.util.matcher.*;

// Exact URL pattern
AntPathRequestMatcher("/admin/**")

// Regular expression
RegexRequestMatcher("/api/v[0-9]+/.*", "GET")

// Specific HTTP method + path
AntPathRequestMatcher("/api/orders/**", "POST")

// Negation
new NegatedRequestMatcher(new AntPathRequestMatcher("/public/**"))

// AND / OR combinations
RequestMatcher matcher = new AndRequestMatcher(
    new AntPathRequestMatcher("/api/**"),
    new AntPathRequestMatcher("/**", "POST")
);
```

### Multiple SecurityFilterChain

Different chains for different URL namespaces:

```java
@Configuration
@EnableWebSecurity
public class MultiChainConfig {

    @Bean
    @Order(1)
    public SecurityFilterChain apiChain(HttpSecurity http) throws Exception {
        http
            .securityMatcher("/api/**")
            .authorizeHttpRequests(auth -> auth
                .requestMatchers("/api/public/**").permitAll()
                .requestMatchers("/api/admin/**").hasRole("ADMIN")
                .anyRequest().authenticated()
            )
            .oauth2ResourceServer(OAuth2ResourceServerConfigurer::jwt)
            .csrf(csrf -> csrf.disable());
        return http.build();
    }

    @Bean
    @Order(2)
    public SecurityFilterChain actuatorChain(HttpSecurity http) throws Exception {
        http
            .securityMatcher("/actuator/**")
            .authorizeHttpRequests(auth -> auth
                .requestMatchers("/actuator/health", "/actuator/info").permitAll()
                .anyRequest().hasRole("ACTUATOR_ADMIN")
            )
            .httpBasic(Customizer.withDefaults());
        return http.build();
    }

    @Bean
    public SecurityFilterChain webChain(HttpSecurity http) throws Exception {
        http
            .authorizeHttpRequests(auth -> auth
                .requestMatchers("/login", "/register").permitAll()
                .anyRequest().authenticated()
            )
            .formLogin(Customizer.withDefaults());
        return http.build();
    }
}
```

## Method Security

Enable method-level authorization with `@EnableMethodSecurity`:

```java
@Configuration
@EnableMethodSecurity  // replaces @EnableGlobalMethodSecurity
public class MethodSecurityConfig {
    // PrePost, Secured, JSR-250 annotations are all enabled by default
}
```

### @PreAuthorize

Evaluates a SpEL expression before method invocation:

```java
@PreAuthorize("hasRole('ADMIN')")
public void deleteUser(Long userId) { ... }

@PreAuthorize("hasAuthority('SCOPE_api:write')")
public Order createOrder(OrderRequest request) { ... }

@PreAuthorize("hasRole('USER') and #userId == authentication.principal.id")
public UserProfile getUserProfile(@P("userId") Long userId) { ... }

@PreAuthorize("hasPermission(#order, 'WRITE')")
public void updateOrder(Order order) { ... }

// Role hierarchy
@PreAuthorize("hasRole('ADMIN') or hasRole('MANAGER')")
public void approveWorkflow(Long workflowId) { ... }
```

### @PostAuthorize

Evaluates after method invocation (can inspect the return value):

```java
@PostAuthorize("returnObject.owner == authentication.name")
public Document getDocument(Long id) { ... }

@PostAuthorize("hasPermission(returnObject, 'READ')")
public Document readDocument(Long id) { ... }
```

### @Secured

Simpler role-based check (no SpEL):

```java
@Secured("ROLE_ADMIN")
public void deleteUser(Long userId) { ... }

@Secured({"ROLE_ADMIN", "ROLE_MANAGER"})
public void manageSystem() { ... }
```

### @RolesAllowed (JSR-250)

```java
@RolesAllowed("ADMIN")
public void deleteUser(Long userId) { ... }
```

### @PreFilter / @PostFilter

Filters collection arguments / return values:

```java
@PreFilter("filterObject.owner == authentication.name")
public void saveDocuments(List<Document> documents) { ... }

@PostFilter("filterObject.owner == authentication.name")
public List<Document> getAllDocuments() { ... }
```

### Method Security with Custom Bean

```java
@Component("securityService")
public class SecurityService {
    public boolean hasAccessToDocument(Long documentId, String username) {
        // Check database for document ownership
        return documentRepository.isOwner(documentId, username);
    }
}

// Usage:
@PreAuthorize("@securityService.hasAccessToDocument(#id, authentication.name)")
public Document getDocument(Long id) { ... }
```

### @EnableMethodSecurity Customization

```java
@Configuration
@EnableMethodSecurity(
    securedEnabled = true,     // @Secured (default: true)
    jsr250Enabled = true,      // @RolesAllowed (default: true)
    prePostEnabled = true      // @PreAuthorize/@PostAuthorize (default: true)
)
public class MethodSecurityConfig {
}
```

## CORS

```java
@Bean
public SecurityFilterChain filterChain(HttpSecurity http) throws Exception {
    http
        .cors(cors -> cors.configurationSource(corsConfigurationSource()))
        .authorizeHttpRequests(auth -> auth.anyRequest().authenticated());
    return http.build();
}

@Bean
public CorsConfigurationSource corsConfigurationSource() {
    CorsConfiguration configuration = new CorsConfiguration();
    configuration.setAllowedOrigins(Arrays.asList("https://app.example.com"));
    configuration.setAllowedMethods(Arrays.asList("GET", "POST", "PUT", "DELETE", "OPTIONS"));
    configuration.setAllowedHeaders(Arrays.asList("*"));
    configuration.setAllowCredentials(true);
    configuration.setMaxAge(3600L);

    UrlBasedCorsConfigurationSource source = new UrlBasedCorsConfigurationSource();
    source.registerCorsConfiguration("/api/**", configuration);
    return source;
}
```

Or combine with `@CrossOrigin` on controllers if CORS is configured both at Spring MVC and Spring Security levels.

## CSRF

### CSRF Protection (Enabled by Default)

```java
// Default (Cookie-based)
http.csrf(Customizer.withDefaults());
```

### Disable CSRF (for stateless REST APIs)

```java
http
    .csrf(csrf -> csrf.disable());
```

### Custom CSRF Configuration

```java
http
    .csrf(csrf -> csrf
        .csrfTokenRepository(CookieCsrfTokenRepository.withHttpOnlyFalse())
        .csrfTokenRequestHandler(new CsrfTokenRequestAttributeHandler())
        .ignoringRequestMatchers("/api/webhook/**")  // Skip CSRF for webhooks
    );
```

### CSRF with OAuth2 Resource Server

When using JWT/Bearer tokens, CSRF is not needed as tokens are not browser-based.

```java
http
    .oauth2ResourceServer(oauth2 -> oauth2.jwt(Customizer.withDefaults()))
    .csrf(csrf -> csrf.disable());
```

### Including CSRF Token in Client

```html
<!-- Thymeleaf auto-includes CSRF token in forms -->
<form action="/logout" method="post">
    <input type="hidden" name="${_csrf.parameterName}" value="${_csrf.token}" />
    <button>Logout</button>
</form>

<!-- JavaScript with CookieCsrfTokenRepository -->
<meta name="_csrf" content="${_csrf.token}" />
<meta name="_csrf_header" content="${_csrf.headerName}" />
```

## Security HTTP Response Headers

### Default Headers

Spring Security adds the following headers by default:

| Header | Default Value |
|--------|---------------|
| `Cache-Control` | `no-cache, no-store, max-age=0, must-revalidate` |
| `Pragma` | `no-cache` |
| `Expires` | `0` |
| `X-Content-Type-Options` | `nosniff` |
| `Strict-Transport-Security` | `max-age=31536000 ; includeSubDomains` (HTTPS only) |
| `X-Frame-Options` | `DENY` |
| `X-XSS-Protection` | `0` |
| `Content-Security-Policy` | (none by default) |

### Custom Headers

```java
http
    .headers(headers -> headers
        .contentSecurityPolicy(csp -> csp
            .policyDirectives("default-src 'self'; script-src 'self'; style-src 'self' 'unsafe-inline'")
        )
        .frameOptions(frame -> frame.sameOrigin())  // Allow same-origin framing
        .xssProtection(xss -> xss.disable())
        .httpStrictTransportSecurity(hsts -> hsts
            .maxAgeInSeconds(31536000)
            .includeSubDomains(true)
            .preload(true)
        )
    );
```

### Cache Control for Static Resources

```java
http
    .headers(headers -> headers
        .cacheControl(cache -> cache.disable())  // Allow caching for public resources
    );
```

## HTTP Firewall

The `HttpFirewall` normalizes and rejects malicious requests before they reach security filters:

```java
// Strict default (recommended)
// Rejects semicolons, backslashes, double-encoded URLs, etc.

// StrictHttpFirewall customization:
@Bean
public HttpFirewall httpFirewall() {
    StrictHttpFirewall firewall = new StrictHttpFirewall();
    firewall.setAllowSemicolon(true);       // Allow ; in URLs (use with caution)
    firewall.setAllowedHostnames(host -> host.equals("example.com"));
    return firewall;
}
```

## Authorization Events

```java
@Component
public class AuthorizationEventListener {

    @EventListener
    public void onDenied(AuthorizationDeniedEvent<?> event) {
        Authentication auth = event.getAuthentication().get();
        Object object = event.getObject();  // Request or method info
        System.out.println("Access denied for " + auth.getName() + " to " + object);
    }

    @EventListener
    public void onGranted(AuthorizationGrantedEvent<?> event) {
        // Track granted authorizations
    }
}
```

## Domain Object Security (ACL)

Spring Security ACLs provide permission-based access at the domain object level.

Dependencies:

```xml
<dependency>
    <groupId>org.springframework.security</groupId>
    <artifactId>spring-security-acl</artifactId>
</dependency>
<dependency>
    <groupId>net.sf.ehcache</groupId>
    <artifactId>ehcache</artifactId>
</dependency>
```

```java
@Configuration
@EnableGlobalMethodSecurity(prePostEnabled = true)
public class AclConfig {

    @Bean
    public MutableAclService aclService(DataSource dataSource) {
        return new JdbcMutableAclService(dataSource, lookupStrategy(), aclCache());
    }

    @Bean
    public PermissionEvaluator permissionEvaluator(MutableAclService aclService) {
        return new AclPermissionEvaluator(aclService);
    }

    @Bean
    public MethodSecurityExpressionHandler expressionHandler(PermissionEvaluator permissionEvaluator) {
        DefaultMethodSecurityExpressionHandler handler = new DefaultMethodSecurityExpressionHandler();
        handler.setPermissionEvaluator(permissionEvaluator);
        return handler;
    }
}
```

Usage:

```java
@PreAuthorize("hasPermission(#document, 'WRITE')")
public void updateDocument(Document document) { ... }
```

## Authorization Rules Quick Reference

| Expression | Description |
|------------|-------------|
| `permitAll()` | Always allow |
| `denyAll()` | Always deny |
| `authenticated()` | Any authenticated user |
| `hasRole('ADMIN')` | Has `ROLE_ADMIN` authority |
| `hasAnyRole('ADMIN', 'USER')` | Has any of `ROLE_ADMIN` or `ROLE_USER` |
| `hasAuthority('SCOPE_read')` | Has exact `SCOPE_read` authority |
| `hasAnyAuthority('SCOPE_read', 'SCOPE_write')` | Has any of the specified authorities |
| `isAnonymous()` | Anonymous user |
| `isRememberMe()` | Authenticated via remember-me |
| `isFullyAuthenticated()` | Authenticated with password (not remember-me) |
| `#param == authentication.principal` | SpEL variable referencing method parameter |

## Request Authorization Decisions Quick Reference

| Method | HttpSecurity DSL | Description |
|--------|------------------|-------------|
| `.permitAll()` | `.requestMatchers("/public/**").permitAll()` | Public access |
| `.denyAll()` | `.requestMatchers("/locked/**").denyAll()` | Deny all |
| `.authenticated()` | `.anyRequest().authenticated()` | Any authenticated user |
| `.hasRole(String)` | `.requestMatchers("/admin/**").hasRole("ADMIN")` | Requires ROLE_ |
| `.hasAnyRole(String...)` | `.requestMatchers("/mod/**").hasAnyRole("ADMIN","MOD")` | Any of the roles |
| `.hasAuthority(String)` | `.requestMatchers("/api/**").hasAuthority("SCOPE_api")` | Exact authority |
| `.hasAnyAuthority(String...)` | `.requestMatchers("/api/**").hasAnyAuthority("SCOPE_a","SCOPE_b")` | Any authority |
| `.access(AuthorizationManager)` | Full custom `AuthorizationManager` | Programmatic rules |
