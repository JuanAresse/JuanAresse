# Juan Arese — AI Engineer

**I build and evaluate LLM systems that need to be right:** RAG with verifiable citations, tool-using agents, and document workflows with human review.

[Español](README.es.md) · [LinkedIn](https://www.linkedin.com/in/juan-arese/) · [Email](mailto:juanareseunr@hotmail.com)

Remote from Rosario, Argentina · Open to **AI Engineer, Applied AI and Forward Deployed** roles (contractor/B2B or EOR) · English C1 (advanced, including speaking) · Spanish native

---

## Evidence first

| Project | What was measured | Result |
|---|---|---|
| **rag-sin v4** | Pre-registered blind holdout, 60 cases, run once | **53/60 = 88.3%** (95% CI 77.8–94.2); reported `degraded` (2 final judge errors) |
| **rag-sin v4** | Confirmation run on exposed dev/regression bank, 140 cases | **132/140 = 94.3%** (89.1–97.1); reported `degraded` (2 final judge errors) |
| **rag-sin-mcp** | Tool-use eval, 26 tasks × 2 models | **22/26 = 84.6%** task success on DeepSeek and Claude |
| **Vox 1.1** | Tool calling (50 cases × 2 reps) and memory (30), real model | **64% equivalence / 22% literal** tool calling; **26.7%** memory equivalence |
| **Vox 1.1** | Latency, real-model run, synthetic audio | First-audio **p50/p95 4.99/10.14 s** (N=25) |
| **DocAgent** | Extraction, 30 synthetic rental files, 582 fields | **549/582 = 94.3%** (95% CI 92.1–95.9); 0/20 PII leaks; 653 tests |
| **Eval-lab ES v0.1** | 112 Spanish tasks × 5 models × 3 reps | **1,680 attempts**; pass^k with CIs, cost and latency; judge calibration N=60, κ=0.725 (external agent, not human) |

Every number comes from a committed run and a reproducible report. The two rag-sin v4 runs are marked `degraded` by the strict criterion (two final judge errors each), and I report them as they are.

### Selected engineering decisions

- **Ground or abstain:** rag-sin validates every citation against the physical PDF record, returns partial answers with the missing evidence named, and abstains when support is insufficient.
- **Evaluate before optimizing:** pre-registered blind holdout, an independent judge from another model family, Wilson confidence intervals and reports generated from committed JSON; failed runs stay in the record.
- **Human-in-the-loop by design:** DocAgent never auto-approves; approvals create an immutable snapshot and documents are generated only from that snapshot.
- **Durable execution:** DocAgent P6 uses PostgreSQL leasing and fencing, typed retries with backoff, a per-file budget ledger and OTel context propagation across attempts.
- **Agent tools with their own evals:** `rag-sin-mcp` exposes three read-only tools and is measured with a 26-task tool-use bank on two models.
- **Real-time voice loop:** Vox measures barge-in, VAD, memory, tool calling and per-stage latency; deterministic fakes keep CI fast and real-model runs show the remaining gaps.

## Flagship projects

### 1. [rag-sin v4](https://github.com/JuanAresse/rag-sin) — verifiable Spanish RAG + MCP + OpenTelemetry
A Spanish-language RAG system over Santa Fe public regulations: **61 PDFs, 1,502 pages, 4,961 passages**. Hybrid retrieval, reranking, strict grounding, citations validated against the physical PDF page, and explicit abstention or partial answer when evidence is missing.

- **Evals:** pre-registered 60-case blind holdout (53/60 = 88.3%, 95% CI 77.8–94.2) with an independent judge from another model family; clean 140-case dev/regression confirmation (132/140 = 94.3%, 89.1–97.1); both `degraded` by 2 final judge errors. A 40-case blind calibration was done by an external agent, not a person (39 scored pairs: 33/39 = 84.6% raw agreement, κ=0.110); it is documented as judge–agent agreement, not human calibration.
- **Agent surface:** [rag-sin-mcp 0.1.0 on PyPI](https://pypi.org/project/rag-sin-mcp/0.1.0/) (and `rag-sin` 0.1.0), GHCR `ghcr.io/juanaresse/rag-sin-mcp:0.1.0`, the official MCP Registry (`io.github.JuanAresse/rag-sin-mcp`) and [Glama](https://glama.ai/mcp/servers/JuanAresse/rag-sin). 26-task tool-use eval on two models.
- **Observability:** opt-in OpenTelemetry GenAI traces (semantic conventions v0.1.0), sample trace and ADRs.
- **Release:** [v4.0.0](https://github.com/JuanAresse/rag-sin/releases/tag/v4.0.0) (2026-12-22) · [MCP eval report](https://github.com/JuanAresse/rag-sin/blob/main/docs/evaluacion-mcp-sin.md) · [v4 report](https://github.com/JuanAresse/rag-sin/blob/main/docs/evaluacion-final-v4-sin.md) · MIT
- **Limits:** the public demo is deploy-ready but not activated; the corpus is bounded to 61 PDFs; N=60 holdout; not legal advice.

### 2. [Vox 1.1](https://github.com/JuanAresse/asistente-ia-voz) — real-time voice agent with evals
Browser voice assistant: **FastAPI/WebSocket + React 19 + PostgreSQL 17/pgvector**, STT → LLM → TTS pipeline, barge-in, VAD, tool calling, memory, BYOK, OpenTelemetry GenAI traces, CI and Playwright E2E.

- **Evals:** tool calling, 50 cases (64% equivalence, 22% literal on a real model); memory, 30 scenarios (26.7% equivalence, 2/30 literal); interruption/hands-free, 9 scenarios; latency and cost report with p50/p95 per stage. Full report: [docs/evaluacion-voz.md](https://github.com/JuanAresse/asistente-ia-voz/blob/main/docs/evaluacion-voz.md).
- **Status:** v1.1 deploy-ready (MIT); public URL not activated; the real-audio run is pending credits (STT/TTS were deterministic fakes in the measured runs).

### 3. [DocAgent](https://github.com/JuanAresse/docagent-alquileres) — agentic document intake with human review
Turns a folder of rental-application documents into a verified file and an approved contract: extraction with evidence and OCR cross-check, deterministic rules, human-in-the-loop exceptions (no auto-approval), immutable approved snapshot, DOCX/PDF generation, append-only audit. The P6 extension adds a durable PostgreSQL worker with retries, budgets, fencing and OTel traces.

- **Evals (30 synthetic files, 582 fields):** extraction 549/582 = 94.3% (95% CI 92.1–95.9); inconsistency detection P/R 78.0%/85.0%; 0/20 PII leaks; 0/30 straight-through by design; 653 deterministic tests; CI green.
- **Limits:** synthetic data only, no real users, real-run contracts generated N=0. [Report](https://github.com/JuanAresse/docagent-alquileres/blob/main/docs/evaluacion-docagent.md) · MIT.

### 4. [Eval-lab ES v0.1](https://github.com/JuanAresse/eval-lab-es) — open Spanish benchmark and harness
112 Spanish tasks (tool calling, RAG with insufficient evidence, memory, structured output, safety) run across 5 model families × 3 repetitions = 1,680 attempts, reporting pass^k with confidence intervals, cost and latency. Judge calibration: N=60, raw agreement 0.867, κ=0.725 with an external agent (not human). [Tag v0.1.0](https://github.com/JuanAresse/eval-lab-es/releases/tag/v0.1.0) · MIT code, CC-BY-4.0 data.

## Repository map

| Repository | What it is | State |
|---|---|---|
| [rag-sin](https://github.com/JuanAresse/rag-sin) | Verifiable Spanish RAG + MCP server + OTel traces | v4.0.0, MIT, CI green, reports published |
| [asistente-ia-voz](https://github.com/JuanAresse/asistente-ia-voz) | Real-time voice agent with evals | v1.1 deploy-ready, MIT, public URL pending |
| [docagent-alquileres](https://github.com/JuanAresse/docagent-alquileres) | Agentic document intake with HITL + durable worker | v1 + P6, MIT, synthetic data |
| [eval-lab-es](https://github.com/JuanAresse/eval-lab-es) | Open Spanish agent benchmark + harness | v0.1.0, MIT code / CC-BY-4.0 data |
| [JuanAresse](https://github.com/JuanAresse/JuanAresse) | This profile README (EN/ES) | Updated 2026-12 |
| [suc](https://github.com/JuanAresse/suc) | Thesis: data integration, validation, reports, audit | Portfolio code (no private data) |

## Open source

- **[opentelemetry-python-genai PR #1356](https://github.com/open-telemetry/opentelemetry-python-genai/pull/1356)** (open, not merged): Spanish RAG example with instrumentation, tests and README for the LangChain instrumentation package; reviewed by a maintainer, EasyCLA signed and review comments addressed. Issue [#1355](https://github.com/open-telemetry/opentelemetry-python-genai/issues/1355).
- **rag-sin-mcp listings:** [Cline Marketplace PR #786](https://github.com/cline/marketplace/pull/786) and [awesome-mcp-servers PR #24464](https://github.com/punkpeye/awesome-mcp-servers/pull/24464) (both in review).

## What I bring

- **Engineering:** Python, FastAPI, Pydantic, SQL, PostgreSQL/pgvector, Qdrant, Docker, CI, pytest/Playwright; React 19/TypeScript. I build the backend, the evaluation harness and the operations around them.
- **LLM systems:** RAG with provenance, tool calling, MCP servers, agent memory, barge-in voice loops, human-in-the-loop workflows, structured extraction, OpenTelemetry GenAI.
- **Rigor:** tests, evals with N and confidence intervals, pre-registered holdouts, ADRs, reports generated from committed JSON, and explicit limits.
- **Domain:** public regulation, real-estate documents and back-office processes; client requirements and teaching experience.

## Experience and education

- **Software Developer, Nillo Solutions** (Jan 2024 – Nov 2026, remote): SaaS for real estate; APIs, authentication, data validation, document generation automation, requirements analysis and direct client work on delivered projects.
- **Individual thesis: SUC — Sistema Unificado de Consultas** (Feb – Oct 2026) for the Government of Santa Fe: Python/FastAPI/SQLite, data integration and validation, traceable queries, PDF/Excel/CSV reports, roles and audit. [Code](https://github.com/JuanAresse/suc)
- **Informatics teacher, Fundación Tendrel** (Jan 2025 – present, part-time): virtual classes for adults.
- **Tecnicatura en Desarrollo de Software**, Instituto Belgrano (2023 – 2026 expected).
- Other repositories: [padilla-contratos](https://github.com/JuanAresse/padilla-contratos) (document automation with OCR; domain evidence, not AI) and [The-Maze](https://github.com/JuanAresse/The-Maze) (Unity/C#).

## How I work

1. Define what "correct" means and build the evaluation before optimizing.
2. Report N, confidence intervals and failures; a `degraded` run stays `degraded`.
3. Keep limits next to the numbers.
4. Ship tests, CI, Docker and runbooks with every project.

### Verify it yourself

- **rag-sin:** `make eval` verifica bancos, pre-registro, resultados JSON y reportes generados; `python -X utf8 scripts/eval_sin.py page` regenera la página estática de resultados desde JSON.
- **Vox:** `python -m evals reporte --verificar` checks the published report against the committed JSON results.
- **DocAgent:** `pytest -q` runs the deterministic suite (653 tests); `make eval` produces the synthetic-data report.
- **Eval-lab ES:** reports live in `docs/reportes/v0.1/`; the README table is regenerated and checked from `report.json`.

## Limits I state up front

- No paying users or production traffic yet: these are evaluated portfolio systems, not production deployments at scale.
- Public demos for rag-sin, Vox and DocAgent are deploy-ready but not activated; Vox's real-audio run is pending credits.
- rag-sin's blind holdout is N=60 and both v4 runs are marked `degraded`; judge calibration used an external agent, not humans.
- DocAgent uses synthetic files only; Vox's measured latency used synthetic audio. I do not claim years of formal AI experience.

## Availability

Remote only, from Rosario, Argentina (UTC−3). I have Argentine work authorization and no relocation plans; for US/EU companies I work as a remote contractor/B2B or through an EOR. Occasional travel is fine.

English C1 (advanced, including speaking) · Spanish native

[LinkedIn](https://www.linkedin.com/in/juan-arese/) · [Email](mailto:juanareseunr@hotmail.com)
