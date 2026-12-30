# Production Hardening & Day-2 Operations Guide

This document details the architectural safeguards, failure-mode mitigations, and operational patterns implemented in `enterprise-agentic-orchestrator`. While proof-of-concept AI systems often fail silently under load, partial outages, or strict enterprise compliance reviews, this reference blueprint addresses the most critical Day-2 production bottlenecks across communication, orchestration, data synchronization, and security.

---

## Table of Contents
- [1. L7 Load Balancing & Async Concurrency for gRPC](#1-l7-load-balancing--async-concurrency-for-grpc)
- [2. Temporal Determinism, Idempotency & Payload Limits](#2-temporal-determinism-idempotency--payload-limits)
- [3. CDC Backpressure, Dead-Letter Queues & Zero-Downtime Re-indexing](#3-cdc-backpressure-dead-letter-queues--zero-downtime-re-indexing)
- [4. Pre-Retrieval Security Filtering (Preventing Vector Leaks)](#4-pre-retrieval-security-filtering-preventing-vector-leaks)
- [5. AI Gateway High Availability & Token FinOps](#5-ai-gateway-high-availability--token-finops)
- [6. Standardized Tool Governance (MCP) & Human-in-the-Loop (HITL)](#6-standardized-tool-governance-mcp--human-in-the-loop-hitl)
- [7. Agent Memory Hygiene & GDPR / Right-to-be-Forgotten](#7-agent-memory-hygiene--gdpr--right-to-be-forgotten)
- [8. Production Readiness Checklist](#8-production-readiness-checklist)

---

## 1. L7 Load Balancing & Async Concurrency for gRPC

### The Production Failure Mode
* **Uneven Pod Traffic (HTTP/2 Pinning):** Because gRPC multiplexes multiple RPC streams over a single long-lived HTTP/2 TCP connection, standard Layer-4 load balancers (such as default Kubernetes `ClusterIP` services or AWS NLB) pin an entire client connection to a single backend pod. Scaling out `ai-inference-worker` replicas will not distribute load evenly.
* **Thread Starvation:** Blocking on slow LLM token streams or network I/O can exhaust platform thread pools in the JVM gateway or Python worker.

### Architectural Mitigations
* **Layer-7 Routing:** Deploy an L7 proxy or service mesh (**Envoy**, **Linkerd**, or **Istio**) between `core-gateway-service` and `ai-inference-worker` to balance individual gRPC requests across healthy pods, or configure client-side round-robin load balancing using headless Kubernetes DNS (`dns:///ai-inference-worker:50051`).
* **Connection Lifecycle Management:** Configure `MAX_CONNECTION_AGE` and `MAX_CONNECTION_AGE_GRACE` on the Python gRPC server so long-lived connections periodically recycle and rebalance when autoscaling events occur.
* **Non-Blocking Execution:**
  * **Java 25 (`core-gateway-service`):** Enable **Virtual Threads** (`spring.threads.virtual.enabled=true`) so high-concurrency I/O waits never block OS carrier threads.
  * **Python (`ai-inference-worker`):** Use `grpc.aio` async servers paired with `httpx.AsyncClient` for non-blocking vector queries and model gateway calls.

---

## 2. Temporal Determinism, Idempotency & Payload Limits

### The Production Failure Mode
* **History Replay Violations:** Temporal reconstructs workflow state by replaying workflow code from event history. Calling non-deterministic functions (such as `UUID.randomUUID()`, `Instant.now()`, or direct HTTP/LLM calls) inside workflow logic causes `NonDeterministicException` failures.
* **Duplicate LLM Spend:** When an LLM API times out after generating tokens—or a worker crashes right before acknowledging completion—retry policies can re-execute expensive inference calls.
* **2 MB Event History Ceiling:** Passing raw multi-megabyte PDFs, large prompt contexts, or full embedding arrays directly in Temporal activity inputs/outputs quickly hits Temporal's payload size limits and bloats persistence storage.

### Architectural Mitigations
* **Strict Workflow / Activity Separation:** Keep workflow code 100% deterministic. Isolate all gRPC inference calls, Qdrant lookups, and MCP tool invocations inside **Temporal Activities**.
* **Claim-Check Pattern (URI References Only):** Store raw documents and large intermediate artifacts in PostgreSQL or S3-compatible object storage. Pass only lightweight metadata and **object URIs** through Temporal workflow state.
* **End-to-End Idempotency Keys:** Generate a deterministic key (`{workflowId}-{activityId}-{attempt}`) inside the activity context and pass it via gRPC metadata to `ai-inference-worker` and `LiteLLM` so duplicate retries hit cached results rather than re-billing tokens.

---

## 3. CDC Backpressure, Dead-Letter Queues & Zero-Downtime Re-indexing

### The Production Failure Mode
* **Embedding Rate-Limit Storms:** A bulk SQL `UPDATE` affecting 50,000 rows in PostgreSQL floods the Write-Ahead Log (WAL) and Redpanda/Kafka topic, causing the embedding worker to slam into upstream embedding API rate limits (`429 Too Many Requests`).
* **Poison-Pill Records:** A single malformed or oversized document crashes the consumer loop repeatedly, stalling real-time synchronization for all subsequent updates.
* **Downtime During Model Upgrades:** Switching embedding models (e.g., changing vector dimensions from 1536 to 3072) breaks live similarity searches if vectors are overwritten in place.

### Architectural Mitigations
* **Transactional Outbox Pattern:** Write domain mutations and outbox events inside the same PostgreSQL transaction (`BEGIN ... COMMIT`) to eliminate dual-write inconsistencies between database state and workflow triggers.
* **Bounded Batching & Backpressure:** Configure Kafka/Redpanda consumers with `max.poll.records` caps, token-bucket rate limiters, and exponential backoff with jitter before calling embedding endpoints.
* **Dead-Letter Queue (DLQ):** Route records that fail schema validation or exceed max retry attempts to a dedicated `cdc.embeddings.dlq` topic with OpenTelemetry alert hooks, allowing healthy records to continue flowing.
* **Blue/Green Collection Aliasing in Qdrant:** Never bind application queries directly to a physical collection name. Query a Qdrant **Collection Alias** (e.g., `enterprise_docs_live` → `enterprise_docs_v1`). During an embedding model migration, backfill `enterprise_docs_v2` asynchronously and atomically swap the alias with zero downtime.

---

## 4. Pre-Retrieval Security Filtering (Preventing Vector Leaks)

### The Production Failure Mode
* **Post-Retrieval Filtering Traps:** Querying Qdrant for `top_k = 10` chunks and *then* filtering out unauthorized documents via Open Policy Agent (OPA) causes two severe issues:
  1. If the top 10 global matches belong to restricted departments, the user receives **0 results** even though authorized documents exist at rank 11+.
  2. Misconfigured error handling in post-filtering can inadvertently leak restricted snippets into the LLM prompt context.

### Architectural Mitigations
* **Mandatory Pre-Retrieval Metadata Filtering:**
  1. `core-gateway-service` extracts the verified JWT/OIDC identity claims and queries **OPA** (or **SpiceDB**) to resolve the user's authorized tenant IDs, roles, and document classifications.
  2. These security predicates are passed in the signed gRPC metadata header (`x-security-context`) to `ai-inference-worker`.
  3. `ai-inference-worker` translates those claims into a mandatory Qdrant `must` filter (`tenant_id == X AND classification IN [...]`) **inside the vector query itself**, guaranteeing unauthorized vectors are never scored or returned.
* **PII Redaction Boundary:** Run **Microsoft Presidio** before sending prompts to external LLM providers via the AI Gateway, replacing sensitive identifiers with reversible placeholders within the isolated enterprise boundary.

---

## 5. AI Gateway High Availability & Token FinOps

### The Production Failure Mode
* **Single Point of Failure & GIL Contention:** A single Python-based proxy container handling hundreds of concurrent SSE/gRPC token streams can become a CPU or Global Interpreter Lock (GIL) bottleneck.
* **Runaway Agent Loops:** A misbehaving agentic tool loop can burn thousands of dollars in API credits within minutes.

### Architectural Mitigations
* **Stateless Horizontal Scaling + Redis State:** Deploy **LiteLLM** (or **Envoy AI Gateway**) as horizontally scaled stateless replicas backed by a clustered **Redis** instance for shared rate limits, virtual API key budgets, and semantic caching.
* **Tiered Model Routing & Fallbacks:** Configure automatic fallback chains (e.g., Primary Cloud Model → Secondary Region/Provider → Self-Hosted vLLM) and route low-complexity classification tasks to smaller, lower-cost models.
* **Hard Circuit Breakers & Spend Caps:** Enforce per-tenant rate limits (`RPM` / `TPM`), maximum workflow step budgets in Temporal, and hard token caps per request.

---

## 6. Standardized Tool Governance (MCP) & Human-in-the-Loop (HITL)

### The Production Failure Mode
* **Uncontrolled Tool Execution:** Embedding raw SQL or internal REST credentials directly inside Python agent scripts creates security blind spots and tight coupling.
* **Autonomous High-Stakes Errors:** Allowing an agent to execute irreversible mutations (e.g., issuing refunds, altering customer records) without oversight creates unacceptable business risk.

### Architectural Mitigations
* **Model Context Protocol (MCP) Boundaries:** Expose enterprise capabilities (database lookups, ERP actions, ticketing) through dedicated, audited **MCP Servers** (such as Spring AI MCP Server). Every tool invocation inherits the caller's scoped OAuth token and passes through OPA authorization checks.
* **Durable Human-in-the-Loop (HITL) Gates:** For actions exceeding risk or monetary thresholds, pause the Temporal workflow using `Workflow.await()` and emit an approval event. The workflow consumes zero compute while waiting and resumes cleanly when a human reviewer submits a **Temporal Signal / Update** (or times out safely via compensation logic).

---

## 7. Agent Memory Hygiene & GDPR / Right-to-be-Forgotten

