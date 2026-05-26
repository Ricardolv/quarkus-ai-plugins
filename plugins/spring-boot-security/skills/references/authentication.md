# Authentication

## Overview

Spring Security's authentication architecture is based on a chain of responsibility: `AuthenticationFilter` → `AuthenticationManager` → `AuthenticationProvider` → `UserDetailsService` / `UserDetailsPasswordService`.

## Authentication Architecture

### Core Components

```
Request → AuthenticationFilter
            ↓ creates unauthenticated Authentication token
         AuthenticationManager
            ↓ delegates to
         AuthenticationProvider
            ↓ loads user from
         UserDetailsService
            ↓ validates password via
         PasswordEncoder
            ↓ returns authenticated Authentication
         SecurityContextHolder.getContext().setAuthentication(auth)
```

### SecurityContextHolder

Stores the `SecurityContext` for the current thread (and potentially child threads).

```java
// Default: MODE_THREADLOCAL
SecurityContext context = SecurityContextHolder.getContext();
Authentication auth = context.getAuthentication();
String username = auth.getName();
Collection<? extends GrantedAuthority> authorities = auth.getAuthorities();

// For reactive/webflux applications, use ReactiveSecurityContextHolder
Mono<String> username = ReactiveSecurityContextHolder.getContext()
    .map(ctx -> ctx.getAuthentication().getName());
```

**Modes:** `MODE_THREADLOCAL` (default), `MODE_INHERITABLETHREADLOCAL` (propagates to child threads), or `MODE_GLOBAL` (shared across entire application).

In Spring Boot, set via:
```properties
spring.security.strategy=MODE_INHERITABLETHREADLOCAL
```

### AuthenticationManager

The main strategy interface. Default implementation is `ProviderManager`.

```java
@Bean
public AuthenticationManager authenticationManager(
        AuthenticationConfiguration authConfig) throws Exception {
    return authConfig.getAuthenticationManager();
}
```

### AuthenticationProvider

Each `ProviderManager` may have multiple `AuthenticationProvider` instances. The first one that supports the authentication token is used.

```java
@Component
public class CustomAuthenticationProvider implements AuthenticationProvider {

    private final UserDetailsService userDetailsService;
    private final PasswordEncoder passwordEncoder;

    @Override
    public Authentication authenticate(Authentication authentication)
            throws AuthenticationException {
        String username = authentication.getName();
        String password = authentication.getCredentials().toString();

        UserDetails user = userDetailsService.loadUserByUsername(username);

        if (!passwordEncoder.matches(password, user.getPassword())) {
            throw new BadCredentialsException("Bad credentials");
        }

        return new UsernamePasswordAuthenticationToken(
            user, password, user.getAuthorities());
    }

    @Override
    public boolean supports(Class<?> authentication) {
        return UsernamePasswordAuthenticationToken.class.isAssignableFrom(authentication);
    }
}
```

Register it:

```java
@Bean
public AuthenticationManager authenticationManager(
        List<AuthenticationProvider> providers) {
    return new ProviderManager(providers);
}
```

### Multiple AuthenticationProviders

```java
@Bean
public AuthenticationManager authenticationManager(HttpSecurity http) throws Exception {
    AuthenticationManagerBuilder builder =
        http.getSharedObject(AuthenticationManagerBuilder.class);
    builder.authenticationProvider(new CustomAuthenticationProvider());
    builder.authenticationProvider(new DaoAuthenticationProvider());
    return builder.build();
}
```

## Password Storage

### PasswordEncoder

Always use a strong, adaptive one-way hash function — never store plain text passwords.

| Encoder | Prefix | Strength | Recommended |
|---------|--------|----------|-------------|
| `BCryptPasswordEncoder` | `{bcrypt}` | 4-31 rounds (default 10) | Yes |
| `SCryptPasswordEncoder` | `{scrypt}` | CPU/memory hard | Yes |
| `Argon2PasswordEncoder` | `{argon2}` | Memory/CPU/parallelism hard | Yes (strongest) |
| `Pbkdf2PasswordEncoder` | `{pbkdf2}` | HMAC-SHA256/512 | Yes |
| `DelegatingPasswordEncoder` | configurable | Delegates by prefix | **Default** |

### DelegatingPasswordEncoder (Default)

The default in Spring Security 7.0 encodes all passwords with a prefix that identifies the encoder:

```java
@Bean
public PasswordEncoder passwordEncoder() {
    return PasswordEncoderFactories.createDelegatingPasswordEncoder();
}
// Encoded: {bcrypt}$2a$10$..., {scrypt}$e0801$..., {argon2}$argon2id$v=19$...
```

This allows password migration — new passwords use the latest algorithm while old ones validate against their original encoder.

### Explicit BCrypt

```java
@Bean
public PasswordEncoder passwordEncoder() {
    return new BCryptPasswordEncoder(12);  // strength 12 rounds
}
```

### PasswordEncoder in UserDetailsService

```java
@Service
public class UserService implements UserDetailsService {

    private final UserRepository userRepository;
    private final PasswordEncoder passwordEncoder;

    public User registerUser(String username, String rawPassword) {
        User user = new User();
        user.setUsername(username);
        user.setPassword(passwordEncoder.encode(rawPassword));
        return userRepository.save(user);
    }

    @Override
    public UserDetails loadUserByUsername(String username) {
        return userRepository.findByUsername(username)
            .orElseThrow(() -> new UsernameNotFoundException("Not found"));
    }
}
```

## Form Login

### Default Configuration

```java
http
    .formLogin(Customizer.withDefaults());
```

Provides:
- A default login page at `/login` (GET)
- Login form submission to `/login` (POST) — processed by `UsernamePasswordAuthenticationFilter`
- Default success redirect to the saved request or the home page
- Default failure URL `/login?error`

### Custom Login Page

```java
http
    .formLogin(form -> form
        .loginPage("/custom-login")
        .loginProcessingUrl("/authenticate")
        .defaultSuccessUrl("/dashboard", true)  // always redirect here
        .failureUrl("/custom-login?error=true")
        .permitAll()
    );
```

Controller for custom login page:

```java
@Controller
public class LoginController {
    @GetMapping("/custom-login")
    public String login() {
        return "login";  // Thymeleaf/Servlet template
    }
}
```

### Custom Success/Failure Handlers

```java
http
    .formLogin(form -> form
        .successHandler((request, response, authentication) -> {
            // authentication.getName(), authentication.getAuthorities()
            response.sendRedirect("/dashboard");
        })
        .failureHandler((request, response, exception) -> {
            response.sendRedirect("/login?error=" + exception.getMessage());
        })
    );
```

## HTTP Basic

```java
http
    .httpBasic(Customizer.withDefaults());
// Sends 401 with WWW-Authenticate header; client sends Base64 credentials
```

## Remember-Me

### Token-Based Remember-Me

```java
http
    .rememberMe(remember -> remember
        .key("unique-and-secret-key")
        .tokenValiditySeconds(86400 * 14)  // 14 days
        .userDetailsService(userDetailsService)
    );
```

### Persistent Token Remember-Me (Database)

```java
@Bean
public PersistentTokenRepository tokenRepository(DataSource dataSource) {
    JdbcTokenRepositoryImpl repo = new JdbcTokenRepositoryImpl();
    repo.setDataSource(dataSource);
    repo.setCreateTableOnStartup(true);  // creates persistent_logins table
    return repo;
}

// In HttpSecurity:
http
    .rememberMe(remember -> remember
        .tokenRepository(persistentTokenRepository)
        .tokenValiditySeconds(86400 * 30)
    );
```

## Session Management

### Concurrent Session Control

```java
http
    .sessionManagement(session -> session
        .sessionCreationPolicy(SessionCreationPolicy.IF_REQUIRED)  // NEVER, STATELESS, ALWAYS, IF_REQUIRED
        .sessionFixation().migrateSession()  // newSession, none, changeSessionId, migrateSession
        .maximumSessions(1)                  // one session per user
        .maxSessionsPreventsLogin(false)     // true = block new login, false = expire old
        .expiredUrl("/login?expired")
    );
```

For stateless (JWT) APIs:

```java
http
    .sessionManagement(session -> session
        .sessionCreationPolicy(SessionCreationPolicy.STATELESS)
    );
```

### SessionCreationPolicy

| Policy | Behavior |
|--------|----------|
| `ALWAYS` | Create session if one doesn't exist |
| `IF_REQUIRED` | Create session only when needed (default with form login) |
| `NEVER` | Never create session; use existing if available |
| `STATELESS` | No session at all (JWT/OAuth2 APIs) |

## Passkeys (WebAuthn / FIDO2)

Spring Security 7.0 supports passkeys for passwordless authentication:

```java
http
    .passkey(passkey -> passkey
        .rpId("example.com")
        .rpName("Example App")
    );
```

Requires `@EnableWebSecurity` and the passkey module:

```xml
<dependency>
    <groupId>org.springframework.security</groupId>
    <artifactId>spring-security-web</artifactId>
</dependency>
```

## Logout

### Default

```java
http
    .logout(Customizer.withDefaults());
```

Provides:
- `/logout` (POST by default) — processed by `LogoutFilter`
- Invalidates session, clears SecurityContext, clears Remember-Me cookie
- Redirects to `/login?logout`

### Custom Logout

```java
http
    .logout(logout -> logout
        .logoutUrl("/perform-logout")
        .logoutSuccessUrl("/goodbye")
        .invalidateHttpSession(true)
        .deleteCookies("JSESSIONID", "REMEMBER_ME")
        .addLogoutHandler((request, response, authentication) -> {
            // Custom cleanup logic
        })
    );
```

### Logout via GET

Not recommended but possible:

```java
http
    .logout(logout -> logout
        .logoutRequestMatcher(new AntPathRequestMatcher("/logout", "GET"))
    );
```

## Anonymous Authentication

```java
http
    .anonymous(anonymous -> anonymous
        .key("anonymous-key")
        .principal("guest")
        .authorities("ROLE_ANONYMOUS")
    );
```

The `AnonymousAuthenticationFilter` is automatically added. Disable with:

```java
http.anonymous(AbstractHttpConfigurer::disable);
```

## Authentication Events

```java
@Component
public class AuthenticationEventListener {

    @EventListener
    public void onSuccess(AuthenticationSuccessEvent event) {
        Authentication auth = event.getAuthentication();
        System.out.println("Login: " + auth.getName());
    }

    @EventListener
    public void onFailure(AbstractAuthenticationFailureEvent event) {
        AuthenticationException ex = event.getException();
        System.out.println("Failed login: " + ex.getMessage());
    }

    @EventListener
    public void onLogout(SessionRegistryEvent event) {
        // Session expired / logged out
    }
}
```

Events fired: `AuthenticationSuccessEvent`, `AuthenticationFailureBadCredentialsEvent`, `AuthenticationFailureExpiredEvent`, `AuthenticationFailureLockedEvent`, `AuthenticationFailureDisabledEvent`, `AuthenticationFailureCredentialsExpiredEvent`, `AuthenticationFailureServiceExceptionEvent`, `AuthenticationFailureProviderNotFoundEvent`, `AuthenticationFailureProxyUntrustedEvent`, `InteractiveAuthenticationSuccessEvent`, `LogoutSuccessEvent`, `SessionDestroyedEvent`.

## Authentication Methods Quick Reference

| Method | Filter | Default URL | Use Case |
|--------|--------|-------------|----------|
| Form Login | `UsernamePasswordAuthenticationFilter` | `POST /login` | Browser-based apps |
| HTTP Basic | `BasicAuthenticationFilter` | All requests | REST APIs, CLIs |
| Remember-Me | `RememberMeAuthenticationFilter` | Cookie | Persistent sessions |
| X.509 | `X509AuthenticationFilter` | Certificate | PKI-based auth |
| Anonymous | `AnonymousAuthenticationFilter` | All requests | Guest access |
| Passkey | WebAuthn filter | Custom | Passwordless |
| OAuth2 Login | `OAuth2LoginAuthenticationFilter` | `/oauth2/authorization/{id}` | Social login |
| SAML2 Login | `Saml2WebSsoAuthenticationFilter` | `/login/saml2/sso/{id}` | Enterprise SSO |
