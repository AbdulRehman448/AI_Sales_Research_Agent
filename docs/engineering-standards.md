# Engineering Standards — AI Sales Research Agent

**Status:** Active
**Applies to:** All contributors (backend, frontend, infrastructure, AI/ML)
**Last updated:** 2026-07-21

This document defines the engineering standards for the AI Sales Research Agent platform. It exists so that every contributor — regardless of when they join the project — can produce code that is consistent, maintainable, secure, and production-ready without needing to ask "how do we do things here?" for every decision.

This is a **living document**. If a rule stops making sense, propose a change via pull request rather than silently deviating from it.

---

## 1. Project Overview

AI Sales Research Agent is a production-grade AI SaaS platform that automates sales research workflows using AI providers, structured data pipelines, and background processing. The system is composed of:

- A **Python/FastAPI backend** exposing a REST API and orchestrating AI-driven research tasks.
- A **Next.js/React frontend** providing the user-facing application.
- **Supabase PostgreSQL** as the system of record.
- **Redis** for queuing and caching.
- **Supabase Storage** for file/blob storage.
- **Supabase Auth** for identity and access management.

**Why this document exists:** the cost of inconsistency compounds. A codebase with five naming conventions, three logging formats, and no shared error-handling pattern is expensive to onboard into and dangerous to change quickly. These standards trade a small amount of upfront rigor for long-term velocity.

---

## 2. Technology Stack

| Layer | Technology |
|---|---|
| Backend language/framework | Python, FastAPI |
| ORM / migrations | SQLAlchemy, Alembic |
| Data validation | Pydantic |
| Frontend framework | Next.js (React), TypeScript |
| Styling | Tailwind CSS |
| Database | Supabase PostgreSQL |
| Queue / cache | Redis |
| File storage | Supabase Storage |
| Authentication | Supabase Auth |

This stack is fixed for the current phase of the project. Introducing a new core technology (a new database, a new frontend framework, a new queue system) is an architectural decision and must go through the **ADR process** (Section 19), not an ad-hoc PR.

---

## 3. Python Version Recommendation

**Standard: Python 3.12.x** (minimum supported: 3.11)

**Why:**
- 3.12 has had enough time in production across the ecosystem that FastAPI, SQLAlchemy, Pydantic v2, and common AI SDKs are fully compatible with it.
- It carries meaningful performance improvements over 3.11 (faster comprehensions, lower interpreter overhead) with no breaking syntax changes relevant to this codebase.
- It is well clear of end-of-life, giving the project multi-year runway before a forced upgrade.
- We deliberately do not track the newest Python release on day one — new AI/data libraries frequently lag a few months behind CPython's latest version, and chasing the newest release introduces avoidable dependency friction.

All CI pipelines, Docker base images, and local development environments must target the same minor version to eliminate "works on my machine" version drift.

---

## 4. Node.js Version Recommendation

**Standard: Node.js 22.x (Active LTS)** (minimum supported: 20.x, which is approaching end of maintenance)

**Why:**
- Node 22 is the current Active LTS line, meaning it receives security patches and is the version Next.js and the broader ecosystem actively test against.
- Using an LTS (not a "current"/odd-numbered) release avoids churn from non-LTS releases that are dropped after ~6 months.
- Pinning to a single major version across contributors' machines and CI avoids subtle `node_modules` and native-addon incompatibilities.

Use an `.nvmrc` (or equivalent version-pin file) once the frontend scaffold exists so the version is enforced automatically rather than relying on tribal knowledge.

---

## 5. Package Manager

### Backend (Python): `uv`

**Recommendation: `uv`** for dependency management, virtual environments, and lockfiles.

**Why:**
- `uv` performs dependency resolution and installation an order of magnitude faster than `pip` or `Poetry`, which matters as the dependency graph grows (AI SDKs pull in large transitive trees).
- It unifies what used to require separate tools — virtual environment creation, dependency installation, and lockfile management — into a single, consistent CLI.
- It produces a deterministic lockfile, which is essential for reproducible builds between developer machines, CI, and production containers.
- It is a drop-in replacement for pip-based workflows, so it doesn't lock the team into a bespoke build system the way some alternatives do.

### Frontend (Node): `pnpm`

**Recommendation: `pnpm`** for the Next.js frontend.

**Why:**
- `pnpm` uses a content-addressable store, so shared dependencies across projects are stored once on disk rather than duplicated — meaningfully faster installs and less disk usage than `npm` or `yarn`.
- It enforces a **strict** `node_modules` structure, meaning code cannot silently import a package it never declared as a dependency (a common class of bug with `npm`'s flat, hoisted layout — known as "phantom dependencies").
- It has first-class workspace support, which costs nothing today but means the project can adopt a monorepo layout later (e.g., shared TypeScript types between frontend and internal tooling) without a package-manager migration.

**Rule:** exactly one package manager per language, enforced by committing the lockfile (`uv.lock`, `pnpm-lock.yaml`) and rejecting PRs that introduce a competing lockfile (`package-lock.json`, `yarn.lock`, `poetry.lock`, `requirements.txt` as a source of truth).

---

## 6. Coding Standards

### For Python

- Follow **PEP 8** as the baseline style; formatting and linting are automated via **`ruff`** (covers both lint rules and formatting), not left to individual judgment.
- **Type hints are mandatory** on all function signatures (parameters and return types). Untyped code cannot be reliably checked by `mypy` or safely refactored.
- Run **`mypy`** in CI; new code must not introduce new type errors.
- Prefer **explicit over implicit**: no wildcard imports (`from x import *`), no bare `except:` clauses.
- Use **dataclasses or Pydantic models** for structured data instead of raw dicts passed between functions — this gives you validation and IDE support for free.
- Docstrings (Google or NumPy style, pick one and stay consistent) are required on public functions, classes, and modules — private/internal helpers only need a docstring if their behavior isn't obvious from the name and signature.

**Why:** Python's flexibility is a liability at scale without enforced conventions. Static typing and linting catch entire classes of bugs before code review even starts, which is far cheaper than catching them in staging or production.

### For TypeScript

- **`strict` mode is mandatory** in `tsconfig.json` — no exceptions per-file.
- **`any` is banned** except in narrowly justified, commented cases (e.g., interop with an untyped third-party library) — prefer `unknown` with narrowing.
- All exported functions must have **explicit return types** — inferred return types on public APIs make refactors silently dangerous.
- Prefer **type-safe patterns over runtime checks** where the compiler can do the work (discriminated unions over manual `if/else` type-checking).
- Linting and formatting via **ESLint + Prettier**, enforced in CI and via pre-commit hook, not just editor settings.

**Why:** TypeScript's value is proportional to how strictly it's used. A codebase with `strict: false` and liberal `any` usage gets the build-time overhead of TypeScript with almost none of its safety benefit.

### For React

- **Functional components and hooks only** — no class components.
- Default to **Next.js Server Components**; opt into Client Components (`"use client"`) only when the component needs interactivity, browser APIs, or state.
- **Colocate** a component's styles, tests, and small helper logic next to the component itself rather than in far-away parallel folder trees.
- Keep components **small and single-purpose**; if a component needs a comment explaining its sections, it likely needs to be split.
- Derive state where possible instead of duplicating it — avoid syncing two pieces of state that could instead be one source of truth plus a computation.

**Why:** Server Components by default reduce client-side JavaScript and improve performance out of the box; reserving Client Components for genuine interactivity keeps that benefit intact instead of eroding it component-by-component.

### For FastAPI

- Every request and response body is a **Pydantic model** — no raw `dict` or untyped `Request` body parsing for structured endpoints.
- Use **`Depends`** for dependency injection (DB sessions, current user, shared services) rather than instantiating dependencies inside route handlers.
- **Route handlers stay thin**: they parse input, call a service/use-case function, and shape the response. Business logic lives in the service layer (see Section 18), not in the route function body.
- Organize routers **per domain/resource**, each in its own module, included into the app via a clear top-level router aggregation point.
- Use FastAPI's dependency system for **cross-cutting concerns** (auth checks, pagination params, rate limiting) so they're declared, not duplicated.

**Why:** FastAPI makes it easy to put everything in the route function. That convenience becomes a maintenance cost as soon as two endpoints need the same logic — thin handlers plus a service layer keep business logic testable independent of HTTP.

---

## 7. Naming Conventions

| Category | Convention | Example |
|---|---|---|
| Folders | `kebab-case` | `sales-research/`, `auth-middleware/` |
| Python files/modules | `snake_case` | `research_service.py` |
| TypeScript/React files (components) | `PascalCase` for component files, `kebab-case` for non-component modules | `CompanyCard.tsx`, `api-client.ts` |
| Variables (Python) | `snake_case` | `lead_score` |
| Variables (TypeScript) | `camelCase` | `leadScore` |
| Functions (Python) | `snake_case`, verb-first | `calculate_lead_score()` |
| Functions (TypeScript) | `camelCase`, verb-first | `calculateLeadScore()` |
| Classes (Python & TypeScript) | `PascalCase` | `ResearchService`, `CompanyProfile` |
| Interfaces (TypeScript) | `PascalCase`, no `I` prefix | `CompanyProfile`, not `ICompanyProfile` |
| Enums | `PascalCase` name, `PascalCase` or `UPPER_SNAKE_CASE` members (pick one per language and stay consistent) | `class LeadStatus(str, Enum): NEW = "new"` |
| Constants | `UPPER_SNAKE_CASE` | `MAX_RETRY_ATTEMPTS = 3` |
| Environment variables | `UPPER_SNAKE_CASE`, prefixed by concern | `DATABASE_URL`, `REDIS_URL`, `SUPABASE_SERVICE_ROLE_KEY` |
| Database tables | `snake_case`, plural nouns | `companies`, `research_reports` |
| Database columns | `snake_case` | `created_at`, `lead_score` |
| API endpoints | `kebab-case`, plural nouns, versioned | `GET /api/v1/research-reports/{id}` |

**Why a table, not prose:** naming inconsistency is one of the most common sources of low-grade friction in a codebase (`companyId` vs `company_id` vs `CompanyID` across a single request/response cycle). A single reference table removes ambiguity and makes deviations easy to spot in review.

**Rule of thumb across all categories:** names describe *what something is* or *what it does*, not how it's implemented (`research_service.py`, not `helper_v2.py`).

---

## 8. Git Strategy

### Branch naming

Format: `type/short-description`, all lowercase, hyphen-separated.

| Type | Use for |
|---|---|
| `feature/` | New functionality |
| `fix/` | Bug fixes |
| `chore/` | Tooling, dependencies, non-functional maintenance |
| `refactor/` | Internal restructuring with no behavior change |
| `docs/` | Documentation-only changes |

Example: `feature/company-enrichment-endpoint`, `fix/redis-connection-timeout`.

### Commit message convention

**Conventional Commits**, format: `type(scope): short summary`

```
feat(api): add company enrichment endpoint
fix(worker): retry Redis connection on startup timeout
docs(engineering-standards): add ADR section
```

Common types: `feat`, `fix`, `docs`, `refactor`, `test`, `chore`, `perf`.

**Why Conventional Commits:** it makes the commit history machine-parseable (automated changelogs, semantic version bumps) and human-scannable — a reviewer can tell what kind of change a commit is before reading the diff.

### Recommended workflow

- **Trunk-based development**: `main` is always deployable. Short-lived feature branches (days, not weeks) merge back via pull request.
- **No direct commits to `main`** — all changes go through a PR with at least one approving review and a green CI run.
- **Squash-merge** feature branches so `main`'s history stays one commit per logical change, matching the Conventional Commits format above.
- **Rebase, don't merge**, feature branches onto `main` to keep history linear and avoid noise merge commits within a branch's own history.
- Delete branches after merge — a long-lived branch list is a sign of stale, undiscovered work.

---

## 9. Folder Organization Principles

No folder tree is defined here — these are the *principles* that will govern the tree when it's scaffolded:

1. **Organize by domain/feature, not by technical layer.** Prefer grouping everything related to "research reports" together over grouping all "models" together, all "routes" together, etc. Feature-based organization scales better as the codebase grows; layer-based organization forces you to touch five distant folders for one feature change.
2. **Separation of concerns between layers still applies within a feature.** Domain-oriented grouping doesn't mean collapsing API, business logic, and data access into one file — it means those layers live *near each other* for a given feature rather than scattered across the whole repo.
3. **Colocate what changes together.** Tests, types, and small feature-specific utilities live next to the code they support, not in a distant parallel `tests/` or `utils/` tree, unless they are genuinely shared across many features.
4. **Shared code must earn its place in a shared location.** Something is only "shared" once at least two features actually use it. Don't preemptively generalize a single feature's logic into a shared module.
5. **No premature nesting.** Don't create a folder for a category that has one file in it "for future growth." Add structure when the third file arrives, not before.
6. **Public surface area should be obvious from folder structure.** A contributor should be able to guess where a given piece of functionality lives without searching, based on domain naming alone.

---

## 10. Configuration Principles

- **Config comes from the environment**, following twelve-factor app principles — no environment-specific values hardcoded in source.
- **`.env` files are for local development only** and are never committed (already enforced via `.gitignore`); production/staging config is injected by the deployment platform's secret/config management.
- **Config is typed, not stringly-typed.** Backend config is loaded through a single Pydantic `BaseSettings`-style object at startup, so a missing or malformed environment variable fails fast at boot rather than causing a runtime error deep in a request. Frontend config uses a typed accessor layer rather than scattering `process.env.X` calls through the codebase.
- **One source of truth per environment.** Local, staging, and production each have their own config values, but they are all validated against the *same* schema, so environments cannot silently drift into having different required variables.
- **Secrets and non-secret config are conceptually separate**, even if both currently arrive as environment variables — secrets are subject to the rules in Section 16 (Security Standards).

**Why:** config-related bugs (a missing env var, a typo'd key) are among the easiest bugs to prevent and among the most disruptive when they reach production. Fail-fast, typed config turns a silent runtime bug into an obvious startup error.

---

## 11. Logging Standards

- **Structured logging (JSON) in all non-local environments** — logs are machine-parseable, not just human-readable strings.
- **Every log line tied to a request carries a correlation/request ID**, propagated from the API layer through to any background worker or AI provider call that request triggers, so a single user action can be traced end-to-end across logs.
- **Log levels are meaningful and consistent**: `DEBUG` for local diagnostics, `INFO` for normal operational events, `WARNING` for recoverable anomalies, `ERROR` for failures requiring attention, `CRITICAL` reserved for failures threatening system availability.
- **Never log secrets, credentials, tokens, or raw PII.** If a payload might contain sensitive fields, redact them before logging rather than logging selectively-chosen fields (allowlist, not denylist).
- **Log actionable information**, not noise — a log line should help someone debug an incident, not just prove that a line of code executed.

**Why:** logs are the primary tool for debugging production incidents *after the fact*, when you cannot attach a debugger. Structured, correlated, appropriately-leveled logs are the difference between finding a root cause in minutes versus hours.

---

## 12. Error Handling Standards

- **Use typed/domain-specific exceptions**, not generic `Exception`. Backend errors should be modeled as a small hierarchy (e.g., `NotFoundError`, `ValidationError`, `ExternalProviderError`) so calling code can handle categories of failure meaningfully.
- **Handle errors at the boundary, not everywhere.** Centralize exception-to-HTTP-response translation in one place (a FastAPI exception handler), rather than wrapping every route in its own `try/except`.
- **Never fail silently.** A caught exception must either be handled meaningfully (retried, converted to a user-facing error, compensated for) or re-raised/logged — never swallowed with an empty `except` block.
- **Distinguish expected failures from bugs.** A user submitting invalid input is an expected, modeled error. A `NoneType has no attribute` is a bug and should be surfaced (logged with a stack trace, alerted on) rather than caught and hidden.
- **Frontend errors follow the same philosophy**: API errors are caught at a single boundary (e.g., a shared API client / error boundary), mapped to user-facing messaging, and logged for observability — not handled ad hoc per component.

**Why:** inconsistent error handling is a top source of confusing production incidents — errors that are swallowed, or handled differently in five different places, make it impossible to reason about what the system actually does when something goes wrong.

---

## 13. API Response Standards

- **Consistent response envelope** for all API responses:

  ```
  Success: { "data": <payload>, "meta": { ... } }
  Error:   { "error": { "code": "...", "message": "...", "details": { ... } } }
  ```

- **Use standard HTTP status codes correctly** — `200`/`201` for success, `400` for validation errors, `401`/`403` for auth failures, `404` for missing resources, `409` for conflicts, `422` for semantically invalid input, `500` for unexpected server errors. Status codes are not decoration; clients and monitoring depend on them.
- **Pagination is consistent across all list endpoints** (e.g., cursor- or offset-based — pick one project-wide) with pagination metadata returned in `meta`, not invented per-endpoint.
- **API versioning via URL prefix** (`/api/v1/...`). A breaking change to a response shape requires a new version, not an in-place mutation of `v1`.
- **Error codes are stable identifiers** (e.g., `RESOURCE_NOT_FOUND`), separate from the human-readable `message`, so frontend/clients can branch on error type without string-matching prose.

**Why:** a predictable response shape means the frontend can build one shared API-handling layer instead of bespoke parsing per endpoint, and it means error handling on the client is systematic rather than reactive.

---

## 14. Documentation Standards

- **Public functions, classes, and modules are documented** (docstrings in Python, TSDoc in TypeScript) — focus on *why* and *contract* (inputs, outputs, side effects), not restating the code.
- **Every deployable unit (backend, frontend) has its own README** covering local setup, how to run tests, and how to run it locally — a new contributor should be productive from that README alone.
- **Significant architectural or technical decisions are recorded as ADRs**, not left as tribal knowledge or buried in a PR description (see Section 19).
- **API documentation is generated, not hand-maintained**, via FastAPI's automatic OpenAPI schema — hand-written API docs drift from the actual implementation almost immediately.
- **Documentation is reviewed like code.** A PR that changes behavior described in a README or docs file updates that file in the same PR.

**Why:** documentation that isn't kept close to the code (or auto-generated from it) rots. The standards above bias toward documentation that is either generated from source or small/targeted enough to realistically stay maintained.

---

## 15. Testing Standards

- **Backend:** `pytest`, with a defined minimum coverage target for new code (agree on a number, e.g. 80%, once the codebase exists — coverage percentage on an empty codebase is meaningless).
- **Frontend:** Vitest (or Jest) for unit tests, React Testing Library for component tests — tests interact with components the way a user would (by role/text), not by reaching into implementation details.
- **Test pyramid**: many fast unit tests, fewer integration tests (real DB/Redis via test containers, not mocks, for anything testing persistence behavior), a small number of end-to-end tests covering critical user journeys only.
- **Naming**: test files mirror the module under test (`research_service.py` → `test_research_service.py`; `CompanyCard.tsx` → `CompanyCard.test.tsx`), and test names describe the behavior under test, not the implementation (`test_returns_404_when_company_not_found`, not `test_function_2`).
- **Tests are not optional for new behavior.** A PR introducing new logic includes tests for that logic; a PR fixing a bug includes a regression test that would have caught it.
- **Flaky tests are a defect, not background noise** — a flaky test is fixed or removed, never left "known flaky" indefinitely.

**Why:** the test pyramid keeps the suite fast (fast feedback loop for contributors) while still catching integration-level issues that unit tests, by design, cannot.

---

## 16. Security Standards

- **Validate all input at system boundaries** (API request bodies, query params, file uploads) using Pydantic/TypeScript types — never trust client-supplied data, including data that "should" already be valid.
- **Secrets never enter source control.** API keys, database credentials, and service-role keys live in environment-managed secrets, not in code, config files committed to the repo, or logs.
- **Least-privilege database access.** Use Supabase Row Level Security (RLS) policies so data access is enforced at the database layer, not solely trusted to application-layer checks. Service-role keys (which bypass RLS) are used only where strictly necessary and never exposed to the frontend.
- **Dependency scanning is part of CI** — both Python and Node dependency trees are checked for known vulnerabilities before merge, not periodically as an afterthought.
- **Authentication tokens are handled per Supabase Auth guidance**: short-lived access tokens, refresh handled via the supported flow, tokens never logged or stored in plain text client-side beyond what the auth library itself manages.
- **Follow OWASP Top 10 awareness** as a baseline: no SQL injection (enforced naturally by using the ORM/parameterized queries, never raw string-interpolated SQL), no XSS (React's escaping is the default — do not bypass it with `dangerouslySetInnerHTML` without justification and sanitization), no broken access control (every endpoint enforces authorization, not just authentication).
- **Rate limit and abuse-protect AI-facing endpoints specifically** — AI provider calls are a cost and abuse vector distinct from ordinary CRUD endpoints.

**Why:** security standards exist to make the *safe* way to write code also the *default* way, so security isn't dependent on every contributor remembering every rule on every PR.

---

## 17. Code Review Checklist

Every PR review should confirm:

- [ ] **Correctness** — does the code do what the PR description says, including edge cases?
- [ ] **Tests** — are there tests for new behavior, and a regression test for any bug fix?
- [ ] **Naming & conventions** — does it follow Sections 6–7 (coding standards, naming conventions)?
- [ ] **Error handling** — are failures handled per Section 12, not swallowed or generic?
- [ ] **Security** — no secrets committed, no unvalidated input trusted, no bypassed authorization (Section 16)?
- [ ] **Scope** — is the PR focused on one logical change, without unrelated drive-by changes?
- [ ] **No dead code** — no commented-out code, unused imports, or leftover debug statements?
- [ ] **Documentation** — are docstrings/README/ADRs updated if the change affects them (Section 14)?
- [ ] **Migrations** — if the DB schema changed, is the migration reversible and reviewed as carefully as application code (Section 21)?
- [ ] **Readability** — could a contributor unfamiliar with this specific change understand it from the code and its comments alone?

**Why a checklist, not just "use good judgment":** a checklist ensures reviews stay consistent across reviewers and don't depend on any one person remembering everything every time.

---

## 18. Future Architecture Principles

These principles govern how the system should evolve as it grows, without being scaffolded prematurely today:

- **Clean Architecture**: business logic (the "core") should not depend on frameworks, databases, or external providers — those are details plugged into the core, not the foundation it's built on. This keeps the core testable and portable.
- **Dependency Injection**: components declare what they need (a database session, an AI provider client) rather than constructing their own dependencies — enables swapping implementations (e.g., a fake AI provider in tests) without changing the component itself.
- **Repository Pattern**: data access is abstracted behind a repository interface, so business logic depends on "give me a company by ID," not on SQLAlchemy query syntax directly. This isolates the impact of a future ORM or database change.
- **Service Layer**: business logic lives in service/use-case functions independent of the HTTP layer, so the same logic can be invoked from an API route, a background worker, or a script without duplication.
- **Provider Abstraction**: AI providers (and other swappable externals, e.g., email or enrichment providers) are accessed through an internal interface, not called directly from business logic — swapping or A/B-testing a provider becomes a configuration change, not a rewrite.
- **SOLID Principles**: in particular, **Single Responsibility** (a module has one reason to change) and **Dependency Inversion** (depend on abstractions, not concrete implementations) are the two most load-bearing for this project's needs; all five remain the guiding reference as the codebase grows.

**Why now, without the code:** naming these principles today means early architectural choices (how a module is structured, where a dependency is injected) are made with the target shape in mind, even before the full layering is formally scaffolded — it's cheaper to grow into this structure than to retrofit it later.

---

## 19. Architecture Decision Records (ADR)

An ADR is a short, permanent record of a significant technical decision — the record exists so future contributors understand *why* the system is shaped the way it is, without having to reconstruct the reasoning from old Slack threads or PR comments.

**When to write one:** for decisions that are costly or slow to reverse — choosing a core technology, changing the authentication model, adopting a new architectural pattern, picking a queuing strategy. Not every decision needs an ADR; a good test is "would a new senior engineer reasonably ask 'why did we do it this way?' six months from now?"

**Template:**

```
# ADR NNNN: <Title>

Status: Proposed | Accepted | Superseded by ADR-NNNN
Date: YYYY-MM-DD

## Context
What problem or situation prompted this decision?

## Decision
What did we decide?

## Consequences
What becomes easier or harder as a result? What are the trade-offs we accepted?
```

**Storage:** `docs/adr/NNNN-short-title.md`, numbered sequentially.

**Immutability:** an accepted ADR is not edited to reflect a later change of mind — it is marked **Superseded** and a new ADR is written referencing it. This preserves an honest history of how the system's thinking evolved, rather than rewriting history to look like the current decision was always the plan.

---

## 20. AI Development Principles

Because this product's core value is AI-driven, the following principles apply specifically to any code that calls, prompts, or depends on an AI provider:

- **Provider abstraction is non-negotiable.** No business logic calls an AI provider's SDK directly — it goes through an internal abstraction (per Section 18), so switching or multi-sourcing providers is a configuration change, not a rewrite.
- **Prompts are versioned, reviewable artifacts**, not inline strings scattered through business logic — treat a prompt change with the same review rigor as a code change, since it changes system behavior just as much.
- **Design for determinism where it's achievable.** Cache and log AI provider inputs/outputs so behavior can be replayed and debugged; don't rely on an AI call's non-determinism where a deterministic step (a database lookup, a rules-based check) would do.
- **Token usage and cost are first-class concerns**, not an afterthought — usage is tracked and attributable (per request, per customer where relevant), so cost regressions are visible before they become a billing surprise.
- **Human-in-the-loop / guardrails before AI output reaches customers unreviewed**, especially early on — validate, filter, or bound AI-generated content (schema-validate structured outputs, apply content checks) rather than passing raw model output straight through.
- **Evaluate before scaling a change.** A prompt or model change is tested against a representative set of cases before being rolled out broadly, the same way a code change is tested before deployment.

**Why:** AI-provider calls are simultaneously the most valuable and least predictable part of this system — the principles above exist to bring the same engineering rigor (versioning, review, cost visibility, testability) to AI behavior that already applies to conventional code.

---

## 21. Database Migration Principles

- **All schema changes go through Alembic migrations** — no manual schema edits against any environment, including local development, once a migration-managed baseline exists.
- **One migration per logical change.** Avoid bundling unrelated schema changes into a single migration; it makes rollback and review harder.
- **Every migration must be reversible** — `downgrade()` is implemented and tested, not left as a `pass`. A migration that can't be safely reversed is a production risk waiting to happen.
- **Never edit a migration that has already been applied to a shared environment or merged to `main`.** Write a new migration instead — editing history that others have already applied leads to divergent, unreconcilable schema state.
- **Design for zero-downtime deploys using the expand/contract pattern**: add new columns/tables as nullable or with defaults first (expand), deploy code that can handle both old and new shape, backfill, then remove the old shape in a later migration (contract) — never a single migration that both adds a `NOT NULL` column and expects old rows to already satisfy it.
- **Migrations are reviewed with the same rigor as application code** — a bad migration is far more expensive to undo in production than a bad function.

**Why:** database schema is the one part of the system where mistakes are the hardest to undo — data loss and downtime from a bad migration are qualitatively worse than a bad application deploy, which just gets rolled back.

---

## 22. Background Worker Standards

- **Tasks must be idempotent.** A task that runs twice (due to retry, a crashed worker, or an at-least-once queue) must not produce a different or duplicated result the second time.
- **Explicit retry and backoff policy per task type** — define max attempts and backoff strategy deliberately; don't rely on queue defaults without considering whether this task should retry at all (some failures should not be retried automatically).
- **Dead-letter handling for repeatedly-failing jobs** — a task that exhausts its retries goes somewhere visible (a dead-letter queue with alerting), not into silent data loss.
- **Every task has a timeout.** An unbounded long-running task risks starving worker capacity for unrelated jobs.
- **Distinguish "fire-and-forget" from "must-complete" jobs explicitly.** A best-effort notification and a billing-critical job need different failure-handling and alerting treatment — this distinction should be a conscious choice per task, not an accident of implementation.
- **Redis-backed queue conventions**: queue/task names are namespaced and descriptive (e.g., `research:generate-report`, not `queue1`), job status is inspectable (not a black box once enqueued), and priority levels are used deliberately rather than everything defaulting to the same priority.

**Why:** background workers fail in ways request/response code doesn't — a worker can crash mid-task, a queue can redeliver a message, a task can run far longer than expected. Idempotency and explicit failure handling are what make those failure modes safe instead of silently corrupting data.

---

## 23. Observability Standards

Distinct from Logging (Section 11) — logging tells you what happened in one place; observability tells you the health of the system as a whole.

- **Metrics** follow a RED (Rate, Errors, Duration) approach for request-driven services and a USE (Utilization, Saturation, Errors) approach for resources (queues, workers, DB connections) — pick metrics that answer "is the system healthy right now?" at a glance.
- **Tracing correlates a request across boundaries** — a single user action should be traceable from the API layer, through any background worker it enqueues, to any database or AI provider call it triggers, using a shared correlation ID (the same one used in structured logs).
- **Alerting is actionable and tied to user-facing impact (SLOs), not raw noise.** An alert should mean "someone needs to act," not "something happened." Avoid alerting on metrics with no defined threshold or owner.
- **Dashboards are treated as code where possible** — defined declaratively and version-controlled rather than manually clicked together and un-reproducible.
- **Every service exposes a health-check endpoint** (`/health` or equivalent) that reflects real readiness (can it reach its database/Redis dependency), not just "the process is running."

**Why:** logging answers "what happened in this one request." Observability answers "is the system, as a whole, currently healthy" — both are necessary, and conflating them leads to either drowning in logs during an incident or having no signal at all before one.

---

## 24. Performance Principles

- **Define performance budgets before optimizing** — e.g., "the research report generation endpoint responds within Xs at p95." Without a target, "is this fast enough" has no answer.
- **Measure before optimizing.** Profile or benchmark to find the actual bottleneck; do not guess-optimize code that isn't demonstrated to be slow. Premature optimization spends effort on the wrong thing and adds complexity for no measured benefit.
- **Use async I/O for anything network-bound** — database queries, Redis calls, AI provider calls, and other HTTP calls should be `async`/non-blocking in the FastAPI request path, since blocking I/O in an async framework stalls the whole event loop, not just one request.
- **Cache deliberately, at the right layer** — Redis for expensive/shared computed results, HTTP caching headers for cacheable API responses, query-level caching for repeated expensive reads. Every cache has an explicit invalidation strategy; a cache without one is a future data-staleness bug.
- **Paginate or stream large payloads** — never return an unbounded list or an entire large file in a single synchronous response.
- **Avoid N+1 queries.** Any loop that issues a database query per iteration is a defect, not a stylistic choice — use joins, batched fetches, or the ORM's eager-loading features instead.

**Why:** performance problems are far cheaper to prevent architecturally (async I/O, sensible caching, no N+1 queries) than to retrofit once a feature is live and slow under real load.

---

## Summary — Rules Every Contributor Must Follow

If you remember nothing else from this document, remember these:

1. **Use the pinned versions and package managers** (Python 3.12 + `uv`, Node 22 + `pnpm`) — no competing lockfiles.
2. **Type everything.** Python type hints + `mypy`, TypeScript `strict` mode + no `any`.
3. **Business logic lives in a service layer, not in route handlers** — keep FastAPI routes and React components thin.
4. **Follow the naming conventions table (Section 7) exactly** — consistency here prevents a thousand small confusions.
5. **All schema changes go through reversible, reviewed Alembic migrations** — never edit the database by hand, never edit an already-applied migration.
6. **No secrets in code, ever** — config comes from the environment, validated and typed at startup.
7. **Every PR includes tests for its behavior**, and every bug fix includes a regression test.
8. **Handle errors explicitly, never silently** — typed exceptions, centralized handling, no empty `except` blocks.
9. **AI provider calls go through an internal abstraction**, are cost-tracked, and are guarded before reaching customers unreviewed.
10. **Significant, hard-to-reverse decisions get an ADR** — don't rely on institutional memory for why the system is shaped the way it is.
11. **Trunk-based Git workflow**: short-lived branches, Conventional Commits, PR review + green CI required before merge to `main`.
12. **Measure before you optimize, and design for zero-downtime from the start** (async I/O, reversible migrations, idempotent background jobs).
