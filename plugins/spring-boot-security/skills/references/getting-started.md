# Getting Started with Spring Security 7.0

## Overview

Spring Security 7.0.5 provides comprehensive security for Spring Boot 4 applications. This reference covers project setup, architecture, basic configuration, and production-ready patterns.

## Dependency Setup

### Spring Boot Starter (all you need)

```xml
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-security</artifactId>
</dependency>
```

This single starter pulls in:
- `spring-security-config` — Configuration DSL (`HttpSecurity`, `WebSecurityConfigurer` etc.)
- `spring-security-web` — Servlet filter chain, authentication/authorization filters
- `spring-security-core` — Core authentication, authorization, and cryptography
- `spring-boot-starter` — Spring Boot auto-configuration

### Testing

```xml
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-test</artifactId>
    <scope>test</scope>
</dependency>
<dependency>
    <groupId>org.springframework.security</groupId>
    <artifactId>spring-security-test</artifactId>
    <scope>test</scope>
</dependency>
```

### Gradle

```groovy
dependencies {
    implementation 'org.springframework.boot:spring-boot-starter-security'
    testImplementation 'org.springframework.boot:spring-boot-starter-test'
    testImplementation 'org.springframework.security:spring-security-test'
}
```

## Architecture

### Servlet Filter Chain

Spring Security's Servlet support is based on `FilterChainProxy`, a `Filter` that delegates to `SecurityFilterChain` instances.

```
Request → DelegatingFilterProxy → FilterChainProxy → SecurityFilterChain → Filters → DispatcherServlet
```

**`DelegatingFilterProxy`** bridges the Servlet container lifecycle to Spring's `ApplicationContext`.

**`FilterChainProxy`** is the central entry point for all Spring Security Servlet support. It:
- Delegates to `SecurityFilterChain` instances based on `RequestMatcher`
- Clears `SecurityContextHolder` to avoid memory leaks
- Applies `HttpFirewall` for request normalization

**`SecurityFilterChain`** determines which security filters execute for a given request.

### Standard Filter Order

When using `@EnableWebSecurity` with common defaults, the filter chain includes (in order):

| Filter | Purpose |
|--------|---------|
| `DisableEncodeUrlFilter` | Prevents session tracking via URL encoding |
| `WebAsyncManagerIntegrationFilter` | Propagates SecurityContext to async requests |
| `SecurityContextHolderFilter` | Loads SecurityContext from session |
| `HeaderWriterFilter` | Adds security response headers |
| `CsrfFilter` | CSRF protection |
| `LogoutFilter` | Logout handling |
| `UsernamePasswordAuthenticationFilter` | Form login processing |
| `DefaultLoginPageGeneratingFilter` | Auto-generates login page |
| `DefaultLogoutPageGeneratingFilter` | Auto-generates logout page |
| `BasicAuthenticationFilter` | HTTP Basic authentication |
| `RequestCacheAwareFilter` | Replays saved requests after login |
| `SecurityContextHolderAwareRequestFilter` | Wraps request with security-aware wrappers |
| `AnonymousAuthenticationFilter` | Sets anonymous authentication if none present |
| `ExceptionTranslationFilter` | Catches auth/z exceptions; starts login or returns 403 |
| `AuthorizationFilter` | Performs authorization decisions |

### Filter Order Registration

The complete ordering is defined in `FilterOrderRegistration`. You can inspect it at:
`org.springframework.security.config.annotation.web.builders.FilterOrderRegistration`

## Basic Configuration

### Minimal SecurityFilterChain

```java
@Configuration
@EnableWebSecurity
public class SecurityConfig {

    @Bean
    public SecurityFilterChain filterChain(HttpSecurity http) throws Exception {
        http
            .authorizeHttpRequests(authorize -> authorize
                .anyRequest().authenticated()
            )
            .formLogin(Customizer.withDefaults())
            .httpBasic(Customizer.withDefaults());
        return http.build();
    }
}
```

### In-Memory User Details

```java
@Bean
public UserDetailsService users() {
    UserDetails user = User.builder()
        .username("user")
        .password("{bcrypt}$2a$10$...")
        .roles("USER")
        .build();
    UserDetails admin = User.builder()
        .username("admin")
        .password("{bcrypt}$2a$10$...")
        .roles("ADMIN", "USER")
        .build();
    return new InMemoryUserDetailsManager(user, admin);
}
```

### JDBC / Database-Backed Users

```java
@Bean
public UserDetailsService users(DataSource dataSource) {
    return new JdbcUserDetailsManager(dataSource);
}
```

Tables `users` and `authorities` must exist (see `org.springframework.security.core.userdetails.jdbc` for default schema).

### Custom UserDetailsService

```java
@Service
public class CustomUserDetailsService implements UserDetailsService {

    private final UserRepository userRepository;

    @Override
    public UserDetails loadUserByUsername(String username) throws UsernameNotFoundException {
        return userRepository.findByEmail(username)
            .map(user -> org.springframework.security.core.userdetails.User.builder()
                .username(user.getEmail())
                .password(user.getPassword())
                .roles(user.getRoles().toArray(String[]::new))
                .build())
            .orElseThrow(() -> new UsernameNotFoundException("User not found: " + username));
    }
}
```

## Multiple SecurityFilterChain Instances

```java
@Configuration
@EnableWebSecurity
public class MultiChainConfig {

    @Bean
    @Order(1)
    public SecurityFilterChain apiFilterChain(HttpSecurity http) throws Exception {
        http
            .securityMatcher("/api/**")
            .authorizeHttpRequests(authorize -> authorize
                .anyRequest().hasRole("API_USER")
            )
            .httpBasic(Customizer.withDefaults())
            .csrf(csrf -> csrf.disable());  // REST APIs often disable CSRF
        return http.build();
    }

    @Bean
    public SecurityFilterChain webFilterChain(HttpSecurity http) throws Exception {
        http
            .authorizeHttpRequests(authorize -> authorize
                .requestMatchers("/login", "/register", "/").permitAll()
                .requestMatchers("/admin/**").hasRole("ADMIN")
                .anyRequest().authenticated()
            )
            .formLogin(Customizer.withDefaults());
        return http.build();
    }
}
```

The first matching chain wins. Use `@Order` to define priority.

## Adding Custom Filters

### Filter Position Guidelines

| If your filter is a(n) | Place it after | Because these events occurred |
|---|---|---|
| Exploit protection filter | `SecurityContextHolderFilter` | SecurityContext loaded |
| Authentication filter | `LogoutFilter` | Session loaded, exploits prevented |
| Authorization filter | `AnonymousAuthenticationFilter` | Authentication completed |

### Custom Filter Example

```java
public class TenantFilter extends OncePerRequestFilter {

    @Override
    protected void doFilterInternal(HttpServletRequest request,
                                    HttpServletResponse response,
                                    FilterChain chain) throws ServletException, IOException {
        String tenantId = request.getHeader("X-Tenant-Id");
        if (tenantId != null && isUserAllowed(tenantId)) {
            chain.doFilter(request, response);
        } else {
            throw new AccessDeniedException("Access denied for tenant");
        }
    }

    private boolean isUserAllowed(String tenantId) {
        // Check current user's tenant access
        return true;
    }
}
```

```java
// Register in SecurityFilterChain
@Bean
SecurityFilterChain filterChain(HttpSecurity http) throws Exception {
    http
        .addFilterAfter(new TenantFilter(), AnonymousAuthenticationFilter.class)
        .authorizeHttpRequests(authorize -> authorize.anyRequest().authenticated());
    return http.build();
}
```

### Filters as Spring Beans

When declaring a `Filter` as a `@Component`, it is auto-registered with the embedded container by Spring Boot, which may cause double invocation. Disable container registration:

```java
@Bean
public FilterRegistrationBean<TenantFilter> tenantFilterRegistration(TenantFilter filter) {
    FilterRegistrationBean<TenantFilter> registration = new FilterRegistrationBean<>(filter);
    registration.setEnabled(false);
    return registration;
}
```

## Exception Handling

### ExceptionTranslationFilter

The `ExceptionTranslationFilter` (inserted automatically) translates:

- **`AuthenticationException`** → Clears `SecurityContextHolder`, saves request to `RequestCache`, triggers `AuthenticationEntryPoint` (redirect to login or send 401)
- **`AccessDeniedException`** → Invokes `AccessDeniedHandler`

### Custom AccessDeniedHandler

```java
@Bean
public SecurityFilterChain filterChain(HttpSecurity http) throws Exception {
    http
        .exceptionHandling(exceptions -> exceptions
            .accessDeniedHandler((request, response, accessDeniedException) -> {
                response.setStatus(403);
                response.getWriter().write("Custom access denied");
            })
            .authenticationEntryPoint((request, response, authException) -> {
                response.setStatus(401);
                response.getWriter().write("Unauthorized");
            })
        );
    return http.build();
}
```

### ProblemDetail Error Responses (Spring Boot 4 / RFC 9457)

```java
@Bean
public SecurityFilterChain filterChain(HttpSecurity http) throws Exception {
    http
        .exceptionHandling(exceptions -> exceptions
            .authenticationEntryPoint(new HttpStatusEntryPoint(HttpStatus.UNAUTHORIZED))
        );
    return http.build();
}
```

Configure `spring.mvc.problemdetails.enabled=true` in `application.properties` for RFC 9457 `ProblemDetail` responses.

## Request Caching

The `RequestCache` saves an unauthenticated request so it can be replayed after login.

### Disable Request Caching

```java
@Bean
SecurityFilterChain filterChain(HttpSecurity http) throws Exception {
    http
        .requestCache(cache -> cache.requestCache(new NullRequestCache()))
        .authorizeHttpRequests(auth -> auth.anyRequest().authenticated())
        .formLogin(Customizer.withDefaults());
    return http.build();
}
```

### Custom RequestCache

```java
HttpSessionRequestCache requestCache = new HttpSessionRequestCache();
requestCache.setMatchingRequestParameterName("continue");  // Only save if "continue" param present
http.requestCache(cache -> cache.requestCache(requestCache));
```

## Configuration Properties

```properties
# Spring Security
spring.security.user.name=admin          # Default user (when no UserDetailsService)
spring.security.user.password=secret     # Default password
spring.security.user.roles=ADMIN         # Default roles

# Security headers
spring.security.filter.order=100         # Filter chain order

# OAuth2 Client
spring.security.oauth2.client.registration.my-client.client-id=xxx
spring.security.oauth2.client.registration.my-client.client-secret=yyy
spring.security.oauth2.client.registration.my-client.provider=github

# OAuth2 Resource Server
spring.security.oauth2.resourceserver.jwt.issuer-uri=https://example.com
```

## Logging

Enable DEBUG/TRACE logging to diagnose security issues:

```properties
logging.level.org.springframework.security=TRACE
```

You will see every filter executed, along with specific reasons for rejections:

```
2023-06-14T09:44:25.814-03:00 DEBUG ... CsrfFilter         : Invalid CSRF token found for http://localhost:8080/hello
2023-06-14T09:44:25.814-03:00 DEBUG ... AccessDeniedHandlerImpl : Responding with 403 status code
```
