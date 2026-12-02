# Sprint 6 tickets — Cloud deployment and documentation (Milestone 3)

Backlog for Sprint 6 ([index](../README.md)). Copy tickets into your issue tracker if you like; keep the IDs (`S6-01`, …) in branch and PR titles.

## Your task for Sprint 6

The cafe works and fits into a portable kiosk, but it still only exists on your own computer. In Sprint 6 you **rent a spot downtown**: the backend container goes to **Render** and the database to **Neon**. Then you give the app a small **settings screen** so any client can be pointed at the cloud, and you write the cafe's **guidebook**: how to set it up, how it is built, how it is deployed, and how to show it to others.

This sprint gets **three weeks**. Week 1 prepares **production settings**, creates the **Neon** database, runs the migrations there, deploys the container to **Render** from GitHub, and smoke-tests the public HTTPS URL. Week 2 adds the **settings screen** and writes the **deployment instructions** and the **architecture overview**. Week 3 finishes the **README setup instructions**, reviews the **API reference**, maps every brief deliverable to evidence in a **deliverables checklist**, and runs the final **two-client demo** against the cloud.

At the end you reach **Milestone 3**: two clients play the same game against a cloud-hosted FastAPI backend and PostgreSQL database, and the documentation the brief asks for is complete. Installable release builds are not part of the core; they are in the optional [Sprint 7](sprint-07-tickets.md).

```text
GitHub push ──► Render builds backend/Dockerfile
                  └─ scripts/start.sh: alembic upgrade head ──► Neon PostgreSQL (sslmode=require)
                                       uvicorn on $PORT ◄── HTTPS ── Bruno (cloud environment)
                                                         ◄── HTTPS ── Flutter client A (settings: Render URL)
                                                         ◄── HTTPS ── Flutter client B (settings: Render URL)
docs/: deployment.md · architecture.md · api.md · deliverables.md · demo.md   +   README.md (setup)
```

**Teaching rules:**

- **One image everywhere.** Render builds the same `backend/Dockerfile` you run with Compose.
- **Secrets live only in `.env` (local) and the Render dashboard (cloud).** Never in the Dockerfile, `docker-compose.yml`, the docs, or Git history.
- **Every environment has its own secrets.** The production `JWT_SECRET` is generated fresh and never used locally.
- **Clients reach the cloud through the settings screen.** The core app is run with `flutter run`; build-time URLs and release builds are optional (Sprint 7).
- **Docs describe what exists.** Every command, URL, and diagram in the docs must match the code and the deployed service.

### Prerequisites from Sprint 5

- `docker compose up --build` runs `db` and `api`, and the start script applies migrations.
- Two clients play a full game against the Compose backend, and history works; `flutter test` passes.
- The backend reads all configuration from `core/config.py`; `.env.example` is complete; CI is green.
- The Bruno collection (or the documented `/docs` flow) plays a full game.

If those are missing, finish [Sprint 5 tickets](sprint-05-tickets.md) first.

### What success looks like

When you finish Sprint 6, you should be able to demo:

1. `https://<your-service>.onrender.com/health` returns `{"status": "ok"}` over HTTPS, and the Render dashboard shows the latest commit deployed.
2. In the Neon console, the tables `users`, `games`, `moves`, and `alembic_version` exist.
3. The cloud smoke test (the Bruno `cloud` environment, or the documented `/docs` steps) plays a full game against Render.
4. On two clients, the settings screen points at the Render URL and **Test connection** shows "API: ok".
5. Two players register on the two clients, create and join a game by code, play to a win against the cloud, and see the result in History.
6. The README's setup instructions, `docs/deployment.md`, and `docs/architecture.md` are complete and match the deployed system.
7. `docs/deliverables.md` maps every brief deliverable to evidence and states that the installable build is optional (Sprint 7).
8. You run the Milestone 3 demo following `docs/demo.md`.

That demo completes the core course project. The optional Sprint 7 adds release builds and hardening.

**Suggested demo flow:** show the architecture diagram → open the Render dashboard and the cloud `/health` → start two clients and point them at the cloud in settings → register and log in → create and join → play to a win → show History → show the Neon tables and the CI runs → open `docs/deliverables.md`.

### New tools & technologies

| Tool / technology | Role in this sprint |
| ----------------- | ------------------- |
| **Render** | Hosts the backend container, builds from GitHub, provides HTTPS |
| **Neon** | Managed serverless PostgreSQL |
| **pydantic validators** | Production checks on settings (strong secret, URL format) |
| **shared_preferences (settings)** | Saved API URL override and theme choice |
| **Mermaid (flowcharts and sequence diagrams)** | Architecture diagrams that render on GitHub |

*(Carried forward: FastAPI, SQLAlchemy, Alembic, Docker, Docker Compose, Bruno, Flutter, Provider, Dio, GitHub Actions.)* See also the matching section in the [sprint index](../README.md).

### What you will learn

- Separate development and production configuration
- Create a managed PostgreSQL database and connect over SSL
- Deploy a container from GitHub to a PaaS and read its logs
- Smoke-test a deployment and reason about free-tier limits
- Configure a client app at run time without rebuilding
- Document setup, architecture, and deployment for someone new to the project
- Prove what you delivered and present a full-stack system

### Where the work goes

```text
backend/app/core/config.py              (S6-01)  production validation, DATABASE_URL normalization
api-collection/environments/cloud.bru   (S6-05)
app/lib/storage/settings_storage.dart   (S6-06)
app/lib/providers/settings_provider.dart (S6-06)
app/lib/screens/settings_screen.dart    (S6-07)
docs/deployment.md                      (S6-02 notes, S6-08)
docs/architecture.md                    (S6-09)
README.md                               (S6-10)  setup instructions
docs/api.md                             (S6-11)  reviewed against the cloud
docs/deliverables.md                    (S6-12)
docs/demo.md                            (S6-13)
```

| Put this here | Not here |
| ------------- | -------- |
| Real production secrets | Render dashboard **only** |
| Rules about which settings are valid | `core/config.py` |
| The API URL a client uses | Settings screen (saved override) |
| Step-by-step setup and deployment | `README.md`, `docs/deployment.md` |
| How the system is built and why | `docs/architecture.md` |

Do not bake `.env` into the image. Do not run `alembic upgrade head` from your laptop as the normal deploy step—the start script does it.

### Flutter settings layering

```text
screens/settings_screen.dart → providers/settings_provider.dart → storage/settings_storage.dart
                                       └─► ApiClient.setBaseUrl(...)
```

### Out of scope (intentionally later)

| Topic | When it arrives |
| ----- | --------------- |
| `--dart-define` API URL for builds | Optional Sprint 7 (S7-01) |
| Cold-start and timeout handling in the app | Optional Sprint 7 (S7-02) |
| Android and Windows release builds | Optional Sprint 7 (S7-03, S7-04) |
| Cloud end-to-end test plan, security review, coverage | Optional Sprint 7 (S7-05 … S7-07) |
| Detailed C4 diagrams, operations guide, v1.0.0 release | Optional Sprint 7 (S7-08 … S7-12) |
| Google Cloud Run and Cloud SQL | Stretch S7-S1 (optional Sprint 7) |
| Hosting the Flutter web build | **Never Must** |
| Kubernetes, Terraform, multiple regions | **Do not build** |

### Week-by-week map

| Week  | Focus | Ticket IDs | Checkpoint |
| ----- | ----- | ---------- | ---------- |
| **1** | Production settings, Neon, migrations, Render, smoke test | S6-01 … S6-05 | Cloud `/health` is live; the smoke test plays a full game against the cloud |
| **2** | Settings screen, deployment instructions, architecture overview | S6-06 … S6-09 | Two clients play against the cloud; deployment and architecture docs exist |
| **3** | README setup, API reference review, deliverables checklist, final demo | S6-10 … S6-13 | **Milestone 3** demo rehearsed from `docs/demo.md` |

### How the tickets fit together

```text
Week 1                                   Week 2                                   Week 3
────────                                 ────────                                 ────────
S6-01 Production settings                S6-06 Settings storage and provider      S6-10 Setup instructions in the README
S6-02 Neon database                      S6-07 Settings screen                    S6-11 API reference review
S6-03 Migrations on Neon                 S6-08 Deployment instructions            S6-12 Deliverables checklist and known limitations
S6-04 Render web service                 S6-09 Architecture overview with diagrams S6-13 Final demo guide and Milestone 3 demo
S6-05 Cloud smoke test
```

Do **Must** tickets first, then **Should** (S6-11), then **Stretch** if you have time.

**How to read each ticket:** **New here** explains the concept and lists **Docs & tutorials**. **Your task** states the deliverable. **Instructions** walk through the work. **Stay in scope** keeps later work out of this ticket. **Commit** means create a new Git commit when the ticket is done (ticket ID in the message).

### Ticket index

| ID | Title | Week | Priority | Estimate |
| -- | ----- | ---- | -------- | -------- |
| [S6-01](#s6-01--production-settings) | Production settings | 1 | Must | M |
| [S6-02](#s6-02--neon-database) | Neon database | 1 | Must | S |
| [S6-03](#s6-03--migrations-on-neon) | Migrations on Neon | 1 | Must | S |
| [S6-04](#s6-04--render-web-service) | Render web service | 1 | Must | M |
| [S6-05](#s6-05--cloud-smoke-test) | Cloud smoke test | 1 | Must | S |
| [S6-06](#s6-06--settings-storage-and-provider) | Settings storage and provider | 2 | Must | S |
| [S6-07](#s6-07--settings-screen) | Settings screen | 2 | Must | M |
| [S6-08](#s6-08--deployment-instructions) | Deployment instructions | 2 | Must | M |
| [S6-09](#s6-09--architecture-overview-with-diagrams) | Architecture overview with diagrams | 2 | Must | M |
| [S6-10](#s6-10--setup-instructions-in-the-readme) | Setup instructions in the README | 3 | Must | M |
| [S6-11](#s6-11--api-reference-review) | API reference review | 3 | Should | S |
| [S6-12](#s6-12--deliverables-checklist-and-known-limitations) | Deliverables checklist and known limitations | 3 | Must | M |
| [S6-13](#s6-13--final-demo-guide-and-milestone-3-demo) | Final demo guide and Milestone 3 demo | 3 | Must | M |
| [S6-S1](#s6-s1--render-blueprint) | Render blueprint | — | Stretch | S |
| [S6-S2](#s6-s2--deploy-only-after-ci-passes) | Deploy only after CI passes | — | Stretch | S |

---

## S6-01 — Production settings

| Field          | Value |
| -------------- | ----- |
| **Type**       | feature |
| **Week**       | 1 |
| **Priority**   | Must |
| **Estimate**   | M |
| **Depends on** | Sprint 5 complete |

### New here: failing fast on bad production config

Mistakes in production config are expensive: a weak `JWT_SECRET` lets anyone forge tokens; a wrong database URL makes every request fail. **Validators** in `Settings` catch these at startup, so a bad deploy fails immediately with a clear log line instead of running in a broken or insecure state.

| Check | Rule |
| ----- | ---- |
| `JWT_SECRET` when `APP_ENV=production` | At least 32 characters and not a placeholder like `change-me` |
| `DATABASE_URL` | Accept `postgres://` or `postgresql://` (as Neon and others provide) and convert to `postgresql+psycopg://` |
| `TEST_DATABASE_URL` | Optional; production does not have a test database |
| `CORS_ORIGINS` | Explicit list; never `*` together with credentials |

**Docs & tutorials:**

- [Pydantic — Validators](https://docs.pydantic.dev/latest/concepts/validators/) — `field_validator` and `model_validator`
- [FastAPI — Settings and environment variables](https://fastapi.tiangolo.com/advanced/settings/) — settings per environment
- [The Twelve-Factor App — Config](https://12factor.net/config) — config in the environment

### Your task

Add production validation and URL normalization to `Settings`, and document the production variables. Your deliverable is a backend that refuses to start with unsafe production settings.

### Instructions

1. Make `test_database_url` optional (`str | None = None`) and have the test fixtures fail with a clear message if it is missing.
2. Add a `field_validator("database_url")` that rewrites a `postgres://` or `postgresql://` prefix to `postgresql+psycopg://`.
3. Add a `model_validator(mode="after")` that, when `app_env == "production"`, raises if `jwt_secret` is shorter than 32 characters or equals the `.env.example` placeholder.
4. Add tests in `tests/test_config.py` constructing `Settings(...)` directly: URL normalization works; production with a weak secret raises; development with a weak secret is allowed.
5. Add a **Production variables** table to `.env.example` comments: `APP_ENV=production`, `DATABASE_URL` (Neon), `JWT_SECRET` (generated), `ACCESS_TOKEN_EXPIRE_MINUTES`, `CORS_ORIGINS`.
6. Check your work: run the container with `-e APP_ENV=production -e JWT_SECRET=short`; it exits with a validation error. With a 32+ character secret it starts.

### Stay in scope

- Leave rate limiting and other hardening ideas to the S7-06 security review.
- Do not disable `/docs` unless you want to; if you do, make it a setting.

### Hints

- Never print the secret in the error message—say "JWT_SECRET is too short", not its value.

### Acceptance criteria

- [ ] Production refuses weak or placeholder JWT secrets at startup
- [ ] `postgres://` and `postgresql://` URLs work without manual editing
- [ ] `TEST_DATABASE_URL` is not required in production
- [ ] Config tests pass and error messages never contain secret values

### Suggested paths

`backend/app/core/config.py`, `backend/tests/test_config.py`, `backend/tests/conftest.py`, `.env.example`

### Commit

When this ticket is done, create a **new Git commit** for it. Do not mix unrelated tickets in the same commit. Put `S6-01` in the message, for example `S6-01: short summary`. Never commit `.env` or secrets.

---

## S6-02 — Neon database

| Field          | Value |
| -------------- | ----- |
| **Type**       | chore |
| **Week**       | 1 |
| **Priority**   | Must |
| **Estimate**   | S |
| **Depends on** | S6-01 |

### New here: managed PostgreSQL

A **managed database** is PostgreSQL run by someone else: backups, upgrades, and hardware are their job. **Neon** is serverless PostgreSQL with a free tier: the database can scale to zero when idle and wakes on the next connection (the first query after a pause is slower).

Neon gives you a **connection string** like `postgresql://user:password@ep-xxx.region.aws.neon.tech/neondb?sslmode=require`. `sslmode=require` means the connection is encrypted—required when the database is on the internet. Neon offers a **direct** and a **pooled** connection string; the direct one is the simplest choice for this project.

Check Neon's current free-tier limits and terms before you create the project.

**Docs & tutorials:**

- [Neon — Sign up](https://neon.com/docs/get-started/signing-up) — creating a project
- [Neon — Connect from any application](https://neon.com/docs/connect/connect-from-any-app) — connection strings
- [Neon — Connect an SQLAlchemy application](https://neon.com/docs/guides/sqlalchemy) — SQLAlchemy specifics

### Your task

Create a Neon project in a region close to your Render region and store its connection string safely. Your deliverable is an empty cloud database you can connect to.

### Instructions

1. Create a Neon account and a project named `tictactoe`, choosing a region in Europe (for example Frankfurt) so it is close to the Render region you pick in S6-04.
2. Copy the **direct** connection string. Store it in a password manager or a local, gitignored file—**not** in the repository.
3. Connect with DBeaver or pgAdmin (S2-12) or the Neon SQL editor and run `select version();`.
4. Start `docs/deployment.md` with a few notes: the region, database name, and the free-tier limits you checked (no passwords). S6-08 turns the notes into a proper draft.
5. Check your work: the query returns a PostgreSQL version string.

### Stay in scope

- Leave creating tables to S6-03.
- Leave Neon branching and preview databases out (**Never Must**).

### Hints

- If the password ever leaks (for example in a screenshot or commit), reset it in the Neon console immediately and update Render.

### Acceptance criteria

- [ ] A Neon project exists in a European region
- [ ] You can connect over SSL
- [ ] The connection string is not in Git, issues, or screenshots

### Suggested paths

`docs/deployment.md`

### Commit

When this ticket is done, create a **new Git commit** for it. Do not mix unrelated tickets in the same commit. Put `S6-02` in the message, for example `S6-02: short summary`. Never commit `.env` or secrets.

---

## S6-03 — Migrations on Neon

| Field          | Value |
| -------------- | ----- |
| **Type**       | chore |
| **Week**       | 1 |
| **Priority**   | Must |
| **Estimate**   | S |
| **Depends on** | S6-02 |

### New here: one migration history, many databases

Your Alembic migrations are the single source of truth for the schema. The same files create the tables in your Compose volume, in CI, and on Neon. Running them once from your laptop now proves the connection string, SSL, and migrations all work **before** you add Render into the picture—so if something fails in S6-04, you know it is not the database.

After this one manual check, the start script (S5-02) applies future migrations automatically on every deploy.

**Docs & tutorials:**

- [Alembic tutorial](https://alembic.sqlalchemy.org/en/latest/tutorial.html) — `upgrade`, `current`, `history`
- [Neon — Schema migration with Alembic](https://neon.com/docs/guides/sqlalchemy-migrations) — Alembic against Neon

### Your task

Run `alembic upgrade head` against Neon from your machine and verify the tables. Your deliverable is a Neon database with the full schema.

### Instructions

1. In a PowerShell terminal with the backend venv active, set the URL **only for this session**: `$env:DATABASE_URL = "<neon-connection-string>"` (macOS/Linux: `export DATABASE_URL=...`).
2. Run `alembic upgrade head`, then `alembic current`.
3. In the Neon SQL editor, list the tables and check the constraints on `moves` (`\d moves` in `psql`, or the console's table view).
4. Close the terminal (or `Remove-Item Env:DATABASE_URL`) so later commands do not hit Neon by accident.
5. Check your work: `users`, `games`, `moves`, and `alembic_version` exist on Neon, and `alembic current` shows the latest revision.

### Stay in scope

- Leave deploying the API to S6-04.
- Do not create demo data by hand in production; use the API.

### Hints

- Environment variables override `.env` values in pydantic-settings, so the session variable wins without editing `.env`.

### Acceptance criteria

- [ ] All tables and constraints exist on Neon
- [ ] `alembic current` on Neon shows the head revision
- [ ] `.env` was not changed to the Neon URL

### Suggested paths

`docs/deployment.md`

### Commit

When this ticket is done, create a **new Git commit** for it. Do not mix unrelated tickets in the same commit. Put `S6-03` in the message, for example `S6-03: short summary`. Never commit `.env` or secrets.

---

## S6-04 — Render web service

| Field          | Value |
| -------------- | ----- |
| **Type**       | chore |
| **Week**       | 1 |
| **Priority**   | Must |
| **Estimate**   | M |
| **Depends on** | S6-03 |

### New here: platform as a service (PaaS)

**Render** is a PaaS: you connect a GitHub repository, and Render builds and runs your app, gives it an HTTPS URL, and redeploys on every push to `main`. You do not manage servers. Render can build your **Dockerfile** directly, so the cloud runs the same image you tested with Compose.

| Render setting | Value for this project |
| -------------- | ---------------------- |
| Language / runtime | Docker |
| Root directory | `backend` (Dockerfile path `./Dockerfile`) |
| Instance type | Free |
| Region | Same area as Neon (for example Frankfurt) |
| Health check path | `/health` |
| Environment | `APP_ENV`, `DATABASE_URL`, `JWT_SECRET`, `ACCESS_TOKEN_EXPIRE_MINUTES`, `CORS_ORIGINS` |

Free instances **spin down** after a period without traffic and take a while to start on the next request. That is fine for a course project; Sprint 6 handles it in the app. Check Render's current free-tier limits before you deploy.

**Docs & tutorials:**

- [Render — Deploy a FastAPI app](https://render.com/docs/deploy-fastapi) — the basics
- [Render — Docker on Render](https://render.com/docs/docker) — building from a Dockerfile
- [Render — Environment variables and secrets](https://render.com/docs/configure-environment-variables) — setting secrets
- [Render — Deploy for free](https://render.com/docs/free) — free-tier behaviour and limits

### Your task

Create a Render web service that builds `backend/Dockerfile` from your GitHub repository and connects to Neon. Your deliverable is a live HTTPS backend.

### Instructions

1. Push `main` with all Sprint 5 changes. In Render, create a **Web Service** from your GitHub repository.
2. Set runtime **Docker**, root directory `backend`, instance type **Free**, and a region close to Neon.
3. Add environment variables: `APP_ENV=production`, `DATABASE_URL` (Neon string), `JWT_SECRET` (new: `python -c "import secrets; print(secrets.token_urlsafe(48))"`), `ACCESS_TOKEN_EXPIRE_MINUTES=60`, `CORS_ORIGINS=["http://localhost:5000"]`.
4. Set the health check path to `/health` and create the service.
5. Watch the deploy logs: build, then Alembic (no new migrations), then Uvicorn listening on Render's port.
6. Check your work: open `https://<your-service>.onrender.com/health` and `/docs`. Push a small change (for example the API version) and watch Render redeploy automatically.

### Stay in scope

- Leave the full game test against the cloud to S6-05.
- Leave the Render Blueprint file to stretch S6-S1.
- Do not reuse your local `JWT_SECRET`.

### Hints

- If the deploy fails at startup, read the logs from the bottom: a settings validation error (S6-01) or a database connection error tells you exactly which variable is wrong.

### Acceptance criteria

- [ ] Render builds the backend from `backend/Dockerfile`
- [ ] `/health` returns `ok` over HTTPS
- [ ] All secrets are set in Render, not in the repository
- [ ] Pushing to `main` triggers a new deploy

### Suggested paths

`backend/Dockerfile`, `docs/deployment.md`

### Commit

When this ticket is done, create a **new Git commit** for it. Do not mix unrelated tickets in the same commit. Put `S6-04` in the message, for example `S6-04: short summary`. Never commit `.env` or secrets.

---

## S6-05 — Cloud smoke test

| Field          | Value |
| -------------- | ----- |
| **Type**       | test |
| **Week**       | 1 |
| **Priority**   | Must |
| **Estimate**   | S |
| **Depends on** | S6-04 |

### New here: smoke testing a deployment

A **smoke test** is a short, end-to-end check right after a deploy: "does the main flow work at all?" It does not replace your pytest suite; it catches deployment problems—wrong env vars, missing migrations, SSL issues—that unit tests cannot see.

Your Bruno collection already plays the whole Milestone 1 flow. A second **environment** pointing at the Render URL turns it into a cloud smoke test you can run after every deploy.

**Docs & tutorials:**

- [Bruno documentation](https://docs.usebruno.com/) — environments
- [Render — Logs](https://render.com/docs/logging) — reading runtime logs while testing

### Your task

Add a `cloud` environment to the Bruno collection and run the full flow against Render. Your deliverable is a passing cloud smoke test and a short results note.

### Instructions

1. In `api-collection/`, add an environment `cloud` with `baseUrl = https://<your-service>.onrender.com`. (If you skipped S4-04, write the same flow as numbered `/docs` steps.)
2. Use cloud-only demo usernames (for example `demo_alice`, `demo_bob`) and demo passwords that you use nowhere else.
3. Run the collection. Note the time of the first request if the service was asleep.
4. In Neon, confirm the new rows in `users`, `games`, and `moves`.
5. Write the results in `docs/demos/sprint-05.md`: date, deploy commit, pass/fail per step, and the cold-start time you observed.
6. Check your work: every request in the collection passes against the cloud.

### Stay in scope

- Leave the Flutter-against-cloud test with release builds to S7-05.
- Do not load-test the free tier.

### Hints

- If the first request times out, wait and retry—the free instance may still be waking up. S7-02 handles this in the app.

### Acceptance criteria

- [ ] The full game flow passes against the Render URL
- [ ] Data appears in Neon
- [ ] Results and the observed cold-start time are written down
- [ ] No real passwords are used or committed

### Suggested paths

`api-collection/environments/cloud.bru`, `docs/demos/sprint-05.md`

### Commit

When this ticket is done, create a **new Git commit** for it. Do not mix unrelated tickets in the same commit. Put `S6-05` in the message, for example `S6-05: short summary`. Never commit `.env` or secrets.

---

## S6-06 — Settings storage and provider

| Field          | Value |
| -------------- | ----- |
| **Type**       | feature |
| **Week**       | 2 |
| **Priority**   | Must |
| **Estimate**   | S |
| **Depends on** | Sprint 5 complete |

### New here: runtime configuration in a client app

Until now the API address came from `config.dart`'s platform default. Soon the same installed app must reach a **cloud** URL, and during the demo you may want to switch between local and cloud without rebuilding. A **saved override** solves that: if the user saved a URL, use it; otherwise use the default.

| Source | Priority | Arrives in |
| ------ | -------- | ---------- |
| Saved override (settings screen) | Highest | S6-06 / S6-07 |
| Build-time `--dart-define=API_BASE_URL` | Middle | S7-01 |
| Platform default (`10.0.2.2` / `localhost`) | Lowest | S1-11 |

When the URL changes, the **one** `Dio` instance must update its `baseUrl`, so `ApiClient` gets a `setBaseUrl` method.

**Docs & tutorials:**

- [Store key-value data on disk (Flutter cookbook)](https://docs.flutter.dev/cookbook/persistence/key-value) — saving settings
- [ThemeMode enum](https://api.flutter.dev/flutter/material/ThemeMode.html) — system, light, dark

### Your task

Create `SettingsStorage` and `SettingsProvider` holding the API URL override and theme mode, and make `ApiClient` follow the chosen URL. Your deliverable is the settings logic the screen in S6-07 uses.

### Instructions

1. Create `lib/storage/settings_storage.dart` with keys `api_base_url_override` and `theme_mode`, and methods to load, save, and clear each.
2. Create `lib/providers/settings_provider.dart` with `apiBaseUrl` (override or `defaultApiBaseUrl()`), `hasOverride`, `themeMode`, `setApiBaseUrl(String)`, `resetApiBaseUrl()`, and `setThemeMode(ThemeMode)`.
3. Add `setBaseUrl(String url)` to `ApiClient` that sets `dio.options.baseUrl`. Call it from `SettingsProvider` whenever the URL changes, and once at startup after loading settings in `main.dart`.
4. Register `SettingsProvider` in `app.dart`; set `MaterialApp.themeMode` from it and add a `darkTheme` built with `ColorScheme.fromSeed(..., brightness: Brightness.dark)`.
5. Add a unit test for the URL priority (override beats default; reset returns to default).
6. Check your work: temporarily set an override in code to your machine's LAN IP and confirm requests go there; remove the temporary code.

### Stay in scope

- Leave the screen to S6-07 and `--dart-define` to S7-01.
- Do not store the token here; `TokenStorage` keeps that job.

### Hints

- Changing the server should log the user out (a token from one server is invalid on another). Call `AuthProvider.logout()` when the URL changes.

### Acceptance criteria

- [ ] The saved override wins over the default, and reset removes it
- [ ] `ApiClient` uses the new URL without restarting the app
- [ ] Theme mode is saved and applied, with a dark theme available
- [ ] Changing the URL logs the user out

### Suggested paths

`app/lib/storage/settings_storage.dart`, `app/lib/providers/settings_provider.dart`, `app/lib/api/api_client.dart`, `app/lib/app.dart`, `app/lib/main.dart`, `app/test/providers/settings_provider_test.dart`

### Commit

When this ticket is done, create a **new Git commit** for it. Do not mix unrelated tickets in the same commit. Put `S6-06` in the message, for example `S6-06: short summary`. Never commit `.env` or secrets.

---

## S6-07 — Settings screen

| Field          | Value |
| -------------- | ----- |
| **Type**       | feature |
| **Week**       | 2 |
| **Priority**   | Must |
| **Estimate**   | M |
| **Depends on** | S6-06 |

### New here: settings UX

A settings screen should be safe to use: validate the URL before saving, offer a **Test connection** button that calls `/health`, and always provide **Reset to default**. It must also be reachable **before** logging in—otherwise a user who needs a different server cannot even reach the login.

Material 3's `SegmentedButton` is a clean way to pick System / Light / Dark.

**Docs & tutorials:**

- [SegmentedButton class](https://api.flutter.dev/flutter/material/SegmentedButton-class.html) — choosing one of a few options
- [Uri.tryParse](https://api.dart.dev/stable/dart-core/Uri/tryParse.html) — validating URLs
- [Build a form with validation (Flutter cookbook)](https://docs.flutter.dev/cookbook/forms/validation) — field validators

### Your task

Build `SettingsScreen` with the API URL field, Test connection, Reset, and theme selector, reachable from the login and home screens. Your deliverable is a usable settings screen.

### Instructions

1. Create `lib/screens/settings_screen.dart` with a URL `TextFormField` prefilled with `apiBaseUrl`. Validate that it parses, starts with `http://` or `https://`, and has a host.
2. Add **Save** (calls `setApiBaseUrl`), **Reset to default** (enabled only when `hasOverride`), and **Test connection** (calls the health repository with the typed URL and shows "API: ok" or the error).
3. Add a `SegmentedButton<ThemeMode>` for System, Light, Dark.
4. Add the `'/settings'` route and a settings icon in the app bars of `LoginScreen` and `HomeScreen`.
5. Check your work: switch to dark mode (persists after restart); point the URL at a wrong port (Test shows an error); reset (Test shows ok).

### Stay in scope

- Leave the cloud URL as a build-time default to S7-01.
- Do not add other settings (sound, language); they are not part of the project.

### Hints

- Test connection should use a temporary `Dio` or a parameter, not change the saved URL until **Save** is pressed.

### Acceptance criteria

- [ ] The API URL can be validated, tested, saved, and reset
- [ ] Theme choice is applied immediately and persists
- [ ] Settings are reachable from both login and home
- [ ] The screen talks only to providers and repositories

### Suggested paths

`app/lib/screens/settings_screen.dart`, `app/lib/screens/login_screen.dart`, `app/lib/screens/home_screen.dart`, `app/lib/app.dart`

### Commit

When this ticket is done, create a **new Git commit** for it. Do not mix unrelated tickets in the same commit. Put `S6-07` in the message, for example `S6-07: short summary`. Never commit `.env` or secrets.

---

## S6-08 — Deployment instructions

| Field          | Value |
| -------------- | ----- |
| **Type**       | docs |
| **Week**       | 2 |
| **Priority**   | Must |
| **Estimate**   | M |
| **Depends on** | S6-05 |

### New here: documenting infrastructure

Cloud setup happens in web dashboards, so it leaves no trace in your code. If you do not write it down now, nobody—including you in a few weeks—will remember which region, settings, and variables you chose. **Deployment instructions** record the setup step by step, from zero, so a classmate could recreate the service on their own accounts. They list every environment variable by **name and purpose**, never by value.

| Section | Answers |
| ------- | ------- |
| Overview | What runs where (Render, Neon) and how they connect |
| Local stack | How to run the same image with Compose |
| Neon setup | Project, region, connection string (where it is kept, not what it is) |
| Render setup | Every setting from S6-04 |
| Environment variables | Name, purpose, example format |
| Migrations | Who runs them and when (the start script) |
| Pointing the app at the cloud | Settings screen steps |
| Free tier and troubleshooting | Sleep, cold starts, common errors |

**Docs & tutorials:**

- [Render — Environment variables and secrets](https://render.com/docs/configure-environment-variables) — what to list (names, not values)
- [Render — Deploy for free](https://render.com/docs/free) — free-tier behaviour to describe
- [Docker Compose quickstart](https://docs.docker.com/compose/gettingstarted/) — wording for the local stack section

### Your task

Turn the notes in `docs/deployment.md` into complete deployment instructions for the local stack and the Render + Neon cloud. Your deliverable is the deployment documentation required by the brief.

### Instructions

1. Restructure `docs/deployment.md` (started in S6-02) into the sections in the table above, written so it reads top to bottom from an empty account.
2. In **Render setup**, list every setting from S6-04 (runtime, root directory, instance type, region, health check path) and the order of the first deploy: build, migrations, Uvicorn.
3. Add the **Environment variables** table: `APP_ENV`, `DATABASE_URL`, `JWT_SECRET` (how to generate one), `ACCESS_TOKEN_EXPIRE_MINUTES`, `CORS_ORIGINS`, with purpose and example format only.
4. Add **Verify the deployment**: cloud `/health`, `/docs`, and the smoke test from S6-05.
5. Add **Pointing the app at the cloud**: open Settings, enter the Render URL, Test connection, Save (S6-07).
6. Add **Free tier and troubleshooting**: the service sleeps when idle and the first request is slow; how to read the Render logs; what a settings validation error (S6-01) looks like.
7. Check your work: a classmate reads `docs/deployment.md` and can explain where every variable is set—without seeing any secret value.

### Stay in scope

- Leave release build commands, rollback, secret rotation, and teardown to the optional S7-09.
- Leave the README setup instructions to S6-10; link this document from there.

### Hints

- Search your docs for `neon.tech`, `postgresql://`, and `JWT_SECRET=` before committing to make sure no real value slipped in.

### Acceptance criteria

- [ ] `docs/deployment.md` describes the local stack, Neon, and Render setup step by step
- [ ] Environment variables are listed by name and purpose, with no values
- [ ] Verification and pointing the app at the cloud are documented
- [ ] Free-tier behaviour and troubleshooting are explained

### Suggested paths

`docs/deployment.md`, `docs/images/`

### Commit

When this ticket is done, create a **new Git commit** for it. Do not mix unrelated tickets in the same commit. Put `S6-08` in the message, for example `S6-08: short summary`. Never commit `.env` or secrets.

---

## S6-09 — Architecture overview with diagrams

| Field          | Value |
| -------------- | ----- |
| **Type**       | docs |
| **Week**       | 2 |
| **Priority**   | Must |
| **Estimate**   | M |
| **Depends on** | S1-02, S6-04 |

### New here: diagrams as code

An **architecture overview** explains how the parts of a system fit together, so a newcomer knows where to look before reading code. Start wide (which apps and services exist, and how they talk) and then zoom in (the layers inside the backend and the app). One **sequence diagram** of the most important flow shows the parts working together in time.

**Mermaid** writes diagrams as text inside Markdown. GitHub renders them, and because they live in Git, they change in the same commit as the code they describe.

| Diagram | Shows |
| ------- | ----- |
| Components | Flutter clients, FastAPI on Render, PostgreSQL on Neon, GitHub Actions |
| Backend layers | `api` → `services` → `repositories` → `models`, plus `domain/rules.py` |
| Flutter layers | screens → providers → repositories → `ApiClient` |
| Move sequence | Tap → `POST` → lock → validate → commit → other client polls |

**Docs & tutorials:**

- [Mermaid flowcharts](https://mermaid.js.org/syntax/flowchart.html) — boxes and arrows
- [Mermaid sequence diagrams](https://mermaid.js.org/syntax/sequenceDiagram.html) — the move flow
- [GitHub — Creating diagrams](https://docs.github.com/en/get-started/writing-on-github/working-with-advanced-formatting/creating-diagrams) — Mermaid on GitHub

### Your task

Write `docs/architecture.md` with the four diagrams and a short decisions list. Your deliverable is the architecture documentation required by the brief.

### Instructions

1. Create `docs/architecture.md` with a one-paragraph overview and a Mermaid **components** diagram: two Flutter clients, the FastAPI backend on Render, PostgreSQL on Neon, and GitHub (CI and deploys).
2. Add the **backend layers** and **Flutter layers** diagrams, with one sentence per layer explaining its job and the folder it lives in.
3. Add a **sequence diagram** for "Alice makes a move and Bob sees it", including the row lock and Bob's next poll.
4. Link the data model (`docs/design/data-model.md`, S1-02) and the API reference (`docs/api.md`) instead of repeating them.
5. Add **Key decisions**, one line each with the reason: polling instead of WebSockets, JWT access tokens, `404` for other users' games, short game codes, the pure rules module, Render + Neon.
6. Check your work: all diagrams render on GitHub, and every layer name matches a real folder.

### Stay in scope

- Leave C4 context, container, and component views and the extra sequence diagrams to the optional S7-08.
- Leave deployment steps to S6-08.

### Hints

- If you built the WebSockets spike (S5-S3), link its write-up in the polling decision.

### Acceptance criteria

- [ ] The components, two layer diagrams, and the move sequence diagram render on GitHub
- [ ] Layer names and paths match the code
- [ ] The data model and API reference are linked, not copied
- [ ] Key decisions list a reason for each

### Suggested paths

`docs/architecture.md`

### Commit

When this ticket is done, create a **new Git commit** for it. Do not mix unrelated tickets in the same commit. Put `S6-09` in the message, for example `S6-09: short summary`. Never commit `.env` or secrets.

---

## S6-10 — Setup instructions in the README

| Field          | Value |
| -------------- | ----- |
| **Type**       | docs |
| **Week**       | 3 |
| **Priority**   | Must |
| **Estimate**   | M |
| **Depends on** | S6-08 |

### New here: the README as the front door

By now the README has grown sprint by sprint. Its final job is to be the **front door**: in one minute a visitor should know what the project is, and in fifteen minutes they should have it running. **Setup instructions** list the prerequisites, then the shortest working path, then the alternatives. Long explanations move to `docs/`, and the README links to them.

**Docs & tutorials:**

- [About READMEs (GitHub)](https://docs.github.com/en/repositories/managing-your-repositorys-settings-and-features/customizing-your-repository/about-readmes) — what belongs there
- [Basic writing and formatting syntax (GitHub)](https://docs.github.com/en/get-started/writing-on-github/getting-started-with-writing-and-formatting-on-github/basic-writing-and-formatting-syntax) — headings, tables, links

### Your task

Rewrite the README so a newcomer can set up and run the whole project from a fresh clone. Your deliverable is the setup documentation required by the brief.

### Instructions

1. Order the sections: title and one-line pitch, CI badge, **Features**, **Prerequisites** (Git, Python, Docker Desktop, Flutter SDK, Android Studio, with tested versions), **Quick start**, **Running the tests**, **Using the cloud backend**, **Documentation**, **Course context**.
2. In **Quick start**, give the shortest path: clone, copy `.env.example` to `.env`, `docker compose up --build`, then `flutter pub get` and `flutter run` in `app/`.
3. Add **Without Docker** as an alternative: database in Compose, backend in a virtual environment with Uvicorn.
4. In **Running the tests**, give the `pytest` and `flutter test` commands and what a passing run looks like.
5. In **Using the cloud backend**, give the public Render URL and the settings screen steps, and link `docs/deployment.md`.
6. In **Documentation**, link every file in `docs/`: architecture, deployment, API reference, data model, demos.
7. Check your work: clone the repository into a new folder and follow only the README; every command works.

### Stay in scope

- Leave the deliverables checklist and known limitations to S6-12; link them once they exist.
- Leave screenshots, badges for releases, and a download section to the optional S7-10.

### Hints

- Write commands for PowerShell first, with the macOS/Linux variant in a comment, as in the sprint guide.

### Acceptance criteria

- [ ] Prerequisites, quick start, tests, and cloud usage are documented
- [ ] Every command works from a fresh clone
- [ ] The README links to every document in `docs/`

### Suggested paths

`README.md`

### Commit

When this ticket is done, create a **new Git commit** for it. Do not mix unrelated tickets in the same commit. Put `S6-10` in the message, for example `S6-10: short summary`. Never commit `.env` or secrets.

---

## S6-11 — API reference review

| Field          | Value |
| -------------- | ----- |
| **Type**       | docs |
| **Week**       | 3 |
| **Priority**   | Should |
| **Estimate**   | S |
| **Depends on** | S4-05, S6-05 |

### New here: keeping docs and code in sync

Docs **drift**: an error code is renamed, a field is added, and the reference still shows the old version. The cure is a deliberate review against the real system. FastAPI's `/docs` page is generated from the code, so it is always right about **shapes**; your hand-written `docs/api.md` explains the **rules**. Comparing the two, against the deployed service, catches drift before the examiner does.

**Docs & tutorials:**

- [FastAPI — Metadata and docs URLs](https://fastapi.tiangolo.com/tutorial/metadata/) — title, version, and descriptions in OpenAPI
- [FastAPI — Path operation configuration](https://fastapi.tiangolo.com/tutorial/path-operation-configuration/) — `summary` and `description` per route

### Your task

Review `docs/api.md` and the `/docs` summaries against the deployed API and fix every difference. Your deliverable is an API reference that matches the cloud service.

### Instructions

1. Open `https://<your-service>.onrender.com/docs` next to `docs/api.md` and check every endpoint: path, request body, response fields, status codes, and error codes.
2. Fix every difference in `docs/api.md`, and add a missing `summary=` or `description=` to any route in the code.
3. Add a **Base URLs** section: local (`http://localhost:8000`) and cloud (your Render URL).
4. Add a short **Changelog** section listing what changed since Sprint 4.
5. Check your work: pick three endpoints at random and call them on the cloud; the responses match the reference exactly.

### Stay in scope

- Do not change the API's behaviour to fit the docs; change the docs to fit the API, unless you find a real bug (fix that in its own commit).

### Hints

- Error codes are easiest to check from `services/errors.py`: every `code` there should appear in the reference.

### Acceptance criteria

- [ ] Every endpoint in `/docs` is in `docs/api.md` with matching fields and status codes
- [ ] Every error code in `services/errors.py` is documented
- [ ] Local and cloud base URLs are listed

### Suggested paths

`docs/api.md`, `backend/app/api/`

### Commit

When this ticket is done, create a **new Git commit** for it. Do not mix unrelated tickets in the same commit. Put `S6-11` in the message, for example `S6-11: short summary`. Never commit `.env` or secrets.

---

## S6-12 — Deliverables checklist and known limitations

| Field          | Value |
| -------------- | ----- |
| **Type**       | docs |
| **Week**       | 3 |
| **Priority**   | Must |
| **Estimate**   | M |
| **Depends on** | S6-09, S6-10 |

### New here: evidence, not claims

The project brief lists eight final deliverables. A **deliverables checklist** maps each one to **evidence** the examiner can open: a link, a command, a screenshot, a CI run. Being explicit about what is **not** delivered (and why) is part of the same honesty. **Known limitations** list the trade-offs you made on purpose, so nobody mistakes them for bugs.

| Brief deliverable | Evidence in the core sprints |
| ----------------- | ---------------------------- |
| 1. Repository with backend and Flutter source | `backend/`, `app/` |
| 2. REST API with documented endpoints | `docs/api.md`, cloud `/docs` |
| 3. Database model and migrations | `docs/design/data-model.md`, `backend/alembic/` |
| 4. Installable Android or Windows app | **Optional**: Sprint 7 (S7-03, S7-04). Core: `flutter run` with the settings screen |
| 5. Cloud-hosted backend and database | Render URL, Neon project |
| 6. Automated tests and integration evidence | CI runs, `docs/demos/sprint-06.md` smoke test |
| 7. Setup, architecture, deployment docs | `README.md`, `docs/architecture.md`, `docs/deployment.md` |
| 8. Two-client demonstration | `docs/demo.md` (S6-13) |

**Docs & tutorials:**

- [GitHub — Linking to a specific commit or file](https://docs.github.com/en/repositories/working-with-files/using-files/getting-permanent-links-to-files) — stable links for evidence
- [GitHub Actions — Viewing workflow run history](https://docs.github.com/en/actions/monitoring-and-troubleshooting-workflows/viewing-workflow-run-history) — linking a CI run

### Your task

Write `docs/deliverables.md` with the checklist and a known limitations section. Your deliverable is one page that shows what the project delivers and what it does not.

### Instructions

1. Create `docs/deliverables.md` with the table above, replacing each entry with real links (files, the Render URL, a green CI run, demo notes).
2. For deliverable 4, write one sentence explaining that installable builds are in the optional Sprint 7 and how the app is run instead.
3. Add **Known limitations** with one line each: free-tier cold starts (the first request after idle is slow), the token stored unencrypted in `shared_preferences` (a production app would use `flutter_secure_storage`), polling every 2 seconds instead of WebSockets, no login rate limiting, no refresh tokens.
4. Add **How to verify** with the three commands an examiner can run quickly: cloud `/health`, `pytest`, `flutter test`.
5. Link `docs/deliverables.md` from the README's Documentation section.
6. Check your work: open every link in the table from a logged-out browser window; each one works (except private dashboards, which you mark as screenshots).

### Stay in scope

- Leave the security review that analyses these limitations in depth to the optional S7-06.
- Do not claim anything that is not linked to evidence.

### Hints

- Screenshots of the Render and Neon dashboards are good evidence, as long as no secret values are visible.

### Acceptance criteria

- [ ] All eight brief deliverables have evidence or a clear "optional" note
- [ ] Known limitations include cold starts, token storage, polling, and rate limiting
- [ ] Every link works and the README links the page

### Suggested paths

`docs/deliverables.md`, `docs/images/`, `README.md`

### Commit

When this ticket is done, create a **new Git commit** for it. Do not mix unrelated tickets in the same commit. Put `S6-12` in the message, for example `S6-12: short summary`. Never commit `.env` or secrets.

---

## S6-13 — Final demo guide and Milestone 3 demo

| Field          | Value |
| -------------- | ----- |
| **Type**       | docs |
| **Week**       | 3 |
| **Priority**   | Must |
| **Estimate**   | M |
| **Depends on** | S6-05, S6-07, S6-12 |

### New here: demos that survive reality

Live demos fail at the worst moment: the server is asleep, the emulator is slow, the network drops. A **demo guide** lists what you show and click, in order, with a **Before the demo** checklist and a **fallback** for each likely problem. In the core project the app has no special cold-start handling, so warming up the server **before** you start is part of the script.

| Risk | Fallback |
| ---- | -------- |
| Render is asleep | Open `/health` in a browser 2 minutes before you start |
| Cloud is down | Switch both clients to the Compose backend in settings |
| Emulator will not start | Use Windows desktop plus Chrome |
| Everything fails | Show the screenshots from your rehearsal |

**Docs & tutorials:**

- [Flutter CLI reference](https://docs.flutter.dev/reference/flutter-cli) — `flutter devices`, `flutter run -d`
- [Render — Logs](https://render.com/docs/logging) — showing live server activity during the demo

### Your task

Write `docs/demo.md` for the Milestone 3 demo, rehearse it once against the cloud, and record the result. Your deliverable is a rehearsed two-client demo of the cloud-hosted game.

### Instructions

1. Create `docs/demo.md` with **Before the demo**: open the cloud `/health` until it answers, start two clients (for example the emulator and Chrome or Windows desktop) with `flutter run -d <device>`, and point both at the Render URL in settings.
2. Add **Demo steps** following "What success looks like": architecture diagram, cloud `/health`, register two players, create and join by code, play to a win, History on both clients, Neon tables, CI runs, deliverables checklist.
3. Add the fallback table above, adapted to your setup.
4. Rehearse the demo once with a timer, and write the result in `docs/demos/sprint-06-milestone-3.md`: date, deploy commit, pass or fail per step, how long the server took to wake up.
5. Link `docs/demo.md` from the README and from deliverable 8 in `docs/deliverables.md`.
6. Check your work: a classmate follows `docs/demo.md` and plays a game between two clients against the cloud.

### Stay in scope

- Leave the installed-APK demo and a recorded video to the optional S7-11.
- Do not add new features during demo week; fix only bugs found in rehearsal, each in its own commit.

### Hints

- Use two pre-registered demo accounts with made-up passwords so you do not type real passwords in front of the audience.

### Acceptance criteria

- [ ] `docs/demo.md` has a before-the-demo checklist, steps, and fallbacks
- [ ] The warm-up step comes before the first client request
- [ ] One rehearsal against the cloud is recorded with its result
- [ ] The README and the deliverables checklist link the guide

### Suggested paths

`docs/demo.md`, `docs/demos/sprint-06-milestone-3.md`, `docs/deliverables.md`, `README.md`

### Commit

When this ticket is done, create a **new Git commit** for it. Do not mix unrelated tickets in the same commit. Put `S6-13` in the message, for example `S6-13: short summary`. Never commit `.env` or secrets.

---

## Stretch tickets

Optional extras after Must/Should. Same ticket shape; skip them if you are out of time.

## S6-S1 — Render blueprint

| Field          | Value |
| -------------- | ----- |
| **Type**       | chore |
| **Week**       | — |
| **Priority**   | Stretch |
| **Estimate**   | S |
| **Depends on** | S6-04 |

### New here: infrastructure as code

A **Render Blueprint** (`render.yaml`) describes your services in a file, so the setup lives in Git instead of only in the dashboard. Secrets are still never written in the file: mark them `sync: false` (entered in the dashboard) or `generateValue: true` (Render creates a random value).

**Docs & tutorials:**

- [Render — Blueprint YAML reference](https://render.com/docs/blueprint-spec) — services and env vars
- [Render — Infrastructure as code](https://render.com/docs/infrastructure-as-code) — how Blueprints sync

### Your task

Write `render.yaml` describing the web service from S6-04. Your deliverable is a Blueprint that can recreate the service.

### Instructions

1. Create `render.yaml` in the repository root with one `web` service: `runtime: docker`, `rootDir: backend`, `plan: free`, your region, `healthCheckPath: /health`.
2. Add env vars: `APP_ENV` with `value: production`; `JWT_SECRET` with `generateValue: true`; `DATABASE_URL` and `CORS_ORIGINS` with `sync: false`.
3. Validate the file in the Render dashboard (New → Blueprint) on a test service, or compare it carefully with your existing settings.
4. Check your work: the Blueprint matches the running service, and the file contains no secret values.

### Stay in scope

- Do not delete and recreate your working production service just to test the Blueprint.

### Hints

- A generated `JWT_SECRET` on a new service logs everyone out—expected for a new environment.

### Acceptance criteria

- [ ] `render.yaml` describes the service and its env vars
- [ ] No secret values are in the file

### Suggested paths

`render.yaml`, `docs/deployment.md`

### Commit

When this ticket is done, create a **new Git commit** for it. Do not mix unrelated tickets in the same commit. Put `S6-S1` in the message, for example `S6-S1: short summary`. Never commit `.env` or secrets.

---

## S6-S2 — Deploy only after CI passes

| Field          | Value |
| -------------- | ----- |
| **Type**       | chore |
| **Week**       | — |
| **Priority**   | Stretch |
| **Estimate**   | S |
| **Depends on** | S6-04, S4-03 |

### New here: gating deploys on tests

Right now every push to `main` deploys, even if CI fails a minute later. **Gating** means production only updates after the tests pass. You can do it with a Render auto-deploy setting that waits for CI checks, or by turning auto-deploy off and calling a Render **deploy hook** from the last step of your GitHub Actions workflow.

**Docs & tutorials:**

- [Render — Deploys](https://render.com/docs/deploys) — auto-deploy options and deploy hooks
- [GitHub — Using secrets in GitHub Actions](https://docs.github.com/en/actions/security-for-github-actions/security-guides/using-secrets-in-github-actions) — storing the hook URL

### Your task

Make Render deploy only commits that passed the backend CI. Your deliverable is a gated deployment pipeline.

### Instructions

1. Either enable Render's option to auto-deploy only after CI checks pass, or disable auto-deploy and continue with step 2.
2. For the deploy-hook route: copy the service's deploy hook URL into a GitHub secret `RENDER_DEPLOY_HOOK_URL`, and add a final job to `backend-ci.yml` that runs only on `main` after tests pass and calls `curl -X POST "$RENDER_DEPLOY_HOOK_URL"`.
3. Document the chosen approach in `docs/deployment.md`.
4. Check your work: a push with a failing test does not deploy; a passing push does.

### Stay in scope

- Do not print the hook URL in logs; treat it as a secret.

### Hints

- Use `needs:` so the deploy job waits for the test job.

### Acceptance criteria

- [ ] Failing CI prevents a deploy
- [ ] Passing CI on `main` deploys
- [ ] The hook URL (if used) is stored only as a GitHub secret

### Suggested paths

`.github/workflows/backend-ci.yml`, `docs/deployment.md`

### Commit

When this ticket is done, create a **new Git commit** for it. Do not mix unrelated tickets in the same commit. Put `S6-S2` in the message, for example `S6-S2: short summary`. Never commit `.env` or secrets.

---

## Related

- Index: [../README.md](../README.md)
- Previous tickets: [sprint-05-tickets.md](sprint-05-tickets.md)
- Next tickets: [sprint-07-tickets.md](sprint-07-tickets.md) (optional: release builds and hardening)
