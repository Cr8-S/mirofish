# CLAUDE.md — MiroFish AI Assistant Guide

## Project Overview

**MiroFish** is a full-stack **Swarm Intelligence Prediction Engine** — a web application that ingests documents, builds knowledge graphs, generates AI agent personas, runs multi-agent social media simulations (Twitter + Reddit via OASIS), and produces analytical reports.

**Tech stack:**
- Backend: Python (Flask 3, KuzuDB, OASIS, Anthropic/OpenAI APIs)
- Frontend: Vue 3 + Vite + D3.js

---

## Repository Structure

```
mirofish/
├── backend/                    # Python Flask API
│   ├── app/
│   │   ├── api/               # Flask blueprints: graph, simulation, report
│   │   ├── core/              # session, task, resource management
│   │   ├── models/            # Project & Task data models
│   │   ├── resources/         # Adapter pattern stores (projects, docs, graph, sim, report, llm)
│   │   ├── services/          # Core business logic (15+ services)
│   │   ├── tools/             # Composable pipeline tools
│   │   ├── utils/             # LLM client, logger, file parser, retry
│   │   ├── __init__.py        # Flask app factory (create_app)
│   │   └── config.py          # Config class (env-driven)
│   ├── scripts/               # OASIS simulation runner scripts
│   ├── pyproject.toml         # uv project configuration
│   └── run.py                 # Entrypoint
├── frontend/                   # Vue 3 SPA
│   ├── src/
│   │   ├── components/        # Step1-5, GraphPanel, HistoryDatabase
│   │   ├── views/             # Home, MainView, SimulationView, ReportView, InteractionView
│   │   ├── api/               # Axios clients: graph.js, simulation.js, report.js
│   │   ├── router/            # Vue Router config
│   │   ├── store/             # pendingUpload.js (upload state)
│   │   └── main.js            # App entry point
│   ├── vite.config.js         # Dev proxy: /api → localhost:5001
│   └── package.json
├── .github/workflows/          # CI: docker-image.yml (GHCR push on tags)
├── .env.example               # All configurable environment variables
├── docker-compose.yml         # Production deployment (Traefik + port 5001)
├── Dockerfile                 # Multi-stage: Node build → Python runtime
├── package.json               # Root npm scripts (dev, build, setup)
└── README.md
```

---

## Development Workflow

### Prerequisites

- Python 3.11–3.12
- Node.js 18+
- [uv](https://github.com/astral-sh/uv) (Python package manager)
- npm

### First-time Setup

```bash
cp .env.example .env
# Edit .env — set LLM_PROVIDER and credentials at minimum
npm run setup:all   # installs Node deps + runs `uv sync` in backend/
```

### Running Locally

```bash
npm run dev
# Frontend: http://localhost:3000
# Backend API: http://localhost:5001
```

Or run separately:
```bash
npm run frontend    # cd frontend && npm run dev
npm run backend     # cd backend && uv run python run.py
```

### Production (Docker)

```bash
cp .env.example .env
docker compose up -d --build
```

### Building the Frontend

```bash
npm run build       # cd frontend && npm run build → frontend/dist/
```

### Backend Commands (uv)

```bash
cd backend
uv sync             # install/update deps from pyproject.toml
uv run python run.py        # start Flask server
uv run pytest               # run tests
```

---

## Environment Configuration

All settings are read from `.env` (copy from `.env.example`). Key variables:

| Variable | Required | Description |
|---|---|---|
| `LLM_PROVIDER` | Yes | `anthropic`, `openai`, `claude-cli`, `codex-cli` |
| `LLM_API_KEY` | Yes (API modes) | API key for the chosen provider |
| `LLM_MODEL_NAME` | Yes (API modes) | Model identifier (e.g., `claude-sonnet-4-20250514`) |
| `GRAPH_DB_PATH` | No | KuzuDB path (default: `backend/data/graphdb`) |
| `LLM_BOOST_API_KEY` | No | Optional faster-API key for accelerated calls |
| `LLM_BOOST_BASE_URL` | No | Base URL for the boost provider |
| `LLM_BOOST_MODEL_NAME` | No | Model name for boost provider |

**Supported LLM providers:**
- `anthropic` — Anthropic API (Claude models)
- `openai` — OpenAI API (GPT models)
- `claude-cli` — Claude CLI (no API key needed)
- `codex-cli` — Codex CLI (no API key needed)

Default config values (see `backend/app/config.py`):
- Max upload: 50 MB
- Allowed file types: `pdf`, `md`, `txt`, `markdown`
- Text chunking: size=500, overlap=50
- OASIS: max rounds=10, actions: Twitter (like, retweet, reply, create post) + Reddit (same)
- Report agent: max tool calls=5, reflection rounds=2, temperature=0.5

---

## Architecture

### Backend Architecture

The backend uses a layered architecture:

```
Flask Routes (api/)
    ↓
WorkbenchSession (core/session.py)
    ↓
Composable Tools (tools/)             ← one tool per pipeline step
    ├── GenerateOntologyTool
    ├── BuildGraphTool
    ├── PrepareSimulationTool
    ├── RunSimulationTool
    └── GenerateReportTool
    ↓
Services (services/)                   ← core business logic
    ├── entity_extractor.py           — LLM-based entity/relation extraction
    ├── graph_db.py                   — KuzuDB operations
    ├── graph_builder.py              — async graph construction
    ├── ontology_generator.py         — LLM ontology creation
    ├── simulation_runner.py          — OASIS subprocess management
    ├── simulation_manager.py         — agent + action tracking
    ├── report_agent.py               — ReACT agent with tools
    ├── kuzu_tools.py                 — graph search/interview/analysis
    └── llm_client.py                 — multi-provider LLM dispatcher
    ↓
Resources (resources/)                 ← persistence adapters
    ├── ProjectStore
    ├── DocumentStore
    ├── GraphStore
    ├── SimulationStore
    ├── ReportStore
    └── LLMResource
    ↓
Utils (utils/)
    ├── llm_client.py                 — provider dispatch (OpenAI/Anthropic/CLI)
    ├── file_parser.py                — PDF/Markdown/Text extraction
    ├── logger.py                     — Python logging setup
    └── retry.py                      — exponential backoff decorator
```

**Key patterns:**
- **Resource adapter pattern**: All stores wrap persistence, accessed via `WorkbenchSession`
- **Tool pattern**: Composable pipeline steps that orchestrate services
- **ReACT report agent**: Uses tools (graph search, simulation analysis, interview) to reason and generate reports
- **Async task tracking**: `TaskManager` tracks long-running jobs (graph_build, ontology_generate, simulation_run)

### Frontend Architecture

```
Vue Router → Views (6)
    ├── Home.vue                     — project creation / history list
    ├── MainView.vue                 — 5-step pipeline workflow
    ├── SimulationView.vue           — entity review & selection
    ├── SimulationRunView.vue        — simulation progress
    ├── ReportView.vue               — report display
    └── InteractionView.vue          — chat with agents
         ↓
Components
    ├── Step1GraphBuild.vue          — document upload
    ├── Step2EnvSetup.vue            — entity filtering
    ├── Step3Simulation.vue          — simulation config
    ├── Step4Report.vue              — report generation
    ├── Step5Interaction.vue         — agent chat
    ├── GraphPanel.vue               — D3.js knowledge graph
    └── HistoryDatabase.vue          — project list
         ↓
API Clients (src/api/)
    ├── graph.js                     — ontology, build, query
    ├── simulation.js                — prepare, run, results
    └── report.js                    — generate, chat
         ↓
Axios (src/api/index.js)            — retry logic, 5-min timeout, error handling
```

### Pipeline Flow

```
1. Upload documents (PDF/MD/TXT)
2. Generate ontology (LLM extracts schema)
3. Build knowledge graph (LLM → KuzuDB entities/relationships)
4. Filter entities (user selects which agents to simulate)
5. Generate agent personas (LLM → 10–100 agent profiles)
6. Run OASIS simulation (subprocess: Twitter + Reddit, N rounds)
7. Update graph with simulation data (agent actions → graph modifications)
8. Generate report (ReACT agent analyzes simulation data)
9. Interactive chat (user interviews report agent or individual agents)
```

### State Persistence

All state is file-based (no separate database server required):

| Data | Location |
|---|---|
| Project metadata | `backend/uploads/projects/<project_id>/` (JSON) |
| Extracted text | `backend/uploads/projects/<project_id>/extracted_text.txt` |
| Knowledge graph | `backend/data/graphdb/` (KuzuDB embedded) |
| Simulations | `backend/uploads/simulations/<simulation_id>/` |
| Reports | `backend/uploads/reports/<report_id>/` |
| Async task state | `backend/uploads/tasks/<task_id>/` |

---

## Code Conventions

### Python (Backend)

- **Naming**: `snake_case` functions/variables, `PascalCase` classes
- **Logging**: Always use `get_logger('mirofish.module_name')` from `app/utils/logger.py`
- **Error handling**: Flask routes return `{"success": bool, "error": str}` JSON with 400/404/500
- **Imports**: Grouped — stdlib, third-party, local; `# noqa` only for genuine circular imports
- **Docstrings**: Module-level and function-level with Args/Returns sections
- **Package manager**: Use `uv` (not pip) for adding/removing backend dependencies
- **New services**: Place in `backend/app/services/`, follow the existing service class pattern
- **New tools**: Place in `backend/app/tools/`, compose from services

### JavaScript / Vue (Frontend)

- **Components**: `PascalCase` filenames (`Step1GraphBuild.vue`), `kebab-case` in templates
- **Script style**: `<script setup>` (Composition API) throughout
- **State**: Use `src/store/` for cross-component state; prefer props/emits for local state
- **API calls**: Always go through `src/api/` modules (never direct `axios` calls in components)
- **Styling**: Component-scoped styles with `<style scoped>`; global vars in `App.vue`

---

## API Endpoints

All endpoints are prefixed `/api` and served by Flask.

**Graph blueprint** (`/api/graph`):
- `POST /api/graph/ontology` — generate ontology from uploaded docs
- `POST /api/graph/build` — build knowledge graph
- `GET /api/graph/query` — query graph entities/relationships
- `GET /api/graph/status/<task_id>` — async task status

**Simulation blueprint** (`/api/simulation`):
- `POST /api/simulation/prepare` — generate agent personas
- `POST /api/simulation/run` — start OASIS simulation
- `GET /api/simulation/results/<simulation_id>` — fetch simulation data

**Report blueprint** (`/api/report`):
- `POST /api/report/generate` — generate analysis report
- `POST /api/report/chat` — chat with report agent
- `POST /api/report/interview` — interview individual agents

---

## CI/CD

**GitHub Actions** (`.github/workflows/docker-image.yml`):
- Triggers on tag pushes and manual dispatch
- Builds and pushes multi-arch Docker image to GHCR (`ghcr.io/<owner>/mirofish`)
- Uses Docker Buildx + QEMU for multi-arch support

**Dockerfile** (multi-stage):
1. `frontend-build` stage: Node 20 → `npm run build` → `frontend/dist/`
2. `runtime` stage: Python 3.11-slim → copies dist + backend → exposes port 5001

---

## Common Tasks for AI Assistants

### Adding a new LLM feature
1. Add provider logic in `backend/app/utils/llm_client.py` (or extend `LLMClient`)
2. Add service logic in `backend/app/services/`
3. Add tool in `backend/app/tools/` if it's a pipeline step
4. Expose via Flask blueprint in `backend/app/api/`

### Adding a new API endpoint
1. Add route to the appropriate blueprint in `backend/app/api/`
2. Route should delegate to `WorkbenchSession` or a service directly
3. Return `{"success": True, "data": ...}` or `{"success": False, "error": "..."}` with appropriate HTTP status
4. Add corresponding API client function in `frontend/src/api/`

### Modifying the graph schema
- KuzuDB schema is defined/managed in `backend/app/services/graph_db.py`
- Schema changes affect entity extraction prompts in `backend/app/services/entity_extractor.py`
- Ontology generation in `backend/app/services/ontology_generator.py` feeds schema definition

### Debugging simulation issues
- OASIS runs as a subprocess; logs go to `backend/uploads/simulations/<id>/`
- Check `simulation_runner.py` for subprocess management
- Check `simulation_manager.py` for agent/action state tracking

### Running tests
```bash
cd backend
uv run pytest
```

---

## Dependencies — Important Notes

- **Do not use `pip`** to manage backend packages — use `uv add` / `uv remove`
- **Do not use `npm`** at the root level for backend concerns
- `camel-oasis==0.2.5` and `camel-ai==0.2.78` are pinned — OASIS API compatibility is sensitive to version changes
- `kuzu>=0.8.0` — KuzuDB API may differ significantly from older versions; always check [KuzuDB docs](https://kuzudb.com/docs) when working with graph queries

---

## Git Workflow

- Main branch: `main`
- Feature branches: `claude/<feature-name>` (AI-generated) or `<your-feature>` (manual)
- No force-push to `main`
- CI publishes Docker images on tags; tag format: `v<major>.<minor>.<patch>`
