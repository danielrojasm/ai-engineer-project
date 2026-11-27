# TrackFlow — Proyecto de Compañía de Ingeniería de IA

[![4Geeks Academy](https://img.shields.io/badge/4Geeks-Academy-blue)](https://4geeksacademy.com)
[![AI Engineering](https://img.shields.io/badge/track-AI%20Engineering-green)](https://4geeksacademy.com/es/programas-de-carrera/ingenieria-ia)

_Proyecto transversal del Programa de Carrera en Ingeniería de IA — 4Geeks Academy._

_Las instrucciones están [disponibles en inglés](./README.md)._

---

## Propósito

Este monorepo contiene la plataforma digital de **TrackFlow**, empresa de logística de última milla y gestión de almacenes que opera en
Estados Unidos y España (almacenes en Los Ángeles y Zaragoza). El briefing de la empresa está en [`CONTEXT.md`](./CONTEXT.md).

Todo cambio persigue los mismos objetivos de negocio: visibilidad de la operación en tiempo real, menos tareas manuales y errores, mejor
experiencia para clientes B2B y B2C, decisiones respaldadas por datos y capacidad de escalar y operar 24/7.

---

## Estado actual (Milestone 09)

Todo el trabajo de hitos está mergeado en `main`. Lo que incluye hoy la plataforma:

- **Lógica de negocio** en `src/` (TypeScript): inventario, selección de transportista, envíos y validaciones. `uis/backoffice` la importa,
  nunca la copia.
- **Web pública** (`uis/website`): landing en Next.js y formulario B2B en `/aplicar`.
- **Backoffice** (`uis/backoffice`): app interna con login, registro y recuperación de contraseña. Todos los módulos se alcanzan con clics
  desde el inicio, por el menú lateral o el directorio de módulos:
  - Operaciones: panel de operaciones, reporte semanal de desempeño, transportistas, envíos y calidad de datos.
  - Inventario: stock por SKU, entradas y salidas de stock, conteo físico e historial de movimientos.
  - Incidencias: panel, registro de incidencias y análisis CSV.
  - Comercial y proveedores: directorio de proveedores, asistente comercial (RAG) y recepción de RFPs con aprobación humana.
  - Experiencia de cliente: chat de atención al cliente por WebSocket con el First-line CX agent.
  - Tecnología: reporte de telemetría técnica.
  - Cuenta: perfil y cambio de contraseña.
  - Próximamente: devoluciones y dashboard ejecutivo.
- **API** (`services/api`, FastAPI): autenticación con JWT, usuarios, proveedores, incidencias, inventario (Supabase/PostgreSQL con
  SQLModel), telemetría, reporting, tareas en segundo plano, base de conocimiento, agente de soporte y RFPs. Ver
  [`services/api/README.md`](./services/api/README.md).
- **Agente de soporte** (`services/support_agent`, LangGraph): tools fuera del RAG, guardrails, memoria, rate limit y chat en tiempo real.
  Ver [`services/support_agent/README.md`](./services/support_agent/README.md).
- **Flujo de RFPs** (`services/rfp_intake`, `data/pipelines/rfp_intake`): recepción y enrutamiento, generación y evaluación de respuestas,
  aprobación humana y notificaciones SSE de RFPs nuevas.
- **Worker en segundo plano** (`services/tasks`, Celery + Redis): pipeline semanal de desempeño y procesamiento de RFPs, con reintentos y
  dead letter queue. Ver [`services/tasks/README.md`](./services/tasks/README.md).
- **Datos** (`data/`): pipelines con Prefect, RAG sobre Qdrant y modelo de pronóstico de ingresos mensuales.
- **Servidor MCP** (`mcps/trackflow_tools`): herramientas de la compañía expuestas por MCP con OAuth mediante Keycloak. Ver
  [`mcps/trackflow_tools/README.md`](./mcps/trackflow_tools/README.md).
- **Seguridad**: auditoría OWASP Top 10, informe NIST de seguridad en IA y endurecimiento del servidor en
  [`docs/security/`](./docs/security/).
- **Configuración de agentes de código**: [`AGENTS.md`](./AGENTS.md) (+ `CLAUDE.md`), `memory-bank/` y `.agents/` (reglas y skills).

Avance detallado, problemas conocidos y próximos pasos: [`memory-bank/progress.md`](./memory-bank/progress.md).

---

## Estructura del repositorio

```text
sp-aie-danielrojasm-project/
├── README.md / README.es.md
├── CONTEXT.md                # Briefing de la empresa TrackFlow
├── AGENTS.md                 # Protocolo de agentes de código (+ CLAUDE.md)
├── TESTING.md                # Batería de pruebas y cómo ejecutarla
├── docker-compose.yml        # Stack completo: API, UIs, Redis, worker, Qdrant, Keycloak, MCP...
├── .agents/                  # Reglas y skills de agentes de código
├── memory-bank/              # Contexto persistente para agentes de código
├── src/                      # Lógica de negocio (TypeScript)
├── uis/                      # website, backoffice, talent-pipeline-tracker
├── services/                 # api, support_agent, rfp_intake, reporting, tasks, jobs, telemetry
├── mcps/                     # Servidor MCP con las herramientas de la compañía
├── data/                     # raw, process, pipelines, eval
├── docs/                     # Arquitectura, RAG, memoria del agente, telemetría, seguridad, base de conocimiento
├── infra/                    # Realm de Keycloak, scheduler, endurecimiento del servidor
├── tests/                    # Batería de pruebas de Python (pytest)
├── agents/                   # Patrones/plantillas de agentes y documentación de tools
├── packages/shared/          # Paquete compartido (@repo/shared-types)
├── scripts/                  # Scripts (export nocturno, etc.)
├── internal/, shared/, skills/, workflows/
```

---

## Cómo empezar

Requisitos: Docker, Node.js y [uv](https://docs.astral.sh/uv/). Las variables van en el `.env` de la raíz (plantilla en
[`.env.example`](./.env.example)).

### Stack completo con Docker

```bash
cp .env.example .env          # rellenar los valores
docker compose up -d
```

| Servicio       | URL                            |
| -------------- | ------------------------------ |
| Web pública    | http://localhost:3000          |
| Backoffice     | http://localhost:3001          |
| API (docs)     | http://localhost:8000/docs     |
| Servidor MCP   | http://localhost:8001          |
| Keycloak       | http://localhost:8080          |
| Qdrant         | http://localhost:6333          |
| Flower (cola)  | http://localhost:5555          |

### Sin Docker

```bash
uv sync
uv run uvicorn services.api.main:app --reload --port 8000 --env-file .env

npm run install:uis
npm run dev:website           # http://localhost:3000
npm run dev:backoffice        # http://localhost:3002
```

### Worker en segundo plano (Celery + Redis)

Las operaciones largas no corren dentro de la API. `POST /reporting/pipeline-runs` encola el pipeline semanal y responde `202` con un
`task_id`; el worker lo ejecuta y `GET /tasks/{task_id}` informa de su estado.

```bash
docker compose up -d redis worker flower      # broker, worker y Flower
docker compose logs -f worker                 # log de cada intento (task_id, intento, estado, duración)
docker compose stop worker                    # warm shutdown: termina la tarea en curso; lo encolado sigue en Redis

# Worker sin Docker (Redis tiene que estar arriba); en Windows, añadir --pool=solo
uv run --env-file .env celery -A services.tasks.celery_app worker --loglevel=INFO --queues=default,dead_letter
```

---

## Verificaciones y pruebas

```bash
npm run verify                # tipos + lint + build de src/, website y backoffice
uv run pytest                 # batería de Python (tests/)
npm --prefix uis/backoffice test
```

Detalle en [`TESTING.md`](./TESTING.md).

---

## Hitos (referencia)

| Hito | Enfoque       | Entregables típicos                              |
| ---- | ------------- | ------------------------------------------------ |
| 0    | Prework       | Configuración del entorno, primeros prompts      |
| 1    | Web           | Sitio corporativo, formularios, SEO              |
| 2    | Programación  | Lógica de negocio, puntuación, cálculos          |
| 3    | UI con IA     | Interfaces generadas con IA                      |
| 4    | Next.js       | Portales, app de fidelización, UI de operaciones |
| 5    | Backend       | API central (ubicaciones, menús, ventas, etc.)   |
| 6    | Telemetría    | Pipeline de datos, dashboards                    |
| 7    | RAG y memoria | Base de conocimiento semántica, búsqueda         |
| 8    | Agentes       | Agentes de soporte, onboarding, formación        |
| 9    | Workflows     | Automatizaciones con n8n                         |
| 10   | Tiempo real   | Dashboards en vivo, alertas, streaming           |

