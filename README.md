# IncidentClue

IncidentClue investigates recorded service incidents using an AI agent. It reads
logs and health snapshots, then returns a hypothesis with evidence references,
missing information and suggested checks. If the evidence is insufficient, it
says so.

The **Python backend** uses FastAPI, LangGraph and PostgreSQL to limit model
and tool calls, save progress and resume interrupted investigations.

[Architecture](#architecture) &middot; [Technology choices](#technology-choices) &middot; [Example investigation](#example-investigation) &middot; [Quick start](#quick-start) &middot; [Documentation](#documentation)

## Architecture

The browser calls the REST API. The API and Python CLI share the same code
to create, inspect, pause and resume an investigation by ID.

![IncidentClue architecture showing the shared lifecycle, PostgreSQL checkpoints and optional runbook search](docs/architecture.svg)

### How an investigation works

1. **Gather evidence.** LangGraph routes the agent between deciding what to
   look up and running read-only tools. The backend enforces a limit of three
   model requests and two tool attempts per investigation.
2. **Consult runbooks when enabled.** Local embeddings and pgvector retrieve
   relevant passages. The agent cites runbook guidance separately from
   observations about the incident.
3. **Validate the result.** Pydantic checks the response structure. Application
   code verifies that cited evidence IDs exist. Suggested checks are never
   executed automatically.

**Crash recovery.** PostgreSQL stores graph checkpoints and a separate record of
each attempt. If a crash occurs after an output is saved but before the graph
advances, the backend reuses that output. If an attempt was charged and its
outcome is unknown, the backend blocks replay to preserve the call limits.

See [agent workflow and recovery](docs/workflow.md) for the decision loop,
checkpoint boundaries and failure cases.

## Technology choices

| Technology | Role |
| --- | --- |
| Python + Pydantic | Investigation logic, typed schemas and response validation |
| FastAPI + Uvicorn | REST endpoints for managing investigations |
| LangGraph | Tool selection, execution and diagnosis workflow |
| PostgreSQL + PostgresSaver | Durable graph checkpoints and recovery |
| Groq + OpenAI Python SDK | Model inference, tool calls and structured responses |
| FastEmbed + ONNX Runtime | Local CPU embeddings for runbooks and incident queries |
| pgvector | Similarity search over runbook passages |
| Docker Compose + Nginx | Local deployment and API proxy |
| GitHub Actions + pytest + Playwright | CI, backend tests and browser tests |
| React + TypeScript + Vite | Browser interface |

## Example investigation

The completed investigation shows the evidence behind the hypothesis alongside
separately cited runbook guidance.

![Completed investigation with evidence and runbook guidance](docs/images/completed-investigation.png)

## Quick start

Requires Docker Desktop/Engine with Compose v2.

1. Copy [.env.example](.env.example) to `.env` in the repository root and set
   `GROQ_API_KEY`. If `.env` already exists, update it instead.
2. Start the complete application:

   ```sh
   docker compose --profile frontend up --build -d --wait frontend
   ```

3. Open [IncidentClue](http://localhost:8080) or [Swagger UI](http://localhost:8000/docs).

Docker handles the frontend, backend, database and storage setup. No separate
Python, Node.js or PostgreSQL installation is needed. On Windows, if a build hits
inaccessible local test folders, run `./scripts/Build-Image.ps1` and
`docker compose build frontend`, then repeat the startup command without `--build`.

To stop while preserving saved investigations:

```sh
docker compose --profile frontend stop frontend web postgres
```

Avoid `docker compose down -v`, which deletes saved data.

### Runbook retrieval (optional)

The quick start includes RAG dependencies, version 1 runbooks and a
pgvector-capable database. Retrieval is disabled by default, so no model files
are required to start the application. Follow the [RAG guide](docs/rag.md#quick-start)
to supply a local model, ingest runbooks and enable retrieval in this same stack.

## Documentation

| Guide | Contents |
| --- | --- |
| [Backend](backend/README.md) | Development and tests |
| [Frontend](frontend/README.md) | Development and tests |
| [HTTP API](docs/http-api.md) | Endpoints, Swagger UI and error codes |
| [Agent workflow and recovery](docs/workflow.md) | Investigation flow, storage and crash recovery |
| [Code map](docs/code-map.md) | Main source files and their responsibilities |
| [CLI guide](docs/cli.md) | Docker commands for saved and one-shot investigations |
| [Runbook retrieval (RAG)](docs/rag.md) | Quick start for enabling optional runbook retrieval |

### Testing and validation

The [CI workflow](.github/workflows/ci.yml) checks backend packages on Linux
(Python 3.12/3.13) and Windows (3.13), PostgreSQL recovery, containers and the
frontend. Recovery and concurrency tests use a real PostgreSQL database.
Routine checks use fake model providers.

For local test commands and environment setup, see the [backend](backend/README.md#tests-and-package-checks)
and [frontend](frontend/README.md#tests) guides. The [RAG evaluation summary](evals/rag/README.md)
summarizes measured results and evaluation limitations.
