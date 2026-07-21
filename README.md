# Observability Stack Demo
Production-grade monitoring for Java microservices.

## Components
- **Prometheus** — Metrics collection, with alert rules for error rate, latency, JVM heap, and service-down
- **Grafana** — Auto-provisioned dashboards (JVM, Kafka, HTTP, Business) + Prometheus/Jaeger datasources
- **OpenTelemetry Collector** — Trace collection (OTLP gRPC/HTTP)
- **Jaeger** — Distributed tracing UI
- **Alertmanager** — Alert routing (stubbed for Slack/PagerDuty — see `alertmanager/alertmanager.yml`)
- **ELK Stack** (Elasticsearch, Logstash, Kibana) — Centralized structured logs

## Java Integration
See [`docs/java-integration.md`](./docs/java-integration.md) for exact snippets:
- Micrometer + Prometheus registry
- Spring Boot Actuator endpoints
- Custom business metrics
- Structured logging (JSON + correlation IDs)

## Dashboards Included
- **JVM**: Heap, GC, Threads, CPU
- **Kafka**: Consumer lag, throughput, errors
- **HTTP**: Latency p50/p95/p99, error rate, RPS
- **Business**: Orders/min, Payment success rate, Inventory turns (needs custom counters — see integration doc)

## Run Locally
```bash
docker-compose up -d
```
| Tool | URL |
|---|---|
| Grafana | http://localhost:3000 (admin/admin, or anonymous access is enabled) |
| Prometheus | http://localhost:9090 |
| Jaeger UI | http://localhost:16686 |
| Kibana | http://localhost:5601 |
| Alertmanager | http://localhost:9093 |

## Point Your Java Services At This Stack
Run `payment-service` / `order-microservices` locally (outside or alongside this compose file) and:
- Prometheus scrapes `host.docker.internal:8080-8083` (`/actuator/prometheus`) — already configured in `prometheus/prometheus.yml`
- Point the OTel Java agent at `http://localhost:4318` for traces
