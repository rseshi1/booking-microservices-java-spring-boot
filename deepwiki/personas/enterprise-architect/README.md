# Enterprise Architect Guide - Booking Microservices

> **Persona**: Enterprise Architect responsible for strategic technology decisions, platform standards, integration patterns, and alignment with organizational goals.  
> **Focus**: Enterprise patterns, cloud readiness, governance, compliance, scalability roadmap, and technology landscape alignment.

---

## Executive Architecture Summary

The Booking Microservices platform is a **cloud-native, event-driven distributed system** built on industry-standard patterns and technologies. It demonstrates enterprise-grade capabilities including:

- **Microservices Architecture** with clear bounded contexts (DDD)
- **Event-Driven Integration** ensuring loose coupling and extensibility
- **CQRS** for optimized read/write performance at scale
- **OAuth2/OIDC Security** with centralized identity management (Keycloak)
- **Full Observability** (metrics, traces, logs) via OpenTelemetry ecosystem
- **Container-first Deployment** ready for Kubernetes orchestration

![High Level Architecture](../../diagrams/high-level-architecture.png)

---

## Strategic Architecture Assessment

### Architecture Maturity Model

| Dimension | Current Level | Target Level | Gap |
|-----------|:---:|:---:|-----|
| **Service Decomposition** | 4/5 | 5/5 | Well-decomposed; could add more bounded contexts |
| **Data Architecture** | 4/5 | 5/5 | CQRS + polyglot persistence; needs data mesh patterns |
| **Event-Driven Maturity** | 4/5 | 5/5 | Outbox/Inbox patterns; needs event schema registry |
| **Security** | 3/5 | 5/5 | OAuth2 + Keycloak; needs mTLS, secrets management |
| **Observability** | 4/5 | 5/5 | Full stack; needs SLOs, alerting rules, runbooks |
| **Deployment Automation** | 2/5 | 5/5 | Docker Compose; needs Kubernetes + GitOps |
| **Testing Strategy** | 3/5 | 5/5 | Unit + Integration; needs contract testing, chaos |
| **API Governance** | 3/5 | 5/5 | OpenAPI + gRPC; needs API gateway policies |

---

## Enterprise Integration Patterns

### Current Integration Architecture

```
┌─────────────────────────────────────────────────────────────────┐
│                    ENTERPRISE BOUNDARY                            │
│                                                                   │
│  ┌──────────┐     ┌──────────────┐     ┌───────────────────┐   │
│  │  Client  │────►│  API Gateway │────►│  Microservices    │   │
│  │  Apps    │     │  (Spring CG) │     │  (Flight/Pass/    │   │
│  └──────────┘     └──────┬───────┘     │   Booking)        │   │
│                          │              └────────┬──────────┘   │
│                          │                       │               │
│                    ┌─────▼──────┐          ┌────▼────────┐     │
│                    │  Keycloak  │          │  RabbitMQ   │     │
│                    │  (IdP)     │          │  (ESB-lite) │     │
│                    └────────────┘          └─────────────┘     │
│                                                                   │
│  ┌────────────────────────────────────────────────────────────┐ │
│  │  DATA PLATFORM                                              │ │
│  │  PostgreSQL (OLTP) │ MongoDB (Read Models) │ Redis (Cache)  │ │
│  └────────────────────────────────────────────────────────────┘ │
│                                                                   │
│  ┌────────────────────────────────────────────────────────────┐ │
│  │  OBSERVABILITY PLATFORM                                     │ │
│  │  OpenTelemetry │ Jaeger │ Prometheus │ Grafana │ Loki       │ │
│  └────────────────────────────────────────────────────────────┘ │
│                                                                   │
└─────────────────────────────────────────────────────────────────┘
```

### Integration Styles Used

| Style | Technology | Use Case |
|-------|-----------|----------|
| **Synchronous Request/Reply** | gRPC (binary, HTTP/2) | Real-time data queries between services |
| **Asynchronous Messaging** | RabbitMQ (AMQP) | Event-driven integration, state propagation |
| **API Gateway** | Spring Cloud Gateway | External API aggregation, routing, auth |
| **Database per Service** | PostgreSQL + MongoDB | Data ownership, schema independence |
| **Shared Nothing** | Independent deployment units | Zero shared state between services |

### Enterprise Pattern Compliance

| Pattern | Status | Implementation |
|---------|--------|---------------|
| **Event Sourcing** | Partial (EventStoreDB deployed) | Available for future use |
| **CQRS** | Implemented | Separate read/write models per service |
| **Saga/Choreography** | Implemented (event-based) | Booking flow via domain events |
| **API Composition** | Via Gateway | API Gateway aggregates responses |
| **Backends for Frontends** | Not yet | Single gateway serves all clients |
| **Service Mesh** | Not yet | Candidate for production deployment |
| **Circuit Breaker** | Not yet | Needed for gRPC resilience |
| **Strangler Fig** | Not applicable | Greenfield architecture |

---

## Cloud-Native Readiness Assessment

### 12-Factor App Compliance

| Factor | Status | Notes |
|--------|--------|-------|
| I. Codebase | ✅ | Single repo, multiple services |
| II. Dependencies | ✅ | Maven dependency management |
| III. Config | ⚠️ | Externalized via YAML; needs env-based config for cloud |
| IV. Backing Services | ✅ | All infrastructure via Docker/network |
| V. Build, Release, Run | ⚠️ | Docker build; needs CI/CD pipeline |
| VI. Processes | ✅ | Stateless services, shared-nothing |
| VII. Port Binding | ✅ | Self-contained Spring Boot apps |
| VIII. Concurrency | ✅ | Scale via process replication |
| IX. Disposability | ✅ | Fast startup, graceful shutdown |
| X. Dev/Prod Parity | ⚠️ | Docker Compose for dev; needs prod configs |
| XI. Logs | ✅ | Structured logs via OpenTelemetry |
| XII. Admin Processes | ⚠️ | Flyway migrations; needs one-off task runner |

### Kubernetes Migration Path

```
Current (Docker Compose)          Target (Kubernetes)
─────────────────────────         ─────────────────────
docker-compose.yaml        →      Helm Charts / Kustomize
Container per service       →      Pod per service (Deployment)
Docker network              →      Kubernetes Service + Ingress
Manual scaling              →      HPA (Horizontal Pod Autoscaler)
Docker health checks        →      Liveness/Readiness Probes
ENV files                   →      ConfigMaps + Secrets
Docker volumes              →      PersistentVolumeClaims
-                           →      NetworkPolicies (zero-trust)
-                           →      Service Mesh (Istio/Linkerd)
-                           →      GitOps (ArgoCD/Flux)
```

### Cloud Provider Mapping

| Component | AWS | Azure | GCP |
|-----------|-----|-------|-----|
| Container Orchestration | EKS | AKS | GKE |
| API Gateway | Amazon API Gateway | Azure API Management | Apigee |
| Message Broker | Amazon MQ / SQS+SNS | Azure Service Bus | Pub/Sub |
| PostgreSQL | RDS PostgreSQL | Azure Database for PG | Cloud SQL |
| MongoDB | DocumentDB | Cosmos DB (MongoDB API) | MongoDB Atlas |
| Redis | ElastiCache | Azure Cache for Redis | Memorystore |
| Identity | Cognito / Keycloak on EKS | Azure AD B2C | Identity Platform |
| Observability | CloudWatch + X-Ray | Azure Monitor | Cloud Operations |
| Secrets | Secrets Manager | Key Vault | Secret Manager |

---

## Security Architecture (Enterprise View)

### Current Security Model

```
┌─────────────────────────────────────────────────────────┐
│ SECURITY PERIMETER                                       │
│                                                          │
│  External ──► API Gateway ──► Keycloak JWT Validation   │
│                    │                                     │
│                    ▼                                     │
│  ┌─────────────────────────────────────────────────┐   │
│  │ TRUST BOUNDARY (internal network)                │   │
│  │                                                   │   │
│  │  Service ◄──gRPC──► Service                      │   │
│  │  (no additional auth between services currently) │   │
│  │                                                   │   │
│  └─────────────────────────────────────────────────┘   │
│                                                          │
│  Authentication: Keycloak (OpenID Connect + OAuth2)      │
│  Authorization: JWT claims (roles + scopes)              │
│  Token Format: JWS (signed JWT)                          │
│  Key Management: Keycloak JWKS endpoint                  │
│                                                          │
└─────────────────────────────────────────────────────────┘
```

### Security Roadmap (Recommended)

| Priority | Enhancement | Benefit |
|----------|-------------|---------|
| **P1** | mTLS between services | Zero-trust internal network |
| **P1** | External secrets manager | No credentials in config files |
| **P2** | API rate limiting at Gateway | DDoS protection |
| **P2** | Input validation (beyond current) | Prevent injection attacks |
| **P3** | Network segmentation | Blast radius reduction |
| **P3** | Audit logging | Compliance and forensics |
| **P4** | SAST/DAST in CI/CD | Shift-left security |
| **P4** | Container image scanning | Supply chain security |

---

## Governance & Standards

### Technology Radar

| Category | Adopt | Trial | Assess | Hold |
|----------|-------|-------|--------|------|
| **Languages** | Java 23 | Kotlin | - | Java 8/11 |
| **Frameworks** | Spring Boot 3.x | Quarkus | Micronaut | Spring Boot 2.x |
| **Messaging** | RabbitMQ | - | Kafka | ActiveMQ |
| **Databases** | PostgreSQL, MongoDB | - | CockroachDB | Oracle, MySQL |
| **API** | gRPC, REST/OpenAPI | GraphQL | - | SOAP |
| **Auth** | Keycloak/OIDC | - | Auth0 | Custom JWT |
| **Observability** | OpenTelemetry | - | Datadog | ELK (legacy) |
| **Containers** | Docker, K8s | - | Nomad | VMs |

### API Governance Standards

| Standard | Requirement |
|----------|-------------|
| **API Documentation** | OpenAPI 3.x specification mandatory |
| **Versioning** | URL path versioning (`/api/v1/...`) |
| **Error Format** | RFC 7807 Problem Details |
| **Authentication** | OAuth2 Bearer tokens |
| **Contract Testing** | Proto files (gRPC) + OpenAPI (REST) |
| **Deprecation** | Minimum 6-month sunset period |
| **Rate Limiting** | Configured at API Gateway level |

### Data Governance

| Principle | Implementation |
|-----------|---------------|
| **Data Ownership** | Each service owns its bounded context data |
| **No Shared Databases** | Separate PostgreSQL databases per service |
| **Schema Versioning** | Flyway migrations with version control |
| **Event Contracts** | Shared contract package (buildingblocks/contracts) |
| **Data Privacy** | Passenger PII in dedicated service with access controls |
| **Backup Strategy** | Database-level backups per service |

---

## Total Cost of Ownership (TCO) Considerations

### Infrastructure Components (Production Estimate)

| Component | Min Instances | Resource Estimate | Monthly Cost (Cloud)* |
|-----------|:---:|-----------|------|
| API Gateway | 2 | 1 vCPU, 2GB RAM | ~$60 |
| Flight Service | 2 | 2 vCPU, 4GB RAM | ~$120 |
| Passenger Service | 2 | 1 vCPU, 2GB RAM | ~$60 |
| Booking Service | 2 | 2 vCPU, 4GB RAM | ~$120 |
| PostgreSQL (HA) | 2 | 4 vCPU, 16GB RAM | ~$400 |
| MongoDB (HA) | 3 | 4 vCPU, 8GB RAM | ~$500 |
| RabbitMQ (HA) | 3 | 2 vCPU, 4GB RAM | ~$200 |
| Redis | 2 | 2 vCPU, 4GB RAM | ~$100 |
| Keycloak | 2 | 2 vCPU, 4GB RAM | ~$120 |
| Observability Stack | varies | - | ~$300 |
| **Total (estimated)** | | | **~$1,980/month** |

*Estimates based on mid-tier cloud instances. Actual costs vary by provider and region.

### Operational Overhead

| Area | Effort | Automation Potential |
|------|--------|-------------------|
| Deployment | Medium | High (CI/CD + GitOps) |
| Monitoring | Low (with dashboards) | High (auto-alerting) |
| Incident Response | Medium | Medium (runbooks) |
| Database Management | Medium | Medium (managed services) |
| Security Patching | Medium | High (automated pipelines) |
| Capacity Planning | Low | High (HPA + metrics) |

---

## Evolution Roadmap

### Phase 1: Production Readiness (Current → 3 months)

```
□ Kubernetes deployment manifests (Helm/Kustomize)
□ CI/CD pipeline (GitHub Actions / GitLab CI)
□ Secret management (Vault / AWS Secrets Manager)
□ Production-grade Keycloak configuration
□ Database connection pooling tuning
□ RabbitMQ clustering for HA
□ Health check endpoints hardening
□ Container image optimization (multi-stage builds)
```

### Phase 2: Resilience & Scale (3 → 6 months)

```
□ Circuit breaker pattern (Resilience4j)
□ Retry policies with exponential backoff
□ Bulkhead pattern for resource isolation
□ Horizontal Pod Autoscaler (HPA) policies
□ Database read replicas for read scaling
□ CDN for static assets
□ Load testing with production-like traffic
□ Chaos engineering experiments
```

### Phase 3: Advanced Capabilities (6 → 12 months)

```
□ Service mesh (Istio/Linkerd) for mTLS + observability
□ Event schema registry (Apicurio / Confluent)
□ API versioning and lifecycle management
□ Multi-region deployment
□ Blue/green or canary deployments
□ GraphQL gateway (BFF pattern)
□ Data analytics pipeline (event streaming to data lake)
□ Feature flags for progressive rollouts
```

### Phase 4: Enterprise Platform (12+ months)

```
□ Self-service developer portal
□ Automated compliance scanning
□ Cost optimization and FinOps
□ Multi-tenancy support
□ Platform engineering team ownership
□ Internal developer platform (IDP)
```

---

## Compliance & Standards Alignment

### Framework Alignment

| Framework | Alignment | Notes |
|-----------|-----------|-------|
| **TOGAF** | Application Architecture | Bounded contexts map to TOGAF application components |
| **C4 Model** | System → Container → Component | Natural mapping to microservices architecture |
| **ISO 27001** | Security controls | Keycloak + network segmentation |
| **SOC 2** | Data access controls | Audit logging needed (Phase 2) |
| **GDPR** | Data privacy | Passenger PII isolated in own service |
| **PCI DSS** | N/A (no payment processing) | Future consideration if payments added |

### Architecture Principles Alignment

| Principle | How This Architecture Adheres |
|-----------|-------------------------------|
| **Loose Coupling** | Event-driven, no shared databases, clear contracts |
| **High Cohesion** | DDD bounded contexts, vertical slices |
| **Single Responsibility** | One service per business capability |
| **Open/Closed** | Pipeline behaviors, event consumers (extend without modify) |
| **Infrastructure as Code** | Docker Compose (evolving to K8s manifests) |
| **Cattle Not Pets** | Stateless services, replaceable instances |
| **Defense in Depth** | Gateway auth + service-level JWT validation |
| **Observability by Default** | OpenTelemetry instrumentation built-in |

---

## Key Risks & Mitigations (Enterprise Level)

| Risk | Probability | Impact | Mitigation Strategy |
|------|:-----------:|:------:|---------------------|
| Vendor lock-in | Low | Medium | Open-source stack (Spring, PostgreSQL, RabbitMQ) |
| Skill gap (Java + microservices) | Medium | High | Training investment, hire experienced engineers |
| Complexity overhead | Medium | Medium | Strong documentation, architecture fitness functions |
| Data consistency issues | Medium | High | Event replay capability, compensation transactions |
| Single point of failure (RabbitMQ) | Low | Critical | Clustering, persistent messages, monitoring |
| Security vulnerabilities | Medium | Critical | Regular dependency updates, SAST/DAST, pen testing |
| Cost escalation at scale | Medium | Medium | Right-sizing, autoscaling, reserved instances |

---

## Decision Authority Matrix

| Decision Type | Decides | Consulted | Informed |
|---------------|---------|-----------|----------|
| New bounded context / service | Enterprise Architect | App Architect, Tech Lead | Dev Team |
| Technology choice (new category) | Enterprise Architect | CTO, Security | All Teams |
| Internal pattern change | App Architect | Enterprise Architect, Dev Lead | Dev Team |
| Infrastructure scaling | Platform Team | Enterprise Architect | Service Owners |
| Security policy change | Security Architect | Enterprise Architect | All Teams |
| API breaking change | Service Owner | App Architect | Consumers |
| Database schema change | Service Owner | App Architect | Support Team |
