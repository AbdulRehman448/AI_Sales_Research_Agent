# Decisions

Engineering decisions worth recording but not significant enough for a formal ADR (see `docs/adr/`). Each entry: context, decision, consequence. Cross-reference an ADR number when one exists instead of restating it. See `docs/engineering-standards.md` Section 25.

---

### 2026-07-22 — Frontend TypeScript pinned to the 5.x line, not latest

**Context:** `pnpm add -D typescript` resolved TypeScript 7.0.2 (the newest release) by default, but `typescript-eslint@8.65.0` does not yet support it — linting hard-failed with "typescript-eslint does not support TS 7.0."

**Decision:** Pinned `typescript` to `^5.9.3` in `frontend/package.json` instead of the latest major.

**Consequence:** Frontend tooling stays on the well-supported TS 5.x line until `typescript-eslint` adds TS 7 support; revisit this pin when that support lands rather than chasing the newest TypeScript release automatically.
