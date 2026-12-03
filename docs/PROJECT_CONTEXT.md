# Project context: Annapoorna Link (handoff for the next AI)

**Inspected:** 2026-12-03, on `main` at `7a761f6` (plus this file). Treat branch and status details as a snapshot; re-check with `git log` and `git status` before acting.

Labels used below: **[code]** verified in source, **[run]** verified by running a command on 2026-12-03, **[doc]** stated in project docs, **[unverified]** not checked.

---

## 1. Handoff summary
Annapoorna Link (అన్నపూర్ణ లింక్) is a bilingual (English/Telugu) PWA that moves surplus cooked food from Hyderabad caterers, wedding halls and hostel messes to shelters and community kitchens, with a volunteer pickup and live status. It was built by team **CREED** (Duggineni Akhil = Member A, frontend in `app/`; Kuchipudi Yokshith = Member B, backend in `server/`) for the ACE Builders Hackathon 2026, Problem Statement 2 "Rescue the Surplus".

**State:** the hackathon build window closed on 22 Nov 2026, 11:59 PM IST. The app is feature-complete for the demo and deployed [doc]: frontend on Vercel (`https://annapoorna-link.vercel.app`), API on Render (`https://annapoorna-link-api.onrender.com/api/health`) in memory with `DEMO_MODE=true` (no database). Server tests pass (86) [run]. All data is synthetic.

## 2. Goals and scope
- **Users:** donors (caterers, halls, messes), receivers (shelters, community kitchens), volunteers (pickup riders), sponsors (CSR / city view).
- **Core use cases:** post surplus in under a minute → ranked, explained match to a kitchen (offer cascade) → volunteer pickup with 4-digit handover codes → delivered → impact numbers with stated assumptions.
- **Non-goals / boundaries [doc, README "Safety"]:** never certify food as safe; no tax or legal claims; no real addresses, phones or people; no GPS tracking; voice recordings never stored; sponsor map is area-level only.

## 3. Current status
| Area | Status | Evidence |
|---|---|---|
| Backend tasks B1–B15 (auth, guidance, listings, matching, cascade, tasks/codes, SSE, impact, metrics, Postgres write-through, hardening, demo mode, voice post) | Implemented; 86 tests pass | [code] `server/src`, [run] `npx vitest run` in `server/` |
| Volunteer history, weekly impact, demo kitchens first in `DEMO_MODE` | Implemented (commit `53fa227`) | [code] `server/src/routes/api.ts`, `impact/calc.ts`, `services/flow.ts`; `tests/demoFeatures.test.ts` |
| Frontend A1–A15 (PWA, EN/TE, role screens, maps, SSE, impact, voice UI, demo mode, perf/a11y, redesign) | Implemented, works against real server shapes (`91eaa23`, `084f440`) | [doc] README; [code] `app/src/services/serverShape.ts` |
| Frontend tests (README says 167) | **Not verified here**: local `app/node_modules` is stale (e.g. `@fontsource` missing), so `npx vitest run` fails with `ERR_MODULE_NOT_FOUND`. Run `npm install` in `app/` first | [run] |
| Postgres round trip | Separate suite `npm run test:db`, needs a throwaway `TEST_DATABASE_URL` | [code] `server/vitest.db.config.ts`, `tests/persist.db.dbtest.ts`; [unverified] this session |
| Live deploy | Deployed in memory (resets on restart / free-tier sleep) | [doc] `render.yaml`, README; [unverified] not pinged this session |
| Voice post against real Gnani / AI APIs | Implemented, **never run live** (no keys) | [code] `server/src/voice/` |
| UI v2 (`app-v2/`) | Alternative tile-based UI on branch `b/ui-v2` (`22e2e45`), **not merged**; `main` ships the redesigned `app/` | [code] `git log origin/b/ui-v2`. Untracked `app-v2/dist` and `app-v2/node_modules` exist in the main checkout (build leftovers, not source) |
| CO₂e factor 2.5 kg/kg | Placeholder, unverified source | [code] `server/src/impact/config.ts`, [doc] `docs/11-impact-assumptions.md` |

## 4. Architecture snapshot
```mermaid
flowchart LR
  PWA["app/ React PWA (EN/TE)"] -- "REST + JWT" --> API["server/ Express API"]
  API -- "SSE /api/events" --> PWA
  API --> Repo["DemoRepo (in-memory working set)"]
  Repo -- "write-through per request (optional)" --> PG[(Postgres)]
  API -- "voice post (optional)" --> STT["Gnani STT"] --> LLM["AI model (Anthropic Messages)"]
```
- **Single instance only.** `DemoRepo` (`server/src/data/repo.ts`) holds all state; on boot it is loaded from Postgres if `DATABASE_URL` is set (`src/db/load.ts`), else from the seed.
- **`Flow` (`server/src/services/flow.ts`) is the only place state changes.** Each request's changes are flushed to Postgres in one batch (`src/db/persist.ts`).
- A 30 s scheduler in `src/index.ts` advances offers and expires listings.
- Frontend: `app/src/services/api.ts` (fetch + JWT), `serverShape.ts` (adapts server responses), `liveEvents.ts` + `hooks/useLiveEvents.ts` (SSE with 15 s polling fallback after 3 failures), `app/src/mocks` (mock API, default `VITE_USE_MOCKS=true`).

## 5. Critical data flows
1. **Post:** donor `POST /api/listings` → zod validation (`schemas.ts`) → `computeSafety` (`guidance/computeSafety.ts`) caps pickup-by (`PICKUP_BY_TOO_LATE` if later) → `Flow` ranks kitchens (`matching/index.ts`: eligibility, then `0.4 proximity + 0.3 need + 0.2 time slack + 0.1 reliability`) → first offer.
2. **Cascade:** each offer open 10 min; after 5 offers the listing opens to all eligible kitchens; scheduler expires at pickup-by. DB stores offer status `pending`, API shows `open` (`views.ts`, `publicOfferStatus`).
3. **Accept:** receiver `POST /api/offers/:id/accept` → listing `claimed`, volunteer chosen by distance/capacity → response carries the receiver's `delivery_code`.
4. **Pickup/deliver:** volunteer `/tasks/:id/accept|pickup|deliver` with 4-digit codes; wrong code → 422 `WRONG_CODE` with `tries_left`; 5 wrong → 423 `CODE_LOCKED`.
5. **Live:** every status change → `Hub` (`realtime.ts`, max 5 streams per user) → SSE events carrying ids/status only, to the listing's parties.
6. **Impact:** only delivered food counts (`impact/calc.ts`); `npm run metrics` (`metrics/`) produces the pitch table.

## 6. Repository map and reading order
Read in this order:
1. `README.md` (product, deploy links, commands).
2. `docs/12-team-split.md` §2: **the API contract** between `app/` and `server/`.
3. `server/README.md` (scripts, module map, endpoint table) and `server/DEPLOY.md`.
4. `server/src/services/flow.ts`, then `server/src/routes/api.ts`, `server/src/views.ts`.
5. `server/src/matching/index.ts`, `server/src/guidance/computeSafety.ts`.
6. `app/src/App.tsx`, `app/src/services/api.ts`, `app/src/services/serverShape.ts`, `app/src/types/`.

Other paths: `server/migrations/0001_init.sql`, `0002_code_tries_and_unique_pickup.sql`; `server/src/seed/` (synthetic data generator); `server/src/data/liveFixtures.ts`; `render.yaml`; `app/vercel.json`; `docs/01–16` (planning docs: spec 02, architecture 03, sample data 04, food guidance 10, impact assumptions 11, prompts 13/14, UI direction 16); `CODEBENDERS_USAGE.md` (build log).

## 7. Technology stack [code, package.json]
- **Server:** Node (Render uses 20; `engines >=18`; local was 26), Express 4, TypeScript 5 strict, zod 4, postgres.js 3, pino, helmet 8, express-rate-limit 7, multer, jsonwebtoken (HS256, 12 h), Vitest 5 + supertest, ESLint 8.
- **App:** React 18, Vite, TypeScript, Tailwind 3, React Router 7, Leaflet + OpenStreetMap, Fontsource Archivo + Noto Sans Telugu, vite-plugin-pwa, Vitest + Testing Library (jsdom).
- **Integrations:** Gnani STT `https://api.vachana.ai/stt/v3` (header `X-API-Key-ID`; WAV/MP3/OGG/FLAC/AAC/M4A, no WebM, ≤30 s); Anthropic Messages API for transcript → draft (`AI_MODEL`, default `claude-haiku-5-5`), swappable in `server/src/voice/providers.ts`. Photos/video from Unsplash/Pexels CDNs.
- **Hosting:** Vercel (`app/`), Render blueprint `render.yaml` (`server/`), optional Supabase Postgres.

## 8. Important decisions and constraints
| Decision | Source | Consequence |
|---|---|---|
| In-memory working set + write-through, single instance | `server/README.md`, `src/index.ts` | No horizontal scaling; live deploy without DB resets on restart |
| Server owns all status transitions | README "Architecture", `flow.ts` | Clients never set status; duplicate taps get "not possible right now" |
| Never certify food safety; guidance windows from published rules | `docs/10`, README | Donor may only choose an earlier pickup; copy must avoid "safe/certified" |
| Demo login is public (no passwords) | doc 12 decision D10 | Not production auth |
| SSE token passed as `?token=` | EventSource limitation | Token appears in URLs/logs |
| `DEMO_MODE=true` routes demo donors to demo kitchens at any hour and lets anyone run the scenario | `server/DEPLOY.md` §5 | Demo-only behaviour; normal matching unchanged when off |
| Each member owns one folder (`app/` vs `server/`); ask before editing the other's | `docs/12-team-split.md` | Respect ownership on shared repos |
| Licence: none, all rights reserved | README "License" | Do not add a licence without the team |

## 9. Data and interface contracts
- **Authoritative:** `docs/12-team-split.md` §2 (types `Listing`, `Offer`, `Task`, `TimelineEvent`, `Impact`, endpoint table, error codes, SSE events).
- **Endpoint summary:** see `server/README.md` "Endpoints" (all under `/api`; errors always `{ error_code, message, message_te }`). Added after that table: `GET /api/volunteer/history` → `[{ id, items_title, meals, delivered_at, donor_area, receiver_area }]`.
- `GET /api/map` `recent` = 10 newest deliveries `{ listing_id, area, meals, at }`.
- Voice: multipart `audio`, ≤400 KB, `lang=en|te`; empty transcript → 422 `STT_EMPTY`.
- Compatibility: `app/src/services/serverShape.ts` adapts server shapes; change both sides plus doc 12 together.

## 10. Configuration and secrets (names only)
- **Server** (`server/.env.example`, parsed in `server/src/config.ts`): `PORT`, `NODE_ENV`, `ALLOWED_ORIGIN`, `JWT_SECRET` (≥32 chars in production), `DATABASE_URL`, `GNANI_API_KEY`, `AI_API_KEY`, `AI_MODEL`, `USE_STUBS`, `DEMO_MODE`, `VOICE_DAILY_PER_DONOR`, `VOICE_DAILY_GLOBAL`; `ALLOW_DEMO_RESET` (needed for `demo:reset` in production); tests: `TEST_DATABASE_URL`.
- **App** (`app/.env.example`): `VITE_API_BASE_URL`, `VITE_USE_MOCKS`, `VITE_MOCK_AUTO_ADVANCE`.
- Render generates `JWT_SECRET`. Never commit or print `.env` files.

## 11. Development workflow
```bash
# server/
npm install
npm run dev            # http://localhost:8080, in memory on seed data
npx tsc --noEmit; npm run lint; npm test; npm run build    # npm test verified 2026-12-03: 86 pass
npm run migrate; npm run seed          # with DATABASE_URL (seed/demo:reset TRUNCATE demo tables)
npm run test:db                        # needs TEST_DATABASE_URL to a throwaway DB
npm run metrics [-- --seed-only]

# app/
npm install            # required locally: node_modules was stale on 2026-12-03
npm run dev | build | lint | test      # unverified this session
```
Throwaway Postgres (used earlier): `docker run -d --name annapoorna-test-pg -e POSTGRES_PASSWORD=test -e POSTGRES_DB=scratch -p 54329:5432 postgres:16-alpine`, remove with `docker rm -f` afterwards.
Git: both members push to `main`; always `git pull --rebase origin main` before pushing, never force-push.
Deploy: Vercel root `app/` with `VITE_USE_MOCKS=false`, `VITE_API_BASE_URL=<api>`; Render "New → Blueprint" uses `render.yaml`.

## 12. Known issues, risks and edge cases
- Live API on Render free tier sleeps; first request can take ~1 min; in-memory state resets [doc].
- Voice post untested against real providers; Anthropic provider was an assumption [code].
- CO₂e factor is an unverified placeholder; README results table is generated demo data, not real users [doc].
- Dev-only `npm audit` advisories (vitest/vite) were left in earlier work; the latest commit `7a8702e` says audit findings were fixed [doc, unverified].
- Windows: git prints LF/CRLF warnings (harmless); `git pull` occasionally fails once with "bad pack header", retry.
- `CODEBENDERS_USAGE.md` states the app was built in the Codebenders IDE; part of the backend and the v2 UI were developed with other AI tooling outside it. The team decided how to present this; do not edit that file without asking.

## 13. Next actions (none are required for the closed hackathon)
1. Decide v1 (`app/`) vs v2 (`b/ui-v2`, `app-v2/`); if v2 is dropped, delete the branch only with the team's approval.
2. Run `npm install && npm test` in `app/` to confirm the 167 frontend tests.
3. If continuing past the demo: real auth, Postgres-backed deploy (`server/DEPLOY.md`), verify CO₂e factor, live voice-post test with keys, Telugu copy review.
4. Roadmap in README: pilot with real caterers/kitchens, scheduled pickups, WhatsApp notifications.

## 14. Safe-change guidance
- **Safe:** docs, tests, UI copy (keep EN and TE in sync; no "safe/certified/tax/legal" wording), new read-only endpoints that follow `views.ts` shaping.
- **High impact:** `services/flow.ts` (state machine), `db/persist.ts` + `db/load.ts` + migrations (data integrity), `middleware/auth.ts`, `config.ts`, `views.ts` (who sees handover codes), `render.yaml`, `app/vercel.json`.
- **Invariants:** only `Flow` mutates state; pickup code only to donor, delivery code only to the receiving kitchen; SSE events carry ids/status only; only delivered food counts toward impact; pickup-by never later than the guidance limit.
- **Ask a human first:** editing the other member's folder, pushing to `main` after the freeze, merging `b/ui-v2`, deploys, secrets, licence, the Codebenders build log, any force-push.

## 15. Evidence, freshness and unknowns
- Inspected 2026-12-03: `git log`, `README.md`, `server/README.md`, `server/DEPLOY.md`, `render.yaml`, both `package.json` and `.env.example`, `docs/12-team-split.md` diff, `server/src` and `app/src` layout, `CODEBENDERS_USAGE.md` header.
- Ran: server `npx vitest run` (86 pass); app `npx vitest run` (failed to start, stale `node_modules`).
- **Unknowns:** whether the live Vercel/Render deployments are still up; frontend test status; Postgres round-trip status since `7a8702e`; whether v2 will be kept; any post-hackathon plans.

## 16. Instructions to the next AI
- Start with §6's reading order, then `git status` and `git log -10`.
- Run the narrowest check for what you change (`server`: `npx tsc --noEmit`, `npm run lint`, `npm test`).
- Do not assume the deploys are live or that a database exists; the default is in-memory seed data.
- Do not read `.env` files; use `.env.example`.
- Ask the user before: touching the other member's folder, merging branches, deploying, changing contracts in doc 12, or anything listed in §14 "Ask a human first".
