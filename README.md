# AI Automation Platform

**AI-powered workflow automation platform** with a visual React Flow editor and FastAPI execution engine. Build, manage, and execute intelligent workflows through a modern web interface.

[![Live Demo](https://img.shields.io/badge/Live%20Demo-Visit%20App-00D4AA?style=for-the-badge&logo=vercel)](https://ai-automation-platform.vercel.app)
[![API Docs](https://img.shields.io/badge/API%20Docs-OpenAPI-85EA2D?style=for-the-badge&logo=fastapi)](https://ai-automation-platform-api.onrender.com/docs)
[![GitHub](https://img.shields.io/badge/GitHub-Repository-181717?style=for-the-badge&logo=github)](https://github.com/viveksharma-13/ai-automation-platform)

---

## Overview

The platform provides a visual workflow builder backed by a FastAPI execution engine. Workflows are represented as validated node-and-edge graphs, stored with version history, and executed through a backend worker architecture with Celery/Redis.

### Key Capabilities

- **Visual Workflow Editor** — React Flow based drag-and-drop interface
- **8 Node Types** — Manual/Webhook triggers, HTTP requests, LLM operations, conditions, delays, logging, end nodes
- **Execution Engine** — Graph validation, branching, retries, timeout handling, cancellation, cycle protection
- **Persistence** — PostgreSQL for workflow runs, node-level steps, outputs, logs, errors, duration metrics
- **Async Processing** — Redis + Celery for background workflow execution
- **Auth & Security** — JWT authentication, workspace-based access control, Fernet credential encryption
- **Scheduling** — Cron-based workflow scheduling, webhook endpoints
- **Versioning** — Workflow publish/version history with audit logging

---

## Tech Stack

| Layer | Technology |
|-------|------------|
| **Frontend** | Next.js 15, React 19, TypeScript, React Flow, Tailwind CSS |
| **Backend** | FastAPI, Python 3.11+, SQLAlchemy, Alembic, Pydantic |
| **Database** | PostgreSQL 16 |
| **Message Queue** | Redis 7, Celery |
| **Auth** | JWT (HS256), Fernet encryption |
| **AI/ML** | OpenAI API (GPT-4o-mini) |
| **DevOps** | Docker Compose, GitHub Actions |

---

## Architecture

```
┌─────────────────┐     REST API      ┌─────────────────┐
│   Next.js 15    │ ◄─────────────────► │    FastAPI      │
│   React Flow    │                     │   (Port 8000)   │
└─────────────────┘                     └────────┬────────┘
                                                 │
                    ┌────────────────────────────┼────────────────────────────┐
                    ▼                            ▼                            ▼
            ┌───────────────┐            ┌───────────────┐            ┌───────────────┐
            │  PostgreSQL   │            │     Redis     │            │    Celery     │
            │  (Workflows,  │            │  (Broker +    │            │   Workers     │
            │   Runs, Logs) │            │   Results)    │            │  (Execution)  │
            └───────────────┘            └───────────────┘            └───────────────┘
```

---

## Workflow Nodes

| Node | Purpose | Configuration |
|------|---------|---------------|
| **Manual Trigger** | Start workflow manually | — |
| **Webhook Trigger** | Start via HTTP webhook | Path, secret |
| **HTTP Request** | Call external API | Method, URL, headers, body, timeout |
| **LLM** | Execute LLM-powered step | Prompt, model, temperature, max tokens |
| **Condition** | Route true/false branches | Expression (Jinja2) |
| **Delay** | Pause execution | Seconds |
| **Log** | Record execution message | Message template |
| **End** | Terminate workflow | — |

---

## Quick Start

### Prerequisites

- Docker Desktop with Docker Compose
- Git
- OpenAI API key (for LLM nodes — optional for demo)

### 1. Clone & Configure

```bash
git clone https://github.com/viveksharma-13/ai-automation-platform.git
cd ai-automation-platform

cp .env.example .env
# Edit .env with your values:
# - Generate JWT_SECRET: python -c "import secrets; print(secrets.token_urlsafe(48))"
# - Generate CREDENTIALS_ENCRYPTION_KEY: python -c "from cryptography.fernet import Fernet; print(Fernet.generate_key().decode())"
# - Add OPENAI_API_KEY for LLM nodes (optional)
```

### 2. Run with Docker

```bash
docker compose up --build
```

| Service | URL |
|---------|-----|
| Web App | http://localhost:3000 |
| API | http://localhost:8000 |
| API Docs | http://localhost:8000/docs |
| PostgreSQL | localhost:5432 |
| Redis | localhost:6379 |

### 3. Stop

```bash
docker compose down
# Remove database volume: docker compose down -v
```

---

## Project Structure

```
ai-automation-platform/
├── apps/
│   ├── api/                 # FastAPI backend
│   │   ├── app/
│   │   │   ├── api/v1/      # REST endpoints
│   │   │   ├── models/      # SQLAlchemy models
│   │   │   ├── schemas/     # Pydantic schemas
│   │   │   ├── security/    # JWT, encryption
│   │   │   ├── services/    # Business logic
│   │   │   └── workflow/    # Execution engine
│   │   ├── alembic/         # DB migrations
│   │   └── pyproject.toml
│   └── web/                 # Next.js frontend
│       ├── src/
│       └── package.json
├── infra/docker/            # Dockerfiles
├── packages/shared/         # Shared TypeScript/Python types
├── tests/backend/           # Pytest tests
├── workers/worker/          # Celery worker
├── docker-compose.yml
├── .env.example
└── LICENSE
```

---

## Deployment

### Frontend (Vercel)

1. Import repository in Vercel
2. Set root directory: `apps/web`
3. Environment variables:
   - `NEXT_PUBLIC_API_URL` = `https://your-api.onrender.com`
4. Deploy

### Backend (Render)

1. Create **Web Service** from repository
2. Root directory: `apps/api`
3. Build command: `pip install -r requirements.txt && alembic upgrade head`
4. Start command: `uvicorn app.main:app --host 0.0.0.0 --port $PORT`
5. Add **PostgreSQL** and **Redis** managed services
6. Environment variables (from `.env.example`):
   - `DATABASE_URL` → from Render PostgreSQL
   - `REDIS_URL` / `CELERY_BROKER_URL` / `CELERY_RESULT_BACKEND` → from Render Redis
   - `JWT_SECRET`, `CREDENTIALS_ENCRYPTION_KEY` → generate strong values
   - `WEB_ORIGIN` → your Vercel frontend URL
   - `OPENAI_API_KEY` → your OpenAI key (optional for demo)

### Worker (Render Background Worker)

1. Create **Background Worker** from same repository
2. Root directory: `apps/api` (or `workers/worker`)
3. Build/Start commands same as API
4. Same environment variables

---

## Demo Mode

Without an OpenAI API key, the platform runs in **demo mode**:
- All workflow nodes work except LLM nodes
- LLM nodes return a mock response: `[Demo] LLM response for: {prompt}`
- Perfect for exploring the visual editor and execution engine

---

## Testing

```bash
cd apps/api
python -m pytest tests/ -v
```

---

## License

MIT License — see [LICENSE](LICENSE)

---

## Author

**Vivek Sharma** — Full Stack Engineer · AI Engineer · Generative AI · AI Automation

- GitHub: [@viveksharma-13](https://github.com/viveksharma-13)
- LinkedIn: [vivek-sharma-ai](https://linkedin.com/in/vivek-sharma-ai)
- Email: vivek.sharma227777@gmail.com