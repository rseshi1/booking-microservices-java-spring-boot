# Developer Guide - Booking Microservices

> **Persona**: Software Developer working on the Booking Microservices platform.  
> **Focus**: Day-to-day development, code structure, debugging, testing, and feature implementation.

---

## Quick Start

### Prerequisites

- Java 23 (JDK)
- Maven 3.9+
- Docker & Docker Compose
- IDE (IntelliJ IDEA recommended)

### 1. Start Infrastructure

```bash
docker-compose -f ./deployments/docker-compose/docker-compose.infrastructure.yaml up -d
```

This starts: PostgreSQL, MongoDB, RabbitMQ, Redis, Keycloak, EventStoreDB, Jaeger, Prometheus, Grafana, Loki, Tempo, Kibana, OpenTelemetry Collector.

### 2. Build All Services

```bash
# From each service directory:
cd src/buildingblocks && mvn clean install
cd src/services/flight && mvn clean install
cd src/services/passenger && mvn clean install
cd src/services/booking && mvn clean install
cd src/apigateway && mvn clean install
```

### 3. Run Services

```bash
# Each in a separate terminal:
cd src/services/flight && mvn spring-boot:run
cd src/services/passenger && mvn spring-boot:run
cd src/services/booking && mvn spring-boot:run
cd src/apigateway && mvn spring-boot:run
```

### 4. Access APIs

| Service | Swagger UI | Port |
|---------|-----------|------|
| Flight | http://localhost:8085/swagger-ui/index.html | 8085 |
| Passenger | http://localhost:8012/swagger-ui/index.html | 8012 |
| Booking | http://localhost:8060/swagger-ui/index.html | 8060 |
| Gateway | http://localhost:8081 | 8081 |

### 5. Management UIs

| Service | URL | Credentials |
|---------|-----|-------------|
| RabbitMQ | http://localhost:15672 | guest/guest |
| Keycloak | http://localhost:8080 | admin/admin |
| Jaeger | http://localhost:16686 | - |
| Grafana | http://localhost:3000 | admin/admin |
| Kibana | http://localhost:5601 | - |

---

## Project Structure

```
booking-microservices-java-spring-boot/
├── src/
│   ├── apigateway/              # Spring Cloud Gateway
│   ├── buildingblocks/          # Shared library (mediator, events, security, etc.)
│   └── services/
│       ├── flight/              # Flight management microservice
│       ├── passenger/           # Passenger management microservice
│       └── booking/             # Booking orchestration microservice
├── deployments/
│   ├── docker-compose/          # Docker Compose files
│   └── configs/                 # Infrastructure configs (OTel, Prometheus, etc.)
├── assets/                      # Architecture diagrams
└── booking.rest                 # REST Client test file
```

---

## Adding a New Feature (Step-by-Step)

### Example: Adding "UpdateBooking" to Booking Service

#### 1. Create the Vertical Slice

```
src/services/booking/src/main/java/io/bookingmicroservices/booking/bookings/features/updatebooking/
├── UpdateBookingController.java
├── UpdateBookingCommand.java
├── UpdateBookingCommandHandler.java
├── UpdateBookingCommandValidator.java
├── UpdateBookingRequestDto.java
├── UpdateBookingMongoCommand.java
├── UpdateBookingMongoCommandHandler.java
└── BookingUpdatedDomainEvent.java
```

#### 2. Create the Command

```java
public record UpdateBookingCommand(
    UUID id,
    UUID flightId,
    String seatNumber
) implements ICommand<BookingDto> {}
```

#### 3. Create the Validator

```java
@Component
public class UpdateBookingCommandValidator implements IValidator<UpdateBookingCommand> {
    @Override
    public List<ValidationError> validate(UpdateBookingCommand command) {
        var errors = new ArrayList<ValidationError>();
        if (command.id() == null) {
            errors.add(new ValidationError("id", "Booking ID is required"));
        }
        return errors;
    }
}
```

#### 4. Create the Command Handler

```java
@Component
@RequiredArgsConstructor
public class UpdateBookingCommandHandler implements ICommandHandler<UpdateBookingCommand, BookingDto> {
    
    private final BookingRepository bookingRepository;
    private final IMediator mediator;
    
    @Override
    @Transactional
    public BookingDto handle(UpdateBookingCommand command) {
        var entity = bookingRepository.findById(command.id())
            .orElseThrow(() -> new NotFoundException("Booking not found"));
        
        // Update domain logic
        entity.update(command.flightId(), command.seatNumber());
        
        bookingRepository.save(entity);
        
        // Publish domain event
        mediator.publish(new BookingUpdatedDomainEvent(entity.getId()));
        
        return Mappings.toBookingDto(entity);
    }
}
```

#### 5. Create the Controller (REPR Pattern)

```java
@RestController
@RequiredArgsConstructor
@Tag(name = "Booking", description = "Booking management APIs")
public class UpdateBookingController {
    
    private final IMediator mediator;
    
    @PutMapping("/api/v1/booking/{id}")
    @Operation(summary = "Update a booking")
    public ResponseEntity<BookingDto> updateBooking(
            @PathVariable UUID id,
            @RequestBody UpdateBookingRequestDto request) {
        
        var command = new UpdateBookingCommand(id, request.flightId(), request.seatNumber());
        var result = mediator.send(command);
        return ResponseEntity.ok(result);
    }
}
```

#### 6. Create the MongoDB Sync Handler

```java
@Component
@RequiredArgsConstructor
public class UpdateBookingMongoCommandHandler implements ICommandHandler<UpdateBookingMongoCommand, Void> {
    
    private final BookingReadRepository readRepository;
    
    @Override
    public Void handle(UpdateBookingMongoCommand command) {
        var document = readRepository.findById(command.id())
            .orElse(new BookingDocument());
        document.update(command);
        readRepository.save(document);
        return null;
    }
}
```

#### 7. Add Integration Event Contract

In `src/buildingblocks`:
```java
// buildingblocks/contracts/booking/BookingUpdated.java
public record BookingUpdated(UUID id, UUID flightId, String seatNumber) 
    implements IntegrationEvent {}
```

---

## Key Development Patterns

### Mediator Usage

```java
// Sending a command (returns result)
BookingDto result = mediator.send(new CreateBookingCommand(...));

// Sending a query (returns result)
BookingDto result = mediator.send(new GetBookingByIdQuery(id));

// Publishing a notification (fire-and-forget)
mediator.publish(new BookingCreatedDomainEvent(bookingId));
```

### Domain Event Flow

```java
// 1. Domain model raises event
public class Booking extends AggregateRoot {
    public static Booking create(...) {
        var booking = new Booking(...);
        booking.addDomainEvent(new BookingCreatedDomainEvent(booking.getId()));
        return booking;
    }
}

// 2. EventMapper maps domain → integration event
public class EventMapperImpl implements EventMapper {
    @Override
    public IntegrationEvent mapToIntegrationEvent(DomainEvent domainEvent) {
        if (domainEvent instanceof BookingCreatedDomainEvent e) {
            return new BookingCreated(e.getId(), ...);
        }
        return null;
    }
}

// 3. EventDispatcher publishes to RabbitMQ automatically
```

### gRPC Client Usage (in Booking Service)

```java
// GrpcClientsConfiguration.java sets up channels
// Then inject and call:
@Component
public class CreateBookingCommandHandler {
    private final FlightServiceGrpc.FlightServiceBlockingStub flightClient;
    private final PassengerServiceGrpc.PassengerServiceBlockingStub passengerClient;
    
    public BookingDto handle(CreateBookingCommand command) {
        // Sync call to Flight Service
        var flight = flightClient.getById(GetByIdRequestDto.newBuilder()
            .setId(command.flightId().toString())
            .build());
        
        // Sync call to Passenger Service
        var passenger = passengerClient.getById(PassengerRequestDto.newBuilder()
            .setId(command.passengerId().toString())
            .build());
        
        // Reserve seat
        var seat = flightClient.reserveSeat(ReserveSeatRequestDto.newBuilder()
            .setFlightId(command.flightId().toString())
            .setSeatNumber(command.seatNumber())
            .build());
    }
}
```

---

## Testing

### Unit Tests

```bash
cd src/services/flight && mvn test
```

Uses **Mockito** for mocking dependencies and **JUnit 5** for test framework.

### Integration Tests (Testcontainers)

```bash
cd src/services/flight && mvn verify
```

Uses **Testcontainers** to spin up real PostgreSQL, MongoDB, and RabbitMQ instances for end-to-end testing.

### REST Client Tests

Use the `booking.rest` file with VS Code REST Client extension for manual API testing.

---

## Debugging Tips

### Trace a Request
1. Make a request to any service
2. Open Jaeger UI: http://localhost:16686
3. Select the service and find the trace
4. See the full call chain across services

### Check RabbitMQ Messages
1. Open RabbitMQ Management: http://localhost:15672
2. Navigate to Queues tab
3. Inspect messages in queues

### View Logs
1. Open Kibana: http://localhost:5601
2. Create index pattern for service logs
3. Filter by service name, trace ID, or error level

### Database Inspection
```bash
# Connect to PostgreSQL
docker exec -it postgres psql -U postgres

# List databases
\l

# Connect to a service DB
\c flight_write

# Query tables
SELECT * FROM flights;
```

---

## Code Conventions

| Convention | Standard |
|-----------|----------|
| Naming | CamelCase for Java, snake_case for DB columns (auto-mapped) |
| Records | Use Java records for DTOs, Commands, Queries |
| Immutability | Value Objects and Commands are immutable |
| Exceptions | Domain-specific exceptions extending `CustomException` |
| Validation | Separate validator classes per command |
| Controllers | One endpoint per controller (REPR pattern) |
| Dependencies | Constructor injection via `@RequiredArgsConstructor` |
| Annotations | Minimal - use Spring stereotypes only where needed |

---

## Common Issues & Solutions

| Issue | Solution |
|-------|----------|
| Port already in use | Check Docker containers: `docker ps` and stop conflicting ones |
| MongoDB connection refused | Ensure Docker Compose infrastructure is running |
| Keycloak token invalid | Verify Keycloak realm is configured; check JWT issuer URL |
| gRPC connection failed | Ensure target service is running and ports match |
| Flyway migration error | Check migration files in `src/main/resources/db/migration/` |
| RabbitMQ not receiving events | Verify exchange bindings in RabbitMQ Management UI |
