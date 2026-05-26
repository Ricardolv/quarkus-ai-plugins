# Production Deployment Reference

Reference: Spring Boot 4.0.6 — Production, Actuator, Observability
Source: https://docs.spring.io/spring-boot/reference/actuator/index.html
Source: https://docs.spring.io/spring-boot/reference/deployment/index.html

## Application Profiles

### Profile Configuration

```yaml
# application.yml (shared defaults)
spring:
  application:
    name: myapp
  datasource:
    hikari:
      maximum-pool-size: 10

server:
  port: 8080

---
# application-dev.yml
spring:
  datasource:
    url: jdbc:postgresql://localhost:5432/myapp_dev
  jpa:
    show-sql: true
    hibernate:
      ddl-auto: update

---
# application-prod.yml
spring:
  datasource:
    url: ${DATABASE_URL}
    hikari:
      maximum-pool-size: 30
  jpa:
    hibernate:
      ddl-auto: validate
```

### Activating Profiles

```properties
# application.properties
spring.profiles.active=${SPRING_PROFILES_ACTIVE:dev}
```

```bash
java -jar app.jar --spring.profiles.active=prod
```

### Multi-Document YAML (as shown above)

Use `---` to separate profile-specific sections.

## Externalized Configuration

### Order of Precedence

1. Devtools global settings
2. `@TestPropertySource` annotations
3. `@SpringBootTest` properties
4. Command line arguments (`--key=value`)
5. `SPRING_APPLICATION_JSON` environment variable
6. `ServletConfig` init parameters
7. `ServletContext` init parameters
8. JNDI attributes
9. System properties (`-Dkey=value`)
10. OS environment variables
11. `application-{profile}.properties` / `.yml`
12. `application.properties` / `.yml`
13. `@PropertySource` annotations
14. Defaults (Spring Boot)

### Type-Safe Configuration

```java
@ConfigurationProperties("app")
public class ApplicationProperties {
    private String name;
    private String environment;
    private DataSourceConfig datasource = new DataSourceConfig();
    private CorsConfig cors = new CorsConfig();

    // getters & setters

    public static class DataSourceConfig {
        private String url;
        private String username;
        private String password;
        // getters & setters
    }

    public static class CorsConfig {
        private List<String> allowedOrigins = List.of("*");
        // getters & setters
    }
}
```

```java
@SpringBootApplication
@ConfigurationPropertiesScan
public class Application { }
```

```yaml
app:
  name: myapp
  environment: ${ENV:dev}
  datasource:
    url: ${DATABASE_URL}
  cors:
    allowed-origins: https://myapp.com
```

## Actuator Endpoints

### Dependencies

```groovy
implementation 'org.springframework.boot:spring-boot-starter-actuator'
```

### Enablement

```properties
# Enable all endpoints (over HTTP)
management.endpoints.web.exposure.include=health,info,metrics,prometheus,env,loggers,threaddump,heapdump

# Enable specific endpoints only
management.endpoints.web.exposure.include=health,info,metrics
management.endpoints.web.exposure.exclude=env,beans

# Enable JMX
management.endpoints.jmx.exposure.include=health,info
```

### Key Actuator Endpoints

| Endpoint | Path | Description |
|---|---|---|
| Health | `/actuator/health` | Application health status |
| Info | `/actuator/info` | Custom application info |
| Metrics | `/actuator/metrics` | Micrometer metrics |
| Prometheus | `/actuator/prometheus` | Prometheus-scraped metrics |
| Env | `/actuator/env` | Environment properties |
| Configprops | `/actuator/configprops` | @ConfigurationProperties |
| Loggers | `/actuator/loggers` | Logger levels (GET/POST) |
| Threaddump | `/actuator/threaddump` | Thread dump |
| Heapdump | `/actuator/heapdump` | Heap dump (GET — large response) |
| Mappings | `/actuator/mappings` | Request mappings |
| Shutdown | `/actuator/shutdown` | Graceful shutdown (POST, disabled by default) |

### Customizing /health

```properties
management.endpoint.health.show-details=when-authorized
management.endpoint.health.show-components=when-authorized
management.endpoint.health.roles=ADMIN

# Always show details
management.endpoint.health.show-details=always
```

### Custom Health Indicator

```java
@Component
public class DatabaseHealthIndicator implements HealthIndicator {

    private final DataSource dataSource;

    public DatabaseHealthIndicator(DataSource dataSource) {
        this.dataSource = dataSource;
    }

    @Override
    public Health health() {
        try (var conn = dataSource.getConnection()) {
            if (conn.isValid(1000)) {
                return Health.up().build();
            }
            return Health.down()
                    .withDetail("reason", "Connection validation failed")
                    .build();
        } catch (Exception e) {
            return Health.down(e).build();
        }
    }
}
```

### Custom Info Endpoint

```properties
info.app.name=@project.name@
info.app.version=@project.version@
info.java.version=@java.version@
```

Maven/Gradle resource filtering must be enabled for `@...@` placeholders.

## SSL/TLS Configuration

```properties
server.ssl.enabled=true
server.ssl.key-store=file:/etc/secrets/keystore.p12
server.ssl.key-store-type=PKCS12
server.ssl.key-store-password=${KEYSTORE_PASSWORD}
server.ssl.key-alias=myapp
server.ssl.enabled-protocols=TLSv1.3,TLSv1.2
server.ssl.ciphers=TLS_AES_256_GCM_SHA384,TLS_AES_128_GCM_SHA256
```

### HTTP/2

```properties
server.http2.enabled=true
```

### Redirect HTTP to HTTPS

```java
@Configuration
public class RedirectToHttpsConfig {

    @Bean
    TomcatServletWebServerFactory tomcatRedirect() {
        var factory = new TomcatServletWebServerFactory() {
            @Override
            protected void postProcessContext(Context context) {
                var securityConstraint = new SecurityConstraint();
                securityConstraint.setUserConstraint("CONFIDENTIAL");
                var collection = new SecurityCollection();
                collection.addPattern("/*");
                securityConstraint.addCollection(collection);
                context.addConstraint(securityConstraint);
            }
        };
        factory.addAdditionalTomcatConnectors(createHttpConnector());
        return factory;
    }

    private Connector createHttpConnector() {
        var connector = new Connector(TomcatServletWebServerFactory.DEFAULT_PROTOCOL);
        connector.setScheme("http");
        connector.setPort(8080);
        connector.setSecure(false);
        connector.setRedirectPort(8443);
        return connector;
    }
}
```

## Docker Configuration

### Dockerfile

```dockerfile
FROM eclipse-temurin:25-jre-alpine

RUN addgroup -S appgroup && adduser -S appuser -G appgroup

WORKDIR /app
COPY build/libs/*.jar app.jar

RUN chown -R appuser:appgroup /app
USER appuser

EXPOSE 8080

ENV JAVA_OPTS="-Xms512m -Xmx1024m -XX:+UseZGC"
ENV SPRING_PROFILES_ACTIVE=prod

ENTRYPOINT ["sh", "-c", "java $JAVA_OPTS -jar app.jar"]
```

### Buildpacks (Spring Boot Maven/Gradle plugin)

```bash
# Maven
./mvnw spring-boot:build-image -Dspring-boot.build-image.imageName=myapp:latest

# Gradle
./gradlew bootBuildImage --imageName=myapp:latest
```

### Docker Compose

```yaml
version: '3.8'
services:
  app:
    build: .
    ports:
      - "8080:8080"
    environment:
      - SPRING_PROFILES_ACTIVE=prod
      - DATABASE_URL=jdbc:postgresql://db:5432/myapp
      - REDIS_HOST=redis
    depends_on:
      db:
        condition: service_healthy
      redis:
        condition: service_started

  db:
    image: postgres:16-alpine
    environment:
      POSTGRES_DB: myapp
      POSTGRES_USER: ${DB_USER}
      POSTGRES_PASSWORD: ${DB_PASSWORD}
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U ${DB_USER} -d myapp"]
      interval: 5s
      timeout: 5s
      retries: 5
    volumes:
      - postgres_data:/var/lib/postgresql/data

  redis:
    image: redis:7-alpine
    ports:
      - "6379:6379"

volumes:
  postgres_data:
```

## Kubernetes Deployment

### Deployment Manifest

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: myapp
  labels:
    app: myapp
spec:
  replicas: 3
  selector:
    matchLabels:
      app: myapp
  template:
    metadata:
      labels:
        app: myapp
    spec:
      containers:
        - name: myapp
          image: myapp:latest
          ports:
            - containerPort: 8080
          env:
            - name: SPRING_PROFILES_ACTIVE
              value: "prod"
            - name: DATABASE_URL
              valueFrom:
                secretKeyRef:
                  name: db-secret
                  key: url
          livenessProbe:
            httpGet:
              path: /actuator/health/liveness
              port: 8080
            initialDelaySeconds: 30
            periodSeconds: 10
          readinessProbe:
            httpGet:
              path: /actuator/health/readiness
              port: 8080
            initialDelaySeconds: 20
            periodSeconds: 5
          resources:
            requests:
              memory: "512Mi"
              cpu: "500m"
            limits:
              memory: "1Gi"
              cpu: "1000m"
---
apiVersion: v1
kind: Service
metadata:
  name: myapp-service
spec:
  selector:
    app: myapp
  ports:
    - port: 80
      targetPort: 8080
  type: ClusterIP
```

### Liveness and Readiness Probes

Spring Boot provides dedicated health groups:

```properties
management.endpoint.health.group.liveness.include=ping
management.endpoint.health.group.readiness.include=ping,db
```

These are available at `/actuator/health/liveness` and `/actuator/health/readiness`.

## Observability with Micrometer

### Dependencies

```groovy
implementation 'io.micrometer:micrometer-registry-prometheus'
```

### Configuration

```properties
management.endpoints.web.exposure.include=health,metrics,prometheus
management.metrics.export.prometheus.enabled=true
management.metrics.tags.application=${spring.application.name}
```

### Common Tags

```properties
management.observations.key-values.region=${CLOUD_REGION:us-east-1}
management.observations.key-values.stack=production
```

### Micrometer Metrics Categories

| Category | Example Metrics |
|---|---|
| JVM | `jvm.memory.*`, `jvm.gc.*`, `jvm.threads.*` |
| System | `system.cpu.*`, `system.load.average.*` |
| Application | `http.server.requests.*`, `spring.*` |
| Database | `hikaricp.connections.*`, `jdbc.connections.*` |
| Cache | `cache.*` (Redis, Caffeine) |
| Custom | Annotated methods with `@Timed` |

### Custom Metrics

```java
@Component
public class OrderMetrics {

    private final Counter orderCreated;
    private final Timer orderProcessing;
    private final DistributionSummary orderValue;

    public OrderMetrics(MeterRegistry registry) {
        this.orderCreated = Counter.builder("orders.created")
                .description("Total orders created")
                .register(registry);
        this.orderProcessing = Timer.builder("orders.processing")
                .description("Order processing time")
                .publishPercentiles(0.5, 0.95, 0.99)
                .register(registry);
        this.orderValue = DistributionSummary.builder("orders.value")
                .description("Order value distribution")
                .baseUnit("USD")
                .register(registry);
    }

    public void recordOrder(Order order) {
        orderCreated.increment();
        orderValue.record(order.getTotal().doubleValue());
    }
}
```

## Prometheus and Monitoring

### Prometheus Scrape Config

```yaml
# prometheus.yml
scrape_configs:
  - job_name: 'myapp'
    scrape_interval: 15s
    metrics_path: '/actuator/prometheus'
    static_configs:
      - targets: ['localhost:8080']
```

### Grafana Dashboards

Import these community dashboards:
- **Spring Boot Statistics** (ID: 6756)
- **JVM Micrometer** (ID: 4701)
- **HikariCP** (ID: 6090)

## Logging

### Logback Configuration

```yaml
# application-prod.yml
logging:
  level:
    root: INFO
    com.example: INFO
    org.springframework: WARN
    org.hibernate: WARN
    org.hibernate.SQL: WARN  # don't log queries in prod
  pattern:
    console: "%d{yyyy-MM-dd HH:mm:ss.SSS} [%thread] %-5level %logger{36} - %msg%n"
    file: "%d{yyyy-MM-dd HH:mm:ss.SSS} [%thread] %-5level %logger{36} - %msg%n"
  file:
    name: /var/log/myapp/application.log
    max-size: 100MB
    max-history: 30
```

### Structured Logging (JSON)

```xml
<!-- logback-spring.xml -->
<configuration>
    <appender name="JSON" class="ch.qos.logback.core.ConsoleAppender">
        <encoder class="net.logstash.logback.encoder.LogstashEncoder"/>
    </appender>

    <root level="INFO">
        <appender-ref ref="JSON"/>
    </root>
</configuration>
```

```groovy
implementation 'net.logstash.logback:logstash-logback-encoder:7.4'
```

### MDC (Mapped Diagnostic Context)

```java
@Component
public class MdcFilter implements Filter {

    @Override
    public void doFilter(ServletRequest request, ServletResponse response, FilterChain chain)
            throws IOException, ServletException {
        try {
            MDC.put("requestId", UUID.randomUUID().toString());
            MDC.put("user", SecurityContextHolder.getContext().getAuthentication().getName());
            chain.doFilter(request, response);
        } finally {
            MDC.clear();
        }
    }
}
```

## Graceful Shutdown

```properties
server.shutdown=graceful
spring.lifecycle.timeout-per-shutdown-phase=30s
```

```java
@Component
public class GracefulShutdownHandler {

    @EventListener
    public void onShutdown(ContextClosedEvent event) {
        // close resources, drain queues, etc.
        log.info("Application shutting down gracefully...");
    }
}
```

## Production Checklist

### Configuration

- [ ] `spring.profiles.active` set to `prod`
- [ ] `spring.jpa.hibernate.ddl-auto=validate`
- [ ] All secrets externalized (environment variables / vault)
- [ ] Logging level set to WARN for frameworks
- [ ] Graceful shutdown enabled
- [ ] Connection pool sized appropriately
- [ ] Thread pool sized appropriately

### Security

- [ ] Actuator endpoints secured (not public)
- [ ] TLS enabled
- [ ] CSRF configured correctly
- [ ] CORS restricted to known origins
- [ ] Default credentials changed
- [ ] Security headers configured

### Observability

- [ ] Health endpoints configured (liveness + readiness)
- [ ] Prometheus metrics exposed
- [ ] Metrics exported to monitoring system
- [ ] Log aggregation configured
- [ ] Alerts defined for key metrics

### Infrastructure

- [ ] Resource limits set (CPU, memory)
- [ ] Liveness/readiness probes configured
- [ ] Database backups configured
- [ ] Reverse proxy / load balancer configured
- [ ] CI/CD pipeline automated
