# Spring MVC Guide

Reference: Spring Boot 4.0.6 — Spring MVC Framework
Source: https://docs.spring.io/spring-boot/reference/web/servlet.html
Source: https://docs.spring.io/spring-framework/reference/web/webmvc.html

## DispatcherServlet

All incoming requests go through `DispatcherServlet` (front controller pattern):

```
Request → DispatcherServlet → HandlerMapping → Controller → ViewResolver (if needed) → Response
```

Spring Boot auto-configures `DispatcherServlet` and registers it at `/`.

## Auto-configuration

Spring Boot auto-configures Spring MVC with sensible defaults:

- `ContentNegotiatingViewResolver`
- `BeanNameViewResolver`
- Support for static resources (`/static`, `/public`, `/resources`, `/META-INF/resources`)
- `HttpMessageConverters` for JSON/XML
- `Validator` (Hibernate Validator if on classpath)
- `ConversionService`
- `WebBindingInitializer`
- `ConfigurableWebBindingInitializer`

### Controlling MVC Configuration

```java
@Configuration
@EnableWebMvc  // full control — disables Boot auto-config
public class WebConfig implements WebMvcConfigurer {
    // fine-grained overrides
}

// Without @EnableWebMvc — Boot auto-config + overrides
@Configuration
public class WebConfig implements WebMvcConfigurer {
    // partial overrides
}
```

**Prefer NOT using `@EnableWebMvc`** unless you need complete control; it disables Boot's auto-configuration.

## Interceptors

```java
@Configuration
public class WebConfig implements WebMvcConfigurer {

    @Override
    public void addInterceptors(InterceptorRegistry registry) {
        registry.addInterceptor(new RequestTimingInterceptor())
                .addPathPatterns("/api/**")
                .excludePathPatterns("/api/health");
    }
}

public class RequestTimingInterceptor implements HandlerInterceptor {

    private static final String START_TIME = "startTime";

    @Override
    public boolean preHandle(HttpServletRequest request,
                             HttpServletResponse response, Object handler) {
        request.setAttribute(START_TIME, System.currentTimeMillis());
        return true;
    }

    @Override
    public void postHandle(HttpServletRequest request,
                           HttpServletResponse response, Object handler,
                           ModelAndView modelAndView) {
        // called after handler but before view rendering
    }

    @Override
    public void afterCompletion(HttpServletRequest request,
                                HttpServletResponse response, Object handler,
                                Exception ex) {
        long start = (long) request.getAttribute(START_TIME);
        long duration = System.currentTimeMillis() - start;
        log.info("{} {} took {}ms", request.getMethod(),
                 request.getRequestURI(), duration);
    }
}
```

## Static Resources

```properties
# Custom static resource location
spring.web.resources.static-locations=classpath:/static/,file:/opt/assets/
```

```java
@Configuration
public class WebConfig implements WebMvcConfigurer {

    @Override
    public void addResourceHandlers(ResourceHandlerRegistry registry) {
        registry.addResourceHandler("/uploads/**")
                .addResourceLocations("file:/opt/uploads/")
                .setCachePeriod(3600);
    }
}
```

## Path Matching

Spring Boot 4 uses `PathPatternParser` by default (instead of `AntPathMatcher`).

```properties
# Switch to legacy AntPathMatcher (if needed)
spring.mvc.pathmatch.matching-strategy=ant-path-matcher
```

### Path Patterns

| Pattern | Matches |
|---|---|
| `/api/users` | Exact |
| `/api/users/*` | One level |
| `/api/users/**` | Multiple levels |
| `/api/users/{id}` | Path variable |
| `/api/users/{id:[0-9]+}` | Path variable with regex |
| `/api/**/*.json` | Nested `.json` files |

## View Controllers (No-Logic Redirects)

```java
@Configuration
public class WebConfig implements WebMvcConfigurer {

    @Override
    public void addViewControllers(ViewControllerRegistry registry) {
        registry.addRedirectViewController("/", "/api/v1/users");
        registry.addViewController("/login").setViewName("login");
    }
}
```

## Async Requests

Spring MVC supports async request processing:

```java
@GetMapping("/async")
public DeferredResult<String> asyncProcess() {
    DeferredResult<String> result = new DeferredResult<>(5000L); // timeout
    result.onTimeout(() -> result.setErrorResult("timeout"));

    taskExecutor.execute(() -> {
        String output = performLongTask();
        result.setResult(output);
    });

    return result;
}

// Or use Callable:
@GetMapping("/callable")
public Callable<String> callableProcess() {
    return () -> {
        Thread.sleep(1000);
        return "done";
    };
}
```

### Configuring Async Support

```properties
spring.mvc.async.request-timeout=5000
```

## HTTP Message Converters

```java
@Configuration
public class WebConfig implements WebMvcConfigurer {

    @Override
    public void extendMessageConverters(List<HttpMessageConverter<?>> converters) {
        converters.add(new MyCustomConverter());
    }
}

// Or just add a bean:
@Bean
public MappingJackson2HttpMessageConverter mappingJackson2HttpMessageConverter(
        ObjectMapper objectMapper) {
    return new MappingJackson2HttpMessageConverter(objectMapper);
}
```

## Formatters

```java
@Configuration
public class WebConfig implements WebMvcConfigurer {

    @Override
    public void addFormatters(FormatterRegistry registry) {
        registry.addConverter(new StringToCurrencyConverter());
    }
}

public class StringToCurrencyConverter implements Converter<String, Currency> {
    @Override
    public Currency convert(String source) {
        return Currency.getInstance(source.toUpperCase());
    }
}
```

## Data Binder

```java
@InitBinder
public void initBinder(WebDataBinder binder) {
    binder.registerCustomEditor(LocalDate.class,
            new CustomDateEditor(new DateTimeFormatter("yyyy-MM-dd"), false));
    binder.setDisallowedFields("id");
}

@InitBinder
public void initValidatorBinder(WebDataBinder binder) {
    binder.addValidators(new UserValidator());
}
```

## Internationalization (i18n)

```java
@Configuration
public class WebConfig implements WebMvcConfigurer {

    @Bean
    public LocaleResolver localeResolver() {
        AcceptHeaderLocaleResolver resolver = new AcceptHeaderLocaleResolver();
        resolver.setDefaultLocale(Locale.US);
        return resolver;
    }

    @Override
    public void addInterceptors(InterceptorRegistry registry) {
        registry.addInterceptor(new LocaleChangeInterceptor());
    }
}
```

```properties
spring.messages.basename=messages
spring.messages.encoding=UTF-8
```

## Error Handling (MVC-specific)

```java
// Whitelabel error page customization
@Bean
public ErrorAttributes errorAttributes() {
    return new DefaultErrorAttributes() {
        @Override
        public Map<String, Object> getErrorAttributes(
                WebRequest webRequest, ErrorAttributeOptions options) {
            var attrs = super.getErrorAttributes(webRequest, options);
            attrs.put("app", "spring-boot-expert");
            return attrs;
        }
    };
}
```

```properties
server.error.include-stacktrace=never
server.error.include-message=always
server.error.include-binding-errors=always
```

## Performance Considerations

- Use `PathPatternParser` (default in Boot 4) — faster than `AntPathMatcher`
- Keep controllers thin — delegate to services
- Use DTOs — avoid serializing entities directly (prevents N+1 in JSON)
- Configure async timeout via `spring.mvc.async.request-timeout`
- Use `@ResponseBody` or `@RestController` to skip view resolution
- Prefer `WebMvcConfigurer` over `@EnableWebMvc` to keep Boot auto-config
