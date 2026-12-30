# Enterprise Agentic Orchestrator: Next-Generation Backend Reference Architecture

A reference blueprint for a **next-generation, AI-native enterprise backend**—combining deterministic core business services with durable agentic workflows, real-time Change Data Capture (CDC), low-latency gRPC communication, governed vector retrieval, and end-to-end observability.

Rather than forcing a risky rewrite of existing enterprise systems, this architecture demonstrates how organizations can bridge battle-tested relational cores (Java/PostgreSQL) with modern AI capabilities using **language- and cloud-agnostic open standards**.

---

## Table of Contents
- [Architectural Concept](#architectural-concept)
  - [Why Next-Generation Backends Matter](#why-next-generation-backends-matter)
  - [Core Architectural Pillars](#core-architectural-pillars)
  - [Technology-Agnostic & Lock-In Free Design](#technology-agnostic--lock-in-free-design)
- [System Architecture Diagram](#system-architecture-diagram)
- [Reference Technology Stack](#reference-technology-stack)
- [Repository Structure](#repository-structure)
- [Running Locally (Modular Docker Profiles)](#running-locally-modular-docker-profiles)
- [Enterprise Problems Solved](#enterprise-problems-solved)

---

## Architectural Concept

### Why Next-Generation Backends Matter
Traditional backends were built around synchronous CRUD operations and overnight batch jobs. Modern enterprise workloads require systems that act as **real-time, intelligent decision engines**—capable of coordinating long-running AI agents, reasoning over live operational state, and enforcing strict security and cost guardrails in production.

### Core Architectural Pillars
1. **Hybrid Communication (REST/SSE at the Edge, gRPC & Events Inside):** Public clients interact over standard REST and Server-Sent Events (SSE), while internal services communicate via strongly typed, low-latency **gRPC (Protobuf)** and asynchronous event streams.
2. **Durable Execution (Crash-Proof Workflows):** Multi-step business processes and LLM tool-calling loops run as stateful workflows that automatically recover from API timeouts or worker crashes without duplicating transactions or token spend.
3. **Zero-ETL Real-Time Data Mesh:** Change Data Capture (CDC) streams row-level updates from operational databases into vector indexes in milliseconds, eliminating stale RAG knowledge bases.
4. **Governed AI & FinOps Gateways:** Centralized AI gateways and policy engines enforce per-team token budgets, model fallbacks, PII masking, and document-level access control (ReBAC) before an LLM ever sees enterprise data.
5. **Deep OpenTelemetry Observability & Evals:** Unified distributed tracing propagates across polyglot services alongside automated quality, latency (TTFT), and hallucination evaluations.

### Technology-Agnostic & Lock-In Free Design
Every layer of this architecture relies on open wire protocols and multi-language SDKs—allowing enterprises to mix **Java, Python, Go, .NET, or TypeScript** across on-premise, hybrid, or multi-cloud environments without vendor lock-in:
* **Contracts & RPC:** Protobuf / gRPC & OpenAI-compatible HTTP APIs
* **Orchestration:** Polyglot durable workflow SDKs (Java, Go, Python, TypeScript, .NET)
* **Telemetry:** Vendor-neutral OpenTelemetry (`OTLP`) collectors

---

## System Architecture Diagram

```mermaid
flowchart LR
    Client["Web / Enterprise Client"] -->|REST / SSE| Gateway["Core Gateway Service<br/>(Java 25 / Spring Boot)"]
    
    subgraph Orchestration ["Durable Execution Layer"]
        Temporal["Temporal / Restate<br/>Workflow Engine"]
    end

    subgraph DataLayer ["Real-Time Data & Vector Mesh"]
        PG[("PostgreSQL 17<br/>Operational DB")]
        CDC["Debezium + Redpanda<br/>(CDC Stream)"]
        Qdrant[("Qdrant<br/>Vector Store")]
        PG -->|WAL Logs| CDC -->|Async Upsert| Qdrant
    end

    subgraph AILayer ["Polyglot AI & Governance Layer"]
        Worker["AI Inference Worker<br/>(Python / gRPC)"]
        OPA["Open Policy Agent<br/>(RBAC / ReBAC)"]
        AIGateway["LiteLLM / AI Gateway<br/>(Routing, Cache & FinOps)"]
        LLM["External / Local LLMs<br/>(Bedrock, OpenAI, vLLM)"]
    end

    subgraph Obs ["Observability & Evals"]
        OTel["OpenTelemetry Collector"]
        Phoenix["Jaeger / Dynatrace + Arize Phoenix"]
        OTel --> Phoenix
    end

    Gateway <-->|Checkpoint State| Temporal
    Gateway -->|SQL| PG
    Gateway <-->|gRPC + Protobuf| Worker
    Worker -->|Policy Check| OPA
    Worker <-->|gRPC Search| Qdrant
    Worker -->|OpenAI API| AIGateway --> LLM

    Gateway -.->|OTLP Traces| OTel
    Worker -.->|OTLP Traces & Evals| OTel
```

---

## Reference Technology Stack

| Architectural Layer | Reference Technologies | Role & Why It's Chosen |
| :--- | :--- | :--- |
| **Core Edge & Business API** | **Java 25, Spring Boot 3.4+** | High-throughput transactional APIs, REST/SSE edge endpoints, and enterprise security integration. |
| **Internal Service RPC** | **gRPC, Protocol Buffers** | Strongly typed binary contracts and low-latency bidirectional token streaming between Java and Python. |
| **Durable Orchestration** | **Temporal** (or **Restate**) | Crash-proof state machines for multi-step workflows, retries, compensation logic, and human-in-the-loop waits. |
| **Operational Database** | **PostgreSQL 17** | System-of-record for customer, policy, and transactional state with logical replication enabled. |
| **Vector & Hybrid Search** | **Qdrant** | High-speed Rust-based vector search over gRPC with rich metadata filtering for RAG pipelines. |
| **Real-Time CDC & Events** | **Debezium, Redpanda (Kafka)** | Captures database commit logs in real time to keep vector embeddings synchronized without batch ETL. |
| **AI Worker Runtime** | **Python 3.12+, `grpcio`, PydanticAI** | Isolated runtime for embedding generation, agentic tool execution, and prompt orchestration. |
| **Unified AI Gateway** | **LiteLLM** (or **Envoy AI Gateway**) | Centralizes API keys, semantic caching, rate limits, multi-provider fallbacks, and token cost tracking. |
| **Authorization & Guardrails** | **Open Policy Agent (OPA), Presidio** | Enforces fine-grained document access policies and strips PII before external model calls. |
| **Observability & Evals** | **OpenTelemetry, Arize Phoenix** | End-to-end distributed tracing across JVM/Python boundaries plus automated groundedness/drift scoring. |
| **Packaging & Testing** | **Docker Compose, Testcontainers** | Reproducible local PoC deployment and realistic integration testing. |

---

## Repository Structure

```text
enterprise-agentic-orchestrator/
├── docker-compose.yml              # Modular profiles for Core & Full Enterprise stacks
├── proto/
│   └── inference.proto             # Shared gRPC contract (streaming + trace/RBAC metadata)
├── core-gateway-service/           # Java 25 + Spring Boot (REST/SSE edge + Temporal Worker)
│   ├── pom.xml
│   └── src/main/java/...
├── ai-inference-worker/            # Python gRPC service (Qdrant retrieval + AI Gateway client)
│   ├── requirements.txt
│   └── server.py
├── governance/
│   ├── opa/                        # Rego authorization policies for document filtering
│   └── litellm/                    # Model routing, fallback & token budget config
├── docs/
│   └── adr/                        # Architecture Decision Records (trade-offs & rationale)
└── README.md
```

---

## Running Locally (Modular Docker Profiles)

To keep resource usage flexible for local demos and Proofs of Concept (PoCs), services are grouped into two **Docker Compose Profiles**:

### 1. Core Stack (Lightweight Laptop Mode)
Starts Spring Boot, the Python gRPC AI Worker, PostgreSQL, Temporal, Qdrant, and the OpenTelemetry Collector:
```bash
docker compose up --build
```

### 2. Full Enterprise Governance & Streaming Stack
Adds Redpanda, Debezium CDC, LiteLLM AI Gateway, Open Policy Agent (OPA), and Arize Phoenix for live evaluations:
```bash
docker compose --profile enterprise up --build
```

---

## Enterprise Problems Solved

| Enterprise Challenge | Architectural Solution | Business Outcome |
| :--- | :--- | :--- |
| **Fragile Legacy Integration** | Event-driven CDC + contract-first gRPC | Plugs AI capabilities into existing core databases and JVM services without a full rewrite. |
| **Stale RAG Context & Hallucinations** | Debezium real-time WAL streaming into Qdrant | AI agents always reason over up-to-the-second operational state. |
| **Silent Workflow Failures** | Temporal / Restate durable execution | Eliminates lost transactions and duplicate LLM charges during third-party outages. |
| **Data Leakage & Compliance Risk** | OPA pre-retrieval filtering + PII guardrails | Ensures users and AI agents only access records they are explicitly authorized to view. |
| **Uncontrolled AI Spend** | LiteLLM gateway + semantic caching + OTel metrics | Enforces per-department budgets, routes simple tasks to smaller models, and tracks unit economics. |
