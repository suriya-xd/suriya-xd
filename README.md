# Hi, I'm Suriya 👋

**AI engineer building agentic systems, RAG pipelines and full-stack AI products.**

- 🛠️ Technical Project Manager at **truConsent**, on privacy-compliance products. I worked on **truFinder**, a PII discovery tool that uses a custom language model to scan enterprise databases and map where personal data lives.
- 🤖 Previously Applied AI Engineer at **CoBuildX**. I built a multi-agent legal assistant that drafts and reviews complete legal documents using an agent loop over low-cost models.
- 🎓 B.Tech, Electronics & Computer Engineering, VIT Chennai (2025)
- 🔭 Currently building a local-first ecosystem of apps that all sync into one git-backed notes repo

[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?logo=linkedin&logoColor=white)](https://www.linkedin.com/in/suriya1/)

---

## ⭐ Featured projects

### [Noetic](https://github.com/suriya-xd/Noty): local-first notes with git sync and on-device AI
Obsidian-style Markdown notes for desktop and Android. Sync runs on a git state machine in Rust (libgit2) with line-level and canvas-card merging and a conflict picker, all hidden behind "workspaces" so users never see git. Rough notes are filed with help from an **on-device embedding model** (MiniLM on ONNX Runtime) that suggests where each note belongs.
`Tauri v2` `Rust` `React` `CodeMirror 6` `ONNX Runtime` `libgit2`

### [Resume-Buddy](https://github.com/suriya-xd/Resume-Buddy): LLM resume tailoring with hallucination guardrails
A two-pass Gemini pipeline (JD analysis, then tailoring) rewrites a LaTeX resume for a job description. Deterministic guardrails diff every fact against the original, lock the preamble and whitelist macros, and a compile-and-repair loop keeps the result to one page.
`Python` `FastAPI` `Gemini` `React` `LaTeX`

### Mail Merge: serverless outreach platform on Cloudflare
One Worker with five entry points (HTTP, cron, queue, inbound email) backed by D1. It achieves exactly-once sends on an at-least-once queue, throttles through claim limits, uses a per-domain warm-up ramp that stops itself, and tracks opens, clicks and replies. 17 test suites run in the real Workers runtime. *(Private repo.)*
`TypeScript` `Cloudflare Workers` `D1` `Queues` `Hono` `React`

### [FuZa](https://github.com/suriya-xd/FuZa-Event_Hosting): football event booking platform
A player app and an organiser app sharing Supabase and a FastAPI backend. Razorpay payments are verified on the server and confirmed by webhook, Postgres RLS protects data, organiser login uses TOTP MFA, and fixtures export to `.ics`.
`React` `FastAPI` `Supabase` `PostgreSQL` `Razorpay`

---

## 🧩 More projects

| Project | What it is | Stack |
|---|---|---|
| [Harnsy](https://github.com/suriya-xd/Harnsy) | VS Code extension design: Claude interviews you before a build, and nothing enters the plan without your click. Custom MCP tools, stage gates, handoff to Claude Code | TypeScript, Claude Agent SDK |
| Crax *(private)* | Android workout tracker with an 870+ exercise library. Workouts sync as Markdown reports into Noetic | Kotlin, Compose, Room |
| Cents *(private)* | Android expense tracker that builds itself from bank SMS, with auto-tag rules, widgets and daily reports | Kotlin, Compose, Glance |
| Social-Agent *(private)* | Learns a brand's LinkedIn voice, then writes, posts and schedules posts in it | FastAPI, GPT-4o, Apify |
| [Pysch-RAG](https://github.com/suriya-xd/Pysch-RAG) | RAG over psychology papers *(in progress)*: GROBID ingestion with a golden-file parser regression suite | Python, GROBID, Qdrant |

## 🧰 Toolbox

**AI:** LLM pipelines · agents and tool use (MCP, Claude Agent SDK) · RAG · embeddings · guardrails and evals
**Languages:** Python · TypeScript · Rust · Kotlin
**Backend:** FastAPI · Hono · Supabase / PostgreSQL · Cloudflare Workers, D1, Queues
**Frontend & apps:** React · Vite · Tauri · Jetpack Compose
