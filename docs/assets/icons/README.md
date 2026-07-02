# Vendor Icon References

This project uses inline [SimpleIcons CDN](https://cdn.simpleicons.org/) URLs for vendor/product icons in wiki pages. No binary icon files are committed.

## Icon URL Map

| Vendor / Product | SimpleIcons Slug | CDN URL | Evidence |
|---|---|---|---|
| RabbitMQ | `rabbitmq` | `https://cdn.simpleicons.org/rabbitmq` | `deployments/docker-compose/docker-compose.infrastructure.yaml` line 14 |
| PostgreSQL | `postgresql` | `https://cdn.simpleicons.org/postgresql` | `deployments/docker-compose/docker-compose.infrastructure.yaml` line 29 |
| MongoDB | `mongodb` | `https://cdn.simpleicons.org/mongodb` | `deployments/docker-compose/docker-compose.infrastructure.yaml` line 73 |
| Redis | `redis` | `https://cdn.simpleicons.org/redis` | `deployments/docker-compose/docker-compose.infrastructure.yaml` line 89 |
| Jaeger | `jaeger` | `https://cdn.simpleicons.org/jaeger` | `deployments/docker-compose/docker-compose.infrastructure.yaml` line 104 |
| Zipkin | `zipkin` | `https://cdn.simpleicons.org/zipkin` | `deployments/docker-compose/docker-compose.infrastructure.yaml` line 123 |
| OpenTelemetry | `opentelemetry` | `https://cdn.simpleicons.org/opentelemetry` | `deployments/docker-compose/docker-compose.infrastructure.yaml` line 141 |
| Prometheus | `prometheus` | `https://cdn.simpleicons.org/prometheus` | `deployments/docker-compose/docker-compose.infrastructure.yaml` line 166 |
| Grafana | `grafana` | `https://cdn.simpleicons.org/grafana` | `deployments/docker-compose/docker-compose.infrastructure.yaml` line 216 |
| Elasticsearch | `elasticsearch` | `https://cdn.simpleicons.org/elasticsearch` | `deployments/docker-compose/docker-compose.infrastructure.yaml` line 286 |
| Kibana | `kibana` | `https://cdn.simpleicons.org/kibana` | `deployments/docker-compose/docker-compose.infrastructure.yaml` line 320 |
| Keycloak | `keycloak` | `https://cdn.simpleicons.org/keycloak` | `src/buildingblocks/pom.xml` (spring-boot-starter-oauth2-resource-server); `src/services/*/application.yml` |
| gRPC | `grpc` | `https://cdn.simpleicons.org/grpc` | `src/services/flight/pom.xml` (grpc-protobuf, grpc-stub) |
| Spring Boot | `springboot` | `https://cdn.simpleicons.org/springboot` | `src/buildingblocks/pom.xml` parent: spring-boot-starter-parent 3.4.1 |
| Apache Maven | `apachemaven` | `https://cdn.simpleicons.org/apachemaven` | `src/services/*/pom.xml` |

## Vendors Without Official SimpleIcons Slug

| Vendor / Product | Note | Evidence |
|---|---|---|
| EventStoreDB | No official SimpleIcons slug available. Use project logo from [eventstore.com](https://www.eventstore.com/) or textual reference only. | `deployments/docker-compose/docker-compose.infrastructure.yaml` line 53 |
| cAdvisor | No official SimpleIcons slug available. Use project logo from [github.com/google/cadvisor](https://github.com/google/cadvisor) or textual reference only. | `deployments/docker-compose/docker-compose.infrastructure.yaml` line 337 |
| Grafana Tempo | Subproject of Grafana; use Grafana icon (`grafana`). | `deployments/docker-compose/docker-compose.infrastructure.yaml` line 248 |
| Grafana Loki | Subproject of Grafana; use Grafana icon (`grafana`). | `deployments/docker-compose/docker-compose.infrastructure.yaml` line 269 |
| Lombok | No SimpleIcons slug available. | `src/services/*/pom.xml` (org.projectlombok:lombok) |
| Flyway | No SimpleIcons slug available. | `src/buildingblocks/pom.xml` (org.flywaydb:flyway-core) |
| Springdoc OpenAPI | Part of Spring ecosystem; use Spring Boot icon (`springboot`). | `src/buildingblocks/pom.xml` (org.springdoc:springdoc-openapi-starter-webmvc-ui) |
| Spring Cloud Gateway | Part of Spring ecosystem; use Spring Boot icon (`springboot`). | `src/apigateway/` module |
| Spring AMQP | Part of Spring ecosystem; use Spring Boot icon (`springboot`). | `src/buildingblocks/pom.xml` (spring-boot-starter-amqp) |
