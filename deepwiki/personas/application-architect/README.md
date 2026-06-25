# Application Architect Guide - Booking Microservices

> **Persona**: Application Architect responsible for system design decisions, pattern selection, and ensuring the application architecture meets quality attributes.  
> **Focus**: Architecture patterns, design decisions, trade-offs, component interactions, and technical governance.

---

## Architecture Overview

![High Level Architecture](../../diagrams/high-level-architecture.png)

## Architecture Decision Records (ADRs)

### ADR-001: Vertical Slice Architecture over Layered Architecture

**Status**: Accepted

**Context**: The system needs an internal service architecture that minimizes coupling between features and enables independent feature development.

**Decision**: Use Vertical Slice Architecture where each feature is a self-contained slice from controller to database.

**Rationale**:
- Each feature is independent — changing one feature doesn't affect others
- New features only add code; no modification of shared code
- Each slice can choose its own patterns (e.g., custom SQL vs ORM)
- Reduces merge conflicts in team development
- Natural alignment with CQRS (separate command/query slices)

**Trade-offs**:
| Benefit | Cost |
|---------|------|
| Feature independence | Some code duplication between slices |
| Easy to understand individual features | No enforced layering (need conventions) |
| Easy to delete/replace features | Shared concerns need explicit extraction |

---

### ADR-002: CQRS with Separate Databases

**Status**: Accepted

**Context**: The system needs to handle different read and write patterns efficiently. Writes require strong consistency (transactions, validations), while reads need optimized denormalized data.

**Decision**: Implement CQRS with PostgreSQL for writes (relational, transactional) and MongoDB for reads (denormalized, document-based).

**Rationale**:
```
Write Side (Commands):                Read Side (Queries):
┌─────────────────────┐              ┌─────────────────────┐
│ PostgreSQL          │              │ MongoDB             │
│ - Normalized schema │              │ - Denormalized docs │
│ - ACID transactions │              │ - Optimized queries │
│ - Referential integ.│              │ - Eventually consist│
│ - Flyway migrations │              │ - Flexible schema   │
└─────────────────────┘              └─────────────────────┘
         ▲                                      ▲
         │ JPA/Hibernate                        │ Spring Data MongoDB
         │ (command handlers)                   │ (query handlers)
```

**Synchronization**: Event-driven via RabbitMQ (eventual consistency acceptable for reads).

**Trade-offs**:
| Benefit | Cost |
|---------|------|
| Optimized read/write paths | Eventual consistency for reads |
| Independent scaling | Increased complexity (2 DBs per service) |
| Flexible read models | Data synchronization logic needed |
| Better performance | More infrastructure to manage |

---

### ADR-003: Event-Driven Architecture with Outbox/Inbox Patterns

**Status**: Accepted

**Context**: Services need to communicate state changes reliably without tight coupling.

**Decision**: Use RabbitMQ with fanout exchanges for event broadcasting, combined with Outbox Pattern (publisher) and Inbox Pattern (consumer) for reliability.

**Architecture**:

![Event-Driven Data Flow](../../diagrams/event-driven-data-flow.png)

**Outbox Pattern Guarantees**:
```
Transaction Boundary:
┌──────────────────────────────┐
│ BEGIN TRANSACTION            │
│   1. Update Aggregate        │
│   2. Insert into Outbox table│
│ COMMIT                       │
└──────────────────────────────┘
         │
         ▼ (Background worker, outside transaction)
    Publish to RabbitMQ
    Mark outbox entry as processed
```

**Inbox Pattern Guarantees**:
```
On Message Received:
1. Check inbox table for message_id
2. If exists → Skip (idempotent)
3. If not exists:
   a. Insert into inbox table
   b. Process message
   c. Commit
```

**Trade-offs**:
| Benefit | Cost |
|---------|------|
| At-least-once delivery guaranteed | Slight latency for event publishing |
| Exactly-once processing | Additional inbox/outbox tables |
| Services fully decoupled | Eventual consistency model |
| Easy to add new consumers | Message ordering not guaranteed |

---

### ADR-004: gRPC for Synchronous Inter-Service Communication

**Status**: Accepted

**Context**: The Booking Service needs real-time data from Flight and Passenger services to validate and create bookings.

**Decision**: Use gRPC for synchronous service-to-service calls where immediate response is required.

**Rationale**:
- Binary protocol (Protocol Buffers) — faster serialization than JSON
- Strongly typed contracts (.proto files) — compile-time safety
- HTTP/2 multiplexing — efficient connection usage
- Streaming support — useful for future features
- Code generation — reduces boilerplate

**When to use gRPC vs Events**:
| Use gRPC (Sync) | Use Events (Async) |
|-----------------|-------------------|
| Need immediate response | Fire-and-forget notifications |
| Part of a transaction | Read model synchronization |
| Data validation | Cross-service side effects |
| Query data from another service | Decoupled processing |

---

### ADR-005: Mediator Pattern for Request Handling

**Status**: Accepted

**Context**: Need a mechanism to route requests to handlers while supporting cross-cutting concerns (validation, logging, tracing).

**Decision**: Custom Mediator implementation with pipeline behaviors.

**Architecture**:
```
Request → Mediator → [Pipeline Behaviors] → Handler → Response
                          │
                          ├── LoggingBehavior
                          ├── ValidationBehavior
                          └── (extensible)
```

**Benefits**:
- Controllers remain thin (single responsibility)
- Cross-cutting concerns are centralized in behaviors
- Handlers are isolated and testable
- Follows Open/Closed Principle (add behaviors without modifying handlers)

---

### ADR-006: Domain-Driven Design (DDD)

**Status**: Accepted

**Context**: Complex business logic needs to be encapsulated in a way that reflects the actual business domain.

**Decision**: Apply DDD tactical patterns within each bounded context.

![DDD Bounded Contexts](../../diagrams/ddd-bounded-contexts.png)

**Patterns Applied**:

| Pattern | Implementation |
|---------|---------------|
| Bounded Context | One microservice per context |
| Aggregate Root | `Booking`, `Flight`, `Passenger` classes extending `AggregateRoot` |
| Value Object | `BookingId`, `Trip`, `PassengerInfo`, `FlightNumber` |
| Domain Event | `BookingCreatedDomainEvent`, `FlightCreatedDomainEvent` |
| Repository | JPA repositories per aggregate |
| Anti-Corruption Layer | gRPC clients in Booking Service |
| Shared Kernel | `buildingblocks` library |

---

## Component Interaction Patterns

### Request Flow Through the System

![Booking Sequence Flow](../../diagrams/booking-sequence-flow.png)

### Service Dependencies

```
                    ┌─────────────────┐
                    │   API Gateway   │
                    └─────────┬───────┘
                              │ HTTP routing
              ┌───────────────┼───────────────┐
              ▼               ▼               ▼
     ┌──────────────┐ ┌──────────────┐ ┌──────────────┐
     │Flight Service│ │Booking Svc   │ │Passenger Svc │
     │              │ │              │ │              │
     │ gRPC Server  │◄│ gRPC Client  │►│ gRPC Server  │
     │              │ │              │ │              │
     │ Event Pub    │ │ Event Pub    │ │ Event Pub    │
     └──────────────┘ └──────────────┘ └──────────────┘
              │               │               │
              └───────────────┼───────────────┘
                              ▼
                    ┌─────────────────┐
                    │    RabbitMQ     │
                    │  (Event Bus)    │
                    └─────────────────┘
```

**Dependency Direction**: Booking Service depends on Flight & Passenger (via gRPC clients). Flight and Passenger are independent — they don't know about Booking.

---

## Quality Attributes & Architecture Fitness

### Scalability Strategy

| Dimension | Approach |
|-----------|----------|
| **Horizontal** | Each service can be scaled independently |
| **Read scaling** | MongoDB read replicas + multiple query handlers |
| **Write scaling** | PostgreSQL per service (no shared DB) |
| **Event processing** | Competing consumers on RabbitMQ queues |
| **API scaling** | API Gateway can load-balance across service instances |

### Resilience Patterns

| Pattern | Implementation | Protects Against |
|---------|---------------|-----------------|
| Event-driven decoupling | RabbitMQ async messaging | Service-to-service cascading failures |
| Outbox pattern | Transactional event publishing | Lost events on service crash |
| Inbox pattern | Idempotent event processing | Duplicate message processing |
| Database per service | Isolated PostgreSQL/MongoDB | Shared DB bottleneck |
| Health checks | Spring Actuator `/health` | Undetected service failures |

### Eventual Consistency Model

```
Write (PostgreSQL) ──publish──► RabbitMQ ──consume──► Read (MongoDB)
       │                                                    │
       │ Strongly Consistent                    Eventually Consistent
       │ (within service boundary)              (typically < 100ms)
       │                                                    │
       ▼                                                    ▼
  Booking confirmed                            Booking visible in queries
  (immediate response)                         (slight delay acceptable)
```

---

## Architecture Governance

### Service Boundaries Rules

1. **No shared databases** — Each service owns its data
2. **No direct DB access** — Only via service APIs (gRPC/REST)
3. **Events for integration** — Services communicate state changes via events
4. **Shared kernel minimal** — Only infrastructure concerns in buildingblocks
5. **Proto contracts versioned** — gRPC .proto files define service interfaces

### Code Organization Rules

1. **Feature = Slice** — Every feature is a complete vertical slice
2. **One controller per endpoint** — REPR pattern, no fat controllers
3. **Commands separate from Queries** — Strict CQRS separation
4. **Domain logic in domain model** — Not in handlers or services
5. **Integration events in contracts** — Shared buildingblocks package

### Technology Governance

| Category | Allowed | Not Allowed |
|----------|---------|-------------|
| HTTP Framework | Spring MVC | WebFlux (unless justified) |
| ORM (Write) | JPA/Hibernate | Raw JDBC (without justification) |
| ORM (Read) | Spring Data MongoDB | JPA for read models |
| Messaging | Spring AMQP (RabbitMQ) | Kafka (different use case) |
| Internal RPC | gRPC | REST for internal calls |
| Auth | Keycloak + Spring Security | Custom auth implementation |

---

## Extension Points

### Adding a New Microservice

1. Create new Maven module under `src/services/`
2. Add `buildingblocks` as dependency
3. Configure `application.yml` (PostgreSQL, MongoDB, RabbitMQ, Keycloak)
4. Define gRPC `.proto` if exposing internal APIs
5. Implement `EventMapper` for domain → integration event mapping
6. Add route in API Gateway configuration
7. Add to docker-compose for local development

### Adding a New Integration Event

1. Define event record in `buildingblocks/contracts/`
2. Update `EventMapper` in publishing service
3. Create consumer handler in subscribing service
4. Test event flow end-to-end with Testcontainers

### Adding Cross-Cutting Behavior

1. Implement `IRequestPipelineBehavior<Req, Res>`
2. Register in `MediatorConfiguration`
3. Behavior automatically applies to all requests in pipeline

---

## Architecture Risk Register

| Risk | Likelihood | Impact | Mitigation |
|------|-----------|--------|------------|
| Event ordering issues | Medium | Medium | Design handlers to be order-independent |
| gRPC single point of failure | Medium | High | Retry policies, circuit breakers (future) |
| Eventual consistency confusion | High | Low | Document consistency model, educate team |
| Shared library coupling | Low | Medium | Keep buildingblocks minimal, version carefully |
| Database migration conflicts | Low | High | Flyway with strict versioning, CI validation |
| Message broker failure | Low | Critical | RabbitMQ clustering, persistent queues |
