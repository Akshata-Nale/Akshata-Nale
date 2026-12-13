# Hi, I'm Akshata Nale 👋

**Backend Engineer · Java & Spring Boot · Distributed systems · Event-driven, multi-tenant data platforms**

I build the backend of a multi-tenant data platform that stores tenant data across several database engines and serves it through REST APIs and event streams. My focus is correctness under concurrency and failure: leases and fencing, optimistic concurrency, idempotent consumers, retry and dead-letter topics, and reconciliation loops. I work in Java 21 and Spring Boot, from the API contract down to the storage engine.

📍 Hyderabad, India · 3+ years in industry

---

### 🛠️ What I work on

- **Java backend & microservices.** Spring Boot services, contract-first REST APIs (OpenAPI), asynchronous request-reply, shared domain libraries.
- **Distributed systems.** Distributed locks and leases, fencing, optimistic concurrency, leader election (ShedLock), the transactional outbox, reconciliation loops.
- **CDC & real-time processing.** Kafka, Debezium, Flink and SeaTunnel; idempotent consumers, retry and dead-letter topics, WebSocket push.
- **Data-intensive systems.** Polyglot persistence across MongoDB, TiDB, PostgreSQL/PostGIS/TimescaleDB, ClickHouse, Neo4j, Elasticsearch and Redis.
- **System design.** Multi-tenancy and tenant isolation, scheduling (Quartz), resumable large-file transfer over S3-compatible storage.

### 💼 Experience

**Gaian Solutions → Mobius Networks** · Hyderabad · *Jun 2023 – present*<br>
Member of Technical Staff III (2025–) · MTS I (2024–25) · Associate MTS I (2023–24)

Backend engineer on a multi-tenant data platform where tenants define data models, ingest records and files, and run rule-based segments, saved analytical queries and knowledge graphs across several database engines.

### ⭐ Selected work

- **Change-driven re-evaluation.** Architected a CDC pipeline (Debezium → Kafka → per-source Flink jobs) that re-evaluates rule-based segments when their source data changes.
- **Concurrent-evaluation correctness.** A Redis lease lock with atomic Lua extend/release, monotonic run IDs and a compare-and-set completion claim, so a stale run can never overwrite a newer result.
- **Durable debounced re-evaluation.** A MongoDB-backed queue that collapses bursts of changes into one evaluation per window, with lease-based claims and a ShedLock-elected sweeper.
- **Cross-service schedule convergence.** Kafka schedule commands through a transactional outbox, idempotent consumers with retry and dead-letter topics, and a reconciler that repairs drift between desired and actual Quartz state.
- **Resumable multi-GB upload.** A server-owned-offset protocol over S3-compatible multipart storage with a fail-closed single-writer lease, validated with a 20 GB upload in a dev environment.
- **Tenant isolation.** Query-level isolation across MongoDB, TiDB, PostgreSQL and Neo4j that an `OR` in user input can't widen; optimistic concurrency with bounded retry and HTTP 409.
- **Platform work.** Created a Quartz scheduling service; led the Java 8 → 21 migration path; took part in decomposing a monolith into Spring Boot microservices.

### 📈 Activity (2023 – 2026)

- **1,290+** merged pull requests
- **2,300+** distinct code changes across **45+** services and libraries
- **300+** teammates' pull requests reviewed and approved

<img src="assets/contributions-by-year.svg" alt="Contributions per year: 2023 399, 2024 3,314, 2025 2,731, 2026 to 13 December 2,520" width="560">

<sub>Most of my professional work lives in private organisation repositories, so it appears on my contribution graph as private contributions. The chart above is a dated snapshot of that calendar, not GitHub's live graph.</sub>

### 📚 Backend Engineering Learning Library

A personal, AI-assisted study library that I'm reviewing topic by topic for system-design depth: Java 21 reference implementations with tests, Mermaid diagrams, architecture decision records and an interactive visual page per topic.

| Area | Topics |
|---|---|
| High-level design | Kafka-style distributed log, distributed rate limiter, Redis-style key-value store, distributed cache, load balancer, API gateway, database sharding, URL shortener, real-time chat, CDN, ride-sharing, video streaming, e-commerce saga & outbox |
| Low-level design | HashMap internals, parking lot, ATM, chess, message queue, inventory, calendar and more (15 in total) |
| Foundations | OOP, SOLID, 8 GoF design patterns, OS and DBMS internals |
| Data | Database engineering handbook; Kafka vs Debezium vs SeaTunnel deep dive |

<sub>🔒 These repositories are private while I review them. Links will be added here as each one is published.</sub>

### 🧰 Tech stack

| Area | Technologies |
|---|---|
| **Languages** | Java (8, 11, 21), SQL, Cypher, Python |
| **Frameworks** | Spring Boot, Spring Kafka, Spring Data, Spring AOP, Quartz, WebSocket, FastAPI |
| **Data stores** | MongoDB, TiDB, PostgreSQL, PostGIS, TimescaleDB, ClickHouse, Neo4j, Elasticsearch, Redis, MinIO, Azure Blob Storage |
| **Streaming** | Apache Kafka, Apache Flink, Debezium, Apache SeaTunnel |
| **Testing & tooling** | JUnit 5, Mockito, k6, Grafana, Maven |

### 📫 Contact

[![LinkedIn](https://img.shields.io/badge/LinkedIn-akshata--nale-0A66C2?style=flat-square&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/akshata-nale)
[![Email](https://img.shields.io/badge/Email-akshatanale111%40gmail.com-D14836?style=flat-square&logo=gmail&logoColor=white)](mailto:akshatanale111@gmail.com)

Resume available on request.
