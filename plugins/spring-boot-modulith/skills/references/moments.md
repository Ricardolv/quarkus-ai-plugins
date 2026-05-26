# Moments — Passage of Time Events Reference

Reference: Spring Modulith 2.0.6 — Moments API
Source: https://docs.spring.io/spring-modulith/reference/moments.html

## Overview

Moments is a "Passage of Time Events" implementation. It fires domain events when a period of time has passed, allowing decoupled time-based triggers without scheduled tasks.

## Dependency

```xml
<dependency>
  <groupId>org.springframework.modulith</groupId>
  <artifactId>spring-modulith-moments</artifactId>
</dependency>
```

```groovy
dependencies {
  implementation 'org.springframework.modulith:spring-modulith-moments'
}
```

## Available Events

| Event | Granularity |
|---|---|
| `HourHasPassed` | Fired every hour |
| `DayHasPassed` | Fired every day at midnight |
| `WeekHasPassed` | Fired every Monday (or configured week start) |
| `MonthHasPassed` | Fired on the first of every month |
| `QuarterHasPassed` | Fired at quarter boundaries |
| `YearHasPassed` | Fired on January 1st |

## Usage

```java
@Component
class ReportGenerationService {

    @ApplicationModuleListener
    void on(DayHasPassed event) {
        // generate daily sales report
        // event contains: date, dateTime, period
    }
}

@Component
class DataRetentionService {

    @ApplicationModuleListener
    void on(MonthHasPassed event) {
        // archive data older than 6 months
    }
}
```

### Accessing Event Properties

```java
@Component
class ComplianceService {

    @ApplicationModuleListener
    void on(QuarterHasPassed event) {
        LocalDate quarterStart = event.getPeriod().getStart();
        LocalDate quarterEnd = event.getPeriod().getEnd();
        // generate quarterly compliance report
    }
}
```

## TimeMachine

For integration testing, enable TimeMachine to simulate time passage:

```properties
spring.modulith.moments.enable-time-machine=true
```

```java
@Autowired
private TimeMachine timeMachine;

@Test
void shouldGenerateDailyReport() {
    timeMachine.shift(DayHasPassed.class);
    // verify report was generated
}
```

## Configuration Properties

```properties
# Enable TimeMachine for testing
spring.modulith.moments.enable-time-machine=false

# Minimum granularity (hours or days)
spring.modulith.moments.granularity=hours

# Locale for week boundary determination
spring.modulith.moments.locale=en-US

# Month at which quarters start (JANUARY, FEBRUARY, MARCH, APRIL)
spring.modulith.moments.quarter-start-month=JANUARY

# ZoneId for event timestamps
spring.modulith.moments.zone-id=UTC
```

## Custom Clock

```java
@Configuration
class MomentsConfig {

    @Bean
    Clock momentsClock() {
        return Clock.systemUTC();
    }
}
```

## Real-World Use Cases

| Pattern | Event | Action |
|---|---|---|
| Daily report | `DayHasPassed` | Generate and email daily sales summary |
| Data retention | `MonthHasPassed` | Archive/delete records older than retention period |
| Subscription billing | `MonthHasPassed` | Charge monthly subscribers |
| Compliance | `QuarterHasPassed` | Generate quarterly regulatory reports |
| Maintenance | `WeekHasPassed` | Trigger index rebuilds or cache warming |
| Fiscal year | `YearHasPassed` | Close books, reset annual counters |

## Integration with @ApplicationModuleTest

```java
@ApplicationModuleTest
@SpringBootTest(properties = "spring.modulith.moments.enable-time-machine=true")
class DailyReportTest {

    @Autowired
    private TimeMachine timeMachine;

    @Test
    void shouldGenerateReportOnDayPassed(Scenario scenario) {
        scenario.publish(timeMachine.shift(DayHasPassed.class))
            .andWaitForEventOfType(ReportGenerated.class)
            .toArriveAndVerify(event -> {
                assertThat(event.getReportDate()).isEqualTo(LocalDate.now());
            });
    }
}
```
