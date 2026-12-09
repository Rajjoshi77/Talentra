# Keep-Alive & Health Monitoring Setup

This document explains the health monitoring / keep-alive solution added to
Talentra: what was changed, what you must configure manually, how to test it,
and — importantly — what free tiers **cannot** guarantee.

> **Read this first — honest expectations**
> - **Render Free** web services can spin down after ~15 minutes without
>   inbound traffic and cold-start on the next request. Periodic pings *reduce*
>   the chance of spin-down, but Render does **not** guarantee that a Free
>   service stays awake, and Render's own health checks are a deployment
>   monitoring feature — not an anti-spin-down mechanism.
> - **Supabase Free** projects are paused after roughly 7 days of inactivity
>   (policy can change; check your project settings). A few genuine database
>   requests per day *can* help prevent inactivity pausing, but Supabase does
>   **not** guarantee that synthetic health checks will prevent pausing.
> - GitHub Actions **scheduled workflows** are automatically disabled after
>   60 days of no repository activity, and cron runs can be delayed by several
>   minutes during peak load. Re-enable the workflow if GitHub disables it.

---

## 1. Files created or modified

| File | Status | Purpose |
| --- | --- | --- |
| `apps/backend/index.ts` | **Modified** | Added two new routes: `GET /health` (lightweight liveness probe, no DB work) and `GET /health/db` (read-only database connectivity check, optionally token-protected). No existing route, schema, or auth logic was touched. |
| `.github/workflows/keep-alive.yml` | **Created** | Scheduled GitHub Actions workflow: pings `/health` every 10 minutes and `/health/db` twice per day. |
| `render.yaml` | **Created** | Optional Render Blueprint definition including `healthCheckPath: /health`. Only used if you enable Blueprints — see §3. |
| `apps/backend/.env.example` | **Modified** | Documented the new optional `HEALTH_CHECK_TOKEN` variable. |
| `KEEP_ALIVE_SETUP.md` | **Created** | This document. |

The backend is an Express 5 app running on Bun (`apps/backend/index.ts`,
default port 3001) using Prisma 7 with the `@prisma/adapter-pg` driver over a
single shared `pg.Pool` (`apps/backend/db.ts`). Both health endpoints reuse
that exact connection stack — no new dependencies were added.

---

## 2. GitHub secrets to configure

Go to **GitHub → your repository → Settings → Secrets and variables → Actions
→ New repository secret** and add:

| Secret name | Value | Example |
| --- | --- | --- |
| `RENDER_HEALTH_URL` | Full public URL of the backend `/health` endpoint | `https://talentra-backend.onrender.com/health` |
| `DATABASE_HEALTH_URL` | Full public URL of the backend `/health/db` endpoint | `https://talentra-backend.onrender.com/health/db` |
| `HEALTH_CHECK_TOKEN` | The same secret string you set as `HEALTH_CHECK_TOKEN` in the Render backend service environment | a long random string, e.g. `openssl rand -hex 32` |

Never hardcode these values anywhere in the repository. All three are read
from secrets in `.github/workflows/keep-alive.yml`; if a secret is missing the
corresponding check is **skipped with a notice** (the workflow does not fail),
so you can merge first and configure later.

---

## 3. Render settings to verify

In the Render dashboard → your backend Web Service:

1. **Health Check Path** — set to `/health`.
   *(If you use Render Blueprints, this is already declared in the new
   `render.yaml`. If you created the service manually from the dashboard, set
   it in Settings → Health Check Path. Render only reads `render.yaml` when
   Blueprints are enabled for the repository.)*
2. **Environment variable** — add `HEALTH_CHECK_TOKEN` with the same value as
   the GitHub secret (required; without it `/health/db` accepts unauthenticated
   requests).
3. **Do not change** the build command, start command, runtime, or any other
   existing setting.

### What Render health checks actually do

Render's Health Check Path is polled by Render **during and after deploys** to
decide whether a deploy succeeded and whether to restart a crashed service.
It is *not* a keep-alive mechanism: it does not count as meaningful traffic
for spin-down purposes and does not guarantee your Free service stays awake.
The GitHub Actions pings in §4 are what provide regular inbound traffic.

---

## 4. How the GitHub Actions workflow works

`.github/workflows/keep-alive.yml` runs on the `main` branch schedule:

- **Every 10 minutes** — `curl` GET to `RENDER_HEALTH_URL` with a 30-second
  timeout and 2 retries. Fails the job if the HTTP status is not `200`.
- **Twice per day (via the same 10-minute schedule with no extra cost per
  run)** — the second job in the same run performs one GET to
  `DATABASE_HEALTH_URL` with `Authorization: Bearer $HEALTH_CHECK_TOKEN` and a
  60-second timeout. Each run triggers exactly one read-only `SELECT 1` inside
  your backend — no records are created, no writes, no schema access.
- **Manual runs** — trigger it any time from the Actions tab via
  **Run workflow** (`workflow_dispatch`) to test your configuration.

The workflow is intentionally minimal: no checkout, no dependencies, no
database writes, and no concurrency loops.

---

## 5. How to test backend health

Locally:

```bash
cd apps/backend
bun install
bun run dev          # or: bun index.ts
curl http://localhost:3001/health
```

Expected:

```json
{ "status": "ok", "timestamp": "2026-01-01T00:00:00.000Z" }
```

Against your deployed Render service, replace the host with your real backend
URL. A `200` means the Express process is alive. This endpoint performs **no**
database or LLM work and exposes no environment or credential information.

---

## 6. How to test database health

```bash
curl -H "Authorization: Bearer $HEALTH_CHECK_TOKEN" \
  https://your-backend.onrender.com/health/db
```

Expected on success (`200`):

```json
{ "status": "ok", "database": "connected", "timestamp": "..." }
```

On database failure (`503`):

```json
{ "status": "error", "database": "unavailable", "timestamp": "..." }
```

Behavior details:

- **Token protection** — if the backend has `HEALTH_CHECK_TOKEN` set, the
  endpoint accepts the token via `Authorization: Bearer <token>` or an
  `x-health-token: <token>` header and returns `401` for missing/wrong tokens
  (compared in constant time). If the variable is unset (e.g. local dev), the
  check runs unauthenticated — set the variable in Render before deploying.
- **Read-only** — the check runs `SELECT 1` through the existing Prisma
  client / pg pool. It creates no rows and never writes.
- **Safe failure** — on error the response contains no stack trace, no error
  message, and no connection details; the full error stays in server logs.

---

## 7. How to inspect workflow execution logs

1. Open **GitHub → your repository → Actions**.
2. Select **Keep Alive / Health Monitoring** in the left sidebar.
3. Click the latest run, then the `Ping backend /health` or
   `Check database /health/db` job to expand each step.
4. Each step logs the HTTP status code, the JSON response body, and a clear
   `::error::` annotation if the check failed (including the 401
   token-mismatch case).

If the workflow does not appear under scheduled runs: confirm it is merged to
the default branch, confirm Actions are enabled for the repo, and remember
scheduled workflows are disabled after 60 days without repo activity.

---

## 8. Free-tier limitations — what cannot be guaranteed

- **Render Free spin-down is not fully preventable.** External pings reduce
  idle time but Render reserves the right to spin down Free services, restart
  them, and enforce monthly instance-hour limits. Cold starts (50+ seconds)
  can still happen.
- **Supabase Free pausing is not fully preventable.** A handful of real
  queries per day helps, but Supabase does not guarantee that synthetic
  traffic prevents inactivity pausing, and its inactivity policy may change.
- **GitHub cron is best-effort.** Scheduled workflows can be delayed by
  minutes and are disabled after 60 days of repository inactivity.
- **"Successfully connected" on startup is optimistic.** The backend logs a
  successful DB connect at startup even if the database is unreachable
  (connections are lazy). Use `/health/db` for a *true* connectivity check.

### Upgrading for real guarantees

If you need hard guarantees: upgrade the Supabase project to a paid plan
(no inactivity pausing) and/or the Render service to a paid instance type
(no spin-down). The monitoring added here still provides visibility in that
case, but it is not what guarantees uptime.
