# Agent Instructions

Repository guidelines for AI coding agents and contributors. Read these before planning, scoping, or writing code.

## 1. Read First (Source of Truth)

Before planning, scoping, or implementing new work:

1. Read [docs/adr/README.md](./docs/adr/README.md) and any relevant ADRs in `docs/adr/`:
   - [ADR 0001](./docs/adr/0001-v0-architecture.md) — v0 architecture (per-user SQLite Durable Objects, WorkOS auth, isolation, MCP seam)
   - [ADR 0002](./docs/adr/0002-testing-strategy.md) — Testing strategy & build tooling (Vite, Vitest, Wrangler, Playwright)
   - [ADR 0003](./docs/adr/0003-external-calendar-sync-seam.md) — Deferred external calendar sync seam (Google Calendar & iCloud)
2. Read [docs/conventions.md](./docs/conventions.md) for naming, file/function limits, TypeScript/ESLint rules, and `knip`.
3. For GTD domain mechanics and UI, check [docs/reference/da-software-notes.md](./docs/reference/da-software-notes.md) and the approved interactive prototype in [docs/mockups/README.md](./docs/mockups/README.md) ([gtd-mvp-mockups.html](./docs/mockups/gtd-mvp-mockups.html)).
4. If a task conflicts with or reverses an accepted ADR, **pause and flag the conflict** — propose a new ADR from [docs/adr/0000-template.md](./docs/adr/0000-template.md) rather than silently drifting.

## 2. Working Folders

- **`docs/adr/`** — Durable architectural decisions (tracked in git).
- **`docs/conventions.md`** — Code conventions and automated ESLint/Knip guardrails.
- **`docs/mockups/`** — Approved standalone UI mockups for the Steel-Thread MVP.
- **`docs/reference/`** — Domain notes (`da-software-notes.md` is tracked; `*.pdf` binaries are gitignored and stay local only).
- **`tmp/`** — Gitignored per-worktree / per-branch scratch space for checklists, drafts, and temporary test artifacts (e.g., Playwright state). Never commit files inside `tmp/`.

## 3. Delivery Phasing

- **Milestone 1 (v0 walking skeleton):** Scaffold + auth (WorkOS + triple-locked dev mode) + `UserGtdDO` + minimal `actions` table CRUD (`schedule_kind` defaulting to `'asap'`, nullable `done_at`).
- **Milestone 2 (v1 Steel Thread):** Expand `UserGtdDO` to the full core GTD loop (Inbox, Process/Clarify, Projects, Actions, Waiting, Someday, Weekly Review).
- **Milestone 3 (verification & deploy):** Vitest + Playwright coverage, `pnpm check`, and production Workers Free + WorkOS Free deploy checklist (confirm `AUTH_MODE` is unset in production).
- **Deferred (v2 seams — do not build speculatively):** Remote MCP OAuth 2.1 (`/mcp` + `OAUTH_KV`), external calendar sync (ADR 0003), binary R2 attachments, and inbound email-to-inbox.

## 4. Architecture, Stack & Security Guardrails

- **Package manager:** **`pnpm`** only.
- **Free-tier target (`$0/mo`):** Every platform dependency must run on its free tier (Cloudflare Workers Free, SQLite DOs included on Free, WorkOS AuthKit Free). Watch request/CPU/DO duration budgets; batch dashboard reads into a single `getDashboardSummary()` RPC call.
- **Runtime & routing:** Node `>= 22.22.0`, React `>= 19.2.7`, **React Router 8** (Framework mode, SSR enabled — SPA mode is unsupported with `@cloudflare/vite-plugin`), middleware + `RouterContextProvider` / `createContext`. Import from `react-router` / `react-router/dom`; **never import `react-router-dom`**.
- **Build & UI:** Vite 7+ (`@cloudflare/vite-plugin`, `nodejs_compat`), Tailwind CSS v4 + **shadcn/ui (Base UI)** owned under `app/components/ui/*`.
- **Storage & SQL:** One SQLite-backed Durable Object per user (`UserGtdDO`, `new_sqlite_classes`) with typed Workers RPC methods. **No D1 and no Drizzle ORM** in v0/v1 (plain parameterized SQL; revisit Drizzle only if schema complexity crosses the ADR 0001 trigger).
- **DO SQLite constraints:**
  - Track migrations in a `schema_migrations` table inside `blockConcurrencyWhile()`. **Never use `PRAGMA user_version`** (unsupported in DO SQLite).
  - Verify foreign-key behavior in tests and enforce referential checks inside RPC methods.
  - Native **FTS5** is supported for search.
  - DOs support **one alarm per instance** — multiplex pending triggers by `MIN(trigger_at)`.
- **Auth & isolation:**
  - WorkOS AuthKit stays strictly for app identity (GitHub OAuth + Passkeys); keep `{ clientId: env.WORKOS_CLIENT_ID }`, verify OAuth `state` CSRF cookie, and propagate rotated `Set-Cookie` headers on refresh.
  - Never trust client-supplied `userId` values. Always route Durable Object access via `env.USER_GTD.getByName(principal.userId)` and enforce `requireScope(principal, ...)`.
  - Never weaken the triple lock on `AUTH_MODE=dev` local auto-login (`env.AUTH_MODE === "dev"` AND localhost host check AND `import.meta.env.DEV === true`; fail closed with `500` in non-dev builds) or `/auth/dev-switch` (`dev-alice` / `dev-bob`).
- **Calendar sync seam (ADR 0003):** Keep future calendar OAuth/CalDAV separate from WorkOS login, encrypt tokens with Web Crypto AES-GCM (`CALENDAR_TOKEN_KEY`), and sync **only** `schedule_kind = 'calendar_on'` items.

## 5. UI & Product Direction

Match the approved prototype in [docs/mockups/gtd-mvp-mockups.html](./docs/mockups/gtd-mvp-mockups.html):

- **Split Landing + Sign-In:** Public `/` has a clean headline, one-line subtitle, single **Get started** CTA (plus quiet header **Sign in** link), and product preview — **no sign-in box on the landing page**. `/sign-in` is a bare centered auth view (`Continue with GitHub`, `Sign in with Passkey`, plus dev-only `Alice | Bob` switcher).
- **Calm, open-canvas aesthetic:** Hairline dividers, generous negative space, tabular numerals, single primary accent, semantic light/dark CSS tokens. Avoid box-inside-box dashboard clutter and verbose subtitles.
- **Core GTD UX mechanics:**
  - **Today:** Hairline 3-metric health strip (`Inbox`, `Stalled`, `Overdue`), single-row overdue bar (**Move to Next**, **Reschedule**, **Cancel**), borderless `Calendar` / `Due` / `Start` lists, and inline Quick Capture (`/`).
  - **Clarify & Organize:** One-at-a-time `/process` flow with horizontal disposition bar and inline 4-way `[ONE! ONLY]` timing toggle (`asap` / `start_by` / `due_by` / `calendar_on`).
  - **Completion prompt:** Completing a project's last open next action prompts to finish the project or define the next action.
- **Accessibility & modern web:** Build on Base UI keyboard-accessible primitives, use semantic HTML (`aria-current="page"`, accessible `<dialog>` behavior, `:user-invalid` validation synced with ARIA), and keep views print-friendly via CSS `@media print` where appropriate.
- **Browser support:** Target Baseline Widely Available features; allow Newly Available features only with lightweight custom fallbacks (`<= 20` lines, no external polyfills).

## 6. Code Conventions & Automated Guardrails

See [docs/conventions.md](./docs/conventions.md) for full details and exemptions:

- **Naming:** Source files and folders under `app/`, `workers/`, `tests/`, `scripts/` must be `snake_case` (dot suffixes like `.test.ts`, `.spec.ts`, `.d.ts` are allowed). Exemptions: root config files, `docs/**`, and `shadcn/ui`-generated `app/components/ui/**`.
- **No parallel copies:** Never create `-2`, `_old`, `-legacy`, `_v2`, `_copy`, `_tmp`, `_backup`, `_final`, `_wip`, or `_fixed` file suffixes — edit or replace files in place.
- **Size & complexity limits:** Files `<= 400` lines (`600` in tests), functions `<= 80` lines (`off` in tests), cyclomatic complexity `<= 10` (`15` in tests), ignoring blank lines and comments.
- **Type safety & hygiene:** Strict TypeScript; no `any`, no `@ts-ignore` / `@ts-nocheck` / bare `@ts-expect-error`, no non-null assertions (`!`). Every `eslint-disable` must be scoped and explained; never disable core architectural/readability rules. Keep code free of unused imports, files, exports, and dependencies (`unused-imports` + `knip`).

## 7. Testing & Worktree Isolation

Per [ADR 0002](./docs/adr/0002-testing-strategy.md):

- **Separate configs:** Use `@cloudflare/vitest-plugin` in a dedicated `vitest.config.ts` (**never** the deprecated `@cloudflare/vitest-pool-workers`). Keep `vite.config.ts` strictly for dev/build.
- **Worktree isolation:** Scope local dev persistence to `<worktree>/.wrangler/state`, ignore `**/.wrangler/**` in Vite's watcher, use a unique port and gitignored `.dev.vars` per worktree, and **never set `remote: true`** on dev/test bindings.
- **Test isolation:** Vitest uses ephemeral Miniflare state and unique DO names per test (`crypto.randomUUID()`). Playwright uses a dedicated persistence directory (`WRANGLER_PERSIST_PATH=./tmp/playwright-wrangler-state`) and port.
- **Critical test coverage:** `schema_migrations` upgrades, `clarifyInboxItem` atomicity, `[ONE! ONLY]` `schedule_kind` enforcement, stalled-project completion prompt, user-A vs. user-B DO isolation, unauthenticated & spoofed `userId` rejection, and triple-lock fail-closed behavior in non-dev mode.

## 8. Verification Before Finishing

Once the project is scaffolded, run before handing back changes:

- `pnpm check` (runs `lint`, `lint:unused`, `typecheck`, `check:conventions`, and `test`)
- `pnpm build` when touching build, routing, Worker, or config files
- `pnpm test:e2e` when changing user flows, auth, or multi-user isolation
