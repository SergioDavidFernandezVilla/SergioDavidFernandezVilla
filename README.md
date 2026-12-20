# Sergio David Fernández Villa

**AI Systems, Concurrent Backends & GPU Computing | Go, Python, C++20, LangGraph, PostgreSQL & Vulkan 1.3 | Founder @ LoveShaders**

Culiacán, Sinaloa, México (UTC-7) · Open to AI/Backend engineering roles, research internships & select freelance work

[![Website](https://img.shields.io/badge/LoveShaders-loveshaders.com-ff4b4b?style=flat&logo=webgl&logoColor=white)](https://loveshaders.com/)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-Connect-0a66c2?style=flat&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/sergio-david-fern%C3%A1ndez-villa-6b86b328b/)
[![Upwork](https://img.shields.io/badge/Upwork-Hire%20me-14a800?style=flat&logo=upwork&logoColor=white)](https://www.upwork.com/freelancers/~01d17254e1cb1840bf?mp_source=share)
[![Email](https://img.shields.io/badge/Email-Contact-ea4335?style=flat&logo=gmail&logoColor=white)](mailto:sergio.david.fernandez.dev@gmail.com)

---

## About me

I build **production AI agent systems**, **concurrent backend services**, and **GPU-native neural rendering engines**. My work spans stateful LLM workflows and evaluation harnesses (LangGraph, FastAPI, pgvector, LiteLLM, Langfuse), high-concurrency backend & cloud/IaC architecture (Go, PostgreSQL, Terraform, LocalStack, AWS/GCP/Azure), and low-level C++20/Vulkan 1.3 neural graphics runtimes.

I care about how software behaves under real load, how cleanly it isolates failure modes, and how verifiable it is with reproducible benchmarks. Whether it is a crash-resilient HITL audit agent, an idempotent payment ledger, or a 120 FPS neural 3D engine with MCP automation, I focus on isolating the core bottleneck and shipping systems backed by measurable evidence.

## Focus areas

- **AI Agent Systems & Evals** — Stateful LangGraph workflows with crash-resilient Human-in-the-Loop (HITL) checkpointing, evidence-grounding pipelines, hybrid `pgvector`/lexical RAG, multi-model routing (LiteLLM), nested tracing (Langfuse), MCP servers, and frozen evaluation benchmarks.
- **Concurrent Backends & Cloud/IaC** — High-concurrency APIs in Go (`chi/v5`, `pgx/v5`), Java 21 (`Spring Boot`), and Python (`FastAPI`), PostgreSQL 16/17, SQLite (WAL), Redis, Kafka, River job queues, Cloudflare R2, Docker, Kubernetes (Kind lab), Terraform, LocalStack, AWS/GCP/Azure, and real-service GitHub Actions CI/CD.
- **Real-Time Graphics & GPU Computing** — Vulkan 1.3 (C++20, Dynamic Rendering, Synchronization2, Reverse-Z, VMA), Slang automatic differentiation, WebGPU/WebGL2, GLSL, FP16 vectorization, HDR PBR, IBL, and declarative Render Graphs.
- **Neural Graphics & Tooling** — Differentiable & GPU-native Neural SDFs, Eikonal regularization, adaptive sphere tracing, PyTorch 3D reconstruction, plus React 19, TypeScript, Next.js 16, Tailwind CSS 4, Playwright, and Tauri desktop tooling.

## Tech stack

| AI Systems & Evals | Backend & Cloud/IaC | Graphics & GPU | Frontend & Tools |
| --- | --- | --- | --- |
| Python 3.12, LangGraph, FastAPI | Go (chi/v5, pgx/v5), Java 21, Spring Boot, Rust (Axum, Tantivy), Node.js, C# / ASP.NET Core | C++20, Vulkan 1.3 (SDL3, VMA) | TypeScript, React 19, React Native, Expo, Next.js 16 |
| Pydantic v2, LiteLLM, Langfuse, MCP | PostgreSQL 16/17, SQLite (WAL), pgvector, Redis | Slang, GLSL, WGSL, WebGPU/WebGL2 | Tailwind CSS 4, Astro, Tauri |
| FastEmbed, FAISS, CrossEncoder | Kafka, RabbitMQ, SQL Server, River, MongoDB, Cloudflare R2, Stripe | FP16 Vectorization, PBR, HDR, IBL | Playwright, Grafana k6, Monaco Editor, `@xyflow/react` |
| PyTorch, Neural SDFs, AutoDiff, MoE | Docker, Kubernetes (Kind), Terraform, LocalStack, AWS/GCP/Azure | Render Graph, EnTT, RmlUi, Unity 6 | CMake, Ninja, CTest, OpenTelemetry |

## Featured projects

### [LoveShaders](https://loveshaders.com/) — Real-time shader platform & desktop studio
Full-stack web and Tauri desktop platform for WebGL2, WebGPU, and GLSL graphics programming.
- **Backend & Data:** 94-endpoint Go/chi API backed by 53 PostgreSQL 16 tables (53 reversible migrations), 149 Go tests (with Testcontainers integration suites passing under `-race`), and 7 River job types across 3 queues using transactional enqueueing (`InsertTx`).
- **Storage & Search:** Presigned Cloudflare R2 staging uploads with server-side validation and ETag-conditional promotion (`CopySourceIfMatch`); marketplace SQL benchmarked on 20,000 published assets (`0.31 ms` median keyset pagination at 5,000-row depth; `4.75 ms` median full-text search via partial GIN index).
- **Auth, Payments & Workspace:** Row-locked (`FOR UPDATE`) JWT refresh rotation, OAuth 2.0, RBAC, PostgreSQL-backed OTP limits, HMAC-SHA256 Stripe webhooks, plus a React 19/Tauri workspace with Monaco Editor, 3D glTF/GLB viewer, 4 GPU profiles, and a cycle-checked Shader Graph (`@xyflow/react`).

`Go` · `PostgreSQL 16` · `River` · `Cloudflare R2` · `Stripe` · `React 19` · `TypeScript` · `Tauri` · `WebGPU` · `WebGL2` · `GLSL`

### [virtualSandbox](https://github.com/SergioDavidFernandezVilla/virtual-sandbox) — Real-Time Vulkan 1.3 & GPU-Native Neural Rendering Engine
Modular Vulkan 1.3 rendering engine and native ECS desktop editor built in C++20, featuring Reverse-Z HDR PBR, directional shadows, IBL, a declarative Render Graph, and GPU-native 2D/3D Neural SDF training/inference using Slang automatic differentiation and Adam optimization.
- **20.7× Neural Rendering Speedup:** Achieved **`5.81 → 120.35 FPS`** headless 720p (`6.61 → 65.84 FPS` in-editor with selection) on integrated AMD Radeon 780M graphics via vectorized FP16 inference, aligned UBOs, double-angle Fourier recurrence, adaptive sphere tracing, and single-pass selection masks (`96.1%` Forward time reduction; `99.83%` overlay reduction).
- **Fidelity, Footprint & MCP Automation:** Preserved visual fidelity at **`53.39 dB` PSNR** and **`99.73%` silhouette accuracy** with a `4.43 KB` model in a `36 MiB` headless (`100 MiB` editor) VRAM footprint; includes an EnTT/RmlUi editor and a 15-tool JSON-RPC 2.0 MCP server (`4,200` concurrent loopback responses with `0` errors; `55/55` CTest suites and `0` Vulkan SyncVal errors).

`C++20` · `Vulkan 1.3` · `Slang` · `GLSL` · `EnTT` · `SDL3` · `RmlUi` · `CMake` · `MCP (JSON-RPC 2.0)`

### [pr-sql-auditor](https://github.com/SergioDavidFernandezVilla/pr-sql-auditor) — Stateful HITL PR & PostgreSQL migration auditor with Evals
Production-oriented LangGraph agent auditing Git pull requests and PostgreSQL migrations via isolated database dry-runs, hybrid RAG, crash-resilient human approval gates, and a frozen 50-case evaluation suite.
- **Benchmarks & Evals:** Outperformed a strong-LLM baseline (`88.5%` micro-F1, `$0.46 / 100 PRs`) across 50 SHA-256-frozen cases, reaching **`90.0–94.7%` micro-F1** and up to **`98%` block accuracy** at **`76–79%` lower cost** (`$0.09–$0.11 / 100 PRs`) by pairing a fast model with deterministic PostgreSQL dry-runs and hybrid `pgvector`/lexical RAG (`384d` FastEmbed).
- **Isolated SQL Sandbox & HITL Recovery:** Executed migrations inside a network-isolated PostgreSQL 16 sandbox (restricted role, ephemeral schemas, `2s` lock / `5s` statement timeouts, autocommit cleanup for `CONCURRENTLY`), matching **`28/28` SQL outcomes** with `0` residual schemas; resumes interrupted reviews across restarts via `AsyncPostgresSaver`, transactional advisory locks (`HTTP 409` duplicate guard), and FastAPI SSE (`Last-Event-ID` reconciliation).
- **Caching, Tracing & CI:** Cut paired re-audit p95 latency by **`99.97%` (`14.7 s → 4.8 ms`)** across 10 Redis warm-cache hits (`0` LLM calls), with nested LiteLLM + Langfuse cost/latency tracing and real-service GitHub Actions CI.

`Python 3.12` · `LangGraph` · `FastAPI` · `PostgreSQL 16` · `pgvector` · `Redis` · `FastEmbed` · `LiteLLM` · `Langfuse` · `Docker` · `GitHub Actions`

### [Search Chamba](https://github.com/SergioDavidFernandezVilla/search-chamba) — Evidence-Grounded AI Job Assessment & Document Pipeline
Async human-in-the-loop LLM ingestion, evidence verification, and application workflow platform.
- **Ingestion & Evidence Grounding:** Async pipeline (`httpx` + `asyncio` with per-host locks, semaphores, and retry/backoff) ingesting 200 active company boards across 8 ATS/feed integrations with deterministic pre-filters and privacy allowlists; pairs a 40-endpoint FastAPI + 17-table SQLite (WAL) backend (`HTTP 409` OCC, SHA-256 PDF snapshots) with an anti-hallucination engine blocking fabricated metrics across bilingual (EN/ES) drafts and 1-page LaTeX PDFs (`pypdf` audited).
- **Review Workspace & Testing:** 6-view Next.js 16 / TypeScript workspace featuring a skill-gap simulator, bilingual interview rehearsal, and SQL funnel analytics with 95% Wilson intervals (`0.176 ms` median / `0.297 ms` p95 over 500 local runs), verified by 150 automated tests (126 Python, 24 Node.js) and packaged as a zero-credential Docker demo.

`Python 3.12` · `FastAPI` · `Pydantic v2` · `SQLite (WAL)` · `DeepSeek API` · `Next.js 16` · `React 19` · `TypeScript` · `Playwright` · `Docker`

### [webhook-guard](https://github.com/SergioDavidFernandezVilla/webhook-guard) — Idempotent payment webhook processor, ledger & orders outbox
Go service for ingesting payment webhooks into an append-only ledger with strict ordering, replay protection, and gateway reconciliation, paired with a read-only Astro/Caddy observability dashboard and an internal Java 21 / Spring Boot orders outbox service.
- **Transactional Guarantees:** Two-phase `TX1/TX2` pipeline verifying HMAC signatures over raw payloads (300s tolerance), persisting events once (`ON CONFLICT`) with transactional River enqueueing, per-charge locking, guarded state transitions, `late_events` quarantine, and a reconciliation CLI with SHA-256 export checksums.
- **Guarded vs. Naive Benchmark:** Under 1,000 duplicate requests (500 logical events, concurrency 20), the guarded route returned `500` accepted / `500` duplicate `200`s with **`0` 5xx errors**, compared to **`500` 5xx errors** on the naive baseline; verified in CI against PostgreSQL 17.
- **Java orders service:** Built a Java 21 and Spring Boot REST API with a PostgreSQL transactional outbox and an idempotent Apache Kafka consumer. Across three local bursts of 2,000 orders at 20 concurrent clients, median HTTP throughput was **1,691 requests/s**. Batch consumption reduced median time through verified receipt from **8.67 s to 1.42 s**.
- **Local recovery tests:** Kafka batching reduced median time through verified receipt of 2,000 orders from **8.67 s to 1.42 s**. Recovered 200/200 pending orders in 23.66 s after restarting Kafka and Java.
- **AWS lab:** Provisioned EKS, EC2 worker nodes and ECR with Terraform. Recovered **200/200 orders in 29.77 s** after restarting Kafka and the Java service, observed **13.95 s** for Kubernetes pod replacement, and measured **265 HTTP requests/s** through a kubectl port-forward with 20 clients. Verified teardown after the tests. [AWS methodology and results](https://github.com/SergioDavidFernandezVilla/webhook-guard/blob/main/docs/orders-aws.md).
- **Grafana k6:** Load-tested the orders API locally with 20 virtual users. Verified **6,000/6,000** distinct orders across three bursts at a median **1,719 requests/s** and recovered **200/200** queued orders in **21.89 s** after stopping Kafka and forcing Java to exit. [k6 benchmark and results](https://github.com/SergioDavidFernandezVilla/webhook-guard/blob/main/docs/orders-k6.md).
- **Orders operations console:** React and TypeScript UI for comparing Spring Boot order status with a Kafka-fed MongoDB read model. In Docker, 100 duplicate Kafka deliveries produced one receipt, 50/50 queued orders were projected in 3.15 s after restarting MongoDB, and 51/51 scenario receipts were rebuilt from Kafka in 1.23 s. GitHub Actions runs type-aware ESLint, TypeScript checks and the integration suite. [Architecture, tests and Codex implementation record](https://github.com/SergioDavidFernandezVilla/webhook-guard/blob/main/docs/orders-ops.md).
- **Local Kubernetes observability:** Deployed the orders service on kind with Helm, Ansible and Bash. OpenTelemetry exported request metrics to Prometheus and traces to Tempo, with a provisioned Grafana dashboard. The median k6 p95 was **67.64 ms** at 20 VUs across 3,000 requests. Restored two ready pods in **10.89 s** and recovered **200/200 orders in 6.53 s** after Kafka scale-up. [Method and raw results](https://github.com/SergioDavidFernandezVilla/webhook-guard/blob/main/docs/orders-observability.md#recorded-local-results).

- **Order reconciliation console:** Built a read-only Angular and TypeScript console with RxJS for the Spring Boot and PostgreSQL order system. Playwright verified combined filters, pagination, keyboard navigation, retry, and stale response handling in local Docker. Axe reported zero violations on the tested mobile view. [Test method and results](https://github.com/SergioDavidFernandezVilla/webhook-guard/blob/main/docs/orders-reconciliation.md).

`Go` · `Java 21` · `Spring Boot` · `PostgreSQL 17` · `Apache Kafka` · `River` · `React` · `TypeScript` · `Node.js` · `MongoDB` · `Angular` · `RxJS` · `Playwright` · `Vite` · `ESLint` · `Astro` · `Caddy` · `Docker` · `Kubernetes (kind, EKS)` · `Helm` · `Ansible` · `Bash` · `OpenTelemetry` · `Prometheus` · `Grafana` · `Tempo` · `AWS ECR` · `Terraform` · `Grafana k6` · `GitHub Actions`

### [Support SLA Lab](https://github.com/SergioDavidFernandezVilla/support-sla-lab)

Support portal with an incident queue, assignment, versioned edits and SLA breach history.
- Measured **128.34 ms median HTTP p95** across three local Grafana k6 runs at 20 virtual users, with **5,400 HTTP requests** and zero HTTP errors.
- Verified one ticket from **100 duplicate requests**, rejected **15 stale concurrent edits**, and recovered **50/50 overdue SLA jobs in 0.67 s** after restarting the worker. [Test method and raw results](https://github.com/SergioDavidFernandezVilla/support-sla-lab#local-results).
- **Enterprise SSO:** Integrated Keycloak with a Node.js/TypeScript gateway for OIDC on Support Desk and SAML 2.0 on a separate viewer. Browser tests proved SSO in both directions and server-side role enforcement. Measured **181.93 ms browser login p95** over 30 fresh contexts and **8.77 s** to restore sign-in to both apps after restarting Keycloak. Vitest covers authorization policy. [SSO method and raw results](https://github.com/SergioDavidFernandezVilla/support-sla-lab/blob/main/docs/sso.md#local-results).
- **Realtime ticket messaging:** GraphQL history and mutations, WebSocket subscriptions, and cursor replay from MySQL. Measured **235.34 ms end-to-end browser delivery p95** over 40 samples. Recovered **5/5 pending messages in 0.33 s** after reconnecting and deduplicated 20 identical writes to one message. Playwright verified thread permissions, assignment revocation and keyboard use; axe reported zero violations in the tested message section. [Method and raw results](https://github.com/SergioDavidFernandezVilla/support-sla-lab/blob/main/docs/messaging.md#recorded-local-results).

- **Local IAM:** Built a Keycloak, Node.js and TypeScript lab for tenant-scoped service accounts, immediate application permission revocation, and an append-only audit log in PostgreSQL. Vitest verified two denied token states after revocation and one state change across 12 concurrent requests. [Method and test results](https://github.com/SergioDavidFernandezVilla/support-sla-lab/blob/main/docs/iam.md).

`Python` · `Django` · `Django REST Framework` · `MySQL` · `Vue 3` · `TypeScript` · `Vite` · `Gunicorn` · `Caddy` · `Docker Compose` · `Grafana k6` · `Node.js` · `Keycloak` · `IAM` · `PostgreSQL` · `OpenID Connect (OIDC)` · `SAML 2.0` · `Vitest` · `Playwright` · `GraphQL` · `WebSockets` · `HTML` · `CSS` · `axe-core` · `GitHub Actions`

### [Payment Reconciliation Lab](https://github.com/SergioDavidFernandezVilla/payment-reconciliation-lab)

Local batch reconciliation for synthetic orders and payments, with deterministic deduplication and an auditable Kafka offset window.
- Processed **43,120 Kafka deliveries** for **20,000 synthetic orders** per run at a median **5,457 deliveries/s** across three local runs. Removed **3,920 duplicates** per run and passed **nine dbt data-quality tests**.
- Verified PostgreSQL rollback after terminating the loader inside a day replacement. Rebuilt the report in **13.57 s** through Airflow and dbt, reconciled a late payment, and rejected conflicting duplicate payloads. [Method and raw results](https://github.com/SergioDavidFernandezVilla/payment-reconciliation-lab#recorded-local-benchmark).

`Python` · `Apache Spark` · `PySpark` · `Apache Airflow` · `dbt` · `Apache Kafka` · `PostgreSQL` · `Docker Compose` · `GitHub Actions`

### [.NET Payments Ledger](https://github.com/SergioDavidFernandezVilla/dotnet-payments-ledger)

Double-entry payment ledger with C#, ASP.NET Core, SQL Server and RabbitMQ.
- Verified **3,000 balanced payments** in local k6 tests at a median **316 requests/s** and **120.33 ms HTTP p95** with 20 virtual users.
- Recovered **200/200 queued payments in 7.55 s** after restarting RabbitMQ and the API. Verified one payment and one receipt after 1,000 repeated HTTP submissions and 100 additional RabbitMQ deliveries. [Method and raw results](https://github.com/SergioDavidFernandezVilla/dotnet-payments-ledger/blob/main/docs/benchmark.md).

`C#` · `ASP.NET Core` · `.NET 11` · `SQL Server 2022` · `RabbitMQ 4.1` · `REST` · `Grafana k6` · `Docker Compose` · `GitHub Actions`

### [Rust Search Lab](https://github.com/SergioDavidFernandezVilla/rust-search-lab) — Local document search API

Rust REST API for document search with Tantivy and BM25.
- Measured **0.874 nDCG@5** across 12 labeled synthetic queries and **1.004 ms median p95** across three local k6 runs at 20 virtual users.
- Verified **5,001 indexed documents** and the latest acknowledged update across three forced process restarts. Median restart-to-verification took **511 ms**. [Benchmark method and raw results](https://github.com/SergioDavidFernandezVilla/rust-search-lab#local-benchmark)

- **Local reranking:** Used PyTorch and LangChain to raise nDCG@5 from **0.570 to 0.770** and Recall@5 from **79.17% to 95.83%** across 12 synthetic queries. Hybrid search measured **164.877 ms p95** with two k6 virtual users. Confirmed BM25 fallback on all 12 queries after stopping the reranker. [Benchmark and raw results](https://github.com/SergioDavidFernandezVilla/rust-search-lab/blob/main/docs/reranker.md).

`Rust` · `Axum` · `Tokio` · `Tantivy` · `BM25` · `REST` · `Grafana k6` · `Docker` · `GitHub Actions` · `Python` · `FastAPI` · `PyTorch` · `LangChain`

### [Incident Desk](https://github.com/SergioDavidFernandezVilla/incident-desk) — Offline incident tracking

Offline incident tracking with React Native, JavaScript, SQLite and a Node.js REST API.
- Synced **200/200 queued incidents** in **3.64 s median** across three localhost integration runs. Replaying the same operation across **100 concurrent HTTP requests** yielded one record and **99 recognized replays**.
- Verified version conflict resolution with two clients, retry after a lost HTTP response and persistence across an offline reload in Edge. Exported the Android bundle.

`React Native` · `Expo` · `JavaScript` · `SQLite` · `Node.js` · `REST` · `Playwright`

### [PixAssis](https://github.com/SergioDavidFernandezVilla/PixAssis) — Two-stage dense RAG & streaming API
FastAPI Retrieval-Augmented Generation service (15 endpoints, 10-command admin CLI) for PDF/web ingestion using 384-dim `all-MiniLM-L6-v2` embeddings, FAISS `IndexFlatL2`, configurable CrossEncoder reranking, async MongoDB (Motor) persistence, and a Next.js streaming UI with NextAuth OAuth sessions.
- **Measured Trade-offs:** Local evaluation across 40 ASGI requests and a pre-labeled query set showed CrossEncoder reranking raising **Recall@3** (`0.54 → 0.77`) and **MRR@3** (`0.58 → 0.85`), trading `16.38 ms` for `1.19 s` p95 time-to-first-chunk on CPU; offloading streaming retrieval to FastAPI's thread pool kept `/api/health` at `1.46 ms p95` under concurrent streams.

`Python` · `FastAPI` · `FAISS` · `CrossEncoder` · `MongoDB` · `Next.js` · `NextAuth`

### Neural Graphics & Differentiable SDFs — 3D reconstruction & mesh generation
Research-oriented PyTorch implementations exploring few-view 3D object reconstruction using Differentiable Signed Distance Functions, Eikonal regularization, and GPU-accelerated sphere tracing. Includes **Mini-MeshGPT_MoE**, an experimental >1M-parameter hybrid 3D mesh generation model combining Mixture of Experts, Transformers, and SDF point-cloud conditioning.

`PyTorch` · `Differentiable SDFs` · `Sphere Tracing` · `MoE` · `Transformers` · `Rerun`

### Su Majestad Glotona — 2.5D/3D physics-based game *(Google Play closed beta)*
Top-down slime absorption game built in Unity 6 (URP) targeting Android and PC, featuring physics-driven mechanics, AI competitors, dynamic arena events, and incremental progression.

`Unity 6` · `C#` · `Android` · `Shaders`

## More projects

| Project | Stack |
| --- | --- |
| [3D portfolio](https://github.com/SergioDavidFernandezVilla/portafolio) | Next.js, React, TypeScript, Three.js, React Three Fiber, Framer Motion |
| [Spring Boot web application](https://github.com/SergioDavidFernandezVilla/PROYECTO-FINAL-SPRING-BOOT-WEB-CON-POSTGRES) | Java 17, Spring Boot, Spring Security, Spring Data JPA, Thymeleaf, PostgreSQL, Maven |
| [Full-stack online store](https://github.com/SergioDavidFernandezVilla/Proyecto-1-CON-REACT-JS-Tienda_Online) | React, JavaScript, Node.js, Express, PostgreSQL |
| [Next.js storefront practice](https://github.com/SergioDavidFernandezVilla/PROJECTO-TIENDA-NEXT-JS-FRONTEND-TYPESCRIPT) | Next.js, React, TypeScript, Mongoose, styled-components |
| [Mini Messages](https://github.com/SergioDavidFernandezVilla/PROYECTO-MINi-MESSAGES-FLUTTER) | Flutter, Dart, Provider |

## Contact

- **Website:** [loveshaders.com](https://loveshaders.com/)
- **LinkedIn:** [Sergio David Fernández Villa](https://www.linkedin.com/in/sergio-david-fern%C3%A1ndez-villa-6b86b328b/)
- **Upwork:** [Top Rated / Freelance Profile](https://www.upwork.com/freelancers/~01d17254e1cb1840bf?mp_source=share)
- **Email:** [sergio.david.fernandez.dev@gmail.com](mailto:sergio.david.fernandez.dev@gmail.com)
- **GitHub:** [@SergioDavidFernandezVilla](https://github.com/SergioDavidFernandezVilla)
