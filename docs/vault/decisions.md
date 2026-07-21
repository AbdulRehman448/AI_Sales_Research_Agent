# Decisions

Engineering decisions worth recording but not significant enough for a formal ADR (see `docs/adr/`). Each entry: context, decision, consequence. Cross-reference an ADR number when one exists instead of restating it. See `docs/engineering-standards.md` Section 25.

---

### 2026-07-22 — Frontend TypeScript pinned to the 5.x line, not latest

**Context:** `pnpm add -D typescript` resolved TypeScript 7.0.2 (the newest release) by default, but `typescript-eslint@8.65.0` does not yet support it — linting hard-failed with "typescript-eslint does not support TS 7.0."

**Decision:** Pinned `typescript` to `^5.9.3` in `frontend/package.json` instead of the latest major.

**Consequence:** Frontend tooling stays on the well-supported TS 5.x line until `typescript-eslint` adds TS 7 support; revisit this pin when that support lands rather than chasing the newest TypeScript release automatically.

### 2026-07-22 — Backend temporarily targets Python 3.14 instead of the documented 3.12 standard

> **⚠️ TEMPORARY, MACHINE-SPECIFIC DEVIATION — NOT A PROJECT STANDARD CHANGE.**
> The project's documented Python standard remains **3.12.x** (Engineering Standards Section 3). `backend/.python-version = 3.14` applies **only** to local development on this one machine, because of that machine's Windows Application Control policy — not because 3.12 is unsupported or the standard has changed.

**Context:** Engineering Standards Section 3 sets Python 3.12.x as the project standard, and Phase 0 was set up against it. This machine's Windows Defender Application Control policy started blocking `uv.exe`/the 3.12-targeted environment from executing, while the already-installed system Python 3.14 (used elsewhere on this machine without issue) is unaffected.

**Decision:** Repointed `backend/.python-version` to `3.14` and re-synced the `uv` environment against the local Python 3.14.6 install, as a temporary, machine-specific workaround. `pyproject.toml`'s `requires-python = ">=3.11"` already permits this without modification. **`.github/workflows/ci.yml` keeps targeting Python 3.12 unchanged** — it runs on GitHub-hosted runners, which aren't subject to this local policy, and CI/production must stay consistent with the documented 3.12 standard.

**Dependency-compatibility check (2026-07-22):** re-synced the exact same locked dependency set (`uv sync --locked`) against the system Python 3.12 install in a disposable scratch venv — all 24 packages resolved and installed identically to the 3.14 venv, confirming nothing in `backend/uv.lock` actually requires a 3.13/3.14-only feature. `ruff` ran fine under 3.12 in that test; `mypy`'s compiled extension hit the *same* Application Control block under 3.12 that prompted this decision in the first place — reinforcing that this is a machine security-policy issue, not a package/Python-version incompatibility.

**Guidance until the project officially upgrades:** do not use any Python 3.13/3.14-only language features (e.g., newer `typing`/pattern-matching additions gated behind 3.13+) anywhere in `backend/` — all code must stay valid under 3.12, since that's what CI and production actually run. `mypy`/CI running on 3.12 will be the enforcement backstop once real code exists (Phase 1+).

**Consequence:** Local backend dev on this machine runs on 3.14 instead of the documented 3.12 standard until the Application Control issue is resolved. This is a **local, temporary deviation** — Section 3's 3.12 standard is unchanged for CI/production, and `.python-version` should be switched back to `3.12` once `uv` can run reliably against it again on this machine.
