# DeepWiki - Booking Microservices (Java Spring Boot)

<div align="center">

**Comprehensive Architecture & Design Documentation**

*A multi-persona knowledge base for the Booking Microservices platform*

</div>

---

## About This Wiki

This DeepWiki provides comprehensive documentation for the **Booking Microservices** platform — a distributed system built with Java Spring Boot implementing modern architectural patterns including Microservices, CQRS, Event-Driven Architecture, DDD, and Vertical Slice Architecture.

The documentation is organized by **persona** to provide targeted, role-appropriate information for each stakeholder type.

---

## Architecture at a Glance

![High Level Architecture](diagrams/high-level-architecture.png)

### Key Facts

| Attribute | Value |
|-----------|-------|
| **Language** | Java 23 |
| **Framework** | Spring Boot 3.4.1 |
| **Architecture** | Microservices + Vertical Slice + CQRS + DDD |
| **Services** | API Gateway, Flight, Passenger, Booking |
| **Communication** | gRPC (sync) + RabbitMQ (async) |
| **Databases** | PostgreSQL (write) + MongoDB (read) |
| **Security** | Keycloak (OAuth2/OIDC) |
| **Observability** | OpenTelemetry + Jaeger + Prometheus + Grafana + Loki |

---

## Documentation Structure

```
deepwiki/
├── README.md                           ← You are here
├── high-level-design/
│   └── README.md                       ← System architecture overview
├── low-level-design/
│   └── README.md                       ← Internal service design details
├── personas/
│   ├── developer/
│   │   └── README.md                   ← Developer guide & coding patterns
│   ├── support-engineer/
│   │   └── README.md                   ← Operations, monitoring & troubleshooting
│   ├── application-architect/
│   │   └── README.md                   ← Design patterns & ADRs
│   └── enterprise-architect/
│       └── README.md                   ← Enterprise strategy & governance
└── diagrams/
    ├── high-level-architecture.png     ← System-wide architecture
    ├── low-level-cqrs-architecture.png ← CQRS & Vertical Slice internals
    ├── ddd-bounded-contexts.png        ← DDD bounded contexts
    ├── deployment-infrastructure.png   ← Deployment & infrastructure topology
    ├── event-driven-data-flow.png      ← Event-driven integration patterns
    └── booking-sequence-flow.png       ← End-to-end booking sequence
```

---

## Persona-Based Navigation

### [Developer](personas/developer/README.md)
*For software engineers working on the codebase day-to-day*

- Quick start & setup guide
- Project structure walkthrough
- Step-by-step feature implementation
- Key development patterns (Mediator, CQRS, Events, gRPC)
- Testing strategies
- Debugging tips & code conventions

### [Support Engineer](personas/support-engineer/README.md)
*For operations and support teams maintaining the platform*

- Service health checks & monitoring
- Distributed tracing with Jaeger
- Metrics & alerting with Prometheus/Grafana
- Log management with Loki/Kibana
- Incident response playbooks
- Operational commands & escalation matrix

### [Application Architect](personas/application-architect/README.md)
*For architects making design decisions and ensuring quality*

- Architecture Decision Records (ADRs)
- Pattern analysis (Vertical Slice, CQRS, Event-Driven, DDD)
- Component interaction & dependency mapping
- Quality attributes & fitness functions
- Architecture governance rules
- Extension points & risk register

### [Enterprise Architect](personas/enterprise-architect/README.md)
*For enterprise architects aligning with organizational strategy*

- Strategic architecture assessment
- Enterprise integration patterns
- Cloud-native readiness (12-factor, K8s migration path)
- Security architecture & roadmap
- Technology radar & governance
- TCO analysis & evolution roadmap
- Compliance & standards alignment

---

## Architecture Diagrams

| Diagram | Description |
|---------|-------------|
| ![](diagrams/high-level-architecture.png) | **High Level Architecture** — System-wide view with all services, infrastructure, and communication patterns |
| ![](diagrams/low-level-cqrs-architecture.png) | **CQRS & Vertical Slice** — Internal service architecture showing command/query separation |
| ![](diagrams/ddd-bounded-contexts.png) | **DDD Bounded Contexts** — Domain model with aggregates, value objects, and events |
| ![](diagrams/deployment-infrastructure.png) | **Deployment & Infrastructure** — Docker Compose topology with all ports and services |
| ![](diagrams/event-driven-data-flow.png) | **Event-Driven Data Flow** — RabbitMQ exchanges, queues, outbox/inbox patterns |
| ![](diagrams/booking-sequence-flow.png) | **Booking Sequence Flow** — End-to-end request flow through all services |

---

## Quick Links

| Resource | URL |
|----------|-----|
| Swagger (Flight) | http://localhost:8085/swagger-ui/index.html |
| Swagger (Passenger) | http://localhost:8012/swagger-ui/index.html |
| Swagger (Booking) | http://localhost:8060/swagger-ui/index.html |
| RabbitMQ Management | http://localhost:15672 |
| Keycloak Admin | http://localhost:8080 |
| Jaeger Tracing | http://localhost:16686 |
| Grafana Dashboards | http://localhost:3000 |
| Prometheus | http://localhost:9090 |
| Kibana Logs | http://localhost:5601 |

---

## Contributing to This Wiki

When updating this documentation:
1. Keep diagrams in the `diagrams/` folder
2. Update the relevant persona document
3. Maintain consistency with actual code
4. Use architecture diagrams for visual communication
5. Keep ADRs up to date when making architecture changes
