# Sprint 5 tickets — Containers and first cloud deploy

Backlog for Sprint 5 ([index](../README.md)). Copy tickets into your issue tracker if you like; keep the IDs (`S5-01`, …) in branch and PR titles.

## Your task for Sprint 5

The cafe works: members sign in, play at the tables, and read the scorebook. But it only exists on your own computer. In Sprint 5 you **pack the cafe into a portable kiosk**—a Docker image that runs the same way everywhere—and **rent a spot downtown**: the backend goes to **Render** and the database to **Neon**.

In Week 1 you write a **Dockerfile** for the backend, a start script that runs **migrations before the server starts**, and extend `docker-compose.yml` so one command starts the database **and** the API. On the Flutter side you add a small **settings screen** where the API address can be changed and saved, plus a light/dark theme choice.

In Week 2 you prepare **production settings**, create a **Neon** PostgreSQL database, run the migrations there, deploy the container to **Render** from GitHub, and run your Bruno collection against the public HTTPS URL. The release builds and the final polish wait for Sprint 6.

```text
Local (Week 1)                                   Cloud (Week 2)
──────────────                                   ──────────────
docker compose up --build                        GitHub push ──► Render builds backend/Dockerfile
  db  (postgres:16, volume pgdata)                                 └─ scripts/start.sh
  api (backend/Dockerfile)                                              alembic upgrade head ──► Neon PostgreSQL
       scripts/start.sh                                                 uvicorn on $PORT ◄── HTTPS ── Bruno / Flutter
         alembic upgrade head → uvicorn
```

**Teaching rules:**

- **One image everywhere.** The image you run with Compose is built from the same `backend/Dockerfile` that Render builds.
- **Secrets live only in `.env` (local) and the Render dashboard (cloud).** Never in the Dockerfile, `docker-compose.yml`, `render.yaml`, or Git history.
- **Every environment has its own secrets.** The production `JWT_SECRET` is generated fresh and never used locally.
- **Migrations run before the server accepts traffic**, from `scripts/start.sh`, on every start.
- **Inside a container, `localhost` is the container itself.** The API reaches the database at host name `db` in Compose, and at the Neon host in the cloud.

### Prerequisites from Sprint 4

- Two clients can play a full game against the local backend, and history works.
- The backend reads all configuration from `core/config.py`; `.env.example` is complete.
- `alembic upgrade head` creates all tables on an empty database; CI is green.
- The Bruno collection (or a documented `/docs` flow) plays a full game.

If those are missing, finish [Sprint 4 tickets](sprint-04-tickets.md) first.

### What success looks like

When you finish Sprint 5, you should be able to demo:

1. After `docker compose down -v`, running `docker compose up --build` starts `db` and `api`; the API log shows migrations running, and `http://localhost:8000/health` returns `ok`.
2. The Flutter app plays a game against the containerized backend exactly as before.
3. `https://<your-service>.onrender.com/health` returns `{"status": "ok"}` over HTTPS.
4. In the Neon console, the tables `users`, `games`, `moves`, and `alembic_version` exist.
5. The Bruno collection runs against the `cloud` environment: register, log in, create, join, play to a win, history.
6. If you did the settings tickets: the Flutter app's settings screen points at the Render URL, and a game can be played against the cloud.

That demo unlocks Sprint 6 (cloud client, release, and final demo).

**Suggested demo flow:** `docker compose down -v` → `docker compose up --build` → `/health` → play one local game in the app → open the Render dashboard (latest deploy live) → cloud `/health` → run the Bruno `cloud` environment → show tables in the Neon console.

### New tools & technologies

| Tool / technology | Role in this sprint |
| ----------------- | ------------------- |
| **Dockerfile** | Recipe for the backend image |
| **`.dockerignore`** | Keeps `.venv`, tests caches, and secrets out of the image |
| **Docker Compose (multi-service)** | `db` + `api` with health-based startup order |
| **Render** | Hosts the backend container, builds from GitHub, provides HTTPS |
| **Neon** | Managed serverless PostgreSQL |
| **pydantic validators** | Production checks on settings (strong secret, URL format) |
| **shared_preferences (settings)** | Saved API URL override and theme choice |

*(Carried forward: FastAPI, SQLAlchemy, Alembic, Docker Desktop, Bruno, Flutter, Provider, Dio, GitHub.)* See also the matching section in the [sprint index](../README.md).

### What you will learn

- Write a small, secure Dockerfile for a Python web app
- Run migrations automatically and safely at container start
- Orchestrate several local services with Compose and health checks
- Separate development and production configuration
- Create a managed PostgreSQL database and connect over SSL
- Deploy a container from GitHub to a PaaS and read its logs
- Smoke-test a deployment and reason about free-tier limits

### Backend and ops layout

```text
backend/Dockerfile            (S5-01)  image recipe
backend/.dockerignore         (S5-01)
backend/scripts/start.sh      (S5-02)  alembic upgrade head && exec uvicorn
.gitattributes                (S5-02)  keep *.sh with LF line endings
docker-compose.yml            (S5-03)  db + api
backend/app/core/config.py    (S5-06)  production validation, DATABASE_URL normalization
api-collection/environments/cloud.bru  (S5-10)
docs/deployment.md            (S5-11)  first draft; finalized in S6-09
```

| Put this here | Not here |
| ------------- | -------- |
| Build steps and the default command | `Dockerfile` |
| Startup order (migrate, then serve) | `scripts/start.sh` |
| Local service wiring and local-only env overrides | `docker-compose.yml` |
| Real production secrets | Render dashboard **only** |
| Rules about which settings are valid | `core/config.py` |

Do not bake `.env` into the image. Do not run `alembic upgrade head` from your laptop as the normal deploy step—the start script does it.

### Flutter settings layering

```text
screens/settings_screen.dart → providers/settings_provider.dart → storage/settings_storage.dart
                                       └─► ApiClient.setBaseUrl(...)
```

### Out of scope (intentionally later)

| Topic | When it arrives |
| ----- | --------------- |
| `--dart-define` API URL for release builds | Sprint 6 (S6-01) |
| Cold-start and timeout handling in the app | Sprint 6 (S6-02) |
| Android and Windows release builds | Sprint 6 (S6-03, S6-04) |
| Security review document | Sprint 6 (S6-06) |
| Final deployment guide | Sprint 6 (S6-09) |
| Google Cloud Run and Cloud SQL | Stretch S6-S1 |
| Hosting the Flutter web build | **Never Must** |
| Kubernetes, Terraform, multiple regions | **Do not build** |

### Week-by-week map

| Week  | Focus | Ticket IDs | Checkpoint |
| ----- | ----- | ---------- | ---------- |
| **1** | Dockerfile, start script, Compose stack, Flutter settings | S5-01 … S5-05 | `docker compose up --build` runs db + api with migrations; the app plays against it |
| **2** | Production settings, Neon, Render, smoke test, docs | S5-06 … S5-11 | Cloud `/health` is live; Bruno plays a full game against the cloud |

### How the tickets fit together

```text
Week 1                                   Week 2
────────                                 ────────
S5-01 Backend Dockerfile                 S5-06 Production settings
S5-02 Start script with migrations       S5-07 Neon database
S5-03 Full Compose stack                 S5-08 Migrations on Neon
S5-04 Settings storage and provider      S5-09 Render web service
S5-05 Settings screen                    S5-10 Cloud smoke test
                                         S5-11 Deployment notes and Sprint 5 demo
```

Do **Must** tickets first, then **Should** (S5-04, S5-05), then **Stretch** if you have time.

**How to read each ticket:** **New here** explains the concept and lists **Docs & tutorials**. **Your task** states the deliverable. **Instructions** walk through the work. **Stay in scope** keeps later work out of this ticket. **Commit** means create a new Git commit when the ticket is done (ticket ID in the message).

### Ticket index

| ID | Title | Week | Priority | Estimate |
| -- | ----- | ---- | -------- | -------- |
| [S5-01](#s5-01--backend-dockerfile) | Backend Dockerfile | 1 | Must | M |
| [S5-02](#s5-02--start-script-with-migrations) | Start script with migrations | 1 | Must | S |
| [S5-03](#s5-03--full-compose-stack) | Full Compose stack | 1 | Must | M |
| [S5-04](#s5-04--settings-storage-and-provider) | Settings storage and provider | 1 | Should | S |
| [S5-05](#s5-05--settings-screen) | Settings screen | 1 | Should | M |
| [S5-06](#s5-06--production-settings) | Production settings | 2 | Must | M |
| [S5-07](#s5-07--neon-database) | Neon database | 2 | Must | S |
| [S5-08](#s5-08--migrations-on-neon) | Migrations on Neon | 2 | Must | S |
| [S5-09](#s5-09--render-web-service) | Render web service | 2 | Must | M |
| [S5-10](#s5-10--cloud-smoke-test) | Cloud smoke test | 2 | Must | S |
| [S5-11](#s5-11--deployment-notes-and-sprint-5-demo) | Deployment notes and Sprint 5 demo | 2 | Must | S |
| [S5-S1](#s5-s1--render-blueprint) | Render blueprint | — | Stretch | S |
| [S5-S2](#s5-s2--deploy-only-after-ci-passes) | Deploy only after CI passes | — | Stretch | S |

---

## S5-01 — Backend Dockerfile

| Field          | Value |
| -------------- | ----- |
| **Type**       | chore |
| **Week**       | 1 |
| **Priority**   | Must |
| **Estimate**   | M |
| **Depends on** | Sprint 4 complete |

### New here: images, layers, and build context

A **Dockerfile** is a recipe: start from a base image, copy files, install packages, set the start command. `docker build` turns it into an **image**; `docker run` starts a **container** from it. Each instruction creates a **layer** that Docker caches—so copy `requirements.txt` and install packages **before** copying your code. Then a code change does not reinstall every package.

The **build context** is the folder sent to Docker (`backend/`). A **`.dockerignore`** file keeps junk and secrets out of it, just like `.gitignore` does for Git.

| Good practice | Why |
| ------------- | --- |
| `python:3.12-slim` base | Small image, fewer vulnerabilities |
| `PYTHONUNBUFFERED=1` | Logs appear immediately in `docker logs` and on Render |
| `pip install --no-cache-dir` | Smaller image |
| Run as a non-root user | Limits damage if the app is compromised |
| No `.env` in the image | Secrets are passed at run time |

**Docs & tutorials:**

- [FastAPI in containers — Docker](https://fastapi.tiangolo.com/deployment/docker/) — a Dockerfile for FastAPI
- [Docker build best practices](https://docs.docker.com/build/building/best-practices/) — layers, caching, small images
- [Build context and `.dockerignore`](https://docs.docker.com/build/concepts/context/#dockerignore-files) — what gets sent to the build

### Your task

Write `backend/Dockerfile` and `backend/.dockerignore` that build a slim, non-root image running the API on port 8000. Render builds this exact file in S5-09. Your deliverable is an image that starts and answers `/health`.

### Instructions

1. Create `backend/.dockerignore` with `.venv/`, `__pycache__/`, `.pytest_cache/`, `tests/`, `.env`, `*.pyc`.
2. Create `backend/Dockerfile`: `FROM python:3.12-slim`; `ENV PYTHONDONTWRITEBYTECODE=1 PYTHONUNBUFFERED=1`; `WORKDIR /app`; `COPY requirements.txt .`; `RUN pip install --no-cache-dir -r requirements.txt`; `COPY . .`; create and switch to a non-root user; `EXPOSE 8000`; `CMD ["uvicorn", "app.main:app", "--host", "0.0.0.0", "--port", "8000"]`.
3. Build it from the repository root: `docker build -t tictactoe-api ./backend`.
4. Run it against your Compose database. Inside the container `localhost` is the container, so use `host.docker.internal`:

   ```powershell
   docker run --rm -p 8000:8000 --env-file .env `
     -e DATABASE_URL=postgresql+psycopg://tictactoe:tictactoe@host.docker.internal:5432/tictactoe `
     tictactoe-api
   ```

5. Check your work: `http://localhost:8000/health` returns `ok`; `docker image ls tictactoe-api` shows an image of a few hundred MB, not gigabytes; `docker run --rm tictactoe-api ls -a` shows no `.env` or `.venv`.

### Stay in scope

- Leave migrations on start to S5-02 and the Compose `api` service to S5-03.
- Do not add `ENV JWT_SECRET=...` or any other secret to the Dockerfile.

### Hints

- The `--host 0.0.0.0` part matters: `127.0.0.1` inside a container is unreachable from outside it.

### Acceptance criteria

- [ ] `docker build ./backend` succeeds and reuses the dependency layer when only code changes
- [ ] The container runs as a non-root user and serves `/health`
- [ ] `.env`, `.venv`, and tests are not in the image
- [ ] No secrets appear in the Dockerfile

### Suggested paths

`backend/Dockerfile`, `backend/.dockerignore`

### Commit

When this ticket is done, create a **new Git commit** for it. Do not mix unrelated tickets in the same commit. Put `S5-01` in the message, for example `S5-01: short summary`. Never commit `.env` or secrets.

---

## S5-02 — Start script with migrations

| Field          | Value |
| -------------- | ----- |
| **Type**       | chore |
| **Week**       | 1 |
| **Priority**   | Must |
| **Estimate**   | S |
| **Depends on** | S5-01 |

### New here: migrate-then-serve and the `PORT` variable

A fresh database (a new Compose volume, a new Neon project) has no tables. If the API starts before migrations run, every request fails. A small **start script** fixes the order: run `alembic upgrade head`, then start Uvicorn. Alembic only applies migrations that have not run yet, so running it on every start is safe.

Hosting platforms tell your app which port to listen on through the **`PORT`** environment variable (Render uses it). The script uses `${PORT:-8000}`: Render's value in the cloud, 8000 locally.

`exec` replaces the shell with Uvicorn, so stop signals from Docker reach the server directly and shutdown is clean.

**Docs & tutorials:**

- [Alembic tutorial — Running our first migration](https://alembic.sqlalchemy.org/en/latest/tutorial.html#running-our-first-migration) — `upgrade head`
- [Render — Web services: port binding](https://render.com/docs/web-services#port-binding) — the `PORT` variable
- [Dockerfile reference — CMD](https://docs.docker.com/reference/dockerfile/#cmd) — exec form

### Your task

Add `backend/scripts/start.sh` that migrates and then serves on `$PORT`, and make it the image's default command. Your deliverable is a container that prepares its own database schema.

### Instructions

1. Create `backend/scripts/start.sh`:

   ```sh
   #!/bin/sh
   set -e
   alembic upgrade head
   exec uvicorn app.main:app --host 0.0.0.0 --port "${PORT:-8000}" --proxy-headers
   ```

2. Create `.gitattributes` in the repository root with `*.sh text eol=lf`, then run `git add --renormalize .`.
3. Change the Dockerfile `CMD` to `["sh", "scripts/start.sh"]`.
4. Rebuild the image and run it against an **empty** database (for example after `docker compose down -v` and `docker compose up -d db`).
5. Check your work: the container log shows Alembic's `Running upgrade ... -> ...` lines, then Uvicorn's startup line; `/health` works and the tables exist.

### Stay in scope

- Leave Compose wiring to S5-03.
- Do not seed demo data in the start script.

### Hints

- If the container fails with `sh: 1: set: Illegal option -` or `\r: not found`, the script has Windows line endings—`.gitattributes` prevents that.

### Acceptance criteria

- [ ] The image's default command runs migrations and then Uvicorn
- [ ] The port comes from `PORT` with a default of 8000
- [ ] `start.sh` is stored with LF line endings
- [ ] A container on an empty database creates all tables before serving

### Suggested paths

`backend/scripts/start.sh`, `backend/Dockerfile`, `.gitattributes`

### Commit

When this ticket is done, create a **new Git commit** for it. Do not mix unrelated tickets in the same commit. Put `S5-02` in the message, for example `S5-02: short summary`. Never commit `.env` or secrets.

---

## S5-03 — Full Compose stack

| Field          | Value |
| -------------- | ----- |
| **Type**       | chore |
| **Week**       | 1 |
| **Priority**   | Must |
| **Estimate**   | M |
| **Depends on** | S5-02 |

### New here: service networking and startup order

Compose puts all services on one private **network** where each service is reachable by its **name**. The API container connects to `db:5432`, not `localhost:5432`. That is why the `api` service overrides `DATABASE_URL` while still reading the rest of `.env`.

`depends_on` with `condition: service_healthy` makes Compose wait for the database health check from S1-08 before starting the API, so the start script's migrations do not fail on a database that is still booting.

| Running the API… | `DATABASE_URL` host |
| ---------------- | ------------------- |
| With Uvicorn on your machine | `localhost` |
| In Compose | `db` |
| On Render | Neon host name |

**Docs & tutorials:**

- [Networking in Compose](https://docs.docker.com/compose/how-tos/networking/) — service names as host names
- [Control startup order in Compose](https://docs.docker.com/compose/how-tos/startup-order/) — `depends_on` with `service_healthy`
- [Compose — Set environment variables](https://docs.docker.com/compose/how-tos/environment-variables/set-environment-variables/) — `env_file` vs `environment`

### Your task

Add an `api` service to `docker-compose.yml` that builds the backend image and starts after the database is healthy. Your deliverable is a one-command local stack.

### Instructions

1. In `docker-compose.yml`, add `api` with `build: ./backend`, `env_file: .env`, and `ports: ["8000:8000"]`.
2. Under `environment`, override `DATABASE_URL: postgresql+psycopg://${POSTGRES_USER}:${POSTGRES_PASSWORD}@db:5432/${POSTGRES_DB}`.
3. Add `depends_on: { db: { condition: service_healthy } }`.
4. Run `docker compose down -v` and then `docker compose up --build`.
5. Check your work: the logs show the database becoming healthy, then the API migrating and starting. `/health` works, and the Flutter app plays a full game against it. Stop the stack with `Ctrl+C` and start it again without `-v`: data is still there.

### Stay in scope

- Keep running Uvicorn directly for daily development; Compose is the reproducible way to run the whole stack.
- Leave the cloud deployment to S5-09.

### Hints

- If port 8000 is busy, stop your local Uvicorn first—both cannot listen on the same port.

### Acceptance criteria

- [ ] `docker compose up --build` starts `db` and `api` from a clean state
- [ ] The API waits for the database health check
- [ ] The API connects to `db`, while local Uvicorn still uses `localhost`
- [ ] The Flutter app works against the containerized API

### Suggested paths

`docker-compose.yml`, `README.md`

### Commit

When this ticket is done, create a **new Git commit** for it. Do not mix unrelated tickets in the same commit. Put `S5-03` in the message, for example `S5-03: short summary`. Never commit `.env` or secrets.

---

## S5-04 — Settings storage and provider

| Field          | Value |
| -------------- | ----- |
| **Type**       | feature |
| **Week**       | 1 |
| **Priority**   | Should |
| **Estimate**   | S |
| **Depends on** | Sprint 4 complete |

### New here: runtime configuration in a client app

Until now the API address came from `config.dart`'s platform default. Soon the same installed app must reach a **cloud** URL, and during the demo you may want to switch between local and cloud without rebuilding. A **saved override** solves that: if the user saved a URL, use it; otherwise use the default.

| Source | Priority | Arrives in |
| ------ | -------- | ---------- |
| Saved override (settings screen) | Highest | S5-04 / S5-05 |
| Build-time `--dart-define=API_BASE_URL` | Middle | S6-01 |
| Platform default (`10.0.2.2` / `localhost`) | Lowest | S1-11 |

When the URL changes, the **one** `Dio` instance must update its `baseUrl`, so `ApiClient` gets a `setBaseUrl` method.

**Docs & tutorials:**

- [Store key-value data on disk (Flutter cookbook)](https://docs.flutter.dev/cookbook/persistence/key-value) — saving settings
- [ThemeMode enum](https://api.flutter.dev/flutter/material/ThemeMode.html) — system, light, dark

### Your task

Create `SettingsStorage` and `SettingsProvider` holding the API URL override and theme mode, and make `ApiClient` follow the chosen URL. Your deliverable is the settings logic the screen in S5-05 uses.

### Instructions

1. Create `lib/storage/settings_storage.dart` with keys `api_base_url_override` and `theme_mode`, and methods to load, save, and clear each.
2. Create `lib/providers/settings_provider.dart` with `apiBaseUrl` (override or `defaultApiBaseUrl()`), `hasOverride`, `themeMode`, `setApiBaseUrl(String)`, `resetApiBaseUrl()`, and `setThemeMode(ThemeMode)`.
3. Add `setBaseUrl(String url)` to `ApiClient` that sets `dio.options.baseUrl`. Call it from `SettingsProvider` whenever the URL changes, and once at startup after loading settings in `main.dart`.
4. Register `SettingsProvider` in `app.dart`; set `MaterialApp.themeMode` from it and add a `darkTheme` built with `ColorScheme.fromSeed(..., brightness: Brightness.dark)`.
5. Add a unit test for the URL priority (override beats default; reset returns to default).
6. Check your work: temporarily set an override in code to your machine's LAN IP and confirm requests go there; remove the temporary code.

### Stay in scope

- Leave the screen to S5-05 and `--dart-define` to S6-01.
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

When this ticket is done, create a **new Git commit** for it. Do not mix unrelated tickets in the same commit. Put `S5-04` in the message, for example `S5-04: short summary`. Never commit `.env` or secrets.

---

## S5-05 — Settings screen

| Field          | Value |
| -------------- | ----- |
| **Type**       | feature |
| **Week**       | 1 |
| **Priority**   | Should |
| **Estimate**   | M |
| **Depends on** | S5-04 |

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

- Leave the cloud URL as a build-time default to S6-01.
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

When this ticket is done, create a **new Git commit** for it. Do not mix unrelated tickets in the same commit. Put `S5-05` in the message, for example `S5-05: short summary`. Never commit `.env` or secrets.

---

## S5-06 — Production settings

| Field          | Value |
| -------------- | ----- |
| **Type**       | feature |
| **Week**       | 2 |
| **Priority**   | Must |
| **Estimate**   | M |
| **Depends on** | S5-03 |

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

- Leave rate limiting and other hardening ideas to the S6-06 security review.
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

When this ticket is done, create a **new Git commit** for it. Do not mix unrelated tickets in the same commit. Put `S5-06` in the message, for example `S5-06: short summary`. Never commit `.env` or secrets.

---

## S5-07 — Neon database

| Field          | Value |
| -------------- | ----- |
| **Type**       | chore |
| **Week**       | 2 |
| **Priority**   | Must |
| **Estimate**   | S |
| **Depends on** | S5-06 |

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

1. Create a Neon account and a project named `tictactoe`, choosing a region in Europe (for example Frankfurt) so it is close to the Render region you pick in S5-09.
2. Copy the **direct** connection string. Store it in a password manager or a local, gitignored file—**not** in the repository.
3. Connect with DBeaver or pgAdmin (S2-12) or the Neon SQL editor and run `select version();`.
4. Start `docs/deployment.md` with a few notes: the region, database name, and the free-tier limits you checked (no passwords). S5-11 turns the notes into a proper draft.
5. Check your work: the query returns a PostgreSQL version string.

### Stay in scope

- Leave creating tables to S5-08.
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

When this ticket is done, create a **new Git commit** for it. Do not mix unrelated tickets in the same commit. Put `S5-07` in the message, for example `S5-07: short summary`. Never commit `.env` or secrets.

---

## S5-08 — Migrations on Neon

| Field          | Value |
| -------------- | ----- |
| **Type**       | chore |
| **Week**       | 2 |
| **Priority**   | Must |
| **Estimate**   | S |
| **Depends on** | S5-07 |

### New here: one migration history, many databases

Your Alembic migrations are the single source of truth for the schema. The same files create the tables in your Compose volume, in CI, and on Neon. Running them once from your laptop now proves the connection string, SSL, and migrations all work **before** you add Render into the picture—so if something fails in S5-09, you know it is not the database.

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

- Leave deploying the API to S5-09.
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

When this ticket is done, create a **new Git commit** for it. Do not mix unrelated tickets in the same commit. Put `S5-08` in the message, for example `S5-08: short summary`. Never commit `.env` or secrets.

---

## S5-09 — Render web service

| Field          | Value |
| -------------- | ----- |
| **Type**       | chore |
| **Week**       | 2 |
| **Priority**   | Must |
| **Estimate**   | M |
| **Depends on** | S5-08 |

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

- Leave the full game test against the cloud to S5-10.
- Leave the Render Blueprint file to stretch S5-S1.
- Do not reuse your local `JWT_SECRET`.

### Hints

- If the deploy fails at startup, read the logs from the bottom: a settings validation error (S5-06) or a database connection error tells you exactly which variable is wrong.

### Acceptance criteria

- [ ] Render builds the backend from `backend/Dockerfile`
- [ ] `/health` returns `ok` over HTTPS
- [ ] All secrets are set in Render, not in the repository
- [ ] Pushing to `main` triggers a new deploy

### Suggested paths

`backend/Dockerfile`, `docs/deployment.md`

### Commit

When this ticket is done, create a **new Git commit** for it. Do not mix unrelated tickets in the same commit. Put `S5-09` in the message, for example `S5-09: short summary`. Never commit `.env` or secrets.

---

## S5-10 — Cloud smoke test

| Field          | Value |
| -------------- | ----- |
| **Type**       | test |
| **Week**       | 2 |
| **Priority**   | Must |
| **Estimate**   | S |
| **Depends on** | S5-09 |

### New here: smoke testing a deployment

A **smoke test** is a short, end-to-end check right after a deploy: "does the main flow work at all?" It does not replace your pytest suite; it catches deployment problems—wrong env vars, missing migrations, SSL issues—that unit tests cannot see.

Your Bruno collection already plays the whole Milestone 1 flow. A second **environment** pointing at the Render URL turns it into a cloud smoke test you can run after every deploy.

**Docs & tutorials:**

- [Bruno documentation](https://docs.usebruno.com/) — environments
- [Render — Logs](https://render.com/docs/logging) — reading runtime logs while testing

### Your task

Add a `cloud` environment to the Bruno collection and run the full flow against Render. Your deliverable is a passing cloud smoke test and a short results note.

### Instructions

1. In `api-collection/`, add an environment `cloud` with `baseUrl = https://<your-service>.onrender.com`. (If you skipped S3-16, write the same flow as numbered `/docs` steps.)
2. Use cloud-only demo usernames (for example `demo_alice`, `demo_bob`) and demo passwords that you use nowhere else.
3. Run the collection. Note the time of the first request if the service was asleep.
4. In Neon, confirm the new rows in `users`, `games`, and `moves`.
5. Write the results in `docs/demos/sprint-05.md`: date, deploy commit, pass/fail per step, and the cold-start time you observed.
6. Check your work: every request in the collection passes against the cloud.

### Stay in scope

- Leave the Flutter-against-cloud test with release builds to S6-05.
- Do not load-test the free tier.

### Hints

- If the first request times out, wait and retry—the free instance may still be waking up. S6-02 handles this in the app.

### Acceptance criteria

- [ ] The full game flow passes against the Render URL
- [ ] Data appears in Neon
- [ ] Results and the observed cold-start time are written down
- [ ] No real passwords are used or committed

### Suggested paths

`api-collection/environments/cloud.bru`, `docs/demos/sprint-05.md`

### Commit

When this ticket is done, create a **new Git commit** for it. Do not mix unrelated tickets in the same commit. Put `S5-10` in the message, for example `S5-10: short summary`. Never commit `.env` or secrets.

---

## S5-11 — Deployment notes and Sprint 5 demo

| Field          | Value |
| -------------- | ----- |
| **Type**       | docs |
| **Week**       | 2 |
| **Priority**   | Must |
| **Estimate**   | S |
| **Depends on** | S5-10 |

### New here: documenting infrastructure

Cloud setup happens in web dashboards, so it leaves no trace in your code. If you do not write it down now, nobody—including you in four weeks—will remember which region, settings, and variables you chose. A **deployment doc** records the setup step by step, without secrets. Sprint 6 (S6-09) turns this draft into the final guide.

**Docs & tutorials:**

- [Render — Environment variables and secrets](https://render.com/docs/configure-environment-variables) — what to list (names, not values)
- [Docker Compose quickstart](https://docs.docker.com/compose/gettingstarted/) — wording for the local stack section

### Your task

Write the first draft of `docs/deployment.md`, update the README with the Compose and cloud sections, and complete the Sprint 5 demo notes. Your deliverable is documentation that lets a classmate reproduce your deployment.

### Instructions

1. Turn the notes in `docs/deployment.md` into a structured draft with sections: **Architecture** (Render + Neon), **Neon setup**, **Render setup** (every setting from S5-09), **Environment variables** (names and meaning, no values), **Migrations** (start script), **Free-tier notes**, **Troubleshooting**.
2. In the README, add **Run with Docker Compose** (`docker compose up --build`) and **Cloud backend** (the public URL and a link to `docs/deployment.md`).
3. Complete `docs/demos/sprint-05.md` with the demo flow from "What success looks like".
4. If you did S5-05, document how to point the app at the cloud through the settings screen.
5. Check your work: a classmate reads `docs/deployment.md` and can explain where every variable is set—without seeing any secret value.

### Stay in scope

- Leave the final architecture document to S6-08 and the final deployment guide to S6-09.

### Hints

- Search your docs for `neon.tech`, `postgresql://`, and `JWT_SECRET=` before committing to make sure no real value slipped in.

### Acceptance criteria

- [ ] `docs/deployment.md` describes Neon and Render setup step by step
- [ ] Environment variables are listed by name and purpose, with no values
- [ ] The README covers Compose and the cloud URL
- [ ] The Sprint 5 demo notes are complete

### Suggested paths

`docs/deployment.md`, `docs/demos/sprint-05.md`, `README.md`

### Commit

When this ticket is done, create a **new Git commit** for it. Do not mix unrelated tickets in the same commit. Put `S5-11` in the message, for example `S5-11: short summary`. Never commit `.env` or secrets.

---

## Stretch tickets

Optional extras after Must/Should. Same ticket shape; skip them if you are out of time.

## S5-S1 — Render blueprint

| Field          | Value |
| -------------- | ----- |
| **Type**       | chore |
| **Week**       | — |
| **Priority**   | Stretch |
| **Estimate**   | S |
| **Depends on** | S5-09 |

### New here: infrastructure as code

A **Render Blueprint** (`render.yaml`) describes your services in a file, so the setup lives in Git instead of only in the dashboard. Secrets are still never written in the file: mark them `sync: false` (entered in the dashboard) or `generateValue: true` (Render creates a random value).

**Docs & tutorials:**

- [Render — Blueprint YAML reference](https://render.com/docs/blueprint-spec) — services and env vars
- [Render — Infrastructure as code](https://render.com/docs/infrastructure-as-code) — how Blueprints sync

### Your task

Write `render.yaml` describing the web service from S5-09. Your deliverable is a Blueprint that can recreate the service.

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

When this ticket is done, create a **new Git commit** for it. Do not mix unrelated tickets in the same commit. Put `S5-S1` in the message, for example `S5-S1: short summary`. Never commit `.env` or secrets.

---

## S5-S2 — Deploy only after CI passes

| Field          | Value |
| -------------- | ----- |
| **Type**       | chore |
| **Week**       | — |
| **Priority**   | Stretch |
| **Estimate**   | S |
| **Depends on** | S5-09, S3-15 |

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

When this ticket is done, create a **new Git commit** for it. Do not mix unrelated tickets in the same commit. Put `S5-S2` in the message, for example `S5-S2: short summary`. Never commit `.env` or secrets.

---

## Related

- Index: [../README.md](../README.md)
- Previous tickets: [sprint-04-tickets.md](sprint-04-tickets.md)
- Next tickets: [sprint-06-tickets.md](sprint-06-tickets.md) (cloud client, release, and final demo)
