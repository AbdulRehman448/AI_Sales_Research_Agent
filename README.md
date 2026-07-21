# AI Sales Research Agent

AI Sales Research Agent is a production-grade AI SaaS platform that automates sales research workflows: a user submits a company, and the system produces a structured, AI-generated research report by combining AI providers, structured data pipelines, and background processing.

## Status

This project is in **Phase 0 — Repository & Environment Setup** of its execution plan. No application code exists yet; this phase establishes the tooling, environment, and documentation baseline every later phase builds on.

## Documentation

- [`docs/engineering-standards.md`](docs/engineering-standards.md) — coding, architecture, and process standards every contributor follows.
- [`docs/development-roadmap.md`](docs/development-roadmap.md) — the master execution plan: phases, milestones, and exit criteria from repository setup through production launch.
- [`docs/vault/`](docs/vault/) — the Engineering-Vault: development log, architecture notes, decisions, bugs, learnings, reusable prompts, reviews, and release notes.
- [`docs/adr/`](docs/adr/) — Architecture Decision Records.

## Stack

| Layer | Technology |
|---|---|
| Backend | Python 3.12, FastAPI |
| Frontend | Next.js (React), TypeScript |
| Database | Supabase PostgreSQL |
| Queue / cache | Redis |
| Auth | Supabase Auth |

See `docs/engineering-standards.md` Section 2 for the full stack and Section 19 for the ADR documenting these choices.

## Local Setup

Backend and frontend setup instructions will be added here as each becomes independently runnable (Phase 1 for the backend, Phase 8 for the frontend), per `docs/engineering-standards.md` Section 14.

For now:
1. Clone the repository.
2. Copy `.env.example` to `.env` and fill in real values as they become needed.
3. Follow `docs/development-roadmap.md` for the current phase's setup steps.

## Contributing

All changes follow `docs/engineering-standards.md` — in particular, the trunk-based Git workflow with Conventional Commits (Section 8) and the Definition of Done (Section 26) before any task is considered complete.

Install pre-commit hooks once, after `uv sync` has been run in `backend/`:
```
uv run --project backend pre-commit install
```
This runs `ruff` (backend) and ESLint + Prettier (frontend) automatically before each commit.
