# High Level Design (HLD) - Booking Microservices

## 1. System Overview

The **Booking Microservices** platform is a distributed system built with **Java Spring Boot** that enables flight booking management through a microservices architecture. The system implements modern architectural patterns including CQRS, Event-Driven Architecture, Domain-Driven Design, and Vertical Slice Architecture.

![High Level Architecture](../diagrams/high-level-architecture.png)

## 2. Architecture Style

| Aspect | Choice | Rationale |
|--------|--------|-----------|
| Architecture Pattern | Microservices | Independent deployment, scaling, and team ownership |
| Internal Architecture | Vertical Slice | Feature-centric organization, reduced coupling |
| Data Pattern | CQRS | Optimized read/write paths, independent scaling |
| Communication (Sync) | gRPC | High-performance binary protocol for internal calls |
| Communication (Async) | RabbitMQ (AMQP) | Reliable event-driven integration between services |
| Domain Modeling | DDD | Complex business logic encapsulation |
| API Style | REST (External) + gRPC (Internal) | REST for client-facing, gRPC for service-to-service |
| Authentication | OAuth2/OIDC (Keycloak) | Industry-standard identity management |

## 3. Service Decomposition

### 3.1 Core Services

| Service | Responsibility | Port | Domain |
|---------|---------------|------|--------|
| **API Gateway** | Request routing, authentication, rate limiting | 8081 | Cross-cutting |
| **Flight Service** | Flight, aircraft, airport, and seat management | 8085 | Flight Operations |
| **Passenger Service** | Passenger registration and profile management | 8012 | Customer Management |
| **Booking Service** | Booking orchestration, trip management | 8060 | Booking Operations |

### 3.2 Building Blocks (Shared Library)

A shared library providing cross-cutting infrastructure:
- **Mediator Pattern** - Command/Query routing and pipeline behaviors
- **Event System** - Domain events, integration events, event dispatching
- **DDD Base Classes** - AggregateRoot, BaseEntity, Value Objects
- **Security** - Keycloak JWT validation, role/scope conversion
- **Data Access** - JPA configuration, Flyway migrations, MongoDB setup
- **Observability** - OpenTelemetry integration, structured logging
- **Messaging** - RabbitMQ configuration, outbox/inbox patterns

## 4. Communication Patterns

### 4.1 Synchronous Communication (gRPC)

```
Booking Service ──gRPC──► Flight Service    (GetById, GetAvailableSeats, ReserveSeat)
Booking Service ──gRPC──► Passenger Service (GetById)
```

Used when the Booking Service needs real-time data from other services to complete a booking transaction.

### 4.2 Asynchronous Communication (RabbitMQ)

```
Flight Service    ──publish──► RabbitMQ (exchange: "flight")    ──consume──► Other Services
Passenger Service ──publish──► RabbitMQ (exchange: "passenger") ──consume──► Other Services
Booking Service   ──publish──► RabbitMQ (exchange: "booking")   ──consume──► Other Services
```

Each service has its own **fanout exchange** that broadcasts domain events to all interested consumers.

### 4.3 Message Reliability

| Pattern | Purpose | Guarantee |
|---------|---------|-----------|
| **Outbox Pattern** | Ensures events are published only if the DB transaction commits | At Least Once Delivery |
| **Inbox Pattern** | Deduplicates incoming messages before processing | Exactly Once Processing |

## 5. Data Architecture

### 5.1 CQRS Data Separation

| Side | Database | Purpose | Access Pattern |
|------|----------|---------|----------------|
| **Write Side** | PostgreSQL | Transactional data, domain model persistence | JPA/Hibernate with Flyway migrations |
| **Read Side** | MongoDB | Denormalized read models, optimized queries | Spring Data MongoDB |

### 5.2 Database Per Service

| Service | Write DB | Read DB |
|---------|----------|---------|
| Flight Service | `flight_write` (PostgreSQL) | `flight_read` (MongoDB) |
| Passenger Service | `passenger_write` (PostgreSQL) | `passenger_read` (MongoDB) |
| Booking Service | `booking_write` (PostgreSQL) | `booking_read` (MongoDB) |

## 6. Security Architecture

```
Client ──► API Gateway ──► Keycloak (JWT Validation) ──► Microservice
                                    │
                                    ▼
                          OpenID Connect / OAuth2
                          Realm: keycloak-realm
```

- **Authentication**: Keycloak with OpenID Connect
- **Authorization**: JWT-based with role and scope claims
- **Token Validation**: Each service validates JWT via Keycloak's JWKS endpoint
- **API Gateway**: Centralized authentication before routing

## 7. Observability Stack

![Deployment & Infrastructure](../diagrams/deployment-infrastructure.png)

| Component | Role | Port |
|-----------|------|------|
| **OpenTelemetry Collector** | Centralized telemetry collection (metrics, traces, logs) | 4317/4318 |
| **Jaeger** | Distributed tracing visualization | 16686 |
| **Prometheus** | Metrics scraping and storage | 9090 |
| **Grafana** | Dashboards and alerting | 3000 |
| **Loki** | Log aggregation | 3100 |
| **Tempo** | Trace storage backend | 3200 |
| **Kibana** | Log visualization and search | 5601 |

## 8. Deployment Architecture

All services are containerized and orchestrated via **Docker Compose** on a shared `infrastructure` network:

- Each microservice runs as an independent Spring Boot application
- Infrastructure services (databases, message broker, monitoring) are pre-configured
- Services communicate over Docker's internal network
- Ports are exposed for local development and debugging

## 9. Non-Functional Requirements

| Requirement | Approach |
|-------------|----------|
| **Scalability** | Independent service scaling, CQRS read/write separation |
| **Resilience** | Event-driven decoupling, outbox/inbox reliability patterns |
| **Performance** | gRPC for internal calls, MongoDB for optimized reads, Redis caching |
| **Observability** | Full OpenTelemetry stack (traces, metrics, logs) |
| **Security** | OAuth2/OIDC, JWT validation, role-based access |
| **Maintainability** | Vertical Slice Architecture, DDD bounded contexts |
| **Extensibility** | Event-driven architecture enables new consumers without modifying producers |

## 10. Technology Stack Summary

| Category | Technology |
|----------|-----------|
| Language | Java 23 |
| Framework | Spring Boot 3.4.1 |
| API Gateway | Spring Cloud Gateway |
| Messaging | Spring AMQP + RabbitMQ |
| Write DB | PostgreSQL + Spring Data JPA |
| Read DB | MongoDB + Spring Data MongoDB |
| Cache | Redis |
| Auth | Keycloak + Spring Security OAuth2 |
| Internal RPC | gRPC |
| Migrations | Flyway |
| API Docs | Springdoc OpenAPI (Swagger) |
| Observability | OpenTelemetry + Jaeger + Prometheus + Grafana + Loki |
| Build | Maven |
| Containerization | Docker + Docker Compose |
