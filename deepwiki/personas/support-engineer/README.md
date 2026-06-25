# Support Engineer Guide - Booking Microservices

> **Persona**: Support Engineer responsible for monitoring, troubleshooting, and maintaining the Booking Microservices platform in production.  
> **Focus**: Incident response, log analysis, monitoring, health checks, and operational procedures.

---

## System Health Overview

### Service Endpoints & Health Checks

| Service | Health Check URL | Port | Expected Status |
|---------|-----------------|------|-----------------|
| API Gateway | http://localhost:8081/actuator/health | 8081 | `{"status":"UP"}` |
| Flight Service | http://localhost:8085/actuator/health | 8085 | `{"status":"UP"}` |
| Passenger Service | http://localhost:8012/actuator/health | 8012 | `{"status":"UP"}` |
| Booking Service | http://localhost:8060/actuator/health | 8060 | `{"status":"UP"}` |

### Infrastructure Services

| Service | Health Check | Port | Dashboard |
|---------|-------------|------|-----------|
| PostgreSQL | `pg_isready -h localhost -p 5432` | 5432 | - |
| MongoDB | `mongosh --eval "db.adminCommand('ping')"` | 27017 | - |
| RabbitMQ | http://localhost:15672/api/healthchecks/node | 5672/15672 | http://localhost:15672 |
| Redis | `redis-cli ping` → PONG | 6379 | - |
| Keycloak | http://localhost:8080/health | 8080 | http://localhost:8080/admin |
| Jaeger | http://localhost:16686 | 16686 | http://localhost:16686 |
| Grafana | http://localhost:3000/api/health | 3000 | http://localhost:3000 |
| Prometheus | http://localhost:9090/-/healthy | 9090 | http://localhost:9090 |

---

## Monitoring & Observability

### Distributed Tracing (Jaeger)

**URL**: http://localhost:16686

#### How to Trace a Request:
1. Open Jaeger UI
2. Select service from dropdown (e.g., `booking`, `flight`, `passenger`)
3. Click "Find Traces"
4. Click on a trace to see the full span tree

#### Key Trace Patterns:
```
booking → flight (gRPC: GetById)
booking → passenger (gRPC: GetById)
booking → flight (gRPC: ReserveSeat)
booking → postgresql (JPA: save)
booking → rabbitmq (publish: BookingCreated)
```

#### Common Trace Issues:
| Symptom | Likely Cause |
|---------|-------------|
| Missing spans | Service not instrumented or OTel collector down |
| Long span duration | Database query slow or downstream service timeout |
| Error span (red) | Exception thrown in handler |
| Broken trace (gap) | Async event lost context propagation |

### Metrics (Prometheus + Grafana)

**Prometheus**: http://localhost:9090  
**Grafana**: http://localhost:3000

#### Key Metrics to Monitor:

```promql
# Request rate per service
rate(http_server_requests_seconds_count[5m])

# Error rate (5xx responses)
rate(http_server_requests_seconds_count{status=~"5.."}[5m])

# Request latency (p95)
histogram_quantile(0.95, rate(http_server_requests_seconds_bucket[5m]))

# JVM Heap usage
jvm_memory_used_bytes{area="heap"}

# Active database connections
hikaricp_connections_active

# RabbitMQ queue depth
rabbitmq_queue_messages_ready
```

#### Alert Thresholds (Recommended):

| Metric | Warning | Critical |
|--------|---------|----------|
| Error Rate | > 1% | > 5% |
| P95 Latency | > 2s | > 5s |
| Queue Depth | > 100 | > 1000 |
| Heap Usage | > 70% | > 90% |
| DB Connections | > 80% pool | > 95% pool |

### Log Management (Loki/Kibana)

**Kibana**: http://localhost:5601

#### Log Query Examples:

```
# Find errors for a specific service
service.name: "booking" AND level: "ERROR"

# Find logs for a specific trace
trace_id: "abc123def456"

# Find slow queries
message: "slow query" AND duration: >1000

# Find authentication failures
message: "authentication" AND level: "WARN"
```

#### Log Levels:
| Level | When Used |
|-------|-----------|
| ERROR | Unhandled exceptions, service failures |
| WARN | Recoverable issues, auth failures, timeouts |
| INFO | Request/response, business events |
| DEBUG | Detailed processing (development only) |

---

## Incident Response Playbooks

### Playbook 1: Service Not Responding

```
1. CHECK: Is the service process running?
   docker ps | grep {service-name}

2. CHECK: Can you reach the health endpoint?
   curl http://localhost:{port}/actuator/health

3. CHECK: Are dependencies healthy?
   - PostgreSQL: docker exec -it postgres pg_isready
   - MongoDB: docker exec -it mongo mongosh --eval "db.adminCommand('ping')"
   - RabbitMQ: curl http://localhost:15672/api/healthchecks/node

4. CHECK: Logs for errors
   docker logs {container-name} --tail 100

5. ACTION: Restart the service
   docker restart {container-name}

6. VERIFY: Service is back up
   curl http://localhost:{port}/actuator/health
```

### Playbook 2: Booking Creation Failing

```
1. CHECK: Trace the request in Jaeger
   - Look for error spans
   - Identify which step fails

2. COMMON FAILURES:
   a) Flight Service unreachable (gRPC timeout)
      → Check Flight Service health & logs
      → Verify gRPC port connectivity

   b) Passenger not found
      → Verify passenger exists in passenger_write DB
      → Check passenger_read MongoDB sync

   c) Seat not available
      → Check seat status in flight_write DB
      → SELECT * FROM seats WHERE flight_id = ? AND seat_number = ?

   d) Database write failure
      → Check PostgreSQL connection pool
      → Check disk space
      → Review Flyway migration status

3. CHECK: RabbitMQ for pending messages
   - Open http://localhost:15672
   - Check if messages are stuck in queues
   - Look for dead-letter queue entries
```

### Playbook 3: Events Not Being Processed

```
1. CHECK: RabbitMQ Management UI
   - Are messages accumulating in queues?
   - Are consumers connected?
   - Check dead-letter queues for failed messages

2. CHECK: Outbox Pattern
   - Query the outbox table for unprocessed events:
   SELECT * FROM outbox WHERE processed = false ORDER BY created_at;

3. CHECK: Inbox Pattern (consumer side)
   - Check inbox table for duplicate message IDs:
   SELECT * FROM inbox WHERE message_id = '{id}';

4. ACTIONS:
   - If consumer is down: Restart the consuming service
   - If messages are poisoned: Move to dead-letter, investigate payload
   - If outbox worker stuck: Check background scheduler logs

5. VERIFY: Events flowing
   - Publish test message to exchange
   - Monitor queue consumer activity
```

### Playbook 4: Authentication Failures

```
1. CHECK: Keycloak is running
   curl http://localhost:8080/health

2. CHECK: Realm configuration
   - Open http://localhost:8080/admin
   - Verify "keycloak-realm" exists
   - Check client configurations

3. CHECK: Token validation
   - Decode JWT: jwt.io
   - Verify issuer matches: http://localhost:8080/realms/keycloak-realm
   - Check token expiration

4. CHECK: JWKS endpoint accessible from services
   curl http://localhost:8080/realms/keycloak-realm/protocol/openid-connect/certs

5. COMMON ISSUES:
   - Token expired → Client needs to refresh
   - Wrong realm → Check application.yml jwk-set-uri
   - Clock skew → Sync system clocks
   - Missing roles → Check Keycloak role mappings
```

### Playbook 5: Database Performance Issues

```
1. CHECK: Connection pool status
   curl http://localhost:{port}/actuator/metrics/hikaricp.connections.active

2. CHECK: Slow queries in PostgreSQL
   docker exec -it postgres psql -U postgres -c "
     SELECT query, calls, total_time/calls as avg_time_ms
     FROM pg_stat_statements
     ORDER BY total_time DESC LIMIT 10;"

3. CHECK: MongoDB performance
   docker exec -it mongo mongosh --eval "
     db.currentOp({secs_running: {'\$gt': 5}})"

4. ACTIONS:
   - Increase connection pool size (spring.datasource.hikari.maximum-pool-size)
   - Add database indexes for slow queries
   - Review MongoDB read model document structure
   - Check for N+1 query patterns in logs
```

---

## Key Configuration Files

### Service Configuration (`application.yml`)

```yaml
# Each service has:
spring:
  datasource:
    url: jdbc:postgresql://localhost:5432/{service}_write
    username: postgres
    password: postgres
  data:
    mongodb:
      uri: mongodb://localhost:27017/{service}_read
  rabbitmq:
    host: localhost
    port: 5672
  security:
    oauth2:
      resourceserver:
        jwt:
          jwk-set-uri: http://localhost:8080/realms/keycloak-realm/protocol/openid-connect/certs
```

### Infrastructure Configuration

| File | Purpose |
|------|---------|
| `deployments/docker-compose/docker-compose.infrastructure.yaml` | All infrastructure containers |
| `deployments/configs/otel-collector-config.yaml` | OpenTelemetry pipeline configuration |
| `deployments/configs/prometheus.yaml` | Prometheus scrape targets |
| `deployments/configs/loki-config.yaml` | Loki log ingestion configuration |
| `deployments/configs/tempo.yaml` | Tempo trace storage configuration |

---

## Operational Commands

### Docker Management

```bash
# Start all infrastructure
docker-compose -f ./deployments/docker-compose/docker-compose.infrastructure.yaml up -d

# Stop all infrastructure
docker-compose -f ./deployments/docker-compose/docker-compose.infrastructure.yaml down

# View logs for a specific container
docker logs -f {container-name} --tail 200

# Check resource usage
docker stats

# Restart a specific service
docker restart {container-name}
```

### Database Operations

```bash
# PostgreSQL backup
docker exec postgres pg_dumpall -U postgres > backup_$(date +%Y%m%d).sql

# PostgreSQL restore
docker exec -i postgres psql -U postgres < backup.sql

# MongoDB backup
docker exec mongo mongodump --out /data/backup

# MongoDB restore
docker exec mongo mongorestore /data/backup

# Check Flyway migration status
# (Via service actuator endpoint)
curl http://localhost:{port}/actuator/flyway
```

### RabbitMQ Operations

```bash
# List queues and message counts
docker exec rabbitmq rabbitmqctl list_queues name messages consumers

# Purge a stuck queue
docker exec rabbitmq rabbitmqctl purge_queue {queue_name}

# List exchanges
docker exec rabbitmq rabbitmqctl list_exchanges name type

# Check cluster status
docker exec rabbitmq rabbitmqctl cluster_status
```

---

## Escalation Matrix

| Severity | Condition | Response Time | Escalate To |
|----------|-----------|---------------|-------------|
| **P1 - Critical** | All bookings failing, service completely down | Immediate | On-call + Team Lead |
| **P2 - High** | Partial failures, degraded performance (>5s latency) | 15 min | On-call engineer |
| **P3 - Medium** | Non-critical feature broken, events delayed | 1 hour | Development team |
| **P4 - Low** | Minor UI issue, non-impacting log errors | Next business day | Development team |

---

## Useful Dashboards

| Dashboard | URL | Purpose |
|-----------|-----|---------|
| Grafana - Overview | http://localhost:3000/d/overview | System-wide health |
| Grafana - JVM | http://localhost:3000/d/jvm | JVM metrics per service |
| Jaeger - Traces | http://localhost:16686 | Distributed trace search |
| RabbitMQ - Queues | http://localhost:15672/#/queues | Queue depths & consumers |
| Kibana - Logs | http://localhost:5601 | Centralized log search |
| Prometheus - Alerts | http://localhost:9090/alerts | Active alert rules |
