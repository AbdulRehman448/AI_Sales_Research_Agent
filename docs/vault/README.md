# Engineering-Vault

This directory is the project's Engineering-Vault: a persistent knowledge base, separate from the codebase, that captures the history, reasoning, and reusable knowledge behind the system as it's built. It exists per `docs/engineering-standards.md` Section 25 ("Knowledge Management & Engineering Vault Standards") and is kept synchronized with the codebase per Section 26 (Definition of Done) and `docs/development-roadmap.md`'s phase-by-phase Engineering Vault updates.

| File / Directory | Purpose |
|---|---|
| `development-log.md` | Chronological, append-only log of completed features and milestones. |
| `architecture-notes.md` | Current-state description of the system's structure — reflects today, not history. |
| `decisions.md` | Engineering decisions worth recording but not significant enough for a formal ADR (see `docs/adr/`). |
| `bugs.md` | Non-trivial bugs: symptom, root cause, fix, and prevention. |
| `learnings.md` | Reusable, general-purpose knowledge gained while building the system. |
| `prompts.md` | Index of reusable AI prompts (the prompts themselves live under `backend/prompts/` once Phase 5 exists). |
| `reviews.md` | Notable review outcomes that changed a standing convention — not a log of every PR. |
| `release-notes.md` | User/stakeholder-facing summary of what shipped in each release. |
| `features/` | One doc per feature: purpose, scope, key decisions, how to use/extend it. |

Vault updates are scoped to what the change actually touched — update the documents relevant to the work, not unrelated ones. See `docs/engineering-standards.md` Section 25 for the full rules, and Section 26 for how Vault updates fit into the Definition of Done.
