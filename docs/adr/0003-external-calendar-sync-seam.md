# ADR 0003: External Calendar Sync Seam (Google Calendar & iCloud, Free-Tier)

- **Status:** Deferred (design seam accepted for future v2 implementation)
- **Date:** 2026-12-31
- **Related:** [ADR 0001: v0 Application Architecture](./0001-v0-architecture.md) · [da-software-notes.md](../reference/da-software-notes.md) (pp. 2, 8, 18)

---

## Context

David Allen's `DA_software.pdf` treats the **hard landscape** (time-specific and day-specific calendar commitments, pp. 2 & 8) as a core pillar of GTD. While **v0 stays minimal** and **free tiers are mandatory across every platform**, we want to keep future two-way **Google Calendar** and **iCloud Calendar** sync clean to add later without re-architecting authentication, storage, or `UserGtdDO`.

---

## Decisions (Seam & Constraints)

1. **Keep calendar auth separate from app login (WorkOS AuthKit):**
   - WorkOS AuthKit stays strictly for app identity (GitHub OAuth + Passkeys). Do not overload login scopes with calendar permissions.
   - Calendar connections are opt-in, connected later inside settings, and stored per user inside `UserGtdDO`.
2. **Encrypt external tokens at rest inside `UserGtdDO`:**
   - Encrypt OAuth refresh tokens / CalDAV app-specific passwords using **Web Crypto AES-GCM** with a Worker secret (`CALENDAR_TOKEN_KEY` via `wrangler secret put`). Zero external secret vault; \$0/mo.
3. **Sync only `schedule_kind = 'calendar_on'` items:**
   - Preserves David Allen's Page 8 `[ONE! ONLY]` rule: `asap` Next Actions, `start_by`, and `due_by` items never pollute a user's external calendar unless explicitly scheduled on the hard landscape.
4. **Provider reality (free-tier paths):**
   - **Google Calendar:** Free Google Calendar API with incremental `syncToken` deltas (`events.list`). Note: `calendar.events` is a sensitive scope — free Testing mode supports up to 100 test users before public Google OAuth verification.
   - **iCloud Calendar:** Apple has no public REST OAuth API for personal iCloud calendars. Support either:
     - **Read-only ICS (`webcal://`) feed** (simplest, free, zero credentials), or
     - **Two-way CalDAV** (`caldav.icloud.com`) with an Apple app-specific password encrypted via AES-GCM.
5. **Free-tier sync cadence (no paid Queues / no aggressive polling):**
   - **Lazy sync on open** (stale-while-revalidate when user loads `/calendar` or Today) + manual **Sync now** button.
   - Optional long-interval `UserGtdDO` alarm (e.g., hourly/daily **only** for users who actively connected a calendar) to stay comfortably within Workers Free (100k req/day) and DO duration (13,000 GB-s/day).
   - **No D1 required for Google push webhooks:** Encode an HMAC-signed `userId` in the Google watch channel token header so inbound webhooks route straight to `env.USER_GTD.getByName(verifiedUserId)`.
6. **Deferred SQLite migration (`calendar_connections` + external columns on `actions`):**
   - Do **not** add these columns in v0. When calendar sync ships, add a `schema_migrations` step for:
     - `calendar_connections (id, provider, calendar_id, encrypted_credentials, sync_token, last_synced_at, enabled)`
     - Nullable sync columns on `actions`: `external_provider`, `external_calendar_id`, `external_event_id`, `external_etag`, `last_synced_at` (plus unique index on `(external_provider, external_calendar_id, external_event_id)`).

---

## Consequences

### Positive
- Zero cost and zero extra Cloudflare bindings (no D1, no Queues, no external vault) required to support future calendar sync.
- Clean separation between login auth (WorkOS) and calendar permissions (Google OAuth / iCloud CalDAV/ICS).
- v0 stays minimal with zero speculative UI or unused tables.

### Trade-offs & Constraints
- Google public OAuth verification for `calendar.events` takes review overhead once moving beyond 100 test users.
- Two-way iCloud CalDAV requires users to generate an app-specific password (more UX friction than Google OAuth; read-only ICS is the zero-friction fallback).
- Lazy/long-interval sync means changes made outside the app may lag slightly unless push webhooks are enabled.

---

## Revisit Triggers

- Revisit adding **D1** or **Cloudflare Queues** only if push-webhook fan-out or multi-user shared calendars exceed free-tier DO/Worker limits.
