# Development Roadmap — AI Sales Research Agent

**Status:** Active — Master Execution Plan
**Applies to:** All contributors (backend, frontend, infrastructure, AI/ML)
**Last updated:** 2026-07-21

This document is the project's master execution plan. It sequences the work required to take AI Sales Research Agent from an empty repository to a production deployment, in the order a professional engineering team would actually build it. It complements, and does not replace, `docs/engineering-standards.md` — the standards document defines *how* code is written; this document defines *what gets built, in what order, and why*.

This is a **planning document only**. It contains no source code, configuration, or scaffolding — only goals, sequencing, deliverables, and criteria.

---

## 1. Project Vision

AI Sales Research Agent automates sales research workflows: a user submits a company, and the system produces a structured, AI-generated research report by combining AI providers, structured data pipelines, and background processing. v1's job is narrow and specific — prove that this core loop (submit a company → get a trustworthy report) works end-to-end, securely, and repeatably, for a single AI provider and a single research report type, before broadening scope in any direction (more providers, more report types, more automation).

Everything in this roadmap is organized around reaching that provable core loop as early as possible, then hardening it for real users and real traffic.

---

## 2. Development Philosophy

- **Backend-first, UI-second.** The core value of this product is the AI research pipeline, not the interface around it. The roadmap proves the pipeline works via API (Phase 7) before a single line of feature UI is built (Phase 9).
- **Architecture before features.** Clean Architecture, the Dependency Rule, and Provider Abstraction (Engineering Standards Sections 18–20) are established in Phases 4–5, before any feature logic exists, so later phases build *into* the intended shape instead of being retrofitted to it.
- **Infrastructure before scale.** Observability (Phase 10) and CI/CD (Phase 11) exist before staging or production deployment — the team should never be flying blind or merging unverified code once real users are involved.
- **Staging before production, always.** No phase skips straight to production. Phase 12 exists specifically to catch what only shows up outside a local/test environment.
- **Small, provable phases over big-bang delivery.** Every phase has explicit exit criteria; a phase is not "roughly done," it either meets its criteria or it doesn't.
- **Documentation and the Engineering-Vault are not a follow-up task.** Per Engineering Standards Sections 25–26, a phase isn't complete until its Vault entries exist — this roadmap treats that as non-negotiable, not aspirational.
- **Do not over-engineer.** Each phase builds the minimum needed to unblock the next one. Generalization, extra abstraction layers, or infrastructure for hypothetical future scale are explicitly deferred to Section 18 (Future Enhancements) unless a phase's exit criteria require them now.

---

## 3. Phase Overview

| # | Phase | One-line Summary |
|---|---|---|
| 0 | Repository & Environment Setup | Establish the repo skeleton and tooling every later phase builds on. |
| 1 | Backend Foundation | A running FastAPI app with config, logging, health checks, and error handling — no business logic yet. |
| 2 | Database & Migrations | Supabase Postgres schema and Alembic baseline for the core domain tables. |
| 3 | Authentication & Authorization | Supabase Auth wired in; Row Level Security as the access-control boundary. |
| 4 | Core Domain & Service Layer | Clean Architecture core for the research domain, independent of frameworks and AI providers. |
| 5 | AI Provider Abstraction & Prompt Management | The provider interface, first concrete provider, and versioned prompt storage. |
| 6 | Background Worker & Queue Infrastructure | Redis-backed queue and worker runtime; AI generation moves off the request path. |
| 7 | Core Research API | The full request → generate → retrieve loop, callable end-to-end with no UI. |
| 8 | Frontend Foundation | Next.js scaffold with auth, a typed API client, and a base layout. |
| 9 | Frontend Core Features | The UI for submitting a company and viewing its report — MVP complete. |
| 10 | Observability & Logging Hardening | Metrics, tracing, and actionable alerting across the API and worker. |
| 11 | CI/CD Pipeline | Lint, type-check, test, and build enforced automatically on every PR. |
| 12 | Staging Deployment & Hardening | Full system deployed to a production-like environment and load/security tested. |
| 13 | Production Deployment & Launch | Promotion to production, with a rehearsed rollback plan. |

---

## 4. Detailed Development Phases

### Phase 0 — Repository & Environment Setup

- **Goal:** Establish the repository skeleton, tooling, and environment configuration so every subsequent phase has a consistent place to add code.
- **Why this phase exists:** Nothing else can proceed safely without a shared baseline — inconsistent package managers or missing environment conventions cause drift between contributors from day one.
- **Deliverables:**
  - Confirmed root structure (`backend/`, `frontend/`, `shared/`, `scripts/`, `docs/`)
  - `.env.example` populated with the config keys anticipated by the approved stack (Supabase, Redis, AI provider)
  - `uv`-managed Python environment for `backend/`; `pnpm` workspace for `frontend/`
  - Pre-commit lint/format hooks wired (`ruff`; ESLint + Prettier)
  - Root README, `.gitignore`, and `LICENSE` confirmed per Engineering Standards Section 14
- **Dependencies:** None — first phase.
- **Exit Criteria:**
  - A new contributor can clone the repo, install dependencies with `uv` and `pnpm`, and copy `.env.example` to `.env` without errors.
  - A CI skeleton exists (even a trivial passing check) for Phase 11 to extend.
- **Suggested Git Commit(s):**
  - `chore(repo): initialize backend and frontend package manager configuration`
  - `chore(repo): add environment variable template and gitignore rules`
- **Required Tests:** None yet — no application code exists. A placeholder CI job proving the pipeline executes is sufficient.
- **Engineering Vault updates:**
  - Development Log: "Repository initialized"
  - Architecture notes: initial current-state description of the empty modular-monolith skeleton

---

### Phase 1 — Backend Foundation

- **Goal:** Stand up a minimal, running FastAPI application with typed configuration, structured logging, centralized error handling, and health checks — before any business logic exists.
- **Why this phase exists:** Every later backend phase needs a place to plug into. Building this scaffold first means those phases add features to a working app instead of building infrastructure under pressure.
- **Deliverables:**
  - FastAPI entrypoint with a top-level router aggregation point
  - `/api/v1` established as the routing prefix for all endpoints from the outset (Section 13), so no endpoint is ever added unversioned
  - Typed `BaseSettings`-style config object (Engineering Standards Section 10)
  - Structured JSON logging with `request_id` correlation wired at the middleware level (Section 11)
  - Centralized exception-to-HTTP-response handler (Section 12)
  - `/health` endpoint reflecting real readiness (Section 23)
- **Dependencies:** Phase 0.
- **Exit Criteria:**
  - The API starts locally and `/health` returns 200.
  - A request produces a structured log line carrying a `request_id`.
  - An unhandled exception returns the standard error envelope (Section 13), not a raw traceback.
- **Suggested Git Commit(s):**
  - `feat(api): scaffold FastAPI app with config, logging, and health check`
  - `feat(api): add centralized exception handling middleware`
- **Required Tests:**
  - `/health` returns 200 when dependencies are reachable.
  - An unhandled exception is converted to the standard error envelope.
- **Engineering Vault updates:**
  - Development Log: "Backend foundation live"
  - Architecture notes: API process internal layout added

---

### Phase 2 — Database & Migrations

- **Goal:** Establish the Supabase PostgreSQL connection, Alembic migration baseline, and the first domain tables (`companies`, `research_reports`).
- **Why this phase exists:** The domain layer (Phase 4) and AI pipeline (Phases 5–7) both need somewhere to persist data. Getting migrations right early avoids the manual-schema-edit anti-pattern the standards explicitly forbid (Section 21).
- **Deliverables:**
  - Alembic configured against Supabase Postgres, with an initial baseline migration
  - `companies` and `research_reports` tables, columns per naming conventions (Section 7), each migration reversible
  - Appropriate indexes (primary key, foreign key, lookup, and composite where warranted) added alongside the tables, not retrofitted later
  - Database session dependency wired via `Depends`
- **Dependencies:** Phase 1.
- **Exit Criteria:**
  - `alembic upgrade head` and `alembic downgrade base` both run cleanly against a fresh database.
  - A route using the DB session dependency executes a trivial query end-to-end.
- **Suggested Git Commit(s):**
  - `feat(db): configure Alembic against Supabase Postgres`
  - `feat(db): add initial companies and research_reports migration`
- **Required Tests:**
  - Migration test: upgrade then downgrade against a disposable test database succeeds.
  - Integration test: a repository-level query against a real test database returns expected rows.
- **Engineering Vault updates:**
  - Development Log: "Initial schema migrated"
  - Architecture notes: data model added
  - Decision entry for any non-obvious schema modeling choice

---

### Phase 3 — Authentication & Authorization

- **Goal:** Wire Supabase Auth into the backend, and establish Row Level Security as the primary access-control boundary.
- **Why this phase exists:** Every feature from Phase 4 onward is built behind an authenticated boundary. Retrofitting auth after business logic exists is exactly the rework the standards' least-privilege and expand/contract principles are meant to avoid (Sections 16, 21).
- **Deliverables:**
  - Supabase Auth token verification dependency for FastAPI routes
  - RLS policies on `companies` and `research_reports` scoping rows to their owning user/account
  - A documented convention for when the service-role key (which bypasses RLS) may be used
- **Dependencies:** Phase 2.
- **Exit Criteria:**
  - An unauthenticated request to a protected route returns 401 per the standard error envelope.
  - A request authenticated as User A cannot read User B's rows (verified by an integration test).
- **Suggested Git Commit(s):**
  - `feat(auth): add Supabase Auth token verification dependency`
  - `feat(db): add row level security policies for companies and research_reports`
- **Required Tests:**
  - Integration test: cross-user data access is denied.
  - Unit test: missing/invalid token returns 401.
- **Engineering Vault updates:**
  - Development Log: "Auth and RLS live"
  - Decision entry documenting the service-role key usage convention

---

### Phase 4 — Core Domain & Service Layer

- **Goal:** Build the Clean Architecture core for the research domain — entities, repository interfaces, and service/use-case functions — independent of any AI provider or HTTP concern.
- **Why this phase exists:** The Dependency Rule (Section 18) only holds if the core is built before the details that plug into it. Building this layer before Phase 5's AI integration keeps the dependency direction correct from day one instead of retrofitted.
- **Deliverables:**
  - Domain entities for `Company` and `ResearchReport` (framework-independent)
  - Repository interfaces (`CompanyRepository`, `ResearchReportRepository`) with a SQLAlchemy-backed implementation
  - Service-layer use cases: `create_company`, `request_research_report`, `get_research_report`
- **Dependencies:** Phase 2, Phase 3.
- **Exit Criteria:**
  - Service-layer functions are unit-testable with a fake repository — no database or HTTP dependency required.
  - No domain entity imports a FastAPI or SQLAlchemy type (Dependency Rule holds, verifiable by inspection).
  - Service-layer use cases never receive or import a SQLAlchemy `Session` (or any persistence-layer type) directly — only repository implementations touch the persistence layer, verifiable by inspection.
- **Suggested Git Commit(s):**
  - `feat(domain): add Company and ResearchReport entities and repository interfaces`
  - `feat(domain): add research report service layer use cases`
- **Required Tests:**
  - Unit tests for each use case using a fake repository.
  - A dependency-direction check confirming entities have zero framework imports.
- **Engineering Vault updates:**
  - Feature doc: "Research Report domain" — purpose, scope, key decisions
  - Development Log: "Core domain layer implemented"

---

### Phase 5 — AI Provider Abstraction & Prompt Management

- **Goal:** Build the internal AI provider interface (Sections 18, 20) and its first concrete implementation, plus versioned prompt storage per Section 27.
- **Why this phase exists:** This is the highest-risk, most product-defining phase. Getting the abstraction right here is what makes "switch providers" a config change later instead of a rewrite; getting prompt versioning right here is what makes a future prompt regression debuggable instead of mysterious.
- **Deliverables:**
  - `AIProvider` interface (e.g. `generate_company_summary(...)`) with one concrete implementation
  - `backend/prompts/` directory holding the first versioned, ID'd prompt(s)
  - A reproducible prompt evaluation dataset (e.g. `backend/prompts/evaluations/`) containing representative test cases and their expected structured outputs
  - Structured response schema (Pydantic model), validated immediately after the provider call (Section 20)
  - Token usage/cost logging for every provider call
  - Configurable usage budgets and alerts to detect unexpected AI spending, building on the token usage/cost logging above
- **Dependencies:** Phase 4.
- **Exit Criteria:**
  - A service-layer use case requests an AI-generated summary and receives a schema-validated structured response.
  - Swapping the concrete provider implementation requires no change to the service layer (verified with a fake-provider test double).
  - A malformed AI response is caught by schema validation and surfaced as a provider error, never passed downstream.
- **Suggested Git Commit(s):**
  - `feat(ai): add provider abstraction and first concrete implementation`
  - `feat(ai): add versioned prompt storage under backend/prompts/`
  - `feat(ai): validate structured AI output against response schema`
- **Required Tests:**
  - Unit test: service layer works against a fake provider double.
  - Unit test: a malformed provider response fails schema validation with the expected error type.
  - Representative-case evaluation of the first prompt version (Section 20) before it's considered done.
- **Engineering Vault updates:**
  - Reusable Prompts entry: first prompt ID, version, and purpose
  - Decision entry: choice of AI provider and why
  - Development Log: "AI provider abstraction live"

---

### Phase 6 — Background Worker & Queue Infrastructure

- **Goal:** Stand up the Redis-backed queue and worker runtime, and move long-running AI generation work off the request/response path.
- **Why this phase exists:** ADR-000 commits to an API + Worker runtime specifically so a slow AI call never blocks a request thread. This is where that architectural decision becomes real infrastructure.
- **Deliverables:**
  - Redis connection and namespaced queue conventions (e.g. `research:generate-report`, per Section 22)
  - Worker process entrypoint, separate from the API entrypoint, sharing the same service layer
  - Configurable worker concurrency (e.g. via an environment variable) so processing capacity can be adjusted without code changes
  - Idempotent `generate_report` task with explicit retry/backoff and dead-letter handling
  - Queue depth/backlog monitoring so stalled or accumulating jobs are detectable
  - Task timeout configured
- **Dependencies:** Phase 5.
- **Exit Criteria:**
  - Enqueuing a `generate_report` job runs it asynchronously on the worker; the result is retrievable once complete.
  - Running the same job twice (simulated retry) does not produce a duplicate report row.
  - A job that exhausts retries lands in a visible dead-letter queue rather than disappearing.
- **Suggested Git Commit(s):**
  - `feat(worker): add worker entrypoint and Redis queue configuration`
  - `feat(worker): add idempotent generate-report task with retry and dead-letter handling`
- **Required Tests:**
  - Integration test: enqueue → process → result retrievable, against a real Redis test instance.
  - Test: re-running a completed job id is a no-op and does not duplicate output.
- **Engineering Vault updates:**
  - Architecture notes: worker runtime added to the current-state description
  - Development Log: "Background worker live end-to-end"

---

### Phase 7 — Core Research API

- **Goal:** Wire the domain, AI abstraction, and worker into a complete, callable API surface: request a report, check its status, retrieve the result.
- **Why this phase exists:** This is the first point where the product's core value loop is fully demonstrable end-to-end, even with no UI — the natural point to validate the whole architecture before investing in frontend work.
- **Deliverables:**
  - `POST /api/v1/research-reports` (enqueues generation, returns 202 + report id)
  - `GET /api/v1/research-reports/{id}` (returns status/result, per the standard response envelope)
  - An explicit report lifecycle/state machine (`PENDING` → `QUEUED` → `PROCESSING` → `COMPLETED`/`FAILED`), with only valid transitions permitted
  - Cursor-based pagination applied to any list endpoints, per the Engineering Standards pagination rule (Section 13)
  - Rate limiting on report-generation endpoints, given the computational and financial cost of AI operations (Section 16)
  - OpenAPI schema reviewed for accuracy
- **Dependencies:** Phase 3, Phase 4, Phase 6.
- **Exit Criteria:**
  - An authenticated end-to-end request — create report, poll status, retrieve completed result — succeeds against a real test environment.
  - API responses match the documented envelope and status codes exactly (Section 13).
  - A repeated `POST` using the same idempotency key does not enqueue a duplicate job.
  - An invalid state transition (e.g., `COMPLETED` → `PENDING`) is rejected by the service layer.
- **Suggested Git Commit(s):**
  - `feat(api): add research report creation and status endpoints`
  - `test(api): add end-to-end test for report generation flow`
- **Required Tests:**
  - End-to-end test covering the full create → poll → retrieve flow.
  - Test for idempotency-key behavior on repeated POSTs.
- **Engineering Vault updates:**
  - Feature doc updated: "Research Report" marked end-to-end functional
  - Development Log: "Core research API complete — product loop works without a UI"

---

### Phase 8 — Frontend Foundation

- **Goal:** Scaffold the Next.js application with auth wiring, a typed API client, and a base layout — no feature UI yet.
- **Why this phase exists:** The frontend scaffold deserves the same deliberate setup the backend got in Phase 1, rather than growing organically feature-by-feature.
- **Deliverables:**
  - Next.js app with `strict` TypeScript, ESLint + Prettier wired
  - Supabase Auth client-side integration (login/logout, session handling)
  - Typed API client with a single shared error-handling boundary (Section 12)
  - TanStack Query (React Query) integrated for server-state management, polling, retries, and cache synchronization
  - Base layout/navigation shell
- **Dependencies:** Phase 3.
- **Exit Criteria:**
  - A user can log in, land on an authenticated shell page, and log out.
  - A deliberately-failing API call is caught by the shared error boundary and shown as a user-facing message, not an unhandled exception.
  - Frontend README added now that the frontend is independently runnable (Section 14).
- **Suggested Git Commit(s):**
  - `feat(frontend): scaffold Next.js app with strict TypeScript and linting`
  - `feat(frontend): add Supabase Auth integration and typed API client`
  - `docs(frontend): add frontend README`
- **Required Tests:**
  - Component test for the authenticated shell rendering correctly for a logged-in user.
  - Test for the shared API error boundary handling a failed request.
- **Engineering Vault updates:**
  - Development Log: "Frontend foundation live"
  - Architecture notes: frontend structure added

---

### Phase 9 — Frontend Core Features

- **Goal:** Build the UI for the product's core loop: submitting a company for research and viewing the resulting report.
- **Why this phase exists:** This is where the backend's core value (Phase 7) becomes usable by an actual human, completing the MVP.
- **Deliverables:**
  - Company research request form (calls `POST /research-reports`)
  - Report status/detail view (polls `GET /research-reports/{id}`)
  - Loading, error, and empty states, using the shared error boundary from Phase 8
  - Distinct user-facing handling for validation errors, network failures, AI processing failures, and timeouts, rather than a single generic error state
- **Dependencies:** Phase 7, Phase 8.
- **Exit Criteria:**
  - A logged-in user can submit a company, see a pending state, and see the completed report.
  - Component tests cover the golden path and at least one failure path.
- **Suggested Git Commit(s):**
  - `feat(frontend): add company research request form`
  - `feat(frontend): add research report detail and status view`
- **Required Tests:**
  - Component tests for the request form and report view (by role/text).
  - End-to-end test covering: log in → submit company → view completed report.
- **Engineering Vault updates:**
  - Feature doc: "Research Report UI" — scope and key UX decisions
  - Development Log: "MVP feature-complete — usable end-to-end by a real user" (Milestone M3)

---

### Phase 10 — Observability & Logging Hardening

- **Goal:** Bring the system up to the observability bar defined in Engineering Standards Section 23 — metrics, tracing, and actionable alerting — before it carries real traffic.
- **Why this phase exists:** Logging exists since Phase 1, but system-wide observability doesn't. Shipping to production without this means the first incident is debugged blind.
- **Deliverables:**
  - RED metrics for the API, USE metrics for the worker/queue/DB
  - Tracing correlating a request across API → worker → AI provider call using the correlation IDs from Section 11
  - Alerting rules tied to defined SLOs, not raw metric noise
  - Dashboards defined declaratively/version-controlled
- **Dependencies:** Phase 1, Phase 6, Phase 7.
- **Exit Criteria:**
  - A single research-report request can be traced end-to-end across API, worker, and AI provider call using one correlation id.
  - At least one alert fires correctly against a simulated failure and is judged actionable, not noisy.
- **Suggested Git Commit(s):**
  - `feat(observability): add RED/USE metrics for API and worker`
  - `feat(observability): wire tracing and alerting for the research report flow`
- **Required Tests:**
  - Verification that a traced request produces a single correlated trace across both processes.
  - Documented manual verification that the alert fires and resolves correctly.
- **Engineering Vault updates:**
  - Architecture notes: observability stack added
  - Development Log: "Observability baseline complete"

---

### Phase 11 — CI/CD Pipeline

- **Goal:** Automate lint, type-check, test, and build for both backend and frontend on every PR, extending the CI skeleton from Phase 0.
- **Why this phase exists:** Every standard in `engineering-standards.md` is only enforced in practice if CI blocks a merge that violates it. This is where the standards document becomes enforceable rather than aspirational.
- **Deliverables:**
  - CI workflow: `ruff` + `mypy` + `pytest` for backend; ESLint + `tsc` + frontend test runner for frontend
  - Dependency vulnerability scanning wired into CI (Section 16)
  - Build artifacts produced for both backend and frontend on a green run
  - Branch protection requiring a green run before merge to `main`
- **Dependencies:** Phase 0, and effectively all prior phases (there must be real tests and code for CI to run against).
- **Exit Criteria:**
  - A PR with a failing test, a lint violation, or a type error is blocked from merging.
  - A PR with a known-vulnerable dependency is flagged before merge.
  - A green PR produces a deployable build artifact for both backend and frontend.
- **Suggested Git Commit(s):**
  - `ci: add backend lint, type-check, and test workflow`
  - `ci: add frontend lint, type-check, and test workflow`
  - `ci: add dependency vulnerability scanning and branch protection rules`
- **Required Tests:** The pipeline itself is the test — verify by intentionally introducing a failing check, confirming it blocks merge, then reverting.
- **Engineering Vault updates:**
  - Development Log: "CI/CD pipeline enforced on main"
  - Decision entry if any standard had to be relaxed to make CI practical

---

### Phase 12 — Staging Deployment & Hardening

- **Goal:** Deploy the full system to a staging environment that mirrors production, and run it under realistic conditions before real users see it.
- **Why this phase exists:** Staging is where configuration drift, missing environment variables, and integration issues between Supabase/Redis/the AI provider get caught cheaply, per Section 10's "one schema, validated per environment" principle.
- **Deliverables:**
  - Staging environment provisioned (Supabase project, Redis instance, deployed API/worker/frontend)
  - Config validated against the same schema as production
  - A basic load/performance pass against the budgets defined for the core endpoints (Section 24)
  - A security review pass against the OWASP-awareness checklist (Section 16)
  - Confirmation that secrets (AI provider API keys, Supabase credentials, etc.) are never committed to the repository and exist only in the deployment platform's secret management (Section 16)
- **Dependencies:** Phase 10, Phase 11.
- **Exit Criteria:**
  - The full user journey (Phase 9's end-to-end test) passes against staging, not just local/test environments.
  - No missing/malformed environment variable causes a startup failure.
  - No Critical/High finding remains open from the security review pass.
- **Suggested Git Commit(s):**
  - `chore(deploy): add staging deployment configuration`
  - `docs(ops): record staging environment setup and access`
- **Required Tests:**
  - Full end-to-end test suite run against staging.
  - Load test against the defined performance budget for the report-generation endpoint.
- **Engineering Vault updates:**
  - Development Log: "Staging environment live and validated"
  - Bugs entries for anything staging surfaced that wasn't caught locally/in CI
  - Decision entry for any staging-specific configuration choice

---

### Phase 13 — Production Deployment & Launch

- **Goal:** Promote the validated staging build to production, with a rollback plan in place, and confirm the system is healthy under real traffic.
- **Why this phase exists:** This is the phase the entire roadmap has been building toward — deliberately last, and deliberately not rushed ahead of observability, CI/CD, or staging validation.
- **Deliverables:**
  - Production environment provisioned, mirroring staging configuration
  - Rollback procedure documented and rehearsed at least once
  - Database backup restoration procedure tested and verified successful, in addition to the application rollback rehearsal
  - Health checks and alerting confirmed live against production traffic
  - Launch-readiness review against this roadmap's Definition of Completion (Section 17) for every prior phase
- **Dependencies:** Phase 12.
- **Exit Criteria:**
  - Production `/health` is green and a real (or first pilot) user completes the full research-report journey in production.
  - An intentionally-triggered rollback succeeds within an agreed time budget.
  - A test restoration from the most recent database backup completes successfully.
  - No open Critical/High risk remains from the Risk Register (Section 16) without an accepted mitigation.
- **Suggested Git Commit(s):**
  - `chore(deploy): add production deployment configuration`
  - `docs(ops): record production rollback procedure`
- **Required Tests:**
  - Smoke test suite run against production immediately post-deploy.
  - Rollback rehearsal, documented as evidence rather than as a new automated test.
- **Engineering Vault updates:**
  - Development Log: "v1 launched to production"
  - Release Notes: user/stakeholder-facing summary of what shipped in v1
  - Architecture notes finalized to reflect the production system as actually deployed

---

## 5. Milestones

| Milestone | Phases | What it proves |
|---|---|---|
| M1 — Foundation Ready | 0–3 | Repo, backend skeleton, database, and auth work together; the team can build features on a stable, secured base. |
| M2 — Core Loop Works End-to-End | 4–7 | A company research report can be requested, generated by an AI provider via a background worker, and retrieved — the core value proposition works, with no UI required. |
| M3 — MVP Usable by a Real User | 8–9 | A logged-in user can complete the entire core loop through a browser. |
| M4 — Production-Ready | 10–11 | The system is observable and every merge is automatically verified — it is safe to operate, not just functional. |
| M5 — Launched | 12–13 | The system is staged, hardened, and running in production with a rehearsed rollback path. |

---

## 6. Deliverables for Each Phase

A compact index of what each phase produces; full detail is in Section 4.

| Phase | Key Deliverables |
|---|---|
| 0 | Repo skeleton, package manager configs, env template |
| 1 | Running FastAPI app, config, logging, error handling, health check |
| 2 | Alembic baseline, `companies` and `research_reports` tables |
| 3 | Supabase Auth verification, RLS policies |
| 4 | Domain entities, repository interfaces, service-layer use cases |
| 5 | AI provider interface + implementation, versioned prompts, output schema validation |
| 6 | Redis queue, worker entrypoint, idempotent generation task |
| 7 | Report creation + status API endpoints |
| 8 | Next.js scaffold, auth integration, typed API client |
| 9 | Research request form, report detail/status view |
| 10 | Metrics, tracing, alerting, dashboards |
| 11 | CI workflows for lint/type-check/test/build, branch protection |
| 12 | Staging environment, load test pass, security review pass |
| 13 | Production environment, rollback rehearsal, launch review |

---

## 7. Dependencies Between Phases

| Phase | Depends On |
|---|---|
| 0 | — |
| 1 | 0 |
| 2 | 1 |
| 3 | 2 |
| 4 | 2, 3 |
| 5 | 4 |
| 6 | 5 |
| 7 | 3, 4, 6 |
| 8 | 3 |
| 9 | 7, 8 |
| 10 | 1, 6, 7 |
| 11 | 0 (extends), all prior phases (validates) |
| 12 | 10, 11 |
| 13 | 12 |

The chain is linear through Phase 7 (the core loop). Phases 8–9 (frontend) branch off Phase 3 and converge with Phase 7 at Phase 9. Phase 10 (observability) can start as soon as there's an API and worker to observe (Phase 6/7) and doesn't block frontend work. Phases 11–13 are strictly sequential and gate production access.

---

## 8. Estimated Complexity

| Phase | Complexity | Rationale |
|---|---|---|
| 0 | Low | Tooling and scaffolding only, no design decisions with lasting consequences. |
| 1 | Low | Well-understood FastAPI scaffolding patterns. |
| 2 | Medium | Schema design decisions have long-term migration consequences. |
| 3 | Medium | Security-sensitive; RLS mistakes are easy to make and costly. |
| 4 | Medium | Requires disciplined adherence to Clean Architecture with no prior example in the codebase. |
| 5 | High | Highest product risk: provider abstraction design, prompt behavior, and schema validation all compound here. |
| 6 | Medium | Idempotency and retry/dead-letter handling require care to get right. |
| 7 | High | Integration point for domain, AI, and worker — most points of failure converge here. |
| 8 | Low | Standard Next.js scaffolding patterns. |
| 9 | Medium | First real UI/UX decisions and async-state handling (pending → complete). |
| 10 | Medium | Requires coordinating metrics/tracing across two separate processes. |
| 11 | Medium | Mostly configuration, but branch protection and scanning must be tuned to avoid false blocks. |
| 12 | Medium | Environment parity and first real load/security testing surface unknowns. |
| 13 | High | Highest operational risk: real users, real data, rollback must actually work. |

---

## 9. Git Commit Strategy

- Follow Engineering Standards Section 8 exactly: Conventional Commits (`type(scope): summary`), squash-merged into `main`.
- Each phase's "Suggested Git Commit(s)" in Section 4 are a minimum granularity guide, not a ceiling — a phase may be split into more, smaller commits/PRs, but should not be collapsed into fewer than suggested, since each listed commit corresponds to an independently reviewable and testable unit of work.
- A commit's scope should name the phase's subject area (`api`, `db`, `auth`, `domain`, `ai`, `worker`, `frontend`, `observability`, `ci`, `deploy`), not the phase number — phase numbers are a planning artifact, not a code artifact.
- No commit closes out a phase's exit criteria implicitly — the phase is only done when Section 17's Definition of Completion is satisfied, regardless of how many commits landed.

---

## 10. Branch Strategy

- Trunk-based development per Engineering Standards Section 8: `main` stays deployable, short-lived feature branches merge in via PR.
- Branches are scoped to a deliverable within a phase (e.g., `feat/research-report-domain`, `feat/ai-provider-abstraction`), not to the phase as a whole — a phase should produce several small PRs, not one long-lived phase-branch.
- `docs/` branches are used for Engineering-Vault and roadmap updates that aren't tied to a code change (e.g., recording a Decision entry after the fact).
- No phase's branches are merged out of order relative to Section 7's dependency table — if Phase 6 isn't merged, Phase 7 work stays in review rather than merging ahead of its dependency.

---

## 11. Testing Strategy

- The test pyramid from Engineering Standards Section 15 applies throughout: most tests are fast unit tests against fakes (as in Phase 4 and 5's provider doubles), fewer integration tests hit real dependencies (Redis, a test database), and end-to-end tests are reserved for the golden-path user journeys explicitly listed in each phase's Required Tests.
- Testing infrastructure (`pytest`, Vitest/RTL, CI wiring) is established in Phases 1 and 8, not bolted on later — every phase from Phase 2 onward has a working place to add tests on day one.
- Coverage is judged by whether critical business logic (service layer, domain rules, provider abstraction, idempotency behavior) is exercised — not by a percentage target, per the revised guidance in Engineering Standards Section 15.
- Each phase's "Required Tests" in Section 4 are the minimum bar for that phase's exit criteria — additional tests are always welcome, fewer are not sufficient to close the phase.

---

## 12. Documentation Strategy

- Code-level documentation (docstrings, TSDoc, OpenAPI) follows Engineering Standards Section 14 and is produced as part of each phase's deliverables, not after the fact.
- The root README is the only required README until Phase 8, at which point the frontend becomes independently runnable and gets its own README (per Section 14's revised wording); the backend README is added at the same point it becomes independently runnable, no later than Phase 1.
- ADRs (Section 19) are written for any decision in this roadmap that's costly or slow to reverse — provider choice (Phase 5), queue design (Phase 6), and deployment topology (Phases 12–13) are the most likely candidates, but not the only ones.
- This roadmap itself is a living document: if a phase's scope changes materially during execution, the roadmap is updated in the same PR as the work, not left to drift from reality.

---

## 13. Engineering Vault Update Rules

- Every phase listed in Section 4 has explicit "Engineering Vault updates" — these are the minimum required entries for that phase to be considered complete, per Engineering Standards Section 25.
- Vault updates happen at the same time as the work, not batched at the end of a milestone — a Development Log entry is written when its phase's exit criteria are met, not retroactively during launch prep.
- Per Section 25, Vault updates stay scoped to what the phase actually touched — completing Phase 6 updates the worker/queue Architecture notes, not an unrelated section of the Vault.
- Milestone completions (Section 5) additionally get a short Development Log entry flagging the milestone by name (e.g., "M2 — Core Loop Works End-to-End reached"), so the Vault's chronology doubles as a milestone history.

---

## 14. CI/CD Roadmap

CI/CD is built incrementally, not delivered whole in one phase:

- **Phase 0:** A trivial CI skeleton exists (proves the pipeline runs) with nothing real to check yet.
- **Phase 1–9:** Each phase adds its own tests, run locally and expected to pass, but not yet gating merges — the team is still establishing patterns.
- **Phase 11:** The CI skeleton is extended into full enforcement: lint, type-check, test, dependency scanning, and build artifacts for both backend and frontend, gating every merge to `main` via branch protection. This is the point where CI stops being advisory.
- **Phase 12:** The pipeline gains a deploy-to-staging step, triggered on merge to `main`.
- **Phase 13:** A manually-gated promotion step deploys the staging artifact to production, with the rollback procedure as a documented, rehearsed companion step rather than a fully automated one for v1.

---

## 15. Deployment Roadmap

| Environment | Introduced | Purpose |
|---|---|---|
| Local | Phase 0 | Individual contributor development against local/test config. |
| CI (ephemeral) | Phase 11 | Verifies every PR against a disposable environment before merge. |
| Staging | Phase 12 | Production-parity environment for full end-to-end, load, and security validation before real users are involved. |
| Production | Phase 13 | Real users, real data. |

Promotion is strictly one-directional (local → CI → staging → production) and gated: nothing reaches production without first passing staging's exit criteria, and nothing reaches staging without a green CI run. Rollback in v1 is a documented, rehearsed manual procedure (redeploy the previous known-good artifact) — automated blue/green or canary rollout is out of scope for v1 (Section 18).

---

## 16. Risk Register

| Risk | Likelihood | Impact | Mitigation |
|---|---|---|---|
| AI provider cost or rate limits exceeded under real usage | Medium | High | Token/cost logging from Phase 5 onward; rate limiting on AI-facing endpoints per Engineering Standards Section 16. |
| AI-generated report content is inaccurate or low-quality | Medium | High | Schema validation (Phase 5) plus representative-case evaluation before any prompt change ships (Engineering Standards Section 20). |
| RLS misconfiguration exposes cross-tenant data | Low | Critical | Explicit cross-user access test as an exit criterion for Phase 3; security review pass in Phase 12. |
| Background job failure causes silent data loss or duplication | Medium | High | Idempotency and dead-letter handling are exit criteria for Phase 6, not an afterthought. |
| Team builds frontend features before the core pipeline is proven, wasting effort on a shape that has to change | Medium | Medium | Roadmap sequencing deliberately defers all frontend feature work (Phase 9) until Phase 7 is done. |
| Migration mistakes on a shared environment | Low | High | Reversible-migration requirement (Engineering Standards Section 21) enforced from Phase 2 onward. |
| Observability gaps mean the first production incident is debugged blind | Medium | High | Phase 10 is a required, gating phase before staging — not something added post-launch. |
| Rollback procedure has never been tested and fails when actually needed | Medium | Critical | Phase 13 requires a rehearsed rollback as an explicit exit criterion, not just a written runbook. |
| Vendor dependency (Supabase, AI provider) outage blocks core functionality | Low | Medium | Provider abstraction (Phase 5) limits blast radius for the AI provider; accepted as a known dependency for Supabase in v1 (see Section 18 for future multi-provider work). |

---

## 17. Definition of Completion for Every Phase

A phase is complete only when all of the following are true — this is the phase-level counterpart to the task-level Definition of Done in Engineering Standards Section 26:

- [ ] Every deliverable listed for the phase in Section 4 exists and works as described.
- [ ] Every test listed under "Required Tests" for the phase passes in CI (or, for phases before Phase 11, passes locally and is queued to be enforced once CI exists).
- [ ] The phase's Exit Criteria are met exactly as written — not "mostly," not "close enough."
- [ ] Every Engineering Vault update listed for the phase has been written (Section 13).
- [ ] No known Critical or High severity bug is open against anything the phase delivered.
- [ ] A Decision entry or ADR exists for any significant architectural or technical choice made during the phase that wasn't already anticipated by `engineering-standards.md`.
- [ ] The phase's suggested commit(s) are merged to `main` following the Branch and Git Commit Strategies (Sections 9–10).

If a phase cannot meet all of the above, it is not complete, regardless of calendar time spent on it — the next phase does not start on a dependency that hasn't actually closed (Section 7).

---

## 18. Future Enhancements (Out of Scope for v1)

The following are deliberately excluded from this roadmap to keep v1 achievable. They are candidates for a future roadmap revision, not omissions to be smuggled into a current phase:

- Extracting any module of the modular monolith into an independently deployed service
- Multiple AI providers with automatic failover or ensemble responses
- Additional research report types beyond the first one proven in Phase 7
- Multi-tenant white-labeling or per-customer branding
- Real-time collaborative viewing/editing of reports
- Advanced analytics or BI-style dashboards for usage/reporting trends
- Formal compliance certification (e.g., SOC 2)
- A native mobile application
- A public, third-party-facing developer API
- Fine-tuned or self-hosted AI models
- Internationalization/localization of the UI
- Automated blue/green or canary production rollouts (v1 uses a manual, rehearsed rollback instead)
