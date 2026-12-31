# Architecture Decision Records (ADRs)

This directory records the durable architectural and technical decisions for this repository.

## Before Planning or Scoping New Work

Run through this quick checklist before proposing architecture changes, dependencies, or major features:

1. Read the **Accepted** ADRs in the index below that touch your area of work.
2. Confirm your plan respects existing constraints (e.g., free-tier limits, per-user DO isolation, triple-locked dev auth, worktree isolation, no deprecated `@cloudflare/vitest-pool-workers`).
3. If your plan conflicts with or extends an existing ADR, **explicitly call it out** and write a new ADR (or mark the old one *Superseded*) before implementing.

## Index

| ADR | Title | Status | Date |
| :--- | :--- | :--- | :--- |
| [0001](./0001-v0-architecture.md) | v0 Application Architecture (Per-User Durable Objects, Auth & Isolation) | Accepted | 2026-12-31 |
| [0002](./0002-testing-strategy.md) | Testing Strategy & Build Tooling (Vite, Vitest, Wrangler, Playwright) | Accepted | 2026-12-31 |
| [0003](./0003-external-calendar-sync-seam.md) | External Calendar Sync Seam (Google Calendar & iCloud, Free-Tier) | Deferred *(seam accepted)* | 2026-12-31 |

## Adding a New ADR

1. Copy [0000-template.md](./0000-template.md) to the next sequential number: `NNNN-short-kebab-title.md`.
2. Fill out **Context**, **Decision Drivers**, **Considered Options**, **Decision**, **Consequences**, and **Revisit Triggers**.
3. Set status to `Proposed` while under discussion, then `Accepted` once confirmed.
4. Add a row to the **Index** table above.
5. Never rewrite history silently — if a decision changes, add a new ADR and update the old ADR's status to `Superseded by ADR NNNN`.
