# Juan Arese — AI Engineer

**Construyo y evalúo sistemas LLM que tienen que ser confiables:** RAG con citas verificables, agentes que usan herramientas y flujos documentales con revisión humana.

[English](README.md) · [LinkedIn](https://www.linkedin.com/in/juan-arese/) · [Email](mailto:juanareseunr@hotmail.com)

Remoto desde Rosario, Argentina · Disponible para roles **AI Engineer, Applied AI y Forward Deployed** (contractor/B2B o EOR) · Inglés C1 avanzado (incluida conversación) · Español nativo

---

## Primero, la evidencia

| Proyecto | Qué se midió | Resultado |
|---|---|---|
| **rag-sin v4** | Holdout ciego pre-registrado, 60 casos, una corrida | **53/60 = 88,3 %** (IC 95 % 77,8–94,2); informado `degradada` (2 errores finales del juez) |
| **rag-sin v4** | Confirmación sobre banco expuesto de dev/regresión, 140 casos | **132/140 = 94,3 %** (89,1–97,1); informada `degradada` (2 errores finales del juez) |
| **rag-sin-mcp** | Eval de tool-use, 26 tareas × 2 modelos | **22/26 = 84,6 %** de éxito en DeepSeek y Claude |
| **Vox 1.1** | Tool calling (50 casos × 2 reps) y memoria (30), modelo real | **64 % equivalencia / 22 % literal** en tool calling; **26,7 %** equivalencia en memoria |
| **Vox 1.1** | Latencia, corrida real con audio sintético | Primer audio **p50/p95 4,99/10,14 s** (N=25) |
| **DocAgent** | Extracción, 30 legajos sintéticos, 582 campos | **549/582 = 94,3 %** (IC 95 % 92,1–95,9); 0/20 fugas de PII; 653 tests |
| **Eval-lab ES v0.1** | 112 tareas en español × 5 modelos × 3 reps | **1.680 intentos**; pass^k con IC, costo y latencia; calibración del juez N=60, κ=0,725 (agente externo, no humano) |

Cada número sale de una corrida versionada y de un reporte reproducible. Las dos corridas de rag-sin v4 están marcadas `degradada` por el criterio estricto (dos errores finales del juez cada una) y las informo tal cual.

### Decisiones de ingeniería seleccionadas

- **Fundamentar o abstenerse:** rag-sin valida cada cita contra el registro físico del PDF, devuelve respuestas parciales nombrando la evidencia faltante y se abstiene cuando el respaldo no alcanza.
- **Evaluar antes de optimizar:** holdout ciego pre-registrado, juez independiente de otra familia de modelos, intervalos de confianza Wilson y reportes generados desde JSON versionado; las corridas con fallas quedan en el registro.
- **Human-in-the-loop por diseño:** DocAgent nunca aprueba automáticamente; la aprobación crea un snapshot inmutable y los documentos se generan solo desde ese snapshot.
- **Ejecución durable:** DocAgent P6 usa leasing y fencing en PostgreSQL, reintentos tipados con backoff, ledger de presupuesto por legajo y propagación de contexto OTel entre intentos.
- **Herramientas para agentes con sus propias evals:** `rag-sin-mcp` expone tres herramientas de solo lectura y se mide con un banco de tool-use de 26 tareas en dos modelos.
- **Bucle de voz en tiempo real:** Vox mide barge-in, VAD, memoria, tool calling y latencia por etapa; los falsos deterministas mantienen la CI rápida y las corridas con modelo real muestran las brechas.

## Proyectos flagship

### 1. [rag-sin v4](https://github.com/JuanAresse/rag-sin) — RAG verificable en español + MCP + OpenTelemetry
Sistema RAG en español sobre normativa pública de Santa Fe: **61 PDFs, 1.502 páginas, 4.961 pasajes**. Recuperación híbrida, reranking, grounding estricto, citas validadas contra la página física del PDF y abstención o respuesta parcial explícita cuando falta evidencia.

- **Evals:** holdout ciego pre-registrado de 60 casos (53/60 = 88,3 %, IC 95 % 77,8–94,2) con juez independiente de otra familia de modelos; confirmación limpia sobre dev/regresión de 140 casos (132/140 = 94,3 %, 89,1–97,1); ambas `degradada` por 2 errores finales del juez. Una calibración ciega de 40 casos la hizo un agente externo, no una persona (39 pares puntuados: 33/39 = 84,6 % de acuerdo crudo, κ=0,110); se documenta como acuerdo juez–agente, no como calibración humana.
- **Superficie para agentes:** [rag-sin-mcp 0.1.0 en PyPI](https://pypi.org/project/rag-sin-mcp/0.1.0/) (y `rag-sin` 0.1.0), imagen GHCR `ghcr.io/juanaresse/rag-sin-mcp:0.1.0`, MCP Registry oficial (`io.github.JuanAresse/rag-sin-mcp`) y [Glama](https://glama.ai/mcp/servers/JuanAresse/rag-sin). Eval de tool-use de 26 tareas en dos modelos.
- **Observabilidad:** trazas OpenTelemetry GenAI opcionales (semantic conventions v0.1.0), traza de ejemplo y ADRs.
- **Release:** [v4.0.0](https://github.com/JuanAresse/rag-sin/releases/tag/v4.0.0) (22/12/2026) · [Reporte eval MCP](https://github.com/JuanAresse/rag-sin/blob/main/docs/evaluacion-mcp-sin.md) · [Reporte v4](https://github.com/JuanAresse/rag-sin/blob/main/docs/evaluacion-final-v4-sin.md) · MIT
- **Límites:** la demo pública está deploy-ready pero sin activar; corpus acotado a 61 PDFs; holdout N=60; no es asesoramiento legal.

### 2. [Vox 1.1](https://github.com/JuanAresse/asistente-ia-voz) — agente de voz en tiempo real con evals
Asistente de voz en navegador: **FastAPI/WebSocket + React 19 + PostgreSQL 17/pgvector**, pipeline STT → LLM → TTS, barge-in, VAD, tool calling, memoria, BYOK, trazas OpenTelemetry GenAI, CI y E2E con Playwright.

- **Evals:** tool calling, 50 casos (64 % equivalencia, 22 % literal con modelo real); memoria, 30 escenarios (26,7 % equivalencia, 2/30 literal); interrupción/manos libres, 9 escenarios; reporte de latencia y costo con p50/p95 por etapa. Reporte completo: [docs/evaluacion-voz.md](https://github.com/JuanAresse/asistente-ia-voz/blob/main/docs/evaluacion-voz.md).
- **Estado:** v1.1 deploy-ready (MIT); URL pública sin activar; corrida con audio real pendiente de créditos (STT/TTS fueron falsos deterministas en las corridas medidas).

### 3. [DocAgent](https://github.com/JuanAresse/docagent-alquileres) — ingreso documental agéntico con revisión humana
Convierte una carpeta de documentos de alquiler en un legajo verificado y un contrato aprobado: extracción con evidencia y cruce OCR, reglas determinísticas, excepciones con revisión humana (sin aprobación automática), snapshot aprobado inmutable, generación DOCX/PDF y auditoría append-only. La extensión P6 agrega worker durable en PostgreSQL con reintentos, presupuestos, fencing y trazas OTel.

- **Evals (30 legajos sintéticos, 582 campos):** extracción 549/582 = 94,3 % (IC 95 % 92,1–95,9); detección de inconsistencias P/R 78,0 %/85,0 %; 0/20 fugas de PII; 0/30 straight-through por diseño; 653 tests deterministas; CI verde.
- **Límites:** solo datos sintéticos, sin usuarios reales, contratos generados en corrida real N=0. [Reporte](https://github.com/JuanAresse/docagent-alquileres/blob/main/docs/evaluacion-docagent.md) · MIT.

### 4. [Eval-lab ES v0.1](https://github.com/JuanAresse/eval-lab-es) — banco y harness abiertos en español
112 tareas en español (tool calling, RAG con evidencia insuficiente, memoria, salida estructurada, seguridad) en 5 familias de modelos × 3 repeticiones = 1.680 intentos, con pass^k, intervalos de confianza, costo y latencia. Calibración del juez: N=60, acuerdo crudo 0,867, κ=0,725 con un agente externo (no humano). [Tag v0.1.0](https://github.com/JuanAresse/eval-lab-es/releases/tag/v0.1.0) · código MIT, datos CC-BY-4.0.

## Mapa de repositorios

| Repositorio | Qué es | Estado |
|---|---|---|
| [rag-sin](https://github.com/JuanAresse/rag-sin) | RAG verificable en español + servidor MCP + trazas OTel | v4.0.0, MIT, CI verde, reportes publicados |
| [asistente-ia-voz](https://github.com/JuanAresse/asistente-ia-voz) | Agente de voz en tiempo real con evals | v1.1 deploy-ready, MIT, URL pública pendiente |
| [docagent-alquileres](https://github.com/JuanAresse/docagent-alquileres) | Ingreso documental agéntico con HITL + worker durable | v1 + P6, MIT, datos sintéticos |
| [eval-lab-es](https://github.com/JuanAresse/eval-lab-es) | Banco y harness abiertos de agentes en español | v0.1.0, MIT código / CC-BY-4.0 datos |
| [JuanAresse](https://github.com/JuanAresse/JuanAresse) | Este README de perfil (EN/ES) | Actualizado 2026-12 |
| [suc](https://github.com/JuanAresse/suc) | Tesis: integración, validación, reportes y auditoría | Código de portfolio (sin datos privados) |

## Open source

- **[opentelemetry-python-genai PR #1356](https://github.com/open-telemetry/opentelemetry-python-genai/pull/1356)** (abierto, sin mergear): ejemplo RAG en español con instrumentación, tests y README para el paquete de instrumentación de LangChain; revisado por un mantenedor, EasyCLA firmado y comentarios atendidos. Issue [#1355](https://github.com/open-telemetry/opentelemetry-python-genai/issues/1355).
- **Listados de rag-sin-mcp:** [Cline Marketplace PR #786](https://github.com/cline/marketplace/pull/786) y [awesome-mcp-servers PR #24464](https://github.com/punkpeye/awesome-mcp-servers/pull/24464) (ambos en revisión).

## Qué aporto

- **Ingeniería:** Python, FastAPI, Pydantic, SQL, PostgreSQL/pgvector, Qdrant, Docker, CI, pytest/Playwright; React 19/TypeScript. Construyo el backend, el arnés de evaluación y la operación alrededor.
- **Sistemas LLM:** RAG con trazabilidad de fuentes, tool calling, servidores MCP, memoria de agentes, bucles de voz con barge-in, flujos con revisión humana, extracción estructurada, OpenTelemetry GenAI.
- **Rigor:** tests, evals con N e intervalos de confianza, holdouts pre-registrados, ADRs, reportes generados desde JSON versionado y límites explícitos.
- **Dominio:** normativa pública, documentos inmobiliarios y procesos administrativos; relevamiento de requerimientos y docencia.

## Experiencia y formación

- **Desarrollador de Software, Nillo Solutions** (ene 2024 – nov 2026, remoto): SaaS inmobiliario; APIs, autenticación, validación de datos, automatización de generación documental, análisis de requerimientos y trato directo con clientes en proyectos entregados.
- **Tesis individual: SUC — Sistema Unificado de Consultas** (feb – oct 2026) para el Gobierno de Santa Fe: Python/FastAPI/SQLite, integración y validación de datos, consultas trazables, reportes PDF/Excel/CSV, roles y auditoría. [Código](https://github.com/JuanAresse/suc)
- **Docente de Informática, Fundación Tendrel** (ene 2025 – actualidad, part-time): clases virtuales para adultos.
- **Tecnicatura en Desarrollo de Software**, Instituto Belgrano (2023 – 2026, finalización prevista).
- Otros repositorios: [padilla-contratos](https://github.com/JuanAresse/padilla-contratos) (automatización documental con OCR; evidencia de dominio, no de IA) y [The-Maze](https://github.com/JuanAresse/The-Maze) (Unity/C#).

## Cómo trabajo

1. Defino qué significa "correcto" y construyo la evaluación antes de optimizar.
2. Informo N, intervalos de confianza y fallas; una corrida `degradada` sigue siendo `degradada`.
3. Pongo los límites al lado de los números.
4. Entrego tests, CI, Docker y runbooks con cada proyecto.

### Verificarlo vos mismo

- **rag-sin:** `make eval` verifica bancos, pre-registro, resultados JSON y reportes generados; `python -X utf8 scripts/eval_sin.py page` regenera la página estática de resultados desde JSON.
- **Vox:** `python -m evals reporte --verificar` compara el reporte publicado contra los JSON versionados.
- **DocAgent:** `pytest -q` corre la suite determinista (653 tests); `make eval` genera el reporte sobre datos sintéticos.
- **Eval-lab ES:** los reportes viven en `docs/reportes/v0.1/`; la tabla del README se regenera y verifica desde `report.json` con `python scripts/actualizar_readme_v01.py --check`.

## Límites que declaro de entrada

- Todavía no hay usuarios pagos ni tráfico de producción: son sistemas de portafolio evaluados, no despliegues de producción a escala.
- Las demos públicas de rag-sin, Vox y DocAgent están deploy-ready pero sin activar; la corrida con audio real de Vox está pendiente de créditos.
- El holdout ciego de rag-sin es N=60 y ambas corridas v4 están marcadas `degradada`; la calibración del juez usó un agente externo, no humanos.
- DocAgent usa solo archivos sintéticos; la latencia medida de Vox usó audio sintético. No afirmo años de experiencia formal en IA.

## Disponibilidad

Solo remoto, desde Rosario, Argentina (UTC−3). Tengo autorización de trabajo en Argentina y no planeo reubicarme; para empresas de EE. UU./Europa trabajo como contractor/B2B remoto o a través de un EOR. Viajes puntuales, sin problema.

Inglés C1 avanzado (incluida conversación) · Español nativo

[LinkedIn](https://www.linkedin.com/in/juan-arese/) · [Email](mailto:juanareseunr@hotmail.com)
