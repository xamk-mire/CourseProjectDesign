# Sprint 5 tickets — Containers and the Flutter game client (Milestone 2)

Backlog for Sprint 5 ([index](../README.md)). Copy tickets into your issue tracker if you like; keep the IDs (`S5-01`, …) in branch and PR titles.

## Your task for Sprint 5

The back room of the cafe is finished and members can sign in at the front desk. But guests still have to shout their moves through a hatch (Bruno and `/docs`), and the whole cafe only runs on your own computer with hand-started parts. Sprint 5 does two things. First it **packs the back room into a portable kiosk**: a Docker image that runs the same way everywhere, started together with the database by one command. Then it builds the **front room**: the Flutter screens where players open or join a table, see the board, tap a cell, and read the **scorebook** on the wall.

This sprint gets **three weeks**. Week 1 writes the **Dockerfile**, a start script that runs **migrations before the server starts**, and the full **Compose** stack, then starts the game client with the game repository and the home screen for **create** and **join**. Week 2 is about **playing**: a game provider, the board widget, submitting moves, and **polling** so each client sees the other's moves. Week 3 is about **polish and proof**: a clear status banner, loading and error states, the history and stats screen, tests, and the two-client demo.

At the end you reach **Milestone 2**: a working Tic-Tac-Toe game where two clients—for example the Android emulator and a Windows or Chrome window—play the same session against the backend running in Docker Compose.

```text
docker compose up --build
  db  (postgres:16, volume pgdata)
  api (backend/Dockerfile) ── scripts/start.sh: alembic upgrade head → uvicorn
                ▲
                │ HTTP + JWT
HomeScreen (create / join)  ─► GameRepository ──────────────────────┐
GameScreen + BoardWidget    ─► GameProvider (Timer every 2 s) ─► GameRepository ─┼─► ApiClient (Dio + AuthInterceptor)
HistoryScreen               ─► HistoryProvider ─► HistoryRepository ─┘
```

**Teaching rules:**

- **One image everywhere.** The image you run with Compose is built from the same `backend/Dockerfile` that the cloud builds in Sprint 6.
- **Migrations run before the server accepts traffic**, from `scripts/start.sh`, on every start.
- **Inside a container, `localhost` is the container itself.** The API reaches the database at host name `db` in Compose.
- **The board on screen is always the server's board.** Do not draw an X before the server confirms the move; disable the board while a move is being sent instead.
- **Every `Timer` is cancelled** when the game ends or the screen closes. A forgotten timer keeps polling forever.

### Prerequisites from Sprint 4

- All game endpoints work, including player history; errors use `{"detail": ..., "code": ...}` with the codes listed in `docs/api.md`.
- CI is green; the Milestone 1 demo plays a full game.
- The backend reads all configuration from `core/config.py`; `.env.example` is complete.
- In the Flutter app, register, login, auto-login, and logout work; `flutter test` passes.

If those are missing, finish [Sprint 4 tickets](sprint-04-tickets.md) first.

### What success looks like

When you finish Sprint 5, you should be able to demo:

1. After `docker compose down -v`, running `docker compose up --build` starts `db` and `api`; the API log shows migrations running, and `http://localhost:8000/health` returns `ok`.
2. On the Android emulator, log in as `alice`; on a second client (Windows or Chrome), log in as `bob`.
3. Alice taps **New game** and sees "Waiting for opponent" with the game code.
4. Bob types the code and taps **Join**; both screens show the board within about 2 seconds, and Alice's banner says "Your turn".
5. They take turns by tapping cells. Tapping when it is not your turn does nothing; each move appears on the other screen within about 2 seconds.
6. When the game ends, both banners show the result ("You won!", "You lost", or "Draw") and polling stops.
7. Both players open **History** and see the finished game and updated stats.
8. Stopping the API (`docker compose stop api`) shows a clear error with a Retry button instead of a crash. `flutter test` passes.

That demo unlocks Sprint 6 (cloud deployment and documentation).

**Suggested demo flow:** `docker compose down -v` → `docker compose up --build` → `/health` → emulator: register alice → Windows/Chrome: register bob → alice: New game → bob: Join with code → play to a win → both: History → `docker compose stop api` → see error → `docker compose start api` → Retry.

### New tools & technologies

| Tool / technology | Role in this sprint |
| ----------------- | ------------------- |
| **Dockerfile** | Recipe for the backend image |
| **`.dockerignore`** | Keeps `.venv`, test caches, and secrets out of the image |
| **Docker Compose (multi-service)** | `db` + `api` with health-based startup order |
| **`GridView`** | The 3×3 board |
| **`dart:async` `Timer`** | Polling the game state |
| **`AppLifecycleListener`** | Pausing polling when the app goes to the background |
| **flutter_test + mocktail** | Widget tests and provider tests with fake repositories |

*(Carried forward: FastAPI, Alembic, Docker Desktop, Flutter, Dart, Material 3, Dio, Provider, the backend from Sprints 1–4.)* See also the matching section in the [sprint index](../README.md).

### What you will learn

- Write a small, secure Dockerfile for a Python web app
- Run migrations automatically and safely at container start
- Orchestrate several local services with Compose and health checks
- Build reusable widgets and a screen driven by a provider
- Poll a server safely with timers and lifecycle awareness
- Show loading, empty, and error states instead of blank screens
- Test widgets and providers without a running backend

### Ops and Flutter layout

```text
backend/Dockerfile            (S5-01)  image recipe
backend/.dockerignore         (S5-01)
backend/scripts/start.sh      (S5-02)  alembic upgrade head && exec uvicorn
.gitattributes                (S5-02)  keep *.sh with LF line endings
docker-compose.yml            (S5-03)  db + api

lib/screens/{home,game,history}_screen.dart, lib/widgets/{board,status_banner,error_view}.dart
   → lib/providers/{game,history}_provider.dart
      → lib/repositories/{game,history}_repository.dart
         → lib/api/api_client.dart
```

| Put this here | Not here |
| ------------- | -------- |
| Build steps and the default command | `Dockerfile` |
| Startup order (migrate, then serve) | `scripts/start.sh` |
| Local service wiring and local-only env overrides | `docker-compose.yml` |
| `Dio` calls, URL paths, JSON → model | `repositories/` |
| State (`isLoading`, `game`, `error`), timers, "can I tap now?" | `providers/` |
| Layout, taps, snack bars, navigation | `screens/`, `widgets/` |

Do not bake `.env` into the image. Do not put `Dio` or URLs in a screen, and do not put `BuildContext` or widgets in a provider.

### Polling without pain

| Rule | Why |
| ---- | --- |
| Poll every 2 seconds only while the game screen is open | Saves battery and server requests |
| Skip a tick if the previous request has not finished | Avoids overlapping requests and out-of-order updates |
| Ignore poll results while a move is being submitted | The move response is newer |
| Stop when `status == "finished"` | Nothing will change anymore |
| Pause when the app goes to the background; refresh on resume | The OS may freeze timers anyway |

### Out of scope (intentionally later)

| Topic | When it arrives |
| ----- | --------------- |
| Production settings, Neon, Render | Sprint 6 (S6-01 … S6-05) |
| Settings screen (API URL override, theme) | Sprint 6 (S6-06, S6-07) |
| Build-time API URL with `--dart-define` | Optional Sprint 7 (S7-01) |
| Slow cloud cold starts and timeouts | Optional Sprint 7 (S7-02) |
| Release APK and Windows build | Optional Sprint 7 (S7-03, S7-04) |
| Leaderboard screen | Stretch S7-S3 (optional Sprint 7) |
| WebSockets | Stretch spike S5-S3 |
| Encrypted token storage (`flutter_secure_storage`) | **Never Must** (trade-off documented in S6-12) |
| Animations, sounds, custom game art | **Never Must** |
| Kubernetes, Terraform | **Do not build** |

### Week-by-week map

| Week  | Focus | Ticket IDs | Checkpoint |
| ----- | ----- | ---------- | ---------- |
| **1** | Dockerfile, start script, Compose stack, game repository, create and join | S5-01 … S5-05 | `docker compose up --build` runs db + api with migrations; Alice creates and Bob joins from the app |
| **2** | Game provider, board, moves, polling | S5-06 … S5-09 | Two clients play a full game against the Compose backend |
| **3** | Status banner, UI states, history, tests, demo | S5-10 … S5-14 | **Milestone 2** demo including history; `flutter test` green |

### How the tickets fit together

```text
Week 1                                   Week 2                            Week 3
────────                                 ────────                          ────────
S5-01 Backend Dockerfile                 S5-06 Game provider               S5-10 Game status banner
S5-02 Start script with migrations       S5-07 Board widget                S5-11 Loading error and empty states
S5-03 Full Compose stack                 S5-08 Game screen and moves       S5-12 History and stats screen
S5-04 Game repository                    S5-09 Polling the game state      S5-13 Widget and provider tests
S5-05 Home screen create and join                                          S5-14 Two-client demo write-up
```

Do **Must** tickets first (this sprint has no **Should** tickets), then **Stretch** if you have time.

**How to read each ticket:** **New here** explains the concept and lists **Docs & tutorials**. **Your task** states the deliverable. **Instructions** walk through the work. **Stay in scope** keeps later work out of this ticket. **Commit** means create a new Git commit when the ticket is done (ticket ID in the message).

### Ticket index

| ID | Title | Week | Priority | Estimate |
| -- | ----- | ---- | -------- | -------- |
| [S5-01](#s5-01--backend-dockerfile) | Backend Dockerfile | 1 | Must | M |
| [S5-02](#s5-02--start-script-with-migrations) | Start script with migrations | 1 | Must | S |
| [S5-03](#s5-03--full-compose-stack) | Full Compose stack | 1 | Must | M |
| [S5-04](#s5-04--game-repository) | Game repository | 1 | Must | S |
| [S5-05](#s5-05--home-screen-create-and-join) | Home screen create and join | 1 | Must | M |
| [S5-06](#s5-06--game-provider) | Game provider | 2 | Must | M |
| [S5-07](#s5-07--board-widget) | Board widget | 2 | Must | M |
| [S5-08](#s5-08--game-screen-and-moves) | Game screen and moves | 2 | Must | M |
| [S5-09](#s5-09--polling-the-game-state) | Polling the game state | 2 | Must | M |
| [S5-10](#s5-10--game-status-banner) | Game status banner | 3 | Must | S |
| [S5-11](#s5-11--loading-error-and-empty-states) | Loading error and empty states | 3 | Must | M |
| [S5-12](#s5-12--history-and-stats-screen) | History and stats screen | 3 | Must | M |
| [S5-13](#s5-13--widget-and-provider-tests) | Widget and provider tests | 3 | Must | M |
| [S5-14](#s5-14--two-client-demo-write-up) | Two-client demo write-up | 3 | Must | S |
| [S5-S1](#s5-s1--flutter-ci-job) | Flutter CI job | — | Stretch | S |
| [S5-S2](#s5-s2--copy-and-share-game-code) | Copy and share game code | — | Stretch | S |
| [S5-S3](#s5-s3--websockets-spike) | WebSockets spike | — | Stretch | L |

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

Write `backend/Dockerfile` and `backend/.dockerignore` that build a slim, non-root image running the API on port 8000. Render builds this exact file in S6-04. Your deliverable is an image that starts and answers `/health`.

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
- Leave the cloud deployment to S6-04.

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

## S5-04 — Game repository

| Field          | Value |
| -------------- | ----- |
| **Type**       | feature |
| **Week**       | 1 |
| **Priority**   | Must |
| **Estimate**   | S |
| **Depends on** | S4-10 |

### New here: one repository per backend area

A **repository** in Flutter is the client-side mirror of the backend's routers: one method per endpoint, returning model objects or throwing `ApiException`. Providers depend on the repository, not on Dio—so in tests (S5-13) you can hand a provider a fake repository and test it without a server.

| Method | Endpoint |
| ------ | -------- |
| `createGame()` | `POST /api/games` |
| `getGame(code)` | `GET /api/games/{code}` |
| `joinGame(code)` | `POST /api/games/{code}/join` |
| `submitMove(code, position)` | `POST /api/games/{code}/moves` |

**Docs & tutorials:**

- [Flutter app architecture — Data layer](https://docs.flutter.dev/app-architecture/guide#data-layer) — repositories and services
- [dio package](https://pub.dev/packages/dio) — `post` with a JSON body

### Your task

Create `GameRepository` with the four methods above. Your deliverable is the data layer for the game screens.

### Instructions

1. Create `lib/repositories/game_repository.dart` with the four methods, each wrapped in `guard` and returning `Game` via `Game.fromJson`.
2. Upper-case and trim the code before building the URL.
3. Register `GameRepository` in the `MultiProvider` in `app.dart` (as a plain `Provider`, not a `ChangeNotifier`).
4. Check your work: temporarily call `createGame()` from a debug button on the home screen and print the code; then remove the debug button.

### Stay in scope

- Leave move history (`GET .../moves`) out; no screen in core needs it.
- Leave `HistoryRepository` to S5-12.

### Hints

- Keep the methods thin—no state, no caching. State belongs in providers.

### Acceptance criteria

- [ ] All four methods return `Game` or throw `ApiException`
- [ ] No widget or provider builds game URLs itself
- [ ] The repository is available through Provider

### Suggested paths

`app/lib/repositories/game_repository.dart`, `app/lib/app.dart`

### Commit

When this ticket is done, create a **new Git commit** for it. Do not mix unrelated tickets in the same commit. Put `S5-04` in the message, for example `S5-04: short summary`. Never commit `.env` or secrets.

---

## S5-05 — Home screen create and join

| Field          | Value |
| -------------- | ----- |
| **Type**       | feature |
| **Week**       | 1 |
| **Priority**   | Must |
| **Estimate**   | M |
| **Depends on** | S4-11, S5-04 |

### New here: navigation with arguments

The home screen is the lobby: **New game** or **Join with a code**. Both end by opening the game screen for one specific game. Named routes can carry an **argument**: `Navigator.pushNamed(context, '/game', arguments: code)`, and the game screen reads it with `ModalRoute.of(context)!.settings.arguments`.

The join field should help the user: force upper case, limit to 6 characters, and validate the length before calling the server. Server errors still matter—`game_not_found`, `game_not_joinable`, and `cannot_join_own_game` each get a clear message from S4-07.

**Docs & tutorials:**

- [Pass arguments to a named route](https://docs.flutter.dev/cookbook/navigation/navigate-with-arguments) — `arguments` and `ModalRoute`
- [TextField `inputFormatters` and `textCapitalization`](https://api.flutter.dev/flutter/material/TextField-class.html) — shaping user input
- [Material 3 buttons](https://api.flutter.dev/flutter/material/FilledButton-class.html) — `FilledButton`, `OutlinedButton`

### Your task

Turn the home screen into a lobby with **New game** and **Join game** that open the game screen. Your deliverable is the entry point to every game.

### Instructions

1. In `HomeScreen`, add a **New game** `FilledButton` that calls `GameRepository.createGame()` and then `Navigator.pushNamed(context, '/game', arguments: game.code)`.
2. Add a join section: a `TextField` (6 characters max, `textCapitalization: TextCapitalization.characters`, a formatter allowing only letters and digits) and a **Join** button that calls `joinGame(code)` and navigates the same way.
3. Show a progress indicator on the pressed button while the request runs, and show `ApiException.message` in a `SnackBar` on failure.
4. Register the `'/game'` route in `app.dart` with a placeholder `GameScreen` that shows the code (S5-08 completes it).
5. Keep the Sprint 1 API status as a small line at the bottom of the screen, or remove it if you prefer.
6. Check your work: Alice creates a game and sees the placeholder with the code; Bob joins it; Bob trying a wrong code sees "No game with that code".

### Stay in scope

- Leave a list of open games out (that is backend stretch S3-S1).
- Leave the history button until S5-12 adds the screen.

### Hints

- Because this screen calls a repository directly for one-off actions, keep that logic in a small helper method; if it grows, move it into a `LobbyProvider`.

### Acceptance criteria

- [ ] **New game** creates a game and opens the game screen with its code
- [ ] **Join** validates the code, joins, and opens the game screen
- [ ] Join errors show friendly messages from `ApiException`
- [ ] Buttons show progress and cannot be double-tapped

### Suggested paths

`app/lib/screens/home_screen.dart`, `app/lib/screens/game_screen.dart`, `app/lib/app.dart`

### Commit

When this ticket is done, create a **new Git commit** for it. Do not mix unrelated tickets in the same commit. Put `S5-05` in the message, for example `S5-05: short summary`. Never commit `.env` or secrets.

---

## S5-06 — Game provider

| Field          | Value |
| -------------- | ----- |
| **Type**       | feature |
| **Week**       | 2 |
| **Priority**   | Must |
| **Estimate**   | M |
| **Depends on** | S5-04 |

### New here: screen-scoped state

`AuthProvider` lives for the whole app. A `GameProvider` should live only as long as **one game screen**: created when the screen opens, disposed when it closes. Create it with `ChangeNotifierProvider(create: ...)` inside the game route, and Provider calls `dispose()` for you when the screen is popped. That is where S5-09 will stop the polling timer.

| Field / method | Purpose |
| -------------- | ------- |
| `game`, `isLoading`, `errorMessage` | What to draw |
| `isSubmitting` | Disable the board during a move |
| `canPlay(position)` | `game.isMyTurn && cell empty && !isSubmitting` |
| `load()` | First fetch (shows spinner) |
| `submitMove(position)` | Send the move, replace `game` with the response |

**Docs & tutorials:**

- [provider package — ChangeNotifierProvider](https://pub.dev/packages/provider) — `create` and automatic `dispose`
- [ChangeNotifier class](https://api.flutter.dev/flutter/foundation/ChangeNotifier-class.html) — `notifyListeners` and `dispose`

### Your task

Create `GameProvider` for one game code with loading, submitting, and error state. Your deliverable is the state object the game screen draws from.

### Instructions

1. Create `lib/providers/game_provider.dart` with a constructor taking `GameRepository` and `String code`.
2. Add fields and methods from the table. `load()` sets `isLoading`, calls `getGame`, and stores `game` or `errorMessage`.
3. `submitMove(position)` returns early if `!canPlay(position)`; otherwise sets `isSubmitting`, calls `submitMove`, replaces `game`, and on `ApiException` sets `errorMessage` and reloads the game so the screen shows the server's truth.
4. Add a `clearError()` method so the screen can dismiss a shown error.
5. Check your work: you test this provider properly in S5-13; for now, wire it into the placeholder game screen and print `game.board` after `load()`.

### Stay in scope

- Leave the timer and polling to S5-09.
- Do not draw an X before the server responds.

### Hints

- Guard every `notifyListeners()` after an `await` with a `_disposed` flag, or the app may throw "used after being disposed" when the user leaves mid-request.

### Acceptance criteria

- [ ] `GameProvider` loads a game and exposes `game`, `isLoading`, `isSubmitting`, `errorMessage`
- [ ] `submitMove` refuses moves that `canPlay` rejects and never updates the board optimistically
- [ ] After a failed move the provider reloads the game
- [ ] No `BuildContext` or widgets inside the provider

### Suggested paths

`app/lib/providers/game_provider.dart`

### Commit

When this ticket is done, create a **new Git commit** for it. Do not mix unrelated tickets in the same commit. Put `S5-06` in the message, for example `S5-06: short summary`. Never commit `.env` or secrets.

---

## S5-07 — Board widget

| Field          | Value |
| -------------- | ----- |
| **Type**       | feature |
| **Week**       | 2 |
| **Priority**   | Must |
| **Estimate**   | M |
| **Depends on** | S4-06 |

### New here: presentational widgets

A **presentational widget** draws what it is given and reports taps through callbacks; it knows nothing about providers or the network. That makes it reusable (the history screen could show a final board) and easy to test (S5-13).

```dart
BoardWidget(
  board: game.board,               // "X...O...."
  enabled: game.isMyTurn && !provider.isSubmitting,   // false while waiting, submitting, or not your turn
  onCellTap: provider.submitMove,  // receives 0..8
)
```

A `GridView.count(crossAxisCount: 3)` inside an `AspectRatio(aspectRatio: 1)` gives a square board that scales on phones, desktops, and browsers. Add **`Semantics`** labels ("Row 1, column 2, empty") so screen readers can play too.

**Docs & tutorials:**

- [GridView class](https://api.flutter.dev/flutter/widgets/GridView-class.html) — `GridView.count`
- [AspectRatio class](https://api.flutter.dev/flutter/widgets/AspectRatio-class.html) — keeping the board square
- [Accessibility in Flutter](https://docs.flutter.dev/ui/accessibility-and-internationalization/accessibility) — `Semantics`

### Your task

Build a reusable `BoardWidget` that shows the 9 cells, reports taps on empty cells when enabled, and is accessible. Your deliverable is the game board.

### Instructions

1. Create `lib/widgets/board_widget.dart` with `BoardWidget({required String board, required bool enabled, required ValueChanged<int> onCellTap})`.
2. Build a 3×3 `GridView.count` (`shrinkWrap: true`, `physics: NeverScrollableScrollPhysics()`) inside `AspectRatio(aspectRatio: 1)` and a `ConstrainedBox(maxWidth: 400)` for wide screens.
3. Each cell is an `InkWell` over a bordered `Container` with a large `Text` (`'X'`, `'O'`, or empty). Call `onCellTap(i)` only when `enabled` and the cell is empty; otherwise `onTap: null`.
4. Color X and O with `colorScheme.primary` and `colorScheme.tertiary`; wrap each cell in `Semantics(label: ..., button: true)`.
5. Check your work: show `BoardWidget(board: 'XO.X.O...', enabled: true, onCellTap: print)` on the placeholder game screen; taps on empty cells print their index, taps on filled cells do nothing.

### Stay in scope

- Leave win-line highlighting and animations out (**Never Must**).
- Do not read any provider inside this widget.

### Hints

- Use `Theme.of(context).colorScheme` instead of hard-coded colors so the dark theme in S6-06 works automatically.

### Acceptance criteria

- [ ] The board renders any 9-character board string correctly
- [ ] Taps call `onCellTap` with the right index only for empty cells when enabled
- [ ] The board stays square and readable on phone, desktop, and web
- [ ] Cells have semantic labels

### Suggested paths

`app/lib/widgets/board_widget.dart`

### Commit

When this ticket is done, create a **new Git commit** for it. Do not mix unrelated tickets in the same commit. Put `S5-07` in the message, for example `S5-07: short summary`. Never commit `.env` or secrets.

---

## S5-08 — Game screen and moves

| Field          | Value |
| -------------- | ----- |
| **Type**       | feature |
| **Week**       | 2 |
| **Priority**   | Must |
| **Estimate**   | M |
| **Depends on** | S5-05, S5-06, S5-07 |

### New here: composing a screen from provider and widgets

The game screen glues the pieces together: it creates a `GameProvider` for the code it received, `watch`es it, and passes plain values to `BoardWidget`. The screen decides **layout** and **reactions** (snack bars); the provider decides **state**; the widget decides **drawing**.

```text
GameScreen(code)
  └─ ChangeNotifierProvider(create: GameProvider(repo, code)..load())
       └─ Scaffold
            ├─ AppBar: "Game K7Q2MD"
            ├─ players line: "alice (X) vs bob (O)"  or  "Waiting for an opponent…"
            └─ BoardWidget(board, enabled, onCellTap)
```

**Docs & tutorials:**

- [provider package — reading values](https://pub.dev/packages/provider#reading-a-value) — `context.watch` vs `context.read`
- [Display a snackbar](https://docs.flutter.dev/cookbook/design/snackbars) — reacting to errors

### Your task

Complete `GameScreen` so a player can see the game and make moves. Your deliverable is a playable game screen (refresh manually until polling lands in S5-09).

### Instructions

1. In `lib/screens/game_screen.dart`, read the code from the route arguments and wrap the body in `ChangeNotifierProvider(create: (ctx) => GameProvider(ctx.read<GameRepository>(), code)..load())`.
2. Show a spinner while `isLoading` and `game == null`.
3. Show the players line: `"${playerX.username} (X) vs ${playerO?.username ?? '…'} (O)"`, and the game code in the app bar.
4. Show `BoardWidget` with `enabled: game.isMyTurn && !isSubmitting` and `onCellTap: provider.submitMove`.
5. When `errorMessage` changes, show it in a `SnackBar` (for example with a post-frame callback) and call `clearError()`.
6. Add a temporary refresh `IconButton` that calls `load()` (S5-09 replaces it with polling).
7. Check your work: with two clients, play a full game by tapping cells and pressing refresh to see the opponent's moves.

### Stay in scope

- Leave the status banner to S5-10 and error and empty views to S5-11.
- Leave automatic updates to S5-09.

### Hints

- Use `context.read` inside callbacks and `context.watch` in `build`.

### Acceptance criteria

- [ ] The game screen shows code, players, and board from `GameProvider`
- [ ] Only the player whose turn it is can tap, and only on empty cells
- [ ] Move errors appear as snack bars and the board shows the server state afterwards
- [ ] The screen never calls a repository directly

### Suggested paths

`app/lib/screens/game_screen.dart`

### Commit

When this ticket is done, create a **new Git commit** for it. Do not mix unrelated tickets in the same commit. Put `S5-08` in the message, for example `S5-08: short summary`. Never commit `.env` or secrets.

---

## S5-09 — Polling the game state

| Field          | Value |
| -------------- | ----- |
| **Type**       | feature |
| **Week**       | 2 |
| **Priority**   | Must |
| **Estimate**   | M |
| **Depends on** | S5-08 |

### New here: periodic requests and lifecycles

**Polling** means asking the server again and again: "anything new?" `Timer.periodic(Duration(seconds: 2), (_) => refresh())` does it. It is simpler than WebSockets and good enough for a turn-based game.

Polling has three traps:

| Trap | Fix |
| ---- | --- |
| Timer keeps running after leaving the screen | Cancel it in `GameProvider.dispose()` |
| Requests overlap on a slow network | Skip a tick while `_refreshing` is `true` |
| A poll response arrives after a move response and overwrites it | Ignore poll results while `isSubmitting` |

Mobile apps also go to the **background**. `AppLifecycleListener` tells you when; pause polling then and refresh immediately on resume.

**Docs & tutorials:**

- [Timer class (dart:async)](https://api.dart.dev/stable/dart-async/Timer-class.html) — `Timer.periodic` and `cancel`
- [AppLifecycleListener class](https://api.flutter.dev/flutter/widgets/AppLifecycleListener-class.html) — `onPause`, `onResume`
- [ChangeNotifier dispose](https://api.flutter.dev/flutter/foundation/ChangeNotifier/dispose.html) — cleaning up

### Your task

Add polling to `GameProvider` so both clients see moves within about 2 seconds, and make sure it always stops. Your deliverable is live-feeling multiplayer without WebSockets.

### Instructions

1. In `GameProvider`, add `startPolling()` that creates a `Timer.periodic(const Duration(seconds: 2), ...)` calling a private `_refresh()`, and `stopPolling()` that cancels it.
2. `_refresh()` returns early if `_refreshing` or `isSubmitting`; otherwise fetches the game silently (no spinner) and calls `notifyListeners()` only if `updatedAt` or `status` changed.
3. Call `stopPolling()` when the game becomes `finished`, and in `dispose()`.
4. Start polling after the first successful `load()`.
5. In `GameScreen`, add an `AppLifecycleListener` that calls `stopPolling()` on pause and `load()` plus `startPolling()` on resume (only if the game is not finished). Dispose the listener with the screen.
6. Remove the temporary refresh button from S5-08.
7. Check your work: play a full game across two clients without touching refresh. Watch the Uvicorn log: requests arrive every 2 seconds per client while playing, and stop when the game ends or you leave the screen.

### Stay in scope

- Leave WebSockets to stretch S5-S3.
- Leave "Reconnecting…" UI for poll failures to S5-11.
- Do not poll from the home or history screens.

### Hints

- Poll errors should not wipe the board; keep the last good `game` and just remember that the last poll failed.

### Acceptance criteria

- [ ] Moves appear on the other client within about 2 seconds
- [ ] Polling stops when the game is finished and when the screen closes
- [ ] Polling pauses in the background and resumes with a fresh load
- [ ] No overlapping requests and no stale overwrites after a move

### Suggested paths

`app/lib/providers/game_provider.dart`, `app/lib/screens/game_screen.dart`

### Commit

When this ticket is done, create a **new Git commit** for it. Do not mix unrelated tickets in the same commit. Put `S5-09` in the message, for example `S5-09: short summary`. Never commit `.env` or secrets.

---

## S5-10 — Game status banner

| Field          | Value |
| -------------- | ----- |
| **Type**       | feature |
| **Week**       | 3 |
| **Priority**   | Must |
| **Estimate**   | S |
| **Depends on** | S5-09 |

### New here: deriving UI text from state

Players should never wonder "can I tap now?" A **status banner** answers from the game state alone. Put the decision in a **pure function** so you can unit test every case, and keep the widget tiny.

| Game state | Banner |
| ---------- | ------ |
| `waiting` | "Waiting for an opponent. Share code K7Q2MD" |
| `in_progress`, my turn | "Your turn (X)" |
| `in_progress`, not my turn | "bob's turn" |
| `finished`, I won | "You won!" |
| `finished`, I lost | "You lost" |
| `finished`, draw | "Draw" |

**Docs & tutorials:**

- [Material 3 Card](https://api.flutter.dev/flutter/material/Card-class.html) — container styles
- [ColorScheme class](https://api.flutter.dev/flutter/material/ColorScheme-class.html) — `primaryContainer`, `errorContainer`

### Your task

Create `statusText(Game)` and a `GameStatusBanner` widget, and add a **Back to lobby** button when the game is over. Your deliverable is a clear status display on the game screen.

### Instructions

1. Create `lib/models/game_status_text.dart` with a pure `String statusText(Game game)` implementing the table (use `game.opponent?.username` and `game.winnerId` compared with the player ids).
2. Create `lib/widgets/game_status_banner.dart` that shows `statusText(game)` in a `Card` with a color per situation (your turn, waiting, won, lost, draw).
3. Place the banner above the board in `GameScreen`.
4. When `game.isFinished`, show a **Back to lobby** button that pops to the home screen.
5. Check your work: walk through every row of the table with two clients and confirm the text on both screens.

### Stay in scope

- Leave history to S5-12; the banner only describes the current game.

### Hints

- Write the unit tests for `statusText` now if you like; S5-13 requires them.

### Acceptance criteria

- [ ] Every row in the table shows the right text for both players
- [ ] The text logic is a pure function, not inside `build`
- [ ] Finished games show a way back to the lobby

### Suggested paths

`app/lib/models/game_status_text.dart`, `app/lib/widgets/game_status_banner.dart`, `app/lib/screens/game_screen.dart`

### Commit

When this ticket is done, create a **new Git commit** for it. Do not mix unrelated tickets in the same commit. Put `S5-10` in the message, for example `S5-10: short summary`. Never commit `.env` or secrets.

---

## S5-11 — Loading error and empty states

| Field          | Value |
| -------------- | ----- |
| **Type**       | feature |
| **Week**       | 3 |
| **Priority**   | Must |
| **Estimate**   | M |
| **Depends on** | S5-10 |

### New here: designing for the unhappy path

A screen has more states than "it worked". Each one needs a deliberate design, or users see a blank page or a red error screen:

| State | Show |
| ----- | ---- |
| Loading (first time) | Centered progress indicator |
| Error with nothing to show | Message + **Retry** button |
| Error while content is visible (for example a failed poll) | Keep the content; show a small "Reconnecting…" hint |
| Empty (no data yet) | Friendly text and the next action |

A reusable `ErrorView(message, onRetry)` keeps all screens consistent.

**Docs & tutorials:**

- [Material 3 progress indicators](https://api.flutter.dev/flutter/material/CircularProgressIndicator-class.html) — `CircularProgressIndicator`, `LinearProgressIndicator`
- [Material Design 3 — Communication patterns](https://m3.material.io/foundations/content-design/overview) — writing helpful messages

### Your task

Add an `ErrorView` widget and handle loading, error, and reconnecting states on the game and home screens. Your deliverable is an app that never shows a blank or broken screen when the backend misbehaves.

### Instructions

1. Create `lib/widgets/error_view.dart` with an icon, the message, and a **Retry** `FilledButton`.
2. In `GameScreen`: show `ErrorView` when the first load fails (Retry calls `load()`); if a poll fails while a game is shown, keep the board and show a thin `LinearProgressIndicator` with "Reconnecting…" until a poll succeeds.
3. Add `lastPollFailed` to `GameProvider` to drive that hint.
4. In `HomeScreen`, make sure create and join errors use snack bars and leave the form usable.
5. Check your work: stop the backend during a game (hint appears, board stays), start it again (hint disappears). Open a game with the backend stopped (error view), start the backend, tap Retry (game loads).

### Stay in scope

- Leave cold-start messages for the cloud ("server is waking up") to S7-02.
- Leave the history screen's empty state to S5-12.

### Hints

- Test on the slowest target you have; emulators make loading states visible.

### Acceptance criteria

- [ ] First-load errors show `ErrorView` with a working Retry
- [ ] Poll failures keep the board visible and show a reconnecting hint
- [ ] No unhandled exception reaches the Flutter error screen when the API is down

### Suggested paths

`app/lib/widgets/error_view.dart`, `app/lib/screens/game_screen.dart`, `app/lib/screens/home_screen.dart`, `app/lib/providers/game_provider.dart`

### Commit

When this ticket is done, create a **new Git commit** for it. Do not mix unrelated tickets in the same commit. Put `S5-11` in the message, for example `S5-11: short summary`. Never commit `.env` or secrets.

---

## S5-12 — History and stats screen

| Field          | Value |
| -------------- | ----- |
| **Type**       | feature |
| **Week**       | 3 |
| **Priority**   | Must |
| **Estimate**   | M |
| **Depends on** | S5-10 |

### New here: list screens and pull to refresh

The history screen is the cafe's **scorebook**: your totals at the top and your finished games below. It uses the endpoint from S4-01, `GET /api/players/{player_id}/history`, with the `id` from `AuthProvider.user`.

| Widget | Job |
| ------ | --- |
| `Row` of small `Card`s | Played, wins, losses, draws |
| `ListView.builder` | One `ListTile` per game: opponent, outcome chip, date |
| `RefreshIndicator` | Pull down to reload |
| Empty state | "No finished games yet. Start one from the lobby." |

**Docs & tutorials:**

- [Work with long lists (Flutter cookbook)](https://docs.flutter.dev/cookbook/lists/long-lists) — `ListView.builder`
- [RefreshIndicator class](https://api.flutter.dev/flutter/material/RefreshIndicator-class.html) — pull to refresh
- [Chip class](https://api.flutter.dev/flutter/material/Chip-class.html) — outcome labels

### Your task

Add `PlayerHistory` models, a `HistoryRepository`, a `HistoryProvider`, and a `HistoryScreen` reachable from home. Your deliverable is the history and stats screen.

### Instructions

1. Create `lib/models/player_history.dart` with `PlayerStats`, `HistoryEntry`, and `PlayerHistory` (`fromJson` matching `docs/api.md`).
2. Create `lib/repositories/history_repository.dart` with `fetchHistory(int playerId)` wrapped in `guard`.
3. Create `lib/providers/history_provider.dart` with `history`, `isLoading`, `errorMessage`, and `load(int playerId)`; create it in the history route with `ChangeNotifierProvider`.
4. Create `lib/screens/history_screen.dart` with the stats row, the list, `RefreshIndicator`, `ErrorView` on failure, and the empty state. Format dates with `MaterialLocalizations.of(context).formatShortDate`.
5. Add the `'/history'` route and a **History** button on the home screen.
6. Check your work: after the two-client game, both players open History and see the game with the correct outcome and stats; a new user sees the empty state.

### Stay in scope

- Leave the leaderboard screen to stretch S7-S3.
- Do not open a finished game from the list; showing it in the list is enough.

### Hints

- Reload history when the screen opens, not only on pull-to-refresh, so a just-finished game appears.

### Acceptance criteria

- [ ] The screen shows stats and finished games for the logged-in user
- [ ] Pull to refresh reloads the data
- [ ] Loading, error, and empty states are handled
- [ ] Layers are respected: screen → provider → repository → API client

### Suggested paths

`app/lib/models/player_history.dart`, `app/lib/repositories/history_repository.dart`, `app/lib/providers/history_provider.dart`, `app/lib/screens/history_screen.dart`, `app/lib/screens/home_screen.dart`, `app/lib/app.dart`

### Commit

When this ticket is done, create a **new Git commit** for it. Do not mix unrelated tickets in the same commit. Put `S5-12` in the message, for example `S5-12: short summary`. Never commit `.env` or secrets.

---

## S5-13 — Widget and provider tests

| Field          | Value |
| -------------- | ----- |
| **Type**       | test |
| **Week**       | 3 |
| **Priority**   | Must |
| **Estimate**   | M |
| **Depends on** | S5-12 |

### New here: testing Flutter without a server

Flutter has three test levels; this sprint uses the first two:

| Level | Tests | Speed |
| ----- | ----- | ----- |
| **Unit** | Pure functions, models, providers with fake repositories | Milliseconds |
| **Widget** | One widget in a test harness: pump, tap, expect | Fast |
| Integration | The whole app on a device | Slow (not required) |

**mocktail** creates fake repositories: `when(() => repo.submitMove('ABC123', 4)).thenAnswer((_) async => game)`. The provider under test never touches the network.

**Docs & tutorials:**

- [Testing Flutter apps](https://docs.flutter.dev/testing/overview) — the three levels
- [An introduction to widget testing](https://docs.flutter.dev/cookbook/testing/widget/introduction) — `pumpWidget`, `tap`, `find`
- [An introduction to unit testing](https://docs.flutter.dev/cookbook/testing/unit/introduction) — `test`, `expect`
- [mocktail package](https://pub.dev/packages/mocktail) — mocks and stubs

### Your task

Write unit tests for `statusText` and `GameProvider`, and widget tests for `BoardWidget` and `LoginScreen` validation. Your deliverable is a meaningful `flutter test` suite.

### Instructions

1. Run `flutter pub add dev:mocktail`.
2. `test/models/game_status_text_test.dart`: one test per row of the S5-10 table.
3. `test/providers/game_provider_test.dart` with a mocked `GameRepository`: `load()` sets `game`; `submitMove` is ignored when not your turn; a successful move replaces `game`; a failed move sets `errorMessage` and reloads.
4. `test/widgets/board_widget_test.dart`: tapping an empty cell calls `onCellTap` with its index; tapping a filled cell or any cell when `enabled: false` does not.
5. `test/screens/login_screen_test.dart`: pressing **Log in** with empty fields shows validation messages (provide a mocked `AuthProvider` or repository).
6. Check your work: `flutter test` passes; `flutter analyze` reports no issues.

### Stay in scope

- Leave integration tests on a device out of scope.
- Leave running Flutter tests in CI to stretch S5-S1.

### Hints

- For the polling tests, do not wait real seconds; test `_refresh` behaviour through a public method or skip timers in this ticket.

### Acceptance criteria

- [ ] `statusText` is fully covered
- [ ] `GameProvider` tests use a mocked repository and cover move success, refusal, and failure
- [ ] `BoardWidget` and `LoginScreen` widget tests pass
- [ ] `flutter test` and `flutter analyze` are clean

### Suggested paths

`app/test/models/game_status_text_test.dart`, `app/test/providers/game_provider_test.dart`, `app/test/widgets/board_widget_test.dart`, `app/test/screens/login_screen_test.dart`, `app/pubspec.yaml`

### Commit

When this ticket is done, create a **new Git commit** for it. Do not mix unrelated tickets in the same commit. Put `S5-13` in the message, for example `S5-13: short summary`. Never commit `.env` or secrets.

---

## S5-14 — Two-client demo write-up

| Field          | Value |
| -------------- | ----- |
| **Type**       | docs |
| **Week**       | 3 |
| **Priority**   | Must |
| **Estimate**   | S |
| **Depends on** | S5-13 |

### New here: running two clients on one computer

Milestone 2 needs **two clients at once**. On one Windows machine you can combine:

| Client A | Client B | Notes |
| -------- | -------- | ----- |
| Android emulator | Windows desktop | Recommended; two separate `flutter run` terminals |
| Android emulator | Chrome (`--web-port 5000`) | Needs `CORS_ORIGINS` to include the web origin |
| Windows desktop | Chrome | For machines that cannot run the emulator |

Each client has its own storage, so each can be logged in as a different user. Run them from two terminals with `flutter run -d <device-id>` (`flutter devices` lists the IDs).

**Docs & tutorials:**

- [Flutter CLI reference](https://docs.flutter.dev/reference/flutter-cli) — `flutter devices`, `flutter run -d`
- [Run apps on the Android Emulator](https://developer.android.com/studio/run/emulator) — starting the emulator

### Your task

Write the Milestone 2 demo guide with exact commands and screenshots, and update the README's Flutter section. Your deliverable is `docs/demos/sprint-04-milestone-2.md`.

### Instructions

1. Create `docs/demos/sprint-04-milestone-2.md` with: prerequisites, starting database and API, starting client A and client B in two terminals, and the demo flow from "What success looks like".
2. Add 3–5 screenshots (login, waiting, in progress on both clients, finished, history) to `docs/images/`.
3. Add a **Known limitations** section (polling delay, unencrypted token storage, local backend only).
4. Update the README Flutter section with the two-client instructions and a link to the demo guide.
5. Check your work: a classmate follows the guide on their machine and plays a game between two clients.

### Stay in scope

- Leave cloud instructions to Sprint 5 (S6-08) and Sprint 6 (S7-09).

### Hints

- Take screenshots with both clients side by side; it shows the multiplayer part instantly.

### Acceptance criteria

- [ ] The guide lets a classmate run a two-client game from a fresh clone
- [ ] Screenshots show both clients and the result
- [ ] Known limitations are listed honestly
- [ ] The README links to the guide

### Suggested paths

`docs/demos/sprint-04-milestone-2.md`, `docs/images/`, `README.md`

### Commit

When this ticket is done, create a **new Git commit** for it. Do not mix unrelated tickets in the same commit. Put `S5-14` in the message, for example `S5-14: short summary`. Never commit `.env` or secrets.

---

## Stretch tickets

Optional extras after Must/Should. Same ticket shape; skip them if you are out of time.

## S5-S1 — Flutter CI job

| Field          | Value |
| -------------- | ----- |
| **Type**       | chore |
| **Week**       | — |
| **Priority**   | Stretch |
| **Estimate**   | S |
| **Depends on** | S5-13, S4-03 |

### New here: CI for the client

The backend already has CI (S4-03). A second workflow for `app/` runs `flutter analyze` and `flutter test` on every change to the Flutter code, so a broken widget test cannot be merged.

**Docs & tutorials:**

- [subosito/flutter-action](https://github.com/subosito/flutter-action) — installing Flutter in GitHub Actions
- [GitHub Actions quickstart](https://docs.github.com/en/actions/writing-workflows/quickstart) — workflow basics

### Your task

Add `.github/workflows/flutter-ci.yml` that analyzes and tests the app. Your deliverable is a second green CI badge.

### Instructions

1. Create the workflow with `push` and `pull_request` triggers filtered to `app/**`.
2. Steps: checkout, `subosito/flutter-action` (stable channel, cache enabled), `flutter pub get`, `flutter analyze`, `flutter test` with `working-directory: app`.
3. Add the badge to the README.
4. Check your work: the workflow is green; a deliberately failing test on a branch turns it red.

### Stay in scope

- Leave building APKs in CI out; release builds are done locally in S7-03.

### Hints

- Pin the Flutter version to the one you use locally (`flutter --version`) to avoid surprise analyzer changes.

### Acceptance criteria

- [ ] The Flutter workflow runs on app changes and passes
- [ ] The README shows both CI badges

### Suggested paths

`.github/workflows/flutter-ci.yml`, `README.md`

### Commit

When this ticket is done, create a **new Git commit** for it. Do not mix unrelated tickets in the same commit. Put `S5-S1` in the message, for example `S5-S1: short summary`. Never commit `.env` or secrets.

---

## S5-S2 — Copy and share game code

| Field          | Value |
| -------------- | ----- |
| **Type**       | feature |
| **Week**       | — |
| **Priority**   | Stretch |
| **Estimate**   | S |
| **Depends on** | S5-10 |

### New here: the clipboard

Typing a code from one screen into another is clumsy. Flutter's `Clipboard.setData` copies text so the player can paste it into a chat app. On a desktop, the second player can paste it straight into the join field.

**Docs & tutorials:**

- [Clipboard class](https://api.flutter.dev/flutter/services/Clipboard-class.html) — `setData`, `getData`
- [SelectableText class](https://api.flutter.dev/flutter/material/SelectableText-class.html) — letting users select text

### Your task

Add a **Copy code** button to the waiting banner and a **Paste** button to the join field. Your deliverable is easier game sharing.

### Instructions

1. In the waiting state of `GameStatusBanner` (or next to it), add an `IconButton` that copies the code and shows "Code copied" in a snack bar.
2. On the home screen, add a paste icon to the join field that reads the clipboard, cleans it (upper case, trim, 6 characters), and fills the field.
3. Check your work: copy on client A (Windows), paste on client B (Chrome), and join.

### Stay in scope

- Leave deep links and QR codes out.

### Hints

- Clipboard access on the web may need a user gesture; the paste button provides one.

### Acceptance criteria

- [ ] The code can be copied from the waiting game screen
- [ ] The join field can be filled from the clipboard

### Suggested paths

`app/lib/widgets/game_status_banner.dart`, `app/lib/screens/home_screen.dart`

### Commit

When this ticket is done, create a **new Git commit** for it. Do not mix unrelated tickets in the same commit. Put `S5-S2` in the message, for example `S5-S2: short summary`. Never commit `.env` or secrets.

---

## S5-S3 — WebSockets spike

| Field          | Value |
| -------------- | ----- |
| **Type**       | feature |
| **Week**       | — |
| **Priority**   | Stretch |
| **Estimate**   | L |
| **Depends on** | S5-09 |

### New here: spikes and WebSockets

A **spike** is a time-boxed experiment to learn whether an idea works, ending in a short write-up rather than production code. **WebSockets** keep one connection open so the server can **push** updates instantly instead of waiting for the next poll.

| | Polling (core) | WebSockets (spike) |
| --- | --- | --- |
| Delay | Up to 2 s | Almost instant |
| Server work | A request every 2 s per client | One open connection per client |
| Complexity | Low | Connection management, reconnects, auth on connect |
| Multiple server instances | Works | Needs a shared broadcast channel |

**Docs & tutorials:**

- [FastAPI — WebSockets](https://fastapi.tiangolo.com/advanced/websockets/) — endpoints and connection managers
- [web_socket_channel package](https://pub.dev/packages/web_socket_channel) — WebSockets in Flutter
- [Communicate with WebSockets (Flutter cookbook)](https://docs.flutter.dev/cookbook/networking/web-sockets) — client basics

### Your task

Time-box one day to add a `/ws/games/{code}` endpoint that pushes a "game updated" message after each move, and make the client refresh when it arrives. Your deliverable is `docs/spikes/websockets.md` with findings and a recommendation, with polling still working as the fallback.

### Instructions

1. On a branch, add an in-memory connection manager (`services/realtime.py`) keyed by game code, and a WebSocket route that checks the JWT (pass it as a query parameter) and the S3-07 access rule before accepting.
2. After a successful move in the API layer, broadcast `{"type": "game_updated"}` to that game's sockets.
3. In Flutter, open a channel on the game screen; on a message, call `load()`. Keep polling as a fallback at a slower rate (for example 10 s).
4. Write `docs/spikes/websockets.md`: what worked, what broke (reconnects, backgrounding, Render free tier behaviour), and whether to adopt it.
5. Check your work: moves appear instantly on the other client; killing the socket falls back to polling.

### Stay in scope

- Do not remove polling from the core app.
- Do not merge the spike into `main` unless the write-up recommends it and all tests pass.

### Hints

- An in-memory manager only works with one server instance—note that limit in the write-up.

### Acceptance criteria

- [ ] A working prototype exists on a branch
- [ ] The spike document gives a clear recommendation
- [ ] Polling still works when the socket is unavailable

### Suggested paths

`backend/app/services/realtime.py`, `backend/app/api/realtime.py`, `app/lib/providers/game_provider.dart`, `docs/spikes/websockets.md`

### Commit

When this ticket is done, create a **new Git commit** for it. Do not mix unrelated tickets in the same commit. Put `S5-S3` in the message, for example `S5-S3: short summary`. Never commit `.env` or secrets.

---

## Related

- Index: [../README.md](../README.md)
- Previous tickets: [sprint-04-tickets.md](sprint-04-tickets.md)
- Next tickets: [sprint-06-tickets.md](sprint-06-tickets.md) (cloud deployment and documentation)
