# Notification Service (Java & Spring Boot)

A scalable, fault-tolerant, multi-channel notification system built iteratively with **Java 21**, **Spring Boot**, **PostgreSQL**, **Redis**, and **Apache Kafka**.

This project is constructed in stages—starting from a clean synchronous REST API and evolving into an event-driven, asynchronous, production-ready distributed architecture.

---

## Tech Stack

- **Language & Framework:** Java 21, Spring Boot (Web, Data JPA, Validation, Actuator)
- **Database:** PostgreSQL
- **Cache & Coordination (Upcoming):** Redis (Idempotency / Deduplication & Distributed Rate Limiting)
- **Message Broker (Upcoming):** Apache Kafka (Async Event Streaming, Fan-Out & Dead Letter Topics)
- **Infrastructure & Observability (Upcoming):** Docker, Docker Compose, Prometheus, Grafana

---

## Architecture Overview

```text
Client ──► REST API (Controller) ──► Service Layer (Business Logic & DB State) ──► Provider Layer (Email / SMS / Push)
                                            │
                                            ▼
                                       PostgreSQL
```

- **Controller Layer (`controller/`):** Handles HTTP validation and request/response DTO mapping.
- **Service Layer (`service/`):** Orchestrates business rules, persistence, deduplication, and delivery state transitions.
- **Provider Layer (`provider/`):** Abstracts external delivery providers (SMTP/SES, Twilio, or local mock providers) behind a common interface.

---

## Iterative Engineering Roadmap

- [ ] **Stage 1: Synchronous Foundation** — Clean layered architecture, PostgreSQL persistence, and `POST /api/v1/notifications` endpoint.
- [ ] **Stage 2: Asynchronous Processing with Kafka** — Decouple HTTP ingestion from slow external delivery using Kafka producers and consumers.
- [ ] **Stage 3: Resilience & Dead Letter Topic (DLT)** — Exponential backoff retries and DLT isolation for permanently failing messages.
- [ ] **Stage 4: Idempotency & Deduplication** — Redis-backed `Idempotency-Key` enforcement + database state checks to prevent duplicate sends.
- [ ] **Stage 5: Multi-Channel Fan-Out & Templates** — Email, SMS, and Push routing based on user preferences and versioned templates.
- [ ] **Stage 6: Rate Limiting & Backpressure** — Redis Token Bucket / Sliding Window rate limiting to protect downstream providers.
- [ ] **Stage 7: Observability** — Structured JSON logging with correlation IDs, Micrometer metrics, Prometheus, and Grafana dashboards.
- [ ] **Stage 8: Service Split, Load Testing & Deployment** — Separate API and worker services, k6/JMeter benchmarks, and containerized deployment.

---

## Project Structure

```text
notification-service/
├── docker/                 # Dockerfiles and container configs
├── docs/                   # Architecture notes and diagrams
├── scripts/                # Load testing and utility scripts
├── src/main/java/backend/notification_service/
│   ├── config/             # Framework and integration configurations
│   ├── controller/         # REST API controllers
│   ├── domain/
│   │   ├── entity/         # JPA entities
│   │   └── enums/          # Channel, status, and priority enums
│   ├── dto/
│   │   ├── request/        # Inbound API payloads
│   │   └── response/       # Outbound API responses
│   ├── exception/          # Custom exceptions and global handler
│   ├── provider/           # External channel provider implementations
│   ├── repository/         # Spring Data JPA repositories
│   └── service/            # Core business logic
└── src/main/resources/
    └── application.yml     # Application configuration
```

---

## Stage Log

### Stage 1: Project Setup & Architecture *(In Progress)*
- Bootstrapped Spring Boot project with Java 21, Maven, WebMVC, Data JPA, Validation, Actuator, and PostgreSQL driver.
- Structured clean package boundaries (`controller`, `service`, `repository`, `provider`, `domain`, `dto`, `exception`).
