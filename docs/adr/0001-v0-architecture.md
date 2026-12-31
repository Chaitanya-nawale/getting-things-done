# ADR 0001: v0 Application Architecture (Per-User Durable Objects, Auth & Isolation)

- **Status:** Accepted
- **Date:** 2026-12-31
- **Scope:** Initial walking skeleton (v0) — authentication, authorization, isolated per-user task persistence, local dev UX, git worktree isolation, and future remote MCP readiness.

---

## Context

We are building a Getting Things Done (GTD) web application grounded in David Allen's GTD principles and reference PDFs (to be added under `docs/reference/`). Before scaffolding the codebase or implementing the full GTD "steel thread," we need an architectural foundation for a minimal v0 slice that supports:

- User login/logout and full authorization preventing cross-user data access
- Persistent task storage with a Durable Object per user
- Zero extra services to self-host and **free-tier plans on every platform**
- Fast local development without going through OAuth flows on every session
- Safe parallel development across multiple **git worktrees** (isolated dev databases and test suites)
- A clean seam to expose a **remote MCP server with OAuth 2.1** later so clients like Claude can manage a user's task system

---

## Decision Drivers

1. **Zero cost at v0:** Every platform dependency must run on its free tier with no separate server to operate.
2. **Strong multi-user isolation:** Users must be structurally unable to read or mutate another user's tasks.
3. **Minimal complexity:** Avoid ORMs, extra databases, and unnecessary dependencies until the domain model (post-PDF ingestion) justifies them.
4. **Agent- and worktree-friendly DX:** Parallel git worktrees and test suites must not corrupt each other's state, and local dev must bypass external OAuth without risking production bypass.
5. **Future remote MCP compatibility:** The same domain API and identity model must serve both the React Router 8 web UI and a future OAuth 2.1 MCP client.

---

## Decisions

| Area | Decision | Status |
| :--- | :--- | :--- |
| Package manager | **pnpm** | Accepted |
| Frontend & routing | **React 19.2.7+** + **React Router 8** (Framework mode, SSR, middleware + `RouterContextProvider`) | Accepted |
| Styling & UI primitives | **Tailwind CSS v4** + **shadcn/ui (Base UI)** owned under `app/components/ui/*` | Accepted |
| Hosting & runtime | **Cloudflare Workers Free** + **Vite 7+** (`@cloudflare/vite-plugin`), `nodejs_compat` | Accepted |
| Per-user data & compute | **One SQLite-backed Durable Object per user (`UserGtdDO`, `new_sqlite_classes`)** with typed RPC methods | Accepted |
| ORM & migrations | **No Drizzle ORM in v0** — plain parameterized SQL + `schema_migrations` table runner inside `UserGtdDO` *(note: `PRAGMA user_version` is unsupported in DO SQLite)* | Accepted |
| Local dev auth | **Triple-locked dev auto-login** (`AUTH_MODE=dev`, localhost host check, `import.meta.env.DEV`) + dev-only user switcher (`dev-alice` / `dev-bob`) | Accepted |
| Worktree & test isolation | Per-worktree `.wrangler/state` (`persistState` / `--persist-to`), per-worktree dev port & `.dev.vars`, `**/.wrangler/**` watch ignore, no `remote: true` in dev/test; ephemeral Miniflare + unique DO names in Vitest (`@cloudflare/vitest-plugin`) — see [ADR 0002](./0002-testing-strategy.md) | Accepted |
| Remote MCP seam (v2) | Shared `AuthPrincipal` (with `scopes`) + shared `UserGtdDO` RPC methods; add `@cloudflare/workers-oauth-provider` + `OAUTH_KV` later | Accepted (boundary) / Deferred (impl) |
| Production auth provider | **WorkOS AuthKit Free** (up to 1M MAU, hosted GitHub OAuth + Passkeys, stateless sealed `wos-session` cookie) | Accepted |
| Global database (D1) | **Omitted in v0** (use `UserGtdDO` SQLite as sole source of truth until cross-user queries exist) | Accepted |

---

## Considered Options & Rationale

### 1. Persistence: Per-User SQLite Durable Object vs. D1 (+ Drizzle ORM)
- **Chosen:** One SQLite-backed Durable Object (`UserGtdDO`) per user using plain synchronous SQL (`this.ctx.storage.sql.exec`) and a `schema_migrations` tracking table (`PRAGMA user_version` is not supported in Cloudflare DO SQLite). No Drizzle ORM in v0.
- **Why:**
  - SQLite-backed DOs are included on the **Workers Free plan** (100k req/day, 13,000 GB-s/day, 5 GB account total, 1 GB per DO).
  - Each user's data sits in a physically isolated SQLite database, making cross-user leaks structurally impossible at the storage layer.
  - Eliminates needing both D1 and DO in v0 (single source of truth, zero sync logic).
  - Removes ORM bundle/CPU overhead and keeps migrations dead simple until the full GTD schema is defined from David Allen's PDFs.
  - Unlocks DO Alarms (review reminders) and Hibernatable WebSockets (live UI updates when Claude mutates tasks via MCP) later with no re-architecture.
- **Rejected (for now):**
  - *Drizzle ORM:* Unnecessary without Better Auth's Drizzle adapter and with a tiny initial schema.
  - *D1 as primary store:* Adds a second storage primitive without benefit while all v0 data is strictly single-user.

### 2. Authentication: Hosted AuthKit vs. Clerk vs. Self-Hosted Better Auth vs. Direct GitHub OAuth
- **Accepted:** **WorkOS AuthKit Free** (`@workos-inc/node` + encrypted `wos-session` cookie).
- **Why:**
  - Free up to **1,000,000 MAU** with **both GitHub OAuth and native Passkeys** included.
  - Zero extra server to host, zero password hashing CPU cost on Workers Free (10 ms CPU/req), and zero auth tables required.
  - Serves cleanly as the upstream Identity Provider for a future `@cloudflare/workers-oauth-provider` remote MCP server.
- **Rejected:**
  - *Self-hosted Better Auth:* Requires hosting/maintaining auth tables, migrations, and password-hashing CPU inside the Worker Free tier budget.
  - *Clerk Free:* Includes GitHub OAuth (50k MRU) but gates Passkeys behind the paid Pro tier ($25/mo).
- **Fallback if zero third-party auth vendor is preferred:** Direct GitHub OAuth implemented inside the Worker (unlimited free, no Passkeys in v0).

### 3. Local Development Auth & Multi-User Testing
- **Chosen:** Both production auth and local dev bypass produce the same `AuthPrincipal` (`{ userId, email, name, role, scopes, source }`) placed on React Router 8's `RouterContextProvider` by route middleware.
- **Safety guard (triple lock):** Dev auto-login activates only when **all three** hold:
  1. `env.AUTH_MODE === "dev"` (set only in gitignored `.dev.vars`)
  2. Request hostname is `localhost`, `127.0.0.1`, or `[::1]`
  3. `import.meta.env.DEV === true` (fail closed with `500` if `AUTH_MODE=dev` ever appears in a non-dev build)
- A triple-locked `/auth/dev-switch` route switches between local identities (`dev-alice` / `dev-bob`) to verify authorization boundaries without going through OAuth.

### 4. Git Worktree & Test Isolation
- **Chosen:**
  - Local dev persistence scoped to `<worktree>/.wrangler/state` via `@cloudflare/vite-plugin`'s `persistState` (overrideable with `WRANGLER_PERSIST_PATH` / `--persist-to`).
  - `server.watch.ignored` includes `**/.wrangler/**` to avoid SQLite WAL HMR reload loops.
  - Unique dev port per worktree; `.dev.vars` kept gitignored per worktree (seeded from `.dev.vars.example`); `remote: true` forbidden on dev/test bindings.
  - Automated tests run in ephemeral Miniflare via **`@cloudflare/vitest-plugin`** using unique DO instance names per test (`crypto.randomUUID()`). See [ADR 0002: Testing Strategy](./0002-testing-strategy.md) for Vitest, Wrangler, and Playwright setup.

### 5. Future Remote MCP Server Readiness
- **Chosen:** Keep `UserGtdDO` RPC methods domain-centric (`listTasks`, `createTask`, `updateTask`, `deleteTask`, ...) and never pass `userId` from client payloads. Always route via `env.USER_GTD.getByName(principal.userId)` and authorize via `requireScope(principal, ...)`.
- **Deferred to v2:** Adding `@cloudflare/workers-oauth-provider` + `OAUTH_KV` (KV Free) at `/mcp` (either wrapping the main Worker or as a companion MCP Worker binding to `USER_GTD` via `script_name`), delegating human login to the same WorkOS AuthKit tenant.

---

## Consequences

### Positive
- Zero monthly hosting/auth cost across all platforms in v0.
- Hard physical storage isolation per user plus defense-in-depth Worker middleware and scope checks.
- Clean, single RPC seam shared by React Router 8 and the future Claude remote MCP server.
- Multiple git worktrees and parallel test suites run independently with no shared local database corruption.
- Zero OAuth friction during local development while failing closed against accidental production bypass.

### Trade-offs & Constraints
- **Cross-user queries are awkward in per-user DOs:** If teams, shared projects, or global admin views are needed later, add a small D1 metadata/index layer alongside `UserGtdDO`.
- **Durable Objects have no separate IAM:** Security depends strictly on the Worker never exposing unauthenticated DO routing or trusting client-supplied `userId` values.
- **SQLite DO free-tier ceiling:** Account-level daily request (100k/day) and duration (13,000 GB-s/day) limits apply; watch RPC/WebSocket chatiness.
- **React Router 8 baselines:** Requires Node `>= 22.22.0`, React `>= 19.2.7`, Vite `>= 7` (Environment API), ESM-only imports (`react-router` / `react-router/dom`, no `react-router-dom`), and SSR enabled (SPA mode is unsupported with `@cloudflare/vite-plugin`).
- **WorkOS SDK on Workers:** Requires `nodejs_compat`, passing `{ clientId: env.WORKOS_CLIENT_ID }` to `new WorkOS(...)`, OAuth `state` CSRF cookie verification, and propagating rotated `Set-Cookie` headers on `session.refresh()`.

---

## Revisit Triggers

- **Add Drizzle ORM** if the post-PDF GTD schema exceeds ~8–10 tables or manual SQL row mapping becomes error-prone.
- **Add Cloudflare D1** if cross-user features (shared lists, team workspaces, global search/metrics) enter scope.
- **Swap WorkOS AuthKit → Direct GitHub OAuth** if avoiding any third-party identity vendor becomes higher priority than free Passkeys and hosted MCP upstream AuthKit integration.
- **Upgrade off free plans** if daily request, CPU (10 ms/req), or DO duration (13,000 GB-s/day) quotas approach limits.
- **Split `/mcp` into a companion Worker** if bundling `@cloudflare/workers-oauth-provider` + MCP SDK noticeably increases web app cold starts or bundle size.

---

## Open Items Before Scaffolding

All v0 architectural decisions are accepted:
- **Minimal v0 scope** confirmed (auth + isolation + minimal `actions` table CRUD).
- **Plain DO SQL** confirmed for v0/v1 (revisit Drizzle later once full GTD schema complexity warrants it).
- **External calendar sync seam** (Google Calendar / iCloud, free-tier) documented in [ADR 0003](./0003-external-calendar-sync-seam.md).
- David Allen's "ultimate GTD app" PDF is kept locally (gitignored via `docs/reference/*.pdf`) with tracked structured notes in [docs/reference/da-software-notes.md](../reference/da-software-notes.md).
