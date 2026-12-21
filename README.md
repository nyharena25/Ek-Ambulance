# Ek-Ambulance (SAHAYAK-EMS)

**Server-authoritative emergency ambulance dispatch platform for Delhi and Uttar Pradesh.**

Patients book a verified ambulance of the right category. Nearby drivers get the offer in expanding geographic waves. Every mission step is checked and recorded by the database, not by the phone.

> Full write-up (architecture, method, evaluation, limitations): [Ek-Ambulance.md](Ek-Ambulance.md)

---

## Why it is built this way

The mobile apps are **not trusted with mission state**. Mission creation, jurisdiction, dispatch, acceptance, lifecycle transitions and fare calculation all run inside PostgreSQL as authenticated RPCs, protected by Row-Level Security. Each accepted transition writes a sequenced row to an append-only `mission_events` log, which is then pushed to clients in real time.

This keeps the rules in one place, makes every change auditable, and prevents a modified client from skipping steps.

## Architecture

```
Patient app / Driver app (Expo)        Staff console (Vite)
            │  Supabase Auth JWT
            ▼
   Caddy (HTTPS/WSS) ──► Kong 3.9 (routes + per-IP rate limits)
            │                         │
            ▼                         ▼
   Supabase: GoTrue, PostgreSQL 17    Token service ──► Centrifugo v5 ◄── Redis
   + PostGIS, RLS, RPCs, pg_cron      (verifies session, scopes channels,
            │                          admits GPS only from assigned driver)
            ▼
   mission_events (append-only) ──trigger──► Centrifugo ──► clients
```

| Layer | What it does |
|---|---|
| **Clients** | Patient and Driver apps (React Native / Expo, XState, Zustand); Staff KYC & operations console (Vite). Only the anonymous key and the user's own session ship in a bundle. |
| **Gateway** | Kong exposes only needed routes (auth, REST/RPC, storage, realtime token, triage relay) with rate limits, e.g. 20 req/min on auth, 300 req/min on REST. |
| **Database** | PostgreSQL 17 + PostGIS: 96 SQL functions, 29 RLS policies, column privileges, partial unique index so a driver can never hold two active missions. |
| **Realtime** | Centrifugo v5 over WebSockets with Redis; JWT-scoped `mission:{id}` channels. |
| **Scheduling** | `pg_cron` runs `dispatch_tick` every minute, erasure requests hourly, data-retention purge daily. |

## Key features

- **Wave dispatch** — offers go to KYC-approved drivers with a fresh heartbeat, in waves of 3, 6 and 10 km.
- **Mission state machine** — `requested → allocated → en_route_to_patient → on_scene → transporting → arrived_hospital → completed / cancelled`, enforced server-side and mirrored by XState on the client.
- **Clinical triage aid** — deterministic, based on START and ESI protocols.
- **Statutory, non-surge pricing** — aligned with AIS-125 ambulance categories.
- **Driver KYC** — document upload and staff review before a driver can receive offers.
- **Privacy (DPDP Act 2023)** — consent records, erasure requests, scheduled retention purges.

## Repository layout

```
apps/
  patient/        Expo app for patients (@sahayak/patient)
  driver/         Expo app for drivers (@sahayak/driver)
  admin/          Vite staff KYC & operations console (@sahayak/admin)
packages/
  domain/         Pure TypeScript: triage, pricing, jurisdiction, XState machines (no I/O)
  ui/             Shared design system
  config/         Shared TS config
supabase/
  migrations/     Schema, RPCs, RLS, cron jobs
  tests/          SQL behaviour suites + schema validation
docker/           Kong, Centrifugo, Caddy configs; realtime token gateway
scripts/          Data-integrity and static security checks
report_source/    Paper sources, diagrams, benchmarks
```

## Getting started

Requirements: Node 22, pnpm 9, Docker, Supabase CLI, Android device or emulator.

```bash
pnpm install

# Local database (applies migrations)
supabase start
supabase db reset

# Local data plane: Redis, Centrifugo (:8001), token gateway, Kong (:8000)
cp .env.example .env        # optional overrides
KONG_CONFIG=kong.local.yml pnpm services:up

# Apps
pnpm dev:patient
pnpm dev:driver
pnpm adb:reverse            # when using a physical Android device
```

Shared or production deployments add `-f docker-compose.prod.yml`, which requires real secrets and runs the token gateway in strict mode (verifies the caller's JWT and authorises each channel through RLS).

## Verification

```bash
pnpm preflight
```

Runs typecheck and tests across all workspaces, schema validation, gateway tests, data-integrity and static security checks.

SQL behaviour suites in `supabase/tests/` cover the mission API, dispatch hardening, driver board, driver activity, KYC, GPS and fare, hospital handoff, and security hardening.

## Evaluation and limitations

Validated through database behaviour suites, authenticated end-to-end tests on a local stack, and a hosted scenario on a university demo deployment (Oracle Cloud). Confirmed: server-side jurisdiction, wave escalation to waves 2 and 3, the full mission lifecycle including cancel and abort paths, protected realtime channels, and the single-active-mission invariant (a defect first exposed by the evaluation itself, then fixed).

**Not yet evaluated:** physical-device GPS accuracy, large-scale load, field deployment. The final fare can fall back to the booking estimate when transport-leg telemetry is insufficient.

## Authors

- **Ny Harena Ravelomanantsoa** — [@nyharena25](https://github.com/nyharena25)
- **Yogesh Lekhra**

Department of CSE, Sharda School of Engineering and Technology, Sharda University.
