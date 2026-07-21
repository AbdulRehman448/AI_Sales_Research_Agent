# Architecture Notes

Current-state description of how the system is put together (modules, boundaries, data flow). This reflects **current reality**, not history — when the architecture changes, these notes are edited in place, with the "why it changed" captured via an entry in `decisions.md` or an ADR (`docs/adr/`), not duplicated here. See `docs/engineering-standards.md` Section 25.

This file is distinct from `docs/development-roadmap.md` (the sequencing plan) and `docs/engineering-standards.md` (the coding/architecture rules) — it describes what the system *actually looks like right now*.

---

## Current state (as of Phase 0 close-out)

No application code exists. The repository is a tooling/documentation skeleton:

- `backend/` — a bare `uv`-managed Python 3.12 project (`pyproject.toml`, `.python-version`, `uv.lock`). Dev tooling only (`ruff`, `mypy`, `pytest`, `pre-commit`); no FastAPI app, no source modules.
- `frontend/` — a bare `pnpm`-managed Node 22 project (`package.json`, `pnpm-lock.yaml`, `tsconfig.json` with `strict: true`, `eslint.config.js`). Dev tooling only; no Next.js app, no source files.
- `shared/`, `scripts/` — empty, unused so far.
- `docs/` — `engineering-standards.md` and `development-roadmap.md` (frozen), plus this Engineering-Vault (`docs/vault/`) and the ADR directory (`docs/adr/`).
- `.github/workflows/ci.yml` — a skeleton pipeline (two jobs: backend, frontend) that installs each toolchain and verifies the tools run. No lint/test/build gating yet.
- `.pre-commit-config.yaml` — local hooks running `ruff` (backend) and ESLint + Prettier (frontend), invoked directly via `uv run --project backend` and `node <package>/bin/...` respectively (not via `pnpm --dir`, which was found to break file-path resolution — see below).

**Known environment note (this machine only):** this machine's Application Control policy blocks `uv`'s own downloaded standalone Python builds and blocks mypy's compiled (`mypyc`) extension. Worked around by installing Python 3.12 via `winget` and forcing `mypy` to build from source (`--no-binary-package mypy`). Pytest's generated `.exe` launcher is also blocked here specifically; `uv run python -m pytest` works as the equivalent. This is a local-machine policy quirk, not a project configuration issue — CI (GitHub-hosted runners) is unaffected.

No modules, layers, or Clean Architecture boundaries exist yet — those begin in Phase 4.

