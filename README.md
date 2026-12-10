# Sergio David Fernández Villa

**GPU Computing, Neural Graphics & Systems | C++20, Vulkan, PyTorch, WebGPU & Go | Founder @ LoveShaders**

Culiacán, Sinaloa, México (UTC-7) · Open to engineering roles, research internships & select freelance work

[![Website](https://img.shields.io/badge/LoveShaders-loveshaders.com-ff4b4b?style=flat&logo=webgl&logoColor=white)](https://loveshaders.com/)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-Connect-0a66c2?style=flat&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/sergio-david-fern%C3%A1ndez-villa-6b86b328b/)
[![Upwork](https://img.shields.io/badge/Upwork-Hire%20me-14a800?style=flat&logo=upwork&logoColor=white)](https://www.upwork.com/freelancers/~01d17254e1cb1840bf?mp_source=share)
[![Email](https://img.shields.io/badge/Email-Contact-ea4335?style=flat&logo=gmail&logoColor=white)](mailto:sergio.david.fernandez.dev@gmail.com)

---

## About me

I build real-time graphics engines, differentiable 3D pipelines, and concurrent backend systems. My work sits at the intersection of **low-level GPU programming** (Vulkan 1.3, WebGPU, GLSL/WGSL, Slang), **neural graphics** (Differentiable SDFs, PyTorch), and **production backend architecture** (Go, PostgreSQL).

I care about how software behaves under real load, how cleanly it talks to the GPU, and how verifiable it is with reproducible benchmarks. Whether it is a headless Vulkan runtime, a sphere-tracing reconstruction pipeline, or an idempotent payment ledger, I focus on isolating the core bottleneck and shipping systems backed by measurable evidence.

## Focus areas

- **Real-time Graphics & Engines** — Vulkan 1.3 (C++20, Synchronization2, VMA), WebGPU/WebGL2, GLSL, WGSL, Slang/SPIR-V, raymarching, and signed distance fields.
- **Neural Graphics & Scientific Computing** — Differentiable SDFs, Eikonal regularization, GPU-accelerated sphere tracing, and PDE/fluid simulations in PyTorch.
- **Concurrent Backends & Infrastructure** — High-concurrency APIs in Go (`chi/v5`, `pgx/v5`), PostgreSQL 16/17, River job queues, Cloudflare R2, Caddy, Docker, and GitHub Actions CI.
- **Web & Desktop Tooling** — React 19, TypeScript, Next.js, Astro, Tauri, Monaco Editor, node-based graphs (`@xyflow/react`), and Three.js / React Three Fiber.

## Tech stack

| Graphics & GPU | AI & Scientific Computing | Backend & Infra | Frontend & Desktop |
| --- | --- | --- | --- |
| C++20, Vulkan 1.3 (volk, VMA, SDL3) | PyTorch, NumPy | Go, chi/v5, pgx/v5 | TypeScript, React 19, Next.js, Astro |
| GLSL, WGSL, HLSL, Slang / SPIR-V | Differentiable SDFs & MoE | PostgreSQL 16/17, River, MongoDB | Tailwind CSS v4, Tauri |
| WebGPU, WebGL2, Three.js / R3F | Python, FastAPI, FAISS | Cloudflare R2, Caddy, Stripe | Monaco Editor, @xyflow/react |
| EnTT, Dear ImGui, ImGuizmo, Unity 6 | CrossEncoder, Rerun | Docker, Linux, GitHub Actions | Zustand, TanStack Query |

## Featured projects

### [LoveShaders](https://loveshaders.com/) — Real-time shader platform & desktop studio
Full-stack web and Tauri desktop platform for WebGL2, WebGPU, and GLSL graphics programming.
- **Backend & Data:** 94-endpoint Go/chi API backed by 53 PostgreSQL 16 tables (53 reversible migrations), 149 Go tests (with Testcontainers integration suites passing under `-race`), and 7 River job types across 3 queues using transactional enqueueing (`InsertTx`).
- **Storage & Search:** Presigned Cloudflare R2 staging uploads with server-side validation and ETag-conditional promotion (`CopySourceIfMatch`); marketplace SQL benchmarked on 20,000 published assets (`0.31 ms` median keyset pagination at 5,000-row depth; `4.75 ms` median full-text search via partial GIN index).
- **Auth, Payments & Workspace:** Row-locked (`FOR UPDATE`) JWT refresh rotation, OAuth 2.0, RBAC, PostgreSQL-backed OTP limits, HMAC-SHA256 Stripe webhooks, plus a React 19/Tauri workspace with Monaco Editor, 3D glTF/GLB viewer, 4 GPU profiles, and a cycle-checked Shader Graph (`@xyflow/react`).

`Go` · `PostgreSQL 16` · `River` · `Cloudflare R2` · `Stripe` · `React 19` · `TypeScript` · `Tauri` · `WebGPU` · `WebGL2` · `GLSL`

### [virtualSandbox](https://github.com/SergioDavidFernandezVilla/virtual-sandbox) — Agent-first Vulkan 1.3 runtime & ECS editor
Declarative GPU experimentation engine and desktop editor built in C++20 and Vulkan 1.3 (Synchronization2, VMA, SPIRV-Reflect, SDL3, Dear ImGui, EnTT).
- **MCP Automation:** Native C++20 MCP server exposing 8 JSON-RPC 2.0 tools over stdio and TCP loopback with a synchronized command queue dispatching mutations to the main thread (`4,200` concurrent loopback responses verified with `0` errors/timeouts; `1.514 ms p95` idle across 16 clients).
- **Declarative GPU & ECS:** TOML-defined pipelines across 6 experiments (10 compute, 2 graphics passes) with fault-tolerant hot reload, measuring `0.466–0.491 ms p95` GPU pass times over 300 headless 720p frames with Vulkan validation enabled; includes an EnTT editor with stable IDs, ray picking, glTF 2.0 loading, and transactional batch Undo/Redo (`CommandBus`).

`C++20` · `Vulkan 1.3` · `Slang` · `SPIR-V` · `EnTT` · `SDL3` · `Dear ImGui` · `MCP`

### [webhook-guard](https://github.com/SergioDavidFernandezVilla/webhook-guard) — Idempotent payment webhook processor & ledger in Go
Go service for ingesting payment webhooks into an append-only ledger with strict ordering, replay protection, and gateway reconciliation, paired with a read-only Astro/Caddy observability dashboard.
- **Transactional Guarantees:** Two-phase `TX1/TX2` pipeline verifying HMAC signatures over raw payloads (300s tolerance), persisting events once (`ON CONFLICT`) with transactional River enqueueing, per-charge locking, guarded state transitions, `late_events` quarantine, and a reconciliation CLI with SHA-256 export checksums.
- **Guarded vs. Naive Benchmark:** Under 1,000 duplicate requests (500 logical events, concurrency 20), the guarded route returned `500` accepted / `500` duplicate `200`s with **`0` 5xx errors**, compared to **`500` 5xx errors** on the naive baseline; verified in CI against PostgreSQL 17.

`Go` · `PostgreSQL 17` · `River` · `Astro` · `Caddy` · `Docker` · `GitHub Actions`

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

## Contact

- **Website:** [loveshaders.com](https://loveshaders.com/)
- **LinkedIn:** [Sergio David Fernández Villa](https://www.linkedin.com/in/sergio-david-fern%C3%A1ndez-villa-6b86b328b/)
- **Email:** [sergio.david.fernandez.dev@gmail.com](mailto:sergio.david.fernandez.dev@gmail.com)
- **GitHub:** [@SergioDavidFernandezVilla](https://github.com/SergioDavidFernandezVilla)
