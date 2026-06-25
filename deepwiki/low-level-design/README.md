# Low Level Design (LLD) - Booking Microservices

## 1. Internal Service Architecture

Each microservice follows the **Vertical Slice Architecture** combined with **CQRS** and **Domain-Driven Design** patterns.

![CQRS & Vertical Slice Architecture](../diagrams/low-level-cqrs-architecture.png)

## 2. Vertical Slice Structure

Each feature is a self-contained vertical slice containing all layers from controller to data access:

```
src/services/{service}/src/main/java/io/bookingmicroservices/{service}/
├── {domain}/
│   ├── features/
│   │   ├── {featureName}/
│   │   │   ├── {Feature}Controller.java        # REST endpoint (REPR pattern)
│   │   │   ├── {Feature}Command.java           # Command DTO
│   │   │   ├── {Feature}CommandHandler.java     # Write-side handler
│   │   │   ├── {Feature}CommandValidator.java   # Input validation
│   │   │   ├── {Feature}MongoCommand.java       # Read-side sync command
│   │   │   ├── {Feature}MongoCommandHandler.java # Read model updater
│   │   │   ├── {Feature}RequestDto.java         # API request DTO
│   │   │   └── {Feature}DomainEvent.java        # Domain event
│   │   └── Mappings.java                        # Entity ↔ DTO mappers
│   ├── models/
│   │   └── {Domain}.java                        # DDD Aggregate Root
│   ├── valueobjects/
│   │   └── {ValueObject}.java                   # Value Objects
│   ├── dtos/
│   │   └── {Domain}Dto.java                     # Response DTOs
│   └── exceptions/
│       └── {Domain}Exception.java               # Domain exceptions
├── data/
│   ├── jpa/
│   │   ├── entities/
│   │   │   └── {Domain}Entity.java              # JPA entity (Write model)
│   │   ├── repositories/
│   │   │   └── {Domain}Repository.java          # JPA repository
│   │   └── seeds/
│   │       └── DataSeeder.java                  # Initial data
│   └── mongo/
│       ├── documents/
│       │   └── {Domain}Document.java            # MongoDB document (Read model)
│       └── repositories/
│           └── {Domain}ReadRepository.java      # MongoDB repository
├── grpcclient/                                  # gRPC client configurations
├── grpcserver/                                  # gRPC server implementations
└── {Service}Application.java                    # Spring Boot entry point
```

## 3. Domain-Driven Design (DDD) Model

![DDD Bounded Contexts](../diagrams/ddd-bounded-contexts.png)

### 3.1 Flight Service Domain

```java
// Aggregate Root
Flight {
    FlightId id
    FlightNumber flightNumber
    AircraftId aircraftId
    AirportId departureAirportId
    AirportId arriveAirportId
    LocalDateTime departureDate
    LocalDateTime arriveDate
    double durationMinutes
    LocalDateTime flightDate
    FlightStatus status
    double price
    boolean isDeleted
}

// Related Aggregates
Aircraft { AircraftId id, String name, String model, int manufacturingYear }
Airport  { AirportId id, String name, String address, String code }
Seat     { SeatId id, String seatNumber, SeatType type, SeatClass seatClass, FlightId flightId, boolean isReserved }

// Enums
FlightStatus: FLYING, DELAY, CANCELED, COMPLETED
SeatType: WINDOW, MIDDLE, AISLE
SeatClass: FIRST_CLASS, BUSINESS, ECONOMY
```

### 3.2 Passenger Service Domain

```java
// Aggregate Root
Passenger {
    PassengerId id
    String name
    String passportNumber
    PassengerType passengerType
    int age
    boolean isDeleted
}

// Enums
PassengerType: MALE, FEMALE, BABY
```

### 3.3 Booking Service Domain

```java
// Aggregate Root
Booking {
    BookingId id
    Trip trip           // Value Object: { FlightId, String flightNumber, AircraftId, 
                        //                 AirportId departureAirportId, AirportId arriveAirportId,
                        //                 LocalDateTime flightDate, double price, String seatNumber }
    PassengerInfo passengerInfo  // Value Object: { String name }
    boolean isDeleted
}
```

## 4. CQRS Implementation Detail

### 4.1 Command Flow (Write Side)

```
HTTP Request
    │
    ▼
Controller (CreateBookingController)
    │ Maps request DTO to Command
    ▼
Mediator.send(CreateBookingCommand)
    │
    ▼
Validation Pipeline (CreateBookingCommandValidator)
    │ Validates input fields
    ▼
Command Handler (CreateBookingCommandHandler)
    │ 1. Calls Flight Service via gRPC (GetById, ReserveSeat)
    │ 2. Calls Passenger Service via gRPC (GetById)
    │ 3. Creates Booking aggregate (domain logic)
    │ 4. Maps to JPA Entity
    │ 5. Saves to PostgreSQL via BookingRepository
    │ 6. Raises BookingCreatedDomainEvent
    ▼
Event Dispatcher
    │ Dispatches domain event
    ▼
RabbitMQ Publisher (Outbox Pattern)
    │ Publishes BookingCreated integration event
    ▼
Response: BookingDto
```

### 4.2 Event Synchronization (Read Model Update)

```
RabbitMQ Consumer (Inbox Pattern)
    │ Receives BookingCreated event
    │ Deduplicates via inbox
    ▼
Mediator.send(CreateBookingMongoCommand)
    │
    ▼
CreateBookingMongoCommandHandler
    │ Maps event data to BookingDocument
    │ Saves to MongoDB (booking_read)
    ▼
Read Model Updated
```

### 4.3 Query Flow (Read Side)

```
HTTP Request (GET)
    │
    ▼
Controller
    │ Creates Query object
    ▼
Mediator.send(GetBookingQuery)
    │
    ▼
Query Handler
    │ Queries MongoDB (BookingReadRepository)
    │ Returns denormalized document
    ▼
Response: BookingDto
```

## 5. Mediator Pattern Implementation

The custom mediator implementation routes commands and queries to their handlers:

```java
// Core Interfaces
IMediator extends ISender, IPublisher
ISender { <R> R send(ICommand<R> command); <R> R send(IQuery<R> query); }
IPublisher { void publish(INotification notification); }

// Handler Interfaces  
ICommandHandler<C extends ICommand<R>, R> { R handle(C command); }
IQueryHandler<Q extends IQuery<R>, R> { R handle(Q query); }
INotificationHandler<N extends INotification> { void handle(N notification); }

// Pipeline Behaviors
IRequestPipelineBehavior<Req, Res> { Res handle(Req request, RequestHandlerDelegate<Res> next); }
INotificationPipelineBehavior<N> { void handle(N notification, NotificationHandlerDelegate next); }
```

### Pipeline Execution Order:
1. **Logging Behavior** - Logs request/response
2. **Validation Behavior** - Runs validators
3. **Handler** - Executes business logic

## 6. Event System Design

![Event-Driven Data Flow](../diagrams/event-driven-data-flow.png)

### 6.1 Event Hierarchy

```
IEvent (base interface)
├── DomainEvent          (internal to a service, triggers side effects)
├── IntegrationEvent     (published to RabbitMQ for cross-service communication)
└── InternalCommand      (internal command triggered by events)
```

### 6.2 Event Dispatcher Flow

```java
// EventDispatcher orchestrates:
1. Aggregate raises DomainEvent → stored in aggregate's uncommitted events
2. On save: EventDispatcher collects uncommitted events
3. Maps DomainEvents → IntegrationEvents (via EventMapper)
4. Publishes IntegrationEvents to RabbitMQ
5. Clears uncommitted events from aggregate
```

### 6.3 Integration Events (Contracts)

```java
// Flight Context Events
FlightCreated  { UUID id, String flightNumber, UUID aircraftId, ... }
FlightUpdated  { UUID id, String flightNumber, ... }
FlightDeleted  { UUID id }
AircraftCreated { UUID id, String name, String model, int manufacturingYear }
AirportCreated  { UUID id, String name, String address, String code }
SeatCreated    { UUID id, String seatNumber, SeatType type, SeatClass seatClass, UUID flightId }
SeatReserved   { UUID id, String seatNumber, UUID flightId }

// Passenger Context Events
PassengerCreated { UUID id, String name, String passportNumber, PassengerType type }

// Booking Context Events
BookingCreated { UUID id, UUID flightId, UUID passengerId, String seatNumber }
```

## 7. gRPC Service Definitions

### 7.1 Flight Service (gRPC Server)

```protobuf
service FlightService {
    rpc GetById(GetByIdRequestDto) returns (FlightResponseDto);
    rpc GetAvailableSeats(GetAvailableSeatsRequestDto) returns (GetAvailableSeatsResponseDto);
    rpc ReserveSeat(ReserveSeatRequestDto) returns (SeatResponseDto);
}
```

### 7.2 Passenger Service (gRPC Server)

```protobuf
service PassengerService {
    rpc GetById(PassengerRequestDto) returns (PassengerResponseDto);
}
```

## 8. Data Access Layer

### 8.1 Write Side (JPA + PostgreSQL)

- **Entity Mapping**: JPA entities with Hibernate
- **Naming Strategy**: `CamelCaseToUnderscoresNamingStrategy`
- **DDL Management**: Flyway migrations (`validate` mode - no auto-DDL)
- **Auditing**: JPA Auditor for created/modified timestamps
- **Soft Delete**: `isDeleted` flag with Hibernate global filter

### 8.2 Read Side (MongoDB)

- **Documents**: Denormalized read models
- **Repositories**: Spring Data MongoDB repositories
- **Sync**: Event-driven via RabbitMQ consumers

### 8.3 Database Schema (Write Side Example - Booking)

```sql
CREATE TABLE bookings (
    id UUID PRIMARY KEY,
    flight_id UUID NOT NULL,
    flight_number VARCHAR NOT NULL,
    aircraft_id UUID NOT NULL,
    departure_airport_id UUID NOT NULL,
    arrive_airport_id UUID NOT NULL,
    flight_date TIMESTAMP NOT NULL,
    price DECIMAL NOT NULL,
    seat_number VARCHAR NOT NULL,
    passenger_name VARCHAR NOT NULL,
    is_deleted BOOLEAN DEFAULT FALSE,
    created_at TIMESTAMP,
    created_by UUID,
    updated_at TIMESTAMP,
    last_modified_by UUID,
    version BIGINT
);
```

## 9. Security Implementation

### 9.1 Keycloak Integration

```java
// KeycloakConfiguration.java
SecurityFilterChain:
├── CSRF disabled (stateless APIs)
├── Session management: STATELESS
├── OAuth2 Resource Server with JWT
├── Custom JWT converter (roles + scopes)
└── Permit: /swagger-ui/**, /v3/api-docs/**, /actuator/**
```

### 9.2 JWT Token Flow

```
1. Client authenticates with Keycloak → receives access_token
2. Client sends request with: Authorization: Bearer <access_token>
3. API Gateway forwards to service
4. Service validates JWT via Keycloak JWKS endpoint
5. KeycloakRoleConverter extracts realm_access.roles
6. KeycloakScopeConverter extracts scope claim
7. Spring Security enforces @PreAuthorize annotations
```

## 10. API Gateway Configuration

```yaml
Spring Cloud Gateway:
├── Port: 8081
├── Routes:
│   ├── /api/flight/** → Flight Service (8085)
│   ├── /api/passenger/** → Passenger Service (8012)
│   └── /api/booking/** → Booking Service (8060)
├── Filters:
│   ├── JWT Authentication
│   ├── Rate Limiting
│   └── Request/Response Logging
└── Keycloak Integration:
    └── Token relay to downstream services
```

## 11. Booking Flow - End-to-End Sequence

![Booking Sequence Flow](../diagrams/booking-sequence-flow.png)

### Detailed Steps:

1. **Client** sends `POST /api/v1/booking` with JWT token
2. **API Gateway** validates JWT with Keycloak
3. **API Gateway** routes request to Booking Service
4. **Booking Service** creates `CreateBookingCommand` via Mediator
5. **Validation Pipeline** validates the command
6. **Command Handler** calls Flight Service via gRPC (`GetById`)
7. **Command Handler** calls Passenger Service via gRPC (`GetById`)
8. **Command Handler** reserves seat via gRPC (`ReserveSeat`)
9. **Booking aggregate** created with domain logic
10. **JPA Repository** persists to PostgreSQL
11. **Domain Event** `BookingCreatedDomainEvent` raised
12. **Event Dispatcher** publishes `BookingCreated` to RabbitMQ (Outbox)
13. **Consumer** receives event (Inbox), updates MongoDB read model
14. **Response** `BookingDto` returned to client

## 12. Error Handling Strategy

```java
// Exception Hierarchy
CustomException (base)
├── NotFoundException (404)
├── BadRequestException (400)
├── ConflictException (409)
├── ValidationException (422)
├── AggregateNotFoundException (404)
└── InternalServerException (500)

// Domain-specific Exceptions
FlightNotFoundException
PassengerNotFoundException
BookingAlreadyExistException
SeatNumberIsNotAvailableException
AircraftAlreadyExistException
InvalidAircraftIdException
```

Spring MVC's `ProblemDetails` is enabled for standardized error responses (RFC 7807).
