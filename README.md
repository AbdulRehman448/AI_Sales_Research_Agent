# AI Sales Research Agent

AI Sales Research Agent is a production-grade AI SaaS platform that automates sales research workflows: a user submits a company, and the system produces a structured, AI-generated research report by combining AI providers, structured data pipelines, and background processing.

This repository contains source code and configuration only. Engineering standards, the execution roadmap, architecture notes, decisions, and learnings are maintained outside the repo in the team's Engineering-Vault — this README covers everything needed to get the project running locally.

## Status

**Phase 0 (Repository & Environment Setup) is complete.** No application code exists yet — `backend/` and `frontend/` currently contain only tooling/config (package manager setup, linting, type-checking). The first real application code (a FastAPI app) lands in Phase 1.

## Tech Stack

| Layer | Technology |
|---|---|
| Backend | Python 3.12, FastAPI (not yet added) |
| Frontend | Next.js (React), TypeScript (not yet added) |
| Database | Supabase PostgreSQL |
| Queue / cache | Redis |
| Auth | Supabase Auth |
| Backend package manager | [`uv`](https://docs.astral.sh/uv/) |
| Frontend package manager | [`pnpm`](https://pnpm.io/) |

## Prerequisites

- [`uv`](https://docs.astral.sh/uv/getting-started/installation/) (manages its own Python installs — a separate Python install is not required)
- Node.js 22.x and [`pnpm`](https://pnpm.io/installation)
- Git

## Getting Started

1. **Clone the repository**

   ```
   git clone <repo-url>
   cd AI-Sales-Research-Agent
   ```

2. **Backend setup**

   ```
   cd backend
   uv sync
   ```

   This creates a `.venv` and installs the dev toolchain (`ruff`, `mypy`, `pytest`). Verify it worked:

   ```
   uv run ruff --version
   uv run mypy --version
   uv run python -m pytest --version
   ```

3. **Frontend setup**

   ```
   cd frontend
   pnpm install
   ```

   Verify it worked:

   ```
   pnpm exec tsc --version
   pnpm exec eslint --version
   ```

4. **Environment variables**

   ```
   cp .env.example .env
   ```

   Fill in real values as they become needed (Supabase project keys, Redis URL, AI provider credentials). Nothing consumes these yet at Phase 0 — the file just establishes the keys later phases will read.

5. **Pre-commit hooks** (one-time, after step 2)

   ```
   uv run --project backend pre-commit install
   ```

   This runs `ruff` (backend) and ESLint + Prettier (frontend) automatically before each commit.

## Project Structure

```
backend/    Python/FastAPI backend (uv-managed) — tooling only until Phase 1
frontend/   Next.js/TypeScript frontend (pnpm-managed) — tooling only until Phase 8
shared/     Code shared between backend and frontend (empty — introduced if/when needed)
scripts/    One-off operational/dev scripts (empty — introduced if/when needed)
```

## Everyday Commands

| Task | Command |
|---|---|
| Lint/format backend | `uv run ruff check .` / `uv run ruff format .` (from `backend/`) |
| Type-check backend | `uv run mypy .` (from `backend/`) |
| Run backend tests | `uv run python -m pytest` (from `backend/`) |
| Lint frontend | `pnpm run lint` (from `frontend/`) |
| Format-check frontend | `pnpm run format` (from `frontend/`) |

## Contributing

- Branch naming, commit conventions, and the PR/review workflow follow the team's engineering standards (Engineering-Vault, not in this repo).
- Pre-commit hooks (above) run the same checks CI will eventually enforce — don't skip installing them.
- This README is kept current as part of finishing each phase; if a setup step here goes stale, fixing it is part of the next task that touches it, not a follow-up.
