# Java Integration Reference

How each service in `payment-service` / `order-microservices` plugs into this stack.

## 1. Micrometer + Prometheus registry (pom.xml)
```xml
<dependency>
    <groupId>io.micrometer</groupId>
    <artifactId>micrometer-registry-prometheus</artifactId>
</dependency>
```

## 2. Spring Boot Actuator endpoints (application.yml)
```yaml
management:
  endpoints:
    web:
      exposure:
        include: health,info,prometheus,metrics
  metrics:
    tags:
      application: ${spring.application.name}
```
This is already set up in every service across `payment-service` and `order-microservices`.

## 3. Custom business metrics (example)
```java
@Bean
MeterRegistryCustomizer<MeterRegistry> metricsCommonTags() {
    return registry -> registry.config().commonTags("region", "me-central-1");
}

// in OrderService.createOrder():
Counter.builder("orders_created_total")
        .description("Total orders created")
        .register(meterRegistry)
        .increment();
```
Wire these up if you want the Business Metrics dashboard's panels to populate — they're stubbed with `description` fields noting the exact counter name expected.

## 4. Structured JSON logging with correlation IDs (logback-spring.xml)
```xml
<encoder class="net.logstash.logback.encoder.LogstashEncoder">
    <includeMdcKeyName>traceId</includeMdcKeyName>
</encoder>
```
Requires the `logstash-logback-encoder` dependency. Pair with `spring-boot-starter-actuator`'s trace ID (or OpenTelemetry's) in MDC so every log line correlates to a trace.

## 5. OpenTelemetry tracing (no code changes — Java agent)
Attach the OTel Java agent at startup instead of hand-instrumenting:
```bash
java -javaagent:opentelemetry-javaagent.jar \
     -Dotel.service.name=payment-service \
     -Dotel.exporter.otlp.endpoint=http://localhost:4318 \
     -jar app.jar
```
