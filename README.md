# Sergio David Fernández Villa

**GPU Computing, Neural Graphics & Systems | C++20, Vulkan, PyTorch, WebGPU & Go | Founder @ LoveShaders**

Culiacán, Sinaloa, México · Open to engineering roles, research internships & select freelance work

[![Website](https://img.shields.io/badge/LoveShaders-loveshaders.com-ff4b4b?style=flat&logo=webgl&logoColor=white)](https://loveshaders.com/)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-Connect-0a66c2?style=flat&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/sergio-david-fern%C3%A1ndez-villa-6b86b328b/)
[![Upwork](https://img.shields.io/badge/Upwork-Hire%20me-14a800?style=flat&logo=upwork&logoColor=white)](https://www.upwork.com/freelancers/~01d17254e1cb1840bf?mp_source=share)
[![Email](https://img.shields.io/badge/Email-Contact-ea4335?style=flat&logo=gmail&logoColor=white)](mailto:sergiodavidfernandezdev@gmail.com)

---

## About me

I build real-time graphics engines, differentiable 3D pipelines, and concurrent full-stack systems. My work sits at the intersection of **low-level GPU programming** (Vulkan, WebGPU, GLSL/WGSL, Slang), **neural graphics** (Differentiable SDFs, PyTorch), and **production backend architecture** (Go, PostgreSQL).

I care about how software behaves under real load, how cleanly it talks to the GPU, and how verifiable it is in production. Whether it is a headless Vulkan experimentation engine, a sphere-tracing reconstruction pipeline, or a distributed job queue, I focus on isolating the core bottleneck and shipping systems without unnecessary abstraction.

## Focus areas

- **Real-time Graphics & Engines** — Vulkan 1.3 (C++20), WebGPU/WebGL2, GLSL, WGSL, Slang/SPIR-V, raymarching, and signed distance fields.
- **Neural Graphics & Scientific Computing** — Differentiable SDFs, Eikonal regularization, GPU-accelerated sphere tracing, and PDE/fluid simulations in PyTorch.
- **Concurrent Backends & Infrastructure** — High-throughput APIs in Go (`chi/v5`, `pgx/v5`), PostgreSQL 16, River job queues, Cloudflare R2, and Docker.
- **Web & Desktop Tooling** — React 19, TypeScript, Next.js, Tauri, Monaco Editor, node-based graphs (`@xyflow/react`), and Three.js.

## Tech stack

| Graphics & GPU | AI & Scientific Computing | Backend & Infra | Frontend & Desktop |
| --- | --- | --- | --- |
| C++20, Vulkan 1.3 (volk, VMA, SDL3) | PyTorch, NumPy | Go, chi/v5, pgx/v5 | TypeScript, React 19, Next.js |
| GLSL, WGSL, HLSL, Slang / SPIR-V | Differentiable SDFs & MoE | PostgreSQL 16, River | Tailwind CSS v4, Tauri |
| WebGPU, WebGL2, Three.js / R3F | Python, FastAPI, FAISS | Cloudflare R2, Caddy | Monaco Editor, @xyflow/react |
| Rust (`wgpu`), Dear ImGui, Unity 6 | Cross-Encoder, Rerun | Docker, Linux | Zustand, TanStack Query |

## Featured projects

### [LoveShaders](https://loveshaders.com/) — Real-time shader platform & desktop studio
Full-stack web and Tauri desktop platform for WebGL2, WebGPU, and GLSL graphics programming. Features a Monaco-powered live editor, a node-based Shader Graph (`@xyflow/react`), a 3D glTF/GLB viewer, an asset marketplace, community challenges, and scientific computing modules. Backed by Go, PostgreSQL 16, River job queues, OAuth/OTP auth, and Cloudflare R2.
`Go` · `PostgreSQL 16` · `River` · `Cloudflare R2` · `React 19` · `TypeScript` · `Tauri` · `WebGPU` · `WebGL2` · `GLSL`

### [VirtualSandbox](https://github.com/SergioDavidFernandezVilla/virtual-sandbox) — Agent-first Vulkan 1.3 graphics engine
Desktop GPU experimentation engine built in C++20 and Vulkan 1.3. Designed for both interactive work (Dear ImGui docking Project Hub) and automated agent workflows via a native C++20 MCP server (stdio/TCP). Supports declarative TOML manifests, Slang/SPIR-V compilation and reflection, persistent SSBOs, ping-pong textures, glTF 2.0 loading, and headless PNG/JSON reporting.
`C++20` · `Vulkan 1.3` · `Slang` · `SPIR-V` · `SDL3` · `Dear ImGui` · `MCP`

### Neural Graphics & Differentiable SDFs — 3D reconstruction & mesh generation
Research-oriented PyTorch implementations exploring few-view 3D object reconstruction using Differentiable Signed Distance Functions, Eikonal regularization, and GPU-accelerated sphere tracing. Includes **Mini-MeshGPT_MoE**, an experimental >1M-parameter hybrid 3D mesh generation model combining Mixture of Experts, Transformers, and SDF point-cloud conditioning.
`PyTorch` · `Differentiable SDFs` · `Sphere Tracing` · `MoE` · `Transformers` · `Rerun`

### [Webhook Stripe](https://github.com/SergioDavidFernandezVilla/webhook-guard) — Idempotent payment processing in Go
Reference implementation for high-concurrency Stripe webhook ingestion using Go, PostgreSQL 16, and River. Guarantees idempotency with transaction-level advisory locks, dead-letter recovery, and reproducible concurrency load benchmarks.
`Go` · `PostgreSQL 16` · `River` · `Stripe` · `Concurrency`

### [PixAssis](https://github.com/SergioDavidFernandezVilla/PixAssis---Production-Ready-RAG-API-with-Hybrid-Search---Metrics) — RAG API
Retrieval-Augmented Generation system featuring PDF/web ingestion, two-stage semantic retrieval (FAISS vector search + Cross-Encoder re-ranking), streamed LLM responses, OAuth, rate limiting, async MongoDB persistence, an admin CLI, and observability metrics.
`Python` · `FastAPI` · `FAISS` · `Cross-Encoder` · `MongoDB` · `OAuth`

### Su Majestad Glotona — 2.5D/3D physics-based game *(Google Play closed beta)*
Top-down slime absorption game built in Unity 6 targeting Android and PC, featuring physics-driven mechanics and incremental progression.
`Unity 6` · `C#` · `Android` · `Shaders`

## Contact

- **Website:** [loveshaders.com](https://loveshaders.com/)
- **LinkedIn:** [Sergio David Fernández Villa](https://www.linkedin.com/in/sergio-david-fern%C3%A1ndez-villa-6b86b328b/)
- **Email:** [sergiodavidfernandezdev@gmail.com](mailto:sergiodavidfernandezdev@gmail.com)
- **GitHub:** [@SergioDavidFernandezVilla](https://github.com/SergioDavidFernandezVilla)
