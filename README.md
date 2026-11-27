# TrackFlow — AI Engineering Company Project

[![4Geeks Academy](https://img.shields.io/badge/4Geeks-Academy-blue)](https://4geeksacademy.com)
[![AI Engineering](https://img.shields.io/badge/track-AI%20Engineering-green)](https://4geeksacademy.com/es/programas-de-carrera/ingenieria-ia)

_Transversal project of the AI Engineering Career Program — 4Geeks Academy._

> _Instrucciones disponibles en español en [README.es.md](./README.es.md)._

---

## Purpose

This monorepo holds the digital platform of **TrackFlow**, a last-mile logistics and warehouse management company operating in the
United States and Spain (warehouses in Los Angeles and Zaragoza). The company briefing is in [`CONTEXT.md`](./CONTEXT.md).

Every change aims at the same business goals: real-time visibility of the operation, fewer manual tasks and errors, a better B2B and B2C
experience, data-backed decisions, and the ability to scale and run 24/7.

---

## Current status (Milestone 09)

All milestone work is merged into `main`. What the platform includes today:

- **Business logic** in `src/` (TypeScript): inventory, carrier selection, shipments and validations. `uis/backoffice` imports it, never
  copies it.
- **Public website** (`uis/website`): Next.js landing page and the B2B application form at `/aplicar`.
- **Backoffice** (`uis/backoffice`): internal app with sign-in, sign-up and password recovery. Every module can be reached by clicking from
  the home page, through the sidebar or the module directory:
  - Operations: operations dashboard, weekly performance report, carriers, shipments and data quality.
  - Inventory: stock per SKU, inbound and outbound stock, physical count and movement history.
  - Incidents: board, new incident and CSV analysis.
  - Sales and suppliers: supplier directory, sales assistant (RAG) and RFP intake with human approval.
  - Customer experience: support chat over WebSocket with the first-line CX agent.
  - Technology: technical telemetry report.
  - Account: profile and password change.
  - Coming soon: returns and executive dashboard.
- **API** (`services/api`, FastAPI): auth with JWT, users, suppliers, incidents, inventory (Supabase/PostgreSQL with SQLModel), telemetry,
  reporting, background tasks, knowledge base, support agent and RFPs. See [`services/api/README.md`](./services/api/README.md).
- **Support agent** (`services/support_agent`, LangGraph): tools outside the RAG, guardrails, memory, rate limit and real-time chat. See
  [`services/support_agent/README.md`](./services/support_agent/README.md).
- **RFP flow** (`services/rfp_intake`, `data/pipelines/rfp_intake`): intake and routing, answer generation and evaluation, human approval
  and SSE notifications for new RFPs.
- **Background worker** (`services/tasks`, Celery + Redis): weekly performance pipeline and RFP processing, with retries and a dead letter
  queue. See [`services/tasks/README.md`](./services/tasks/README.md).
- **Data** (`data/`): Prefect pipelines, RAG over Qdrant and the monthly revenue forecasting model.
- **MCP server** (`mcps/trackflow_tools`): company tools exposed over MCP with OAuth through Keycloak. See
  [`mcps/trackflow_tools/README.md`](./mcps/trackflow_tools/README.md).
- **Security**: OWASP Top 10 audit, NIST AI security report and server hardening in [`docs/security/`](./docs/security/).
- **Coding-agent setup**: [`AGENTS.md`](./AGENTS.md) (+ `CLAUDE.md`), `memory-bank/` and `.agents/` (rules and skills).

Detailed progress, known issues and next steps: [`memory-bank/progress.md`](./memory-bank/progress.md).

---

## Repository structure

```text
sp-aie-danielrojasm-project/
├── README.md / README.es.md
├── CONTEXT.md                # TrackFlow company briefing
├── AGENTS.md                 # Coding-agent protocol (+ CLAUDE.md)
├── TESTING.md                # Test suite and how to run it
├── docker-compose.yml        # Full stack: API, UIs, Redis, worker, Qdrant, Keycloak, MCP...
├── .agents/                  # Coding-agent rules and skills
├── memory-bank/              # Persistent context for coding agents
├── src/                      # Business logic (TypeScript)
├── uis/                      # website, backoffice, talent-pipeline-tracker
├── services/                 # api, support_agent, rfp_intake, reporting, tasks, jobs, telemetry
├── mcps/                     # MCP server with the company tools
├── data/                     # raw, process, pipelines, eval
├── docs/                     # Architecture, RAG, agent memory, telemetry, security, knowledge base
├── infra/                    # Keycloak realm, scheduler, server hardening
├── tests/                    # Python test suite (pytest)
├── agents/                   # Agent patterns/templates and tools docs
├── packages/shared/          # Shared package (@repo/shared-types)
├── scripts/                  # Scripts (nightly export, etc.)
├── internal/, shared/, skills/, workflows/
```

---

## How to start

Requirements: Docker, Node.js and [uv](https://docs.astral.sh/uv/). Variables go in the root `.env` (template in
[`.env.example`](./.env.example)).

### Full stack with Docker

```bash
cp .env.example .env          # fill in the values
docker compose up -d
```

| Service        | URL                            |
| -------------- | ------------------------------ |
| Website        | http://localhost:3000          |
| Backoffice     | http://localhost:3001          |
| API (docs)     | http://localhost:8000/docs     |
| MCP server     | http://localhost:8001          |
| Keycloak       | http://localhost:8080          |
| Qdrant         | http://localhost:6333          |
| Flower (queue) | http://localhost:5555          |

### Without Docker

```bash
uv sync
uv run uvicorn services.api.main:app --reload --port 8000 --env-file .env

npm run install:uis
npm run dev:website           # http://localhost:3000
npm run dev:backoffice        # http://localhost:3002
```

### Background worker (Celery + Redis)

Long operations do not run inside the API. `POST /reporting/pipeline-runs` enqueues the weekly pipeline and returns `202` with a
`task_id`; the worker runs it and `GET /tasks/{task_id}` reports its state.

```bash
docker compose up -d redis worker flower      # broker, worker and Flower
docker compose logs -f worker                 # per-attempt logs (task_id, attempt, status, duration)
docker compose stop worker                    # warm shutdown: finishes the running task; queued messages stay in Redis

# Worker without Docker (Redis must be running); on Windows add --pool=solo
uv run --env-file .env celery -A services.tasks.celery_app worker --loglevel=INFO --queues=default,dead_letter
```

---

## Checks and tests

```bash
npm run verify                # types + lint + build of src/, website and backoffice
uv run pytest                 # Python suite (tests/)
npm --prefix uis/backoffice test
```

Details in [`TESTING.md`](./TESTING.md).

---

## Milestones (reference)

| Milestone | Focus        | Typical deliverables                        |
| --------- | ------------ | ------------------------------------------- |
| 0         | Prework      | Environment setup, first prompts            |
| 1         | Web          | Corporate website, forms, SEO               |
| 2         | Programming  | Business logic, scoring, calculations       |
| 3         | AI-driven UI | AI-generated interfaces                     |
| 4         | Next.js      | Portals, loyalty app, operations UI         |
| 5         | Backend      | Central API (locations, menus, sales, etc.) |
| 6         | Telemetry    | Data pipeline, dashboards                   |
| 7         | RAG & Memory | Semantic knowledge base, search             |
| 8         | Agents       | Support, onboarding, training agents        |
| 9         | Workflows    | n8n automations                             |
| 10        | Real-time    | Live dashboards, alerts, streaming          |
