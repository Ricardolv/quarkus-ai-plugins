# OAuth2 & OpenID Connect

## Overview

Spring Security provides comprehensive OAuth2 and OpenID Connect support for:
- **OAuth2 Client** — Login with external providers (Google, GitHub, Okta, etc.) and access protected APIs
- **OAuth2 Resource Server** — Protect APIs with bearer tokens (JWT or opaque)
- **OAuth2 Authorization Server** — Issue tokens for your own OAuth2 ecosystem
- **SAML 2.0** — Service Provider integration for enterprise SSO

## Dependencies

```xml
<!-- OAuth2 Client (login, authorized client) -->
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-oauth2-client</artifactId>
</dependency>

<!-- OAuth2 Resource Server -->
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-oauth2-resource-server</artifactId>
</dependency>

<!-- Spring Authorization Server -->
<dependency>
    <groupId>org.springframework.security</groupId>
    <artifactId>spring-security-oauth2-authorization-server</artifactId>
</dependency>

<!-- SAML 2.0 Service Provider -->
<dependency>
    <groupId>org.springframework.security</groupId>
    <artifactId>spring-security-saml2-service-provider</artifactId>
</dependency>
```

## OAuth2 Client

### Login with External Provider

```properties
spring.security.oauth2.client.registration.github.client-id=your-client-id
spring.security.oauth2.client.registration.github.client-secret=your-client-secret
spring.security.oauth2.client.registration.github.scope=user:email,read:user

# Provider metadata (auto-configured for common providers)
spring.security.oauth2.client.provider.github.authorization-uri=https://github.com/login/oauth/authorize
spring.security.oauth2.client.provider.github.token-uri=https://github.com/login/oauth/access_token
spring.security.oauth2.client.provider.github.user-info-uri=https://api.github.com/user
spring.security.oauth2.client.provider.github.user-name-attribute=id
```

```java
@Configuration
@EnableWebSecurity
public class OAuth2LoginConfig {

    @Bean
    public SecurityFilterChain filterChain(HttpSecurity http) throws Exception {
        http
            .oauth2Login(Customizer.withDefaults())
            .authorizeHttpRequests(auth -> auth
                .anyRequest().authenticated()
            );
        return http.build();
    }
}
```

### Custom Login with Multiple Providers

```java
http
    .oauth2Login(oauth2 -> oauth2
        .loginPage("/oauth2/login")                // Custom page with provider links
        .defaultSuccessUrl("/dashboard", true)
        .failureUrl("/oauth2/login?error=true")
        .userInfoEndpoint(userInfo -> userInfo
            .userService(customOAuth2UserService)  // Custom OAuth2UserService
        )
    );
```

### Custom OAuth2UserService

```java
@Component
public class CustomOAuth2UserService extends DefaultOAuth2UserService {

    @Override
    public OAuth2User loadUser(OAuth2UserRequest userRequest) throws OAuth2AuthenticationException {
        OAuth2User oAuth2User = super.loadUser(userRequest);
        String registrationId = userRequest.getClientRegistration().getRegistrationId();

        // Map attributes based on provider
        Map<String, Object> attributes = oAuth2User.getAttributes();
        String email = switch (registrationId) {
            case "github" -> (String) attributes.get("email");
            case "google" -> (String) attributes.get("email");
            case "okta" -> (String) attributes.get("preferred_username");
            default -> throw new IllegalArgumentException("Unknown provider: " + registrationId);
        };

        // Lookup or create local user
        User user = userRepository.findByEmail(email)
            .orElseGet(() -> userRepository.save(new User(email)));

        return new DefaultOAuth2User(
            user.getAuthorities(),
            oAuth2User.getAttributes(),
            userRequest.getClientRegistration().getProviderDetails()
                .getUserInfoEndpoint().getUserNameAttributeName()
        );
    }
}
```

### OAuth2 Client for API Access (Authorized Client)

Access third-party APIs on behalf of the authenticated user:

```java
@Service
public class GitHubService {

    private final RestClient restClient;

    public GitHubService(RestClient.Builder builder,
                         OAuth2AuthorizedClientService authorizedClientService) {
        this.restClient = builder.build();
    }

    public String getRepositories(String username) {
        return restClient.get()
            .uri("https://api.github.com/users/{username}/repos", username)
            .attributes(oauth2AuthorizedClient(authorizedClientService, "github"))
            .retrieve()
            .body(String.class);
    }

    private Consumer<OAuth2AuthorizedClientProvider> oauth2AuthorizedClient(
            OAuth2AuthorizedClientService service, String registrationId) {
        // Uses ServletOAuth2AuthorizedClientExchangeFilterFunction
        return attrs -> {};
    }
}
```

Simpler with `ServletOAuth2AuthorizedClientExchangeFilterFunction`:

```java
@Bean
public RestClient restClient(OAuth2AuthorizedClientManager authorizedClientManager) {
    ServletOAuth2AuthorizedClientExchangeFilterFunction oauth2 =
        new ServletOAuth2AuthorizedClientExchangeFilterFunction(authorizedClientManager);
    oauth2.setDefaultOAuth2AuthorizedClient(true);  // Use default client
    return RestClient.builder()
        .apply(oauth2.oauth2Configuration())
        .build();
}
```

### Authorization Grants

| Grant Type | Use Case |
|------------|----------|
| `authorization_code` | Web app login (server-side) |
| `client_credentials` | Machine-to-machine (no user context) |
| `refresh_token` | Get new access token without re-authentication |
| `jwt-bearer` | Token exchange (token-to-token) |

```properties
# Client Credentials
spring.security.oauth2.client.registration.my-client.authorization-grant-type=client_credentials
spring.security.oauth2.client.registration.my-client.client-id=xxx
spring.security.oauth2.client.registration.my-client.client-secret=yyy
spring.security.oauth2.client.registration.my-client.provider=my-provider
```

### OIDC Logout (RP-Initiated)

```java
http
    .oauth2Login(oauth2 -> oauth2
        .oidcLogout(oidc -> oidc
            .logoutUri("https://idp.example.com/logout")
            .clientRegistrationId("okta")
            .backChannelLogout(logout -> logout
                .registeredLogoutTokenService(registeredLogoutTokenService)
            )
        )
    );
```

## OAuth2 Resource Server

### JWT Validation

The most common approach — validate JWT bearer tokens against a configured issuer.

```properties
spring.security.oauth2.resourceserver.jwt.issuer-uri=https://example.com/auth/realms/my-realm
```

```java
@Configuration
@EnableWebSecurity
public class ResourceServerConfig {

    @Bean
    public SecurityFilterChain filterChain(HttpSecurity http) throws Exception {
        http
            .authorizeHttpRequests(auth -> auth
                .requestMatchers("/api/public/**").permitAll()
                .requestMatchers("/api/admin/**").hasAuthority("SCOPE_admin")
                .anyRequest().authenticated()
            )
            .oauth2ResourceServer(oauth2 -> oauth2
                .jwt(jwt -> jwt
                    .jwtAuthenticationConverter(jwtAuthenticationConverter())
                )
            );
        return http.build();
    }

    private JwtAuthenticationConverter jwtAuthenticationConverter() {
        JwtGrantedAuthoritiesConverter grantedAuthorities = new JwtGrantedAuthoritiesConverter();
        grantedAuthorities.setAuthorityPrefix("SCOPE_");
        grantedAuthorities.setAuthoritiesClaimName("roles");  // Custom claim name

        JwtAuthenticationConverter converter = new JwtAuthenticationConverter();
        converter.setJwtGrantedAuthoritiesConverter(grantedAuthorities);
        return converter;
    }
}
```

### Custom JWT Validator

```java
@Bean
public JwtDecoder jwtDecoder() {
    NimbusJwtDecoder decoder = NimbusJwtDecoder
        .withJwkSetUri("https://example.com/.well-known/jwks.json")
        .jwsAlgorithm(SignatureAlgorithm.RS256)
        .build();

    // Custom validators
    decoder.setJwtValidator(JwtValidators.createDefaultWithCustomValidators(
        new JwtClaimValidator<List<String>>("iss", iss -> iss.contains("example.com"))
    ));
    return decoder;
}
```

### Opaque Token Introspection

```properties
spring.security.oauth2.resourceserver.opaquetoken.introspection-uri=https://example.com/introspect
spring.security.oauth2.resourceserver.opaquetoken.client-id=resource-server
spring.security.oauth2.resourceserver.opaquetoken.client-secret=secret
```

```java
http
    .oauth2ResourceServer(oauth2 -> oauth2
        .opaqueToken(opaque -> opaque
            .introspector(new NimbusOpaqueTokenIntrospector(
                "https://example.com/introspect",
                "resource-server",
                "secret"
            ))
        )
    );
```

### DPoP (Demonstration of Proof-of-Possession)

```java
http
    .oauth2ResourceServer(oauth2 -> oauth2
        .bearerTokenResolver(new DefaultBearerTokenResolver())
        .dpop(Customizer.withDefaults())
    );
```

### Multi-Tenant Resource Server

```java
@Component
public class MultiTenantJwtDecoder implements JwtDecoder {

    private final Map<String, JwtDecoder> decoders = new ConcurrentHashMap<>();

    @Override
    public Jwt decode(String token) throws JwtException {
        String issuer = extractIssuer(token);
        JwtDecoder decoder = decoders.computeIfAbsent(issuer, this::createDecoder);
        return decoder.decode(token);
    }

    private String extractIssuer(String token) {
        String payload = token.split("\\.")[1];
        byte[] decoded = Base64.getUrlDecoder().decode(payload);
        // Parse JSON and extract "iss" claim
        return "https://tenant1.example.com";
    }

    private JwtDecoder createDecoder(String issuer) {
        return NimbusJwtDecoder.withIssuerLocation(issuer).build();
    }
}
```

### @EnableWebSecurity for Resource Server

```java
@Configuration
@EnableWebSecurity
@EnableMethodSecurity
public class ResourceServerConfig {

    @Bean
    public SecurityFilterChain filterChain(HttpSecurity http) throws Exception {
        http
            .authorizeHttpRequests(auth -> auth
                .anyRequest().authenticated()
            )
            .oauth2ResourceServer(oauth2 -> oauth2.jwt(Customizer.withDefaults()));
        return http.build();
    }
}
```

### Extracting Claims in Controllers

```java
@RestController
@RequestMapping("/api")
public class SecuredController {

    @GetMapping("/userinfo")
    public Map<String, Object> userInfo(@AuthenticationPrincipal Jwt jwt) {
        return Map.of(
            "sub", jwt.getSubject(),
            "issuer", jwt.getIssuer().toString(),
            "scopes", jwt.getClaimAsStringList("scope")
        );
    }

    @GetMapping("/me")
    public String currentUser(@AuthenticationPrincipal JwtAuthenticationToken token) {
        return token.getName();  // Extracted from "sub" claim
    }
}
```

## OAuth2 Authorization Server

Spring Authorization Server provides a complete OAuth2.1 / OIDC 1.0 authorization server.

### Basic Setup

```java
@Configuration
@EnableAuthorizationServer
public class AuthorizationServerConfig {

    @Bean
    public RegisteredClientRepository registeredClientRepository() {
        RegisteredClient client = RegisteredClient.withId(UUID.randomUUID().toString())
            .clientId("messaging-client")
            .clientSecret("{bcrypt}$2a$10$...")
            .clientAuthenticationMethod(ClientAuthenticationMethod.CLIENT_SECRET_BASIC)
            .authorizationGrantType(AuthorizationGrantType.AUTHORIZATION_CODE)
            .authorizationGrantType(AuthorizationGrantType.REFRESH_TOKEN)
            .authorizationGrantType(AuthorizationGrantType.CLIENT_CREDENTIALS)
            .redirectUri("http://localhost:8080/login/oauth2/code/messaging-client")
            .scope("openid", "profile", "message.read", "message.write")
            .clientSettings(ClientSettings.builder()
                .requireAuthorizationConsent(true)
                .build())
            .build();

        return new InMemoryRegisteredClientRepository(client);
    }

    @Bean
    public OAuth2AuthorizationService authorizationService() {
        return new InMemoryOAuth2AuthorizationService();
    }

    @Bean
    public OAuth2AuthorizationConsentService authorizationConsentService() {
        return new InMemoryOAuth2AuthorizationConsentService();
    }
}
```

### Protocol Endpoints

| Endpoint | Default Path | Description |
|----------|-------------|-------------|
| Authorization | `/oauth2/authorize` | Auth code / implicit grant request |
| Token | `/oauth2/token` | Token exchange |
| Token Introspection | `/oauth2/introspect` | Introspect tokens (RFC 7662) |
| Token Revocation | `/oauth2/revoke` | Revoke tokens (RFC 7009) |
| JWK Set | `/oauth2/jwks` | Public keys for JWT validation |
| OIDC Discovery | `/.well-known/openid-configuration` | OIDC metadata |
| UserInfo | `/userinfo` | User claims (OIDC) |

### Authorization Server Security

```java
@Configuration
@Order(1)
public class AuthorizationServerSecurityConfig {

    @Bean
    @Order(1)
    public SecurityFilterChain authorizationServerSecurityFilterChain(
            HttpSecurity http) throws Exception {
        OAuth2AuthorizationServerConfiguration.applyDefaultSecurity(http);
        http
            .getConfigurer(OAuth2AuthorizationServerConfigurer.class)
            .oidc(Customizer.withDefaults());
        return http.build();
    }

    @Bean
    @Order(2)
    public SecurityFilterChain defaultSecurityFilterChain(HttpSecurity http) throws Exception {
        http
            .authorizeHttpRequests(auth -> auth.anyRequest().authenticated())
            .formLogin(Customizer.withDefaults());
        return http.build();
    }
}
```

## SAML 2.0

### Service Provider Configuration

```properties
# Identity Provider metadata
spring.security.saml2.relyingparty.registration.my-saml-idp.asserting-party.metadata-uri=https://idp.example.com/metadata.xml

# SP private key (for signing)
spring.security.saml2.relyingparty.registration.my-saml-idp.entity-id=https://sp.example.com/saml2/service-provider-metadata/my-saml-idp
spring.security.saml2.relyingparty.registration.my-saml-idp.signing.credentials[0].certificate-location=classpath:sp.crt
spring.security.saml2.relyingparty.registration.my-saml-idp.signing.credentials[0].private-key-location=classpath:sp.key
```

### SAML Login

```java
http
    .saml2Login(saml2 -> saml2
        .loginProcessingUrl("/login/saml2/sso/{registrationId}")
        .defaultSuccessUrl("/dashboard", true)
    );
```

### SAML Logout

```java
http
    .saml2Logout(saml2 -> saml2
        .logoutUrl("/logout/saml2/slo/{registrationId}")
        .logoutRequest(logoutRequest -> logoutRequest
            .destination("https://idp.example.com/saml2/slo")
        )
        .logoutResponse(logoutResponse -> logoutResponse
            .destination("/saml2/logout-response/{registrationId}")
        )
    );
```
