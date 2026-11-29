# OmniRoute

Event-driven order fulfillment and fleet routing platform built with Java 21, Spring Boot, Kafka, PostgreSQL and a JavaFX desktop client. Orders move through inventory, payment and dispatch using the Saga pattern, with automatic compensation when a step fails.

## Features

- Saga orchestration with an order state machine and an audit log of every step
- Automatic rollback: failed payments release reserved stock
- Idempotent event handling, so duplicate Kafka messages never double-charge or double-reserve
- Warehouse stock reservation with pessimistic locking
- Nearest-truck dispatch using live GPS telemetry and Haversine distance
- Kafka Streams routing engine with spatial grid indexing, as an alternative to the classic engine
- Telemetry simulator that scales to 10,000+ events per second
- Desktop client with an order timeline, a live fleet radar and an inventory view

## Architecture

```mermaid
flowchart LR
    UI[JavaFX client] --> GW[API Gateway]
    GW --> OS[Order Service<br/>Saga orchestrator]
    GW --> WS[Warehouse Service]
    GW --> FS[Fleet Routing Service]
    OS <--> K[(Kafka)]
    WS <--> K
    PS[Payment Service] <--> K
    FS <--> K
    TS[Telemetry Simulator] --> K
    OS --> DB1[(orders_db)]
    WS --> DB2[(warehouse_db)]
    PS --> DB3[(payments_db)]
```

## Saga flows

**Happy path**

![Happy path](docs/saga-happy-path.png)

**Failure and compensation**

![Compensation](docs/saga-compensation.png)

## Tech stack

Java 21, Spring Boot 3.3, Spring Cloud Gateway, Apache Kafka (KRaft) and Kafka Streams, PostgreSQL 16 with Flyway, JavaFX 21, Docker Compose, Prometheus, Grafana, Jaeger

## Run

Requires Java 21, Maven 3.9+ and Docker.

```
cd omniroute
docker compose up --build        # backend, Kafka, databases, monitoring
mvn -pl desktop-client javafx:run   # desktop client
```

Optional: `docker compose --profile streams up --build` starts the Kafka Streams routing engine.

## Test

```
mvn clean verify                 # unit and integration tests
.\omniroute\scripts\demo.ps1     # 100 random orders, then a stock consistency check
```
