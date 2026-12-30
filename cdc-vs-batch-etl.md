# ADR-002: Log-Based Change Data Capture (CDC) & Transactional Outbox over Batch ETL and Dual-Writes

* **Status:** Accepted
* **Date:** 2026-12-30
* **Deciders:** Enterprise Architecture & Platform Engineering
* **Relates To:** `enterprise-agentic-orchestrator` (Data Ingestion, RAG Synchronization & Event Mesh)

---

## Context

In enterprise environments, core operational state (customer records, policy rules, financial ledgers, and compliance documents) resides in established relational databases such as PostgreSQL. For our AI agents and retrieval-augmented generation (RAG) pipelines to make accurate, trustworthy decisions, updates in PostgreSQL must propagate rapidly into downstream consumers—specifically **Qdrant** (vector search), **Valkey** (cache invalidation), and **Temporal** (event-driven workflows).

Historically, teams attempt to solve this synchronization problem using one of three approaches:
1. **Scheduled Batch ETL Jobs:** Nightly or hourly scripts querying modified rows (`SELECT ... WHERE updated_at > last_run`).
2. **Application-Level Dual-Writes:** Updating PostgreSQL and immediately making an HTTP/gRPC/Kafka call to update Qdrant or publish an event within the same request handler.
3. **Database Triggers:** Writing PL/pgSQL triggers that fire synchronous network calls or queue inserts on every row mutation.

Each of these approaches introduces severe reliability, latency, or maintainability bottlenecks at enterprise scale:
* **Stale AI Context:** Batch ETL creates a 1-to-24-hour blind spot where AI agents answer questions or trigger actions based on outdated business state.
* **Data Inconsistency (Dual-Write Race Conditions):** If the application crashes or a network timeout occurs after committing to PostgreSQL—or if the PostgreSQL transaction rolls back after an event was already published—the operational database and vector store drift permanently out of sync.
* **Production Database Contention:** Frequent polling queries (`updated_at` scans) and synchronous triggers degrade CPU, I/O, and lock contention on mission-critical OLTP databases.
* **Legacy Coupling:** Requiring existing upstream services (Java/Spring Boot monoliths or third-party ERP connectors) to implement custom vector-sync logic slows adoption and creates tight coupling.

---

## Decision

We will adopt **Log-Based Change Data Capture (Debezium + Redpanda/Kafka)** paired with the **Transactional Outbox Pattern** in PostgreSQL 17 as the standard mechanism for propagating operational state changes to downstream AI, caching, and workflow systems.

1. **Passive WAL Streaming (Debezium):** Enable PostgreSQL logical replication (`wal_level = logical`) and deploy Debezium connectors to tail the Write-Ahead Log (WAL), streaming committed row-level changes into Redpanda topics in sub-second latency without modifying legacy writer applications.
2. **Transactional Outbox for Domain Events:** When `core-gateway-service` needs to emit explicit domain events (e.g., triggering a Temporal workflow or GDPR deletion cascade) alongside a business state change, it writes both the domain entity and an `outbox_events` row within the **same ACID PostgreSQL transaction**. Debezium captures the committed outbox insert and publishes it reliably.
3. **Downstream Ingestion Pipeline:** Consumers read from Redpanda with bounded batching, route unstructured attachments through **Docling** for layout-aware chunking, generate embeddings, and upsert vectors into **Qdrant** (while invalidating stale keys in **Valkey**).

---

## Alternatives Considered

### Option 1: Scheduled Batch ETL / Polling
* **Pros:** Simple to implement initially; familiar to legacy BI teams.
* **Cons:** Unacceptable data staleness for real-time AI agents; repeated polling scans add unnecessary read load to PostgreSQL; struggles to capture hard row deletes cleanly without soft-delete flags everywhere.
* **Verdict:** Rejected for real-time operational and RAG workloads (retained only for non-time-sensitive offline analytics).

### Option 2: Application-Level Dual-Writes (Postgres + Direct Qdrant/Kafka Call)
* **Pros:** No additional CDC infrastructure components required.
* **Cons:** Fundamentally unsafe without distributed two-phase commit (2PC); partial failures leave vector indexes out of sync with relational truth; forces every upstream producer to implement retry queues, embedding logic, and schema transformations.
* **Verdict:** Rejected due to high risk of silent data drift and tight producer-consumer coupling.

### Option 3: PostgreSQL `LISTEN/NOTIFY`
* **Pros:** Native to PostgreSQL; low latency without external connectors.
* **Cons:** Ephemeral—notifications are lost if no consumer is actively connected at the moment of commit; 8 KB payload limit; lacks replayability, consumer group scaling, or dead-letter queue semantics.
* **Verdict:** Rejected for durable enterprise event processing.

---

## Consequences

### Positive Consequences
* **Guaranteed Eventual Consistency:** Every committed PostgreSQL transaction is guaranteed to be captured from the WAL and delivered at-least-once to downstream consumers, eliminating dual-write bugs.
* **Zero-Code Integration for Legacy Producers:** Existing services writing to PostgreSQL require zero code changes to feed real-time RAG pipelines, search indexes, and audit logs.
* **Minimal OLTP Overhead:** Reading the sequential WAL imposes negligible CPU and I/O impact compared to polling queries.
* **Multi-Consumer Fan-Out:** A single CDC stream simultaneously powers Qdrant vector updates, Valkey cache invalidation, immutable S3/Iceberg compliance audit trails, and real-time fraud/risk scoring.

### Negative Consequences & Mitigations
* **Operational Complexity (WAL Retention & Replication Slots):** If a Debezium connector goes offline for an extended period, PostgreSQL retains unconsumed WAL segments, risking disk exhaustion.
  * *Mitigation:* Configure `max_slot_wal_keep_size` in PostgreSQL and monitor replication slot lag via OpenTelemetry/Prometheus alerts.
* **Schema Coupling on Raw Tables:** Streaming raw internal database tables directly to external consumers can break downstream parsers when internal columns are refactored.
  * *Mitigation:* Use the **Transactional Outbox table** with versioned contracts (governed via Buf/Schema Registry) for cross-team domain events, restricting raw table CDC strictly to internal ingestion workers.
* **Burst Traffic & Embedding Rate Limits:** Bulk SQL updates (e.g., migrating 50,000 rows) can flood downstream embedding APIs.
  * *Mitigation:* Enforce bounded consumer batch sizes, token-bucket rate limiters, and a dedicated Dead-Letter Queue (`cdc.embeddings.dlq`) as detailed in `docs/production-hardening.md`.

---

## When Not to Apply This Pattern

To avoid unnecessary infrastructure overhead, teams should bypass CDC and use simpler alternatives when:
* **Low-Frequency Reference Data:** Lookup tables or static policies updated weekly/monthly can be synchronized via scheduled batch jobs.
* **Ephemeral Session State:** High-churn conversational turns or temporary rate-limit counters belong in **Valkey** with TTLs rather than PostgreSQL WAL streams.
