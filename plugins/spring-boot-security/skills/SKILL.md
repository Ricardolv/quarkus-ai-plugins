---
name: spring-boot-security
description: Expert guidance for securing Spring Boot 4 applications with Spring Security 7.0. Use when implementing SecurityFilterChain with HttpSecurity; configuring form login, HTTP Basic, or OAuth2 authentication; setting up method security with @PreAuthorize/@PostAuthorize/@Secured; protecting against CSRF, CORS, clickjacking, and session fixation; implementing OAuth2 Resource Server with JWT or opaque tokens; configuring OAuth2 Client for login and authorized clients; setting up Spring Authorization Server; securing reactive WebFlux applications; testing security with MockMvc/WebTestClient security annotations; or handling authentication/authorization events and observability. Follows Spring Security 7.0 conventions.
---

# Spring Boot Security

## Overview

Expert guidance for securing **Spring Boot 4** applications with **Spring Security 7.0.5**. Spring Security is the de-facto standard for authentication, authorization, and exploit protection in the Spring ecosystem, supporting both Servlet (imperative) and WebFlux (reactive) applications.

**Key Capabilities:**
- `SecurityFilterChain` and `HttpSecurity` DSL for declarative security configuration
- Authentication architecture (`SecurityContextHolder`, `AuthenticationManager`, `AuthenticationProvider`)
- Form login, HTTP Basic, Digest, Remember-Me, X.509, and anonymous authentication
- Passkeys (WebAuthn/FIDO2) support
- Password storage with `PasswordEncoder` (bcrypt, scrypt, argon2)
- Method security (`@PreAuthorize`, `@PostAuthorize`, `@Secured`, `@RolesAllowed`, `@PreFilter`, `@PostFilter`)
- Request-based authorization with `RequestMatcher` patterns
- OAuth2 Client (login, authorized client, authorization grants)
- OAuth2 Resource Server (JWT, opaque tokens, DPoP, multitenancy)
- OAuth2 Authorization Server
- OpenID Connect 1.0 (OIDC) logout and RP-Initiated Logout
- SAML 2.0 Service Provider login and logout
- CSRF, CORS, security headers, HTTP firewall
- Reactive (WebFlux) security with `SecurityWebFilterChain`
- Testing with MockMvc/WebTestClient security annotations
- Observability with Micrometer, Spring Security events and logging

## When to Use

**Setup & Configuration:**
- "Secure a Spring Boot 4 application with Spring Security"
- "Create a SecurityFilterChain bean for HTTP security"
- "Configure multiple SecurityFilterChain instances for different URL patterns"
- "Set up CORS and CSRF protection"

**Authentication:**
- "Implement form login or HTTP Basic authentication"
- "Configure a custom UserDetailsService for database-backed authentication"
- "Store passwords with bcrypt/argon2 PasswordEncoder"
- "Add remember-me authentication"
- "Implement passkey (WebAuthn) login"
- "Set up OAuth2 login with Google/GitHub"
- "Configure SAML 2.0 Service Provider login"

**Authorization:**
- "Secure endpoints by role with authorizeHttpRequests"
- "Implement method-level security with @PreAuthorize"
- "Use @PostAuthorize to verify access after method execution"
- "Configure domain object security with ACLs"
- "Set up path-based authorization with RequestMatcher"

**OAuth2 & OIDC:**
- "Configure OAuth2 Resource Server to validate JWTs"
- "Set up OAuth2 Client for the authorization code flow"
- "Implement OAuth2 resource server with opaque token introspection"
- "Configure Spring Authorization Server"
- "Build a multi-tenant OAuth2 resource server"

**Protection Against Exploits:**
- "Prevent CSRF attacks on state-changing endpoints"
- "Configure security HTTP response headers"
- "Restrict HTTP methods on allowed endpoints"
- "Use HttpFirewall for request normalization"

**Reactive Security:**
- "Secure a WebFlux application with Spring Security"
- "Configure reactive OAuth2 resource server"
- "Test security with WebTestClient"

**Testing:**
- "Test secured endpoints with MockMvc security annotations"
- "Write method security tests with @WithMockUser"
- "Mock OAuth2 authentication in integration tests"
- "Test CSRF protection behavior"

## Getting Started

```xml
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-security</artifactId>
</dependency>
```

```java
@Configuration
@EnableWebSecurity
public class SecurityConfig {

    @Bean
    public SecurityFilterChain filterChain(HttpSecurity http) throws Exception {
        http
            .authorizeHttpRequests(authorize -> authorize
                .requestMatchers("/", "/home", "/login", "/register").permitAll()
                .requestMatchers("/admin/**").hasRole("ADMIN")
                .anyRequest().authenticated()
            )
            .formLogin(Customizer.withDefaults())
            .logout(Customizer.withDefaults());
        return http.build();
    }

    @Bean
    public UserDetailsService users() {
        UserDetails user = User.withDefaultPasswordEncoder()
            .username("user")
            .password("password")
            .roles("USER")
            .build();
        return new InMemoryUserDetailsManager(user);
    }
}
```

## References

This skill bundles the following reference files:

- **[getting-started.md](./references/getting-started.md)** — Project setup, SecurityFilterChain architecture, HttpSecurity DSL, multiple security filter chains, custom filters, exception handling, request caching, logging
- **[authentication.md](./references/authentication.md)** — Authentication architecture, SecurityContextHolder, AuthenticationManager, AuthenticationProvider, UserDetailsService, PasswordEncoder, form login, HTTP Basic, remember-me, session management, passkeys, logout, authentication events
- **[authorization.md](./references/authorization.md)** — Request-based authorization, SecurityFilterChain patterns, method security (@PreAuthorize, @PostAuthorize, @Secured, @RolesAllowed), CORS, CSRF, security headers, HTTP firewall, authorization events
- **[oauth2-oidc.md](./references/oauth2-oidc.md)** — OAuth2 Client (login, authorization grants, authorized clients), OAuth2 Resource Server (JWT, opaque tokens, DPoP, multitenancy), OAuth2 Authorization Server, OIDC logout, SAML 2.0
- **[reactive-advanced.md](./references/reactive-advanced.md)** — Reactive WebFlux security, SecurityWebFilterChain, reactive authentication, reactive OAuth2, CSRF/headers in reactive, RSocket security, testing with WebTestClient, integration testing, GraalVM native image support

## Related Skills

- **spring-boot-expert** — General Spring Boot guidance including basic Spring Security setup
- **spring-boot-rest-expert** — REST API patterns (often paired with security)
