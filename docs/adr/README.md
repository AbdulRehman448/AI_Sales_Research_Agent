# Architecture Decision Records (ADR)

This directory holds the project's ADRs — short, permanent records of significant technical decisions, so future contributors understand *why* the system is shaped the way it is. This file is a quick-reference index; see `docs/engineering-standards.md` Section 19 for the full process.

**When to write one:** for decisions that are costly or slow to reverse — choosing a core technology, changing the authentication model, adopting a new architectural pattern, picking a queuing strategy. A good test: "would a new senior engineer reasonably ask 'why did we do it this way?' six months from now?"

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

**Naming:** `NNNN-short-title.md`, numbered sequentially.

**Immutability:** an accepted ADR is not edited to reflect a later change of mind — it is marked **Superseded** and a new ADR is written referencing it.

**Index:** No ADRs have been filed as standalone documents yet. The foundational technology and architecture decisions (Modular Monolith, Clean Architecture, FastAPI, Next.js, Supabase, Redis, Provider Abstraction, API + Worker Runtime) are already documented as the ADR-000 worked example in `docs/engineering-standards.md` Section 19. The first ADR filed under this directory will be `0001-<short-title>.md`.
