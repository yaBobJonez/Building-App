# Archon

A university team project for a construction management system covering users, projects, tasks, documents, and site incidents. Portions of the codebase were implemented with LLM assistance.

## Team

- **Taras Marchenko** — Project Manager (schedule and task oversight)
- **Mykhailo Stetsiuk** _(yaBobJonez)_ — Team Lead, Backend (FastAPI, PostgreSQL), DevOps (Docker)
- **Nazar Vilkhivskyi** _(nazar-Vi)_ — Frontend (React, Vite, Tailwind CSS)
- **Matviy Makharynskyi** _(Cbr5hark)_ — QA (Playwright)

## Tech Stack

- **Backend:** Python, FastAPI, Pydantic, SQLAlchemy (asyncpg)
- **Frontend:** React, Vite, Tailwind CSS, Axios, Lucide Icons (served via Nginx)
- **Database:** PostgreSQL with initialization scripts, pgAdmin
- **Testing:** Pytest (backend unit/integration tests in `backend/tests/` and end-to-end tests in `tests/`)
- **Infrastructure:** Docker, Docker Compose

## Running Locally with Docker

Requires Docker and Docker Compose.

1. Clone the repository: `git clone https://github.com/yaBobJonez/Building-App.git`
2. Navigate into the project directory: `cd Building-App`
3. Start all services: `docker compose up --build`

Once running:

- **Frontend:** http://localhost
- **Backend API:** http://localhost:8000 (docs at http://localhost:8000/docs)
- **PostgreSQL:** localhost:5432 (`archondb`)
- **pgAdmin:** http://localhost:5050

## Repository Structure

- `backend/` — FastAPI application, API routers, SQLAlchemy models, Pydantic schemas, and backend tests
- `frontend/` — React/Vite web client
- `database/` — PostgreSQL init scripts (enums, schema, sample data)
- `tests/` — End-to-end integration test suite
- `docker-compose.yml` — Multi-container orchestration for frontend, backend, database, and pgAdmin

## Development Workflow

The repository follows _Git Flow_:

- `main` — stable code; no direct commits
- `develop` — default integration branch
- `feature/*` — feature branches; merged into `develop` via PRs
- `bugfix/*` / `release/*` — fixes and release preparation branches
