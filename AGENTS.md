# Agent Instructions

Repository guidelines for AI coding agents and contributors.

## Always Check ADRs First

Before planning, scoping, or implementing new work:

1. Read [docs/adr/README.md](./docs/adr/README.md) and any relevant ADRs in `docs/adr/`.
2. Ensure changes conform to accepted decisions (stack, free-tier target, per-user SQLite Durable Objects, triple-locked dev auth, git worktree isolation, testing stack).
3. If a task requires changing or reversing an accepted decision, pause and flag the conflict — propose a new ADR from [docs/adr/0000-template.md](./docs/adr/0000-template.md) rather than silently drifting.

## Working Folders

- **`docs/adr/`** — Durable architectural decisions (tracked in git).
- **`docs/reference/`** — Domain reference material (e.g., David Allen GTD PDFs).
- **`tmp/`** — Gitignored per-worktree / per-branch scratch space for checklists, drafts, and temporary test artifacts (e.g., Playwright persistence state). Do not commit files inside `tmp/`.

## Core Guardrails (Summary — see ADRs for detail)

- Package manager: **`pnpm`**.
- Never trust client-supplied `userId` values; always route Durable Object access via `env.USER_GTD.getByName(principal.userId)`.
- Never weaken the triple lock on `AUTH_MODE=dev` local auto-login.
- Never set `remote: true` on dev/test bindings (protects worktree isolation).
- Use `@cloudflare/vitest-plugin` in a dedicated `vitest.config.ts` (never the deprecated `@cloudflare/vitest-pool-workers`), and keep `vite.config.ts` focused on dev/build.
