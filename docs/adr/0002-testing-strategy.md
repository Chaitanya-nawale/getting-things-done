# ADR 0002: Testing Strategy & Build Tooling (Vite, Vitest, Wrangler, Playwright)

- **Status:** Accepted
- **Date:** 2026-12-31
- **Related:** [ADR 0001: v0 Application Architecture](./0001-v0-architecture.md)

---

## Context

We want fast unit and Durable Object integration tests alongside real browser End-to-End (E2E) tests, running cleanly with Cloudflare Workers, Wrangler, React Router 8, and multiple parallel git worktrees. We specifically need to confirm whether Vitest conflicts with Wrangler and clarify the role of Vite vs. Vitest for builds.

---

## Decision

1. **Builds & Dev Server — Vite 7+ + `@cloudflare/vite-plugin`:**
   - **Vite** handles dev servers and production builds (not Vitest — Vitest is strictly the test runner).
   - Wrangler configuration (`wrangler.jsonc`) defines bindings, migrations (`new_sqlite_classes`), and deployment.
2. **Unit & Worker/DO Integration Tests — Vitest + `@cloudflare/vitest-plugin`:**
   - Use **`@cloudflare/vitest-plugin`** (`defineWorkersConfig`, `cloudflareTest({ wrangler: { configPath: "./wrangler.jsonc" } })`).
   - **Do NOT install `@cloudflare/vitest-pool-workers`** — it is deprecated and causes version/runtime conflicts with modern Wrangler, Vite, and Vitest.
   - Keep **`vitest.config.ts` separate from `vite.config.ts`** so `cloudflareTest()` never collides with `@cloudflare/vite-plugin` / `reactRouter()` during app builds.
   - Tests run against ephemeral Miniflare state and never read or mutate `.wrangler/state`.
   - Use unique Durable Object names per test (`crypto.randomUUID()`) so tests and parallel git worktrees stay isolated.
3. **End-to-End Browser Tests — Playwright:**
   - Playwright drives a real Chromium browser against the local Worker/SSR server started via Playwright's `webServer` (`pnpm dev` or `pnpm preview`, backed by real `workerd` through `@cloudflare/vite-plugin`).
   - Run Playwright with a **dedicated persistence directory and port** (e.g., `WRANGLER_PERSIST_PATH=./tmp/playwright-wrangler-state` and a separate port) so E2E runs never corrupt the developer's interactive `.wrangler/state` or collide across worktrees.
   - Authenticate E2E tests via the triple-locked local dev mode (`AUTH_MODE=dev` + `/auth/dev-switch`) to verify multi-user isolation in a real browser without hitting external OAuth.

---

## Does Vitest Conflict with Wrangler?

**No**, provided two guardrails are followed:
1. Use `@cloudflare/vitest-plugin` (the current replacement for deprecated `@cloudflare/vitest-pool-workers`).
2. Keep `vitest.config.ts` separate from `vite.config.ts`.

---

## Coverage Split

| Layer | Tool | What It Verifies |
| :--- | :--- | :--- |
| Pure logic & validation | Vitest (Node) | Zod schemas, domain helpers, scope checks, dev triple-lock logic |
| Durable Object & Worker HTTP | Vitest + `@cloudflare/vitest-plugin` (`workerd`) | `UserGtdDO` SQLite CRUD & persistence, `schema_migrations` upgrades, **user-A vs. user-B isolation**, unauthenticated & spoofed `userId` rejections |
| User journeys & authZ in browser | Playwright | Sign-in/dev-switch flow, creating/persisting/reloading tasks, switching users confirms Alice never sees Bob's tasks, Base UI keyboard/focus behavior |

---

## Consequences

### Positive
- Real `workerd` runtime parity across dev (`@cloudflare/vite-plugin`), Worker/DO tests (`@cloudflare/vitest-plugin`), and E2E (Playwright).
- Zero collision between interactive dev databases, Vitest runs, Playwright runs, and parallel git worktrees.
- Clear separation of concerns: Vite builds, Vitest tests Workers/logic, Playwright tests real browsers.

### Trade-offs
- Two small config files (`vite.config.ts` and `vitest.config.ts`) plus `playwright.config.ts`.
- Playwright runs slightly slower than Vitest, so keep E2E focused on critical vertical slices while keeping exhaustive edge cases in Vitest.

---

## Revisit Triggers

- Revisit adding component/DOM tests (e.g., Testing Library / Vitest browser mode) if UI components accumulate complex client-only state not adequately covered by Playwright.
