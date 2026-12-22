# AIKYA Observability

Centralized observability infrastructure for the AIKYA microservices platform.

## Purpose

This repository contains infrastructure configuration for collecting, storing, visualizing, and alerting on application telemetry across AIKYA services.

It is not a Spring Boot application. The observability components run as independent services, initially orchestrated locally with Docker Compose.

## Components

| Component | Responsibility |
|---|---|
| Prometheus | Metrics collection and storage |
| Grafana | Metrics dashboards and visualization |
| Elasticsearch | Log storage and search |
| Kibana | Log exploration and dashboards |
| Fluent Bit | Log collection and forwarding |
| OpenTelemetry Collector | Telemetry processing and routing |
| Jaeger | Distributed trace storage and UI |
| Alertmanager | Alert grouping, routing, and notifications |

## Repository layout

```text
aikya-observability/
├── docker-compose.yml
├── prometheus/
├── grafana/
├── elasticsearch/
├── kibana/
├── fluent-bit/
├── opentelemetry/
├── jaeger/
├── alertmanager/
└── README.md
```

## Telemetry flow

- **Metrics:** AIKYA services expose metrics; Prometheus scrapes them; Grafana visualizes them.
- **Logs:** AIKYA services write structured logs to stdout; Fluent Bit collects and forwards them to Elasticsearch; Kibana supports search and analysis.
- **Traces:** AIKYA services export traces to the OpenTelemetry Collector, which routes them to Jaeger.
- **Alerts:** Prometheus evaluates alert rules and sends firing alerts to Alertmanager.

## Important principles

- Business requests flow through the API Gateway to the relevant microservice. Observability infrastructure is not in the synchronous business-request path.
- A temporary observability outage must not prevent normal business transactions.
- Do not log passwords, access tokens, refresh tokens, OTPs, secrets, or sensitive personal data.
- Restrict monitoring endpoints and dashboards to authorized users and networks.
- Keep credentials and environment-specific secrets out of Git.

## Local development

Docker Compose configuration and component-specific settings will be added incrementally. See each component directory for its configuration.

## Status

Repository structure initialized. Service configuration and deployment hardening are pending.
