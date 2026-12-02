# Sprint 1 tickets — Design and walking skeleton

Backlog for Sprint 1 ([index](../README.md)). Copy tickets into your issue tracker if you like; keep the IDs (`S1-01`, …) in branch and PR titles.

## Your task for Sprint 1

Before a board-game cafe opens, someone draws the **floor plan** and builds the **empty building**: walls, doors, electricity, and a light that turns on. Nobody plays a game yet. Sprint 1 is exactly that for your project.

In Week 1 you write down **what** you are building: the user flows, the **data model** (players, games, moves), and the **API contract** that the Flutter app and the backend will both follow. These three short documents save you from rewriting code later. Then you set up the repository and the first FastAPI code.

In Week 2 you build a **walking skeleton**: the thinnest possible version of every layer, connected end to end. PostgreSQL runs in Docker, FastAPI answers `GET /health`, and a Flutter app shell calls that endpoint and shows "API: ok". There are **no game features** and **no database tables** yet; those arrive in Sprints 2 and 3.

```text
Flutter app shell ──GET /health──► FastAPI (api → services → schemas)
                                    │
                                    └── reads settings from .env
docker compose up -d db ──► PostgreSQL container (running, empty; used from Sprint 2)
```

### What success looks like

When you finish Sprint 1, you should be able to demo:

1. `docs/design/` contains requirements and user flows, an ER diagram, and an API contract.
2. A classmate clones the repo, copies `.env.example` to `.env`, and runs `docker compose up -d db`; the PostgreSQL container is healthy.
3. They start the backend by following the README and see `{"status": "ok"}` at `http://localhost:8000/health` and the endpoint in `/docs`.
4. `pytest` passes in `backend/`.
5. They run the Flutter app (Android emulator, Windows, or Chrome) and see a Material 3 home screen showing "API: ok". When the backend is stopped, the screen shows a clear "API unreachable" message instead.

That demo unlocks Sprint 2 (database and accounts).

**Suggested demo flow:** clone → copy `.env` → `docker compose up -d db` → start API → open `/health` and `/docs` → `pytest` → `flutter run` → see "API: ok" → stop API → tap Retry → see the error message.

### New tools & technologies

| Tool / technology | Role in this sprint |
| ----------------- | ------------------- |
| **Mermaid** | ER diagram and flow diagrams written as text inside Markdown; GitHub renders them |
| **Git / GitHub** | Repository, `.gitignore`, branches, PRs |
| **Python virtual environment** | Isolates backend dependencies in `backend/.venv` |
| **FastAPI + Uvicorn** | Backend web framework and the server that runs it |
| **Pydantic / pydantic-settings** | Response schemas and typed settings read from `.env` |
| **Docker Desktop + Docker Compose** | Runs PostgreSQL locally without installing it |
| **pytest + FastAPI TestClient** | First automated backend test |
| **Flutter + Dart + Material 3** | Cross-platform client app shell |
| **Dio** | HTTP client used by the Flutter app |
| **Provider** | App state management; first used for the API status |

See also the matching section in the [sprint index](../README.md).

### What you will learn

- Turn a project brief into user flows, an ER diagram, and an API contract
- Set up a clean repository with a `.gitignore` that keeps secrets and build output out of Git
- Structure a FastAPI app in layers, even when the code is tiny
- Read configuration from environment variables instead of hard-coding it
- Run a database in a container and check that it is healthy
- Write and run a first pytest test
- Create a Flutter project, add packages, and make an HTTP call from Dart
- Understand why the Android emulator reaches your computer at `10.0.2.2`

### Backend layered architecture

```text
api/health.py → services/health.py → schemas/health.py
core/config.py  (Settings, read once, used by main.py and later by db/session.py)
main.py         (creates the app, adds CORS middleware, registers routers)
```

| Put this here | Not here |
| ------------- | -------- |
| Route functions, status codes, `APIRouter` | `api/` |
| Logic that decides what to return | `services/` |
| Pydantic request and response models | `schemas/` |
| Settings and env var names | `core/config.py` |

Do not read `os.environ` all over the code; read settings only through `core/config.py`. Do not put logic inside route functions just because it is short—Sprint 3 depends on the habit you build now.

### Flutter layering (from the start)

```text
screens/home_screen.dart → providers/health_provider.dart → repositories/health_repository.dart → api/api_client.dart (Dio)
```

Widgets never create a `Dio` instance or call URLs. They read state from a provider.

### Out of scope (intentionally later)

| Topic | When it arrives |
| ----- | --------------- |
| SQLAlchemy, Alembic, any database tables | Sprint 2 |
| Register, login, JWT | Sprint 2 |
| Game rules (win and draw detection) | Sprint 2 (pure module), Sprint 3 (API) |
| Games, moves, joining, history | Sprint 3 |
| Login and register screens | Sprint 4 |
| Game board, polling, history screen | Sprint 5 |
| Backend Dockerfile and API container | Sprint 5 |
| Cloud deployment (Render, Neon) | Sprint 6 |
| CI with GitHub Actions | Sprint 4 |
| Fancy graphics, animations, sound | **Never Must** |

### Week-by-week map

| Week  | Focus | Ticket IDs | Checkpoint |
| ----- | ----- | ---------- | ---------- |
| **1** | Design docs, repository, FastAPI skeleton | S1-01 … S1-06 | Design docs merged; `GET /health` works in `/docs` |
| **2** | Config, database container, tests, Flutter shell, runbook | S1-07 … S1-12 | Full demo: Flutter shows "API: ok" from a fresh clone |

### How the tickets fit together

```text
Week 1                                   Week 2
────────                                 ────────
S1-01 Requirements and user flows        S1-07 Settings and environment config
S1-02 Data model and ER diagram          S1-08 PostgreSQL with Docker Compose
S1-03 API contract                       S1-09 Pytest smoke test
S1-04 Repository layout and gitignore    S1-10 Flutter app shell
S1-05 FastAPI project skeleton           S1-11 API client and health status screen
S1-06 Health endpoint                    S1-12 README runbook
```

Do **Must** tickets first (this sprint has no **Should** tickets), then **Stretch** if you have time.

**How to read each ticket:** **New here** explains the concept and lists **Docs & tutorials**. **Your task** states the deliverable. **Instructions** walk through the work. **Stay in scope** keeps later work out of this ticket. **Commit** means create a new Git commit when the ticket is done (ticket ID in the message).

### Ticket index

| ID | Title | Week | Priority | Estimate |
| -- | ----- | ---- | -------- | -------- |
| [S1-01](#s1-01--requirements-and-user-flows) | Requirements and user flows | 1 | Must | S |
| [S1-02](#s1-02--data-model-and-er-diagram) | Data model and ER diagram | 1 | Must | M |
| [S1-03](#s1-03--api-contract) | API contract | 1 | Must | M |
| [S1-04](#s1-04--repository-layout-and-gitignore) | Repository layout and gitignore | 1 | Must | S |
| [S1-05](#s1-05--fastapi-project-skeleton) | FastAPI project skeleton | 1 | Must | M |
| [S1-06](#s1-06--health-endpoint) | Health endpoint | 1 | Must | S |
| [S1-07](#s1-07--settings-and-environment-config) | Settings and environment config | 2 | Must | M |
| [S1-08](#s1-08--postgresql-with-docker-compose) | PostgreSQL with Docker Compose | 2 | Must | M |
| [S1-09](#s1-09--pytest-smoke-test) | Pytest smoke test | 2 | Must | S |
| [S1-10](#s1-10--flutter-app-shell) | Flutter app shell | 2 | Must | M |
| [S1-11](#s1-11--api-client-and-health-status-screen) | API client and health status screen | 2 | Must | M |
| [S1-12](#s1-12--readme-runbook) | README runbook | 2 | Must | S |
| [S1-S1](#s1-s1--ruff-linting-and-formatting) | Ruff linting and formatting | — | Stretch | S |
| [S1-S2](#s1-s2--vs-code-workspace-settings) | VS Code workspace settings | — | Stretch | S |

---

## S1-01 — Requirements and user flows

| Field          | Value |
| -------------- | ----- |
| **Type**       | docs |
| **Week**       | 1 |
| **Priority**   | Must |
| **Estimate**   | S |
| **Depends on** | — |

### New here: requirements and user flows

A **requirement** says what the system must do ("a player can join a game with a code"), not how ("use a POST request"). A **user flow** is a numbered path a real user takes through the app, from the first screen to the goal. Writing flows first shows you which screens, endpoints, and tables you need before you write code.

Split requirements into **core** (must ship) and **optional** (nice to have). The project brief already lists both: core is creating, joining, playing, validating, finishing, and viewing history; optional is the leaderboard, WebSockets, matchmaking, AI opponents, and profiles. This plan also puts **user accounts** (register and log in) in the core.

The trap: writing requirements that are too vague to test. "The game works well" cannot be checked. "A move on an occupied cell is rejected" can.

**Docs & tutorials:**

- [User stories with examples (Atlassian)](https://www.atlassian.com/agile/project-management/user-stories) — how to phrase requirements from the user's point of view
- [Mermaid flowchart syntax](https://mermaid.js.org/syntax/flowchart.html) — draw a flow as text
- [Creating diagrams on GitHub](https://docs.github.com/en/get-started/writing-on-github/working-with-advanced-formatting/creating-diagrams) — GitHub renders Mermaid in Markdown

### Your task

Write `docs/design/requirements.md` with core and optional requirements and the main user flows. Every later ticket refers back to these flows, and your final demo follows them. Your deliverable is one reviewed Markdown file.

### Instructions

1. Create `docs/design/requirements.md` with sections **Core requirements**, **Optional requirements**, **User flows**, and **Non-functional requirements**.
2. Under core requirements, write 8–12 testable statements, for example "A logged-in user can create a game and receives a 6-character game code" and "The server rejects a move when it is not the player's turn."
3. Write at least these flows as numbered steps: (a) register and log in, (b) player A creates a game and shares the code, (c) player B joins with the code, (d) both players take turns until a win or draw, (e) a player opens their game history.
4. Add one Mermaid flowchart for flow (d) showing: submit move → server validates → board updates → other client sees the change on its next poll.
5. Under non-functional requirements, note: runs locally on Windows without a phone, server is authoritative, passwords are never stored in plain text, and the backend is deployed to the cloud at the end.
6. Check your work: open the file on GitHub (or in VS Code's Markdown preview) and confirm the Mermaid diagram renders.

### Stay in scope

- Leave tables and columns for S1-02 and endpoints for S1-03.
- Do not design screens in detail; a list of screen names is enough.

### Hints

- Use the brief's "Core Game Features" list as your checklist so nothing is missing.

### Acceptance criteria

- [ ] `docs/design/requirements.md` lists core and optional requirements separately
- [ ] Every core requirement is testable (you could write a check for it)
- [ ] The five user flows (a)–(e) are written as numbered steps
- [ ] One Mermaid flowchart renders on GitHub

### Suggested paths

`docs/design/requirements.md`

### Commit

When this ticket is done, create a **new Git commit** for it. Do not mix unrelated tickets in the same commit. Put `S1-01` in the message, for example `S1-01: short summary`. Never commit `.env` or secrets.

---

## S1-02 — Data model and ER diagram

| Field          | Value |
| -------------- | ----- |
| **Type**       | docs |
| **Week**       | 1 |
| **Priority**   | Must |
| **Estimate**   | M |
| **Depends on** | S1-01 |

### New here: entities, relationships, and ER diagrams

An **entity** is a thing you store (a user, a game, a move). Each becomes a **table**. A **relationship** says how rows connect: a game has two players, and a game has many moves. You store relationships with **foreign keys**—a column that holds another table's `id`.

An **ER (entity-relationship) diagram** shows the tables, their columns, and the lines between them. Drawing it now lets you spot problems early, for example "how do we know whose turn it is?"

This project uses three tables:

| Table | Purpose | Created in |
| ----- | ------- | ---------- |
| `users` | Accounts: `id`, `username` (unique), `password_hash`, `created_at` | Sprint 2 |
| `games` | One row per game: `id`, `code` (unique, 6 chars), `status`, `player_x_id`, `player_o_id` (nullable), `board` (9 chars), `current_turn`, `result` (nullable), `winner_id` (nullable), `created_at`, `updated_at`, `finished_at` | Sprint 3 |
| `moves` | One row per move: `id`, `game_id`, `player_id`, `position` (0–8), `symbol`, `move_number`, `created_at` | Sprint 3 |

The board is stored as a 9-character string, read left to right, top to bottom; `.` means empty. `"X...O...."` means X in the top-left corner and O in the center. The `moves` table keeps the full history; the `board` column is a fast snapshot of the current state.

**Docs & tutorials:**

- [Mermaid entity relationship diagrams](https://mermaid.js.org/syntax/entityRelationshipDiagram.html) — the `erDiagram` syntax
- [PostgreSQL tutorial — Creating a new table](https://www.postgresql.org/docs/current/tutorial-table.html) — tables and column types
- [PostgreSQL — Constraints](https://www.postgresql.org/docs/current/ddl-constraints.html) — primary keys, foreign keys, unique constraints

### Your task

Write `docs/design/data-model.md` with an ER diagram and a column table for `users`, `games`, and `moves`. Sprints 2 and 3 build their SQLAlchemy models directly from this file. Your deliverable is the reviewed data model document.

### Instructions

1. Create `docs/design/data-model.md` with one section per table. For each column give the name, type, nullable or not, and a one-line meaning.
2. Write down the allowed values: `status` is `waiting`, `in_progress`, or `finished`; `current_turn` and `symbol` are `X` or `O`; `result` is `x_won`, `o_won`, or `draw`.
3. Write the constraints: `users.username` unique; `games.code` unique; `moves` unique on (`game_id`, `position`) and on (`game_id`, `move_number`); `position` between 0 and 8.
4. Add a Mermaid `erDiagram` that shows `users` ||--o{ `games` twice (as player X and player O) and `games` ||--o{ `moves`, plus `users` ||--o{ `moves`.
5. Add a short section **Board encoding** explaining the 9-character string and the position numbers (0 top-left, 8 bottom-right) with a 3×3 text drawing.
6. Check your work: the diagram renders, and you can answer "whose turn is it?", "who won?", and "which moves were made, in which order?" using only these columns.

### Stay in scope

- Leave the leaderboard and profile tables out; they are stretch work (S4-S1) and can use these tables.
- Do not write SQL or SQLAlchemy code yet; that is S2-03 and S3-01.

### Hints

- The creator of a game is always player X, so you do not need a separate `created_by` column.
- Keep `player_o_id` nullable: a `waiting` game has only one player.

### Acceptance criteria

- [ ] `docs/design/data-model.md` documents all three tables with types and nullability
- [ ] Allowed values for `status`, `current_turn`, `symbol`, and `result` are listed
- [ ] Unique constraints and the 0–8 position range are written down
- [ ] The Mermaid ER diagram renders and shows all relationships
- [ ] The board encoding is explained with a drawing

### Suggested paths

`docs/design/data-model.md`

### Commit

When this ticket is done, create a **new Git commit** for it. Do not mix unrelated tickets in the same commit. Put `S1-02` in the message, for example `S1-02: short summary`. Never commit `.env` or secrets.

---

## S1-03 — API contract

| Field          | Value |
| -------------- | ----- |
| **Type**       | docs |
| **Week**       | 1 |
| **Priority**   | Must |
| **Estimate**   | M |
| **Depends on** | S1-02 |

### New here: REST API contracts

A **REST API** exposes resources (games, moves) at URLs and uses HTTP **methods** to act on them: `GET` reads, `POST` creates or performs an action. An **API contract** is the agreement between client and server: which URLs exist, what JSON goes in, what JSON comes out, and which **status codes** mean what.

Writing the contract first means the Flutter work in Sprint 4 can start from a document instead of guessing. FastAPI will later generate an interactive version at `/docs` (OpenAPI), but the first draft is yours.

| Status | Meaning in this project |
| ------ | ----------------------- |
| `200` / `201` | OK / created |
| `401` | Not logged in or token invalid |
| `404` | Game does not exist **or** you are not allowed to see it |
| `409` | Conflict with game state: not your turn, cell taken, game full, game finished |
| `422` | Request body is invalid (for example `position` is 12) |

**Docs & tutorials:**

- [HTTP request methods (MDN)](https://developer.mozilla.org/en-US/docs/Web/HTTP/Reference/Methods) — `GET` vs `POST`
- [HTTP response status codes (MDN)](https://developer.mozilla.org/en-US/docs/Web/HTTP/Reference/Status) — what each code means
- [FastAPI — First steps](https://fastapi.tiangolo.com/tutorial/first-steps/) — how FastAPI turns routes into an OpenAPI contract

### Your task

Write `docs/design/api-contract.md` listing every core endpoint with request and response examples and error codes. This is the shared reference for Sprints 2–4. Your deliverable is the contract document.

### Instructions

1. Create `docs/design/api-contract.md`. Start with conventions: base path `/api`, JSON bodies, `Authorization: Bearer <token>` on every endpoint except `/health`, register, and login.
2. Document these endpoints with method, path, auth, request body, success response, and error codes:
   - `GET /health`
   - `POST /api/auth/register`, `POST /api/auth/login`, `GET /api/auth/me`
   - `POST /api/games`, `GET /api/games/{code}`, `POST /api/games/{code}/join`
   - `POST /api/games/{code}/moves` (body `{"position": 4}`), `GET /api/games/{code}/moves`
   - `GET /api/players/{player_id}/history`
3. Write one full example of the **game state** response, including `code`, `status`, `board`, `current_turn`, `player_x`, `player_o`, `your_symbol`, `result`, `winner_id`, and timestamps.
4. Note that login uses form fields (`username`, `password`) because FastAPI's OAuth2 password flow expects a form, and returns `{"access_token": "...", "token_type": "bearer"}`.
5. Add a **Not in core** section listing `GET /api/leaderboard` as a stretch endpoint.
6. Check your work: walk through user flow (d) from S1-01 and confirm every step maps to an endpoint.

### Stay in scope

- Leave implementation to Sprints 2 and 3; this ticket is documentation only.
- Do not add WebSocket endpoints; polling is the core design.

### Hints

- Keep the request for a move minimal. The client never sends its symbol or the board—the server works those out.

### Acceptance criteria

- [ ] All ten core endpoints are documented with method, path, auth, bodies, and errors
- [ ] One complete game state JSON example is included
- [ ] Status codes `401`, `404`, `409`, and `422` are explained for this project
- [ ] The leaderboard is marked as stretch

### Suggested paths

`docs/design/api-contract.md`

### Commit

When this ticket is done, create a **new Git commit** for it. Do not mix unrelated tickets in the same commit. Put `S1-03` in the message, for example `S1-03: short summary`. Never commit `.env` or secrets.

---

## S1-04 — Repository layout and gitignore

| Field          | Value |
| -------------- | ----- |
| **Type**       | chore |
| **Week**       | 1 |
| **Priority**   | Must |
| **Estimate**   | S |
| **Depends on** | — |

### New here: monorepos and `.gitignore`

This project is a **monorepo**: the backend (`backend/`), the Flutter app (`app/`), and the docs live in one Git repository. One clone gives you everything, and one PR can change the API and the client together.

A **`.gitignore`** file lists paths Git should never track: virtual environments, build folders, editor files, and—most importantly—**`.env`**, which holds secrets. Once a secret is committed it stays in the Git history even after you delete the file, so set this up before writing any code.

| Never commit | Why |
| ------------ | --- |
| `.env` | Database passwords, JWT secret |
| `backend/.venv/`, `__pycache__/` | Machine-specific, large |
| `app/build/`, `app/.dart_tool/` | Generated by Flutter |
| `.idea/`, `*.iml` | Editor-specific files |

**Docs & tutorials:**

- [gitignore documentation](https://git-scm.com/docs/gitignore) — pattern syntax
- [github/gitignore templates](https://github.com/github/gitignore) — ready-made Python and Dart templates

### Your task

Create the repository with the target folder layout from the [sprint index](../README.md), a combined `.gitignore`, and a placeholder `README.md`. Your deliverable is a clean first commit on GitHub that every later ticket builds on.

### Instructions

1. Create the GitHub repository and clone it. Add top-level folders `backend/`, `docs/design/` (with the S1-01–S1-03 files if they exist), and leave `app/` for S1-10.
2. Write `.gitignore` combining the Python and Dart/Flutter templates. Make sure it contains `.env`, `.venv/`, `__pycache__/`, `.pytest_cache/`, `build/`, `.dart_tool/`, and `.idea/`.
3. Add a placeholder `README.md` with the project name, a one-paragraph description, and "Setup instructions: see S1-12".
4. Run `git status` and confirm nothing unexpected is listed.
5. Check your work: create a dummy `.env` file, run `git status`, and confirm `.env` is **not** listed. Delete the dummy file.

### Stay in scope

- Leave `.env.example` for S1-07 and `docker-compose.yml` for S1-08.
- Do not create the Flutter project yet; `flutter create` writes its own files in S1-10.

### Hints

- Keep `.env.example` tracked: use the pattern `.env` (not `.env*`) so the example file is still committed.

### Acceptance criteria

- [ ] The repository has `backend/`, `docs/design/`, `.gitignore`, and `README.md`
- [ ] `.env`, virtual environments, and Flutter build folders are ignored
- [ ] `git status` on a fresh clone shows a clean tree

### Suggested paths

`.gitignore`, `README.md`, `backend/`, `docs/design/`

### Commit

When this ticket is done, create a **new Git commit** for it. Do not mix unrelated tickets in the same commit. Put `S1-04` in the message, for example `S1-04: short summary`. Never commit `.env` or secrets.

---

## S1-05 — FastAPI project skeleton

| Field          | Value |
| -------------- | ----- |
| **Type**       | chore |
| **Week**       | 1 |
| **Priority**   | Must |
| **Estimate**   | M |
| **Depends on** | S1-04 |

### New here: virtual environments and FastAPI apps

A **virtual environment** (`venv`) is a private folder of Python packages for one project. It stops this project's FastAPI version from clashing with another project's. You create it once, **activate** it in each terminal, and install packages from `requirements.txt`.

**FastAPI** is a Python web framework. You create one `FastAPI()` object in `app/main.py`, attach **routers** to it, and run it with **Uvicorn**, the server process. `--reload` restarts the server when you save a file.

```text
backend/app/
  main.py          # app = FastAPI(...); app.include_router(...)
  api/ services/ schemas/ core/   # empty packages for now (__init__.py)
```

Creating the layer folders now, even empty, makes the layering rule visible from day one.

**Docs & tutorials:**

- [Python venv](https://docs.python.org/3/library/venv.html) — create and activate environments
- [FastAPI — First steps](https://fastapi.tiangolo.com/tutorial/first-steps/) — the smallest app and `/docs`
- [FastAPI — Bigger applications](https://fastapi.tiangolo.com/tutorial/bigger-applications/) — packages and routers
- [Uvicorn](https://www.uvicorn.org/) — running the server

### Your task

Create the backend package with its layer folders, a `requirements.txt`, and an app that starts with Uvicorn and shows `/docs`. Your deliverable is a backend that starts with one command.

### Instructions

1. In `backend/`, create and activate a virtual environment:

   ```powershell
   python -m venv .venv
   .\.venv\Scripts\Activate.ps1      # macOS/Linux: source .venv/bin/activate
   ```

2. Create `backend/requirements.txt` with `fastapi`, `uvicorn[standard]`, `pydantic-settings`, `pytest`, and `httpx`, then run `pip install -r requirements.txt`.
3. Create the packages `app/`, `app/api/`, `app/services/`, `app/schemas/`, `app/core/`, each with an empty `__init__.py`.
4. In `app/main.py`, create `app = FastAPI(title="Tic-Tac-Toe API", version="0.1.0")`.
5. Start the server from `backend/`: `uvicorn app.main:app --reload`.
6. Check your work: open `http://localhost:8000/docs` and see the empty Swagger UI page with the title "Tic-Tac-Toe API".

### Stay in scope

- Leave the first route for S1-06 and settings for S1-07.
- Leave `models/`, `repositories/`, `db/`, and `domain/` for Sprint 2; create them when they get their first file.

### Hints

- If PowerShell refuses to run `Activate.ps1`, run `Set-ExecutionPolicy -Scope CurrentUser RemoteSigned` once.
- Always run `uvicorn` from `backend/` so `app.main` can be found.

### Acceptance criteria

- [ ] `backend/requirements.txt` exists and installs cleanly in a fresh venv
- [ ] `uvicorn app.main:app --reload` starts without errors
- [ ] `/docs` shows the API title
- [ ] Layer packages `api`, `services`, `schemas`, `core` exist

### Suggested paths

`backend/requirements.txt`, `backend/app/main.py`, `backend/app/api/__init__.py`, `backend/app/services/__init__.py`, `backend/app/schemas/__init__.py`, `backend/app/core/__init__.py`

### Commit

When this ticket is done, create a **new Git commit** for it. Do not mix unrelated tickets in the same commit. Put `S1-05` in the message, for example `S1-05: short summary`. Never commit `.env` or secrets.

---

## S1-06 — Health endpoint

| Field          | Value |
| -------------- | ----- |
| **Type**       | feature |
| **Week**       | 1 |
| **Priority**   | Must |
| **Estimate**   | S |
| **Depends on** | S1-05 |

### New here: health checks and layered routes

A **health endpoint** is a tiny route (`GET /health`) that answers "is this process up?" Render uses it in Sprint 6 to decide whether a deploy succeeded, and your Flutter app uses it in S1-11 to show whether the backend is reachable.

Even for one line of logic, practice the layered flow: the **router** in `api/` receives the request, calls a **service** function, and returns a **schema**. This is the same shape as every game endpoint in Sprint 3.

```text
GET /health → api/health.py → services/health.py → schemas/health.py → {"status": "ok"}
```

**Docs & tutorials:**

- [FastAPI — Response model](https://fastapi.tiangolo.com/tutorial/response-model/) — Pydantic schemas as responses
- [FastAPI — Bigger applications](https://fastapi.tiangolo.com/tutorial/bigger-applications/) — `APIRouter` and `include_router`
- [HTTP response status codes (MDN)](https://developer.mozilla.org/en-US/docs/Web/HTTP/Reference/Status) — `200` vs `503`

### Your task

Implement `GET /health` returning `{"status": "ok"}` through the three layers. Your deliverable is a layered health route visible in `/docs`.

### Instructions

1. Add `app/schemas/health.py` with `class HealthResponse(BaseModel): status: str`.
2. Add `app/services/health.py` with `def get_health() -> HealthResponse` that returns `HealthResponse(status="ok")`. Do not import FastAPI here.
3. Add `app/api/health.py` with `router = APIRouter(tags=["health"])` and `@router.get("/health", response_model=HealthResponse)` that calls the service.
4. Register the router in `app/main.py` with `app.include_router(health.router)`. Note: `/health` has **no** `/api` prefix.
5. Check your work: in `/docs`, use "Try it out" on `GET /health`, or run `curl http://localhost:8000/health`. Expect HTTP 200 and `{"status":"ok"}`.

### Stay in scope

- Leave database checks for the stretch ticket S2-S1; liveness is enough here.
- Do not return environment values, versions of secrets, or stack traces.

### Hints

- Keep the route function to one line: call the service, return the result.

### Acceptance criteria

- [ ] `GET /health` returns HTTP 200 with `{"status": "ok"}`
- [ ] The route lives in `api/`, calls a `services/` function, and uses a `schemas/` response model
- [ ] The endpoint appears in `/docs` under the `health` tag

### Suggested paths

`backend/app/api/health.py`, `backend/app/services/health.py`, `backend/app/schemas/health.py`, `backend/app/main.py`

### Commit

When this ticket is done, create a **new Git commit** for it. Do not mix unrelated tickets in the same commit. Put `S1-06` in the message, for example `S1-06: short summary`. Never commit `.env` or secrets.

---

## S1-07 — Settings and environment config

| Field          | Value |
| -------------- | ----- |
| **Type**       | feature |
| **Week**       | 2 |
| **Priority**   | Must |
| **Estimate**   | M |
| **Depends on** | S1-06 |

### New here: environment variables, `.env`, and CORS

Configuration that changes between your laptop and the cloud—database URL, secrets, allowed origins—belongs in **environment variables**, not in code. Locally you keep them in a **`.env`** file (gitignored). You commit **`.env.example`** with safe placeholder values so others know which variables exist.

**pydantic-settings** reads these variables into a typed `Settings` class. If a required value is missing or has the wrong type, the app fails at startup with a clear error instead of failing later.

**CORS** (Cross-Origin Resource Sharing) is a browser rule: a web page served from `http://localhost:5000` may only call `http://localhost:8000` if the API says that origin is allowed. Android and Windows apps are not browsers and ignore CORS, but Flutter **web** needs it. You add the middleware now so the web build works from day one.

| Variable | Example (local) | Used from |
| -------- | --------------- | --------- |
| `APP_ENV` | `development` | Sprint 1 |
| `CORS_ORIGINS` | `http://localhost:5000` | Sprint 1 |
| `POSTGRES_USER`, `POSTGRES_PASSWORD`, `POSTGRES_DB` | `tictactoe` | S1-08 |
| `DATABASE_URL` | `postgresql+psycopg://tictactoe:tictactoe@localhost:5432/tictactoe` | Sprint 2 |
| `JWT_SECRET`, `JWT_ALGORITHM`, `ACCESS_TOKEN_EXPIRE_MINUTES` | `change-me`, `HS256`, `60` | Sprint 2 |

**Docs & tutorials:**

- [FastAPI — Settings and environment variables](https://fastapi.tiangolo.com/advanced/settings/) — `BaseSettings` and caching settings
- [Pydantic Settings](https://docs.pydantic.dev/latest/concepts/pydantic_settings/) — `.env` files and field types
- [FastAPI — CORS](https://fastapi.tiangolo.com/tutorial/cors/) — `CORSMiddleware`
- [CORS (MDN)](https://developer.mozilla.org/en-US/docs/Web/HTTP/Guides/CORS) — why browsers enforce it

### Your task

Add a `Settings` class, a root `.env.example`, and CORS middleware driven by `CORS_ORIGINS`. Every later sprint adds its settings here. Your deliverable is configuration that comes only from the environment.

### Instructions

1. Create `.env.example` in the repository root with all variables from the table above, using placeholder values. Add a comment line: `# Copy to .env. Never commit .env.`
2. Copy it: `Copy-Item .env.example .env` (macOS/Linux: `cp .env.example .env`).
3. In `backend/app/core/config.py`, define `class Settings(BaseSettings)` with `app_env: str = "development"` and `cors_origins: list[str]`. Point `model_config` at the **repository root** `.env` (for example with a path built from `Path(__file__).resolve().parents[3] / ".env"`) and set `extra="ignore"` so the Postgres and later variables do not cause errors.
4. Add `get_settings()` decorated with `@lru_cache` that returns `Settings()`.
5. In `app/main.py`, add `CORSMiddleware` with `allow_origins=get_settings().cors_origins`, `allow_methods=["*"]`, `allow_headers=["*"]`.
6. Check your work: start the API; it starts. Temporarily rename `.env` and restart: the app fails with a clear "field required" error for `cors_origins`. Rename it back.

### Stay in scope

- Leave `DATABASE_URL` and JWT fields unused until Sprint 2 (S2-01 and S2-07 add them to `Settings`).
- Do not read `os.environ` anywhere else.

### Hints

- For a list in `.env`, write JSON: `CORS_ORIGINS=["http://localhost:5000"]`.
- Never put a real password in `.env.example`—use obvious placeholders.

### Acceptance criteria

- [ ] `.env.example` is committed; `.env` is not
- [ ] `Settings` in `core/config.py` loads values from the root `.env`
- [ ] CORS origins come from `CORS_ORIGINS`, not from code
- [ ] A missing required setting stops the app at startup with a clear error

### Suggested paths

`.env.example`, `backend/app/core/config.py`, `backend/app/main.py`

### Commit

When this ticket is done, create a **new Git commit** for it. Do not mix unrelated tickets in the same commit. Put `S1-07` in the message, for example `S1-07: short summary`. Never commit `.env` or secrets.

---

## S1-08 — PostgreSQL with Docker Compose

| Field          | Value |
| -------------- | ----- |
| **Type**       | chore |
| **Week**       | 2 |
| **Priority**   | Must |
| **Estimate**   | M |
| **Depends on** | S1-07 |

### New here: containers, Compose, and health checks

A **container** runs a program with everything it needs, isolated from your computer. The official `postgres` **image** gives you a working PostgreSQL server without installing it on Windows. **Docker Compose** describes one or more containers in `docker-compose.yml` so one command starts them all.

Two details matter for databases:

| Concept | Why |
| ------- | --- |
| **Volume** | Stores the data outside the container, so `docker compose down` does not delete your tables |
| **Health check** | `pg_isready` tells Compose when PostgreSQL is actually ready, not just started. In Sprint 5 the API container waits for it |

From your computer, the database is at `localhost:5432` because Compose **publishes** that port. In Sprint 5, the API container reaches it at host name `db` instead.

**Docs & tutorials:**

- [Install Docker Desktop on Windows](https://docs.docker.com/desktop/setup/install/windows-install/) — setup and WSL 2
- [Docker Compose quickstart](https://docs.docker.com/compose/gettingstarted/) — services, ports, volumes
- [postgres official image](https://hub.docker.com/_/postgres) — `POSTGRES_USER`, `POSTGRES_PASSWORD`, `POSTGRES_DB`
- [Control startup order in Compose](https://docs.docker.com/compose/how-tos/startup-order/) — health checks and `depends_on`

### Your task

Add a `docker-compose.yml` with a `db` service running PostgreSQL 16 with a named volume and a health check. Sprint 2 connects to it. Your deliverable is a database that starts with `docker compose up -d db`.

### Instructions

1. Create `docker-compose.yml` in the repository root with a `db` service using `image: postgres:16`.
2. Read `POSTGRES_USER`, `POSTGRES_PASSWORD`, and `POSTGRES_DB` from `.env` (Compose reads the root `.env` automatically; reference them as `${POSTGRES_USER}`).
3. Publish port `5432:5432` and mount a named volume `pgdata:/var/lib/postgresql/data`.
4. Add a health check: `test: ["CMD-SHELL", "pg_isready -U $${POSTGRES_USER} -d $${POSTGRES_DB}"]`, `interval: 5s`, `retries: 10`.
5. Start it: `docker compose up -d db`, then `docker compose ps`.
6. Check your work: `docker compose ps` shows `db` as `healthy`. Run `docker compose exec db psql -U tictactoe -d tictactoe -c "select 1;"` and see one row.

### Stay in scope

- Leave the `api` service for S5-03; the backend still runs on your machine with Uvicorn.
- Do not create tables by hand; Alembic creates them from Sprint 2 onward.

### Hints

- If port 5432 is taken by a local PostgreSQL install, publish `5433:5432` and update `DATABASE_URL` in `.env` to match.
- `docker compose down -v` deletes the volume and all data—use it only when you want a clean slate.

### Acceptance criteria

- [ ] `docker compose up -d db` starts PostgreSQL 16 and it becomes `healthy`
- [ ] Credentials come from `.env`, not from `docker-compose.yml`
- [ ] Data survives `docker compose down` followed by `docker compose up -d db`

### Suggested paths

`docker-compose.yml`, `.env.example`

### Commit

When this ticket is done, create a **new Git commit** for it. Do not mix unrelated tickets in the same commit. Put `S1-08` in the message, for example `S1-08: short summary`. Never commit `.env` or secrets.

---

## S1-09 — Pytest smoke test

| Field          | Value |
| -------------- | ----- |
| **Type**       | test |
| **Week**       | 2 |
| **Priority**   | Must |
| **Estimate**   | S |
| **Depends on** | S1-06 |

### New here: pytest and FastAPI's TestClient

**pytest** finds files named `test_*.py`, runs every function named `test_*`, and reports which `assert` statements failed. A **smoke test** is the smallest check that the app starts and answers.

FastAPI's **`TestClient`** calls your app in memory—no running server needed—so tests are fast and repeatable. In Sprint 2 you add database fixtures; in Sprint 4 CI runs these tests on every push.

```python
client = TestClient(app)
response = client.get("/health")
assert response.status_code == 200
```

**Docs & tutorials:**

- [pytest — Get started](https://docs.pytest.org/en/stable/getting-started.html) — test discovery and asserts
- [FastAPI — Testing](https://fastapi.tiangolo.com/tutorial/testing/) — `TestClient`

### Your task

Add `backend/tests/test_health.py` that checks `GET /health`. Your deliverable is a green `pytest` run that later sprints extend.

### Instructions

1. Create `backend/tests/__init__.py` (empty) and `backend/tests/test_health.py`.
2. Write `test_health_returns_ok` that uses `TestClient(app)` to call `/health` and asserts status `200` and body `{"status": "ok"}`.
3. Add a `pytest.ini` (or `[tool.pytest.ini_options]` in `pyproject.toml`) in `backend/` with `testpaths = tests`.
4. Check your work: from `backend/` with the venv active, run `pytest -v` and see 1 passed.

### Stay in scope

- Leave database fixtures and `conftest.py` for S2-04.
- Leave CI for S4-03.

### Hints

- Tests read the same `.env` as the app. If a test fails with a settings error, check that `.env` exists in the repository root.

### Acceptance criteria

- [ ] `pytest -v` in `backend/` runs and passes `test_health_returns_ok`
- [ ] The test uses `TestClient` and needs no running server

### Suggested paths

`backend/tests/__init__.py`, `backend/tests/test_health.py`, `backend/pytest.ini`

### Commit

When this ticket is done, create a **new Git commit** for it. Do not mix unrelated tickets in the same commit. Put `S1-09` in the message, for example `S1-09: short summary`. Never commit `.env` or secrets.

---

## S1-10 — Flutter app shell

| Field          | Value |
| -------------- | ----- |
| **Type**       | chore |
| **Week**       | 2 |
| **Priority**   | Must |
| **Estimate**   | M |
| **Depends on** | S1-04 |

### New here: Flutter projects, Material 3, and named routes

**Flutter** builds one Dart codebase into Android, Windows, and web apps. `flutter create` generates the project, including a folder per platform. `pubspec.yaml` lists packages (like `requirements.txt` in Python); `flutter pub add` adds them.

**Material Design 3** is Google's design system. In Flutter you get it through `MaterialApp` with a `ThemeData` built from a `ColorScheme.fromSeed(...)`, so all buttons and cards share one palette.

**Named routes** map strings such as `/` to screens. Later sprints add `/login`, `/register`, `/game`, `/history`, and `/settings`.

| Target | Command | Good for |
| ------ | ------- | -------- |
| Android emulator | `flutter run` (select emulator) | The main target |
| Windows desktop | `flutter run -d windows` | Fast native testing; needs Visual Studio "Desktop development with C++" |
| Chrome / Edge | `flutter run -d chrome` | Light machines; needs CORS (S1-07) |

**Docs & tutorials:**

- [Install Flutter on Windows](https://docs.flutter.dev/get-started/install/windows) — SDK, Android Studio, `flutter doctor`
- [Flutter CLI reference](https://docs.flutter.dev/reference/flutter-cli) — `flutter create`, `run`, `pub add`
- [Material Design for Flutter](https://docs.flutter.dev/ui/design/material) — Material 3 and theming
- [Navigate with named routes](https://docs.flutter.dev/cookbook/navigation/named-routes) — the `routes` map

### Your task

Create the Flutter project in `app/` with a Material 3 theme, the target folder structure under `lib/`, and a placeholder home screen. Your deliverable is an app that runs on at least one target and shows "Tic-Tac-Toe".

### Instructions

1. From the repository root, run `flutter create --project-name tictactoe_app --platforms android,windows,web app`.
2. In `app/`, run `flutter pub add dio provider`.
3. Create the folders `lib/api/`, `lib/models/`, `lib/repositories/`, `lib/providers/`, `lib/screens/`, `lib/widgets/` (add files as tickets need them).
4. Replace the counter demo: `lib/main.dart` only calls `runApp(const TicTacToeApp())`; `lib/app.dart` defines `TicTacToeApp` with `MaterialApp(title: 'Tic-Tac-Toe', theme: ThemeData(colorScheme: ColorScheme.fromSeed(seedColor: Colors.indigo)), routes: {'/': (_) => const HomeScreen()})`.
5. Create `lib/screens/home_screen.dart` with a `Scaffold`, an `AppBar` titled "Tic-Tac-Toe", and a centered placeholder text.
6. Delete or rewrite `test/widget_test.dart` so it pumps `TicTacToeApp` and finds the "Tic-Tac-Toe" title.
7. Check your work: run `flutter doctor` (fix anything red for your chosen target), then `flutter run` and `flutter test`. The app shows the title; the test passes.

### Stay in scope

- Leave the HTTP call to S1-11.
- Leave login and register screens for Sprint 4; leave the game board for Sprint 5.
- Do not add `shared_preferences` yet; S4-08 adds it.

### Hints

- If the Android emulator is slow, use Windows or Chrome for daily work and test on the emulator once a week.

### Acceptance criteria

- [ ] `app/` is a Flutter project named `tictactoe_app` with Android, Windows, and web platforms
- [ ] `lib/main.dart`, `lib/app.dart`, and `lib/screens/home_screen.dart` exist; the counter demo is gone
- [ ] The app uses a Material 3 `ColorScheme.fromSeed` theme
- [ ] `flutter test` passes

### Suggested paths

`app/pubspec.yaml`, `app/lib/main.dart`, `app/lib/app.dart`, `app/lib/screens/home_screen.dart`, `app/test/widget_test.dart`

### Commit

When this ticket is done, create a **new Git commit** for it. Do not mix unrelated tickets in the same commit. Put `S1-10` in the message, for example `S1-10: short summary`. Never commit `.env` or secrets.

---

## S1-11 — API client and health status screen

| Field          | Value |
| -------------- | ----- |
| **Type**       | feature |
| **Week**       | 2 |
| **Priority**   | Must |
| **Estimate**   | M |
| **Depends on** | S1-06, S1-07, S1-10 |

### New here: Dio, Provider, and `10.0.2.2`

**Dio** is an HTTP client for Dart. You create **one** `Dio` instance with a `baseUrl` and reuse it for every request. **Provider** shares objects down the widget tree. A `ChangeNotifier` holds state (loading, ok, error) and calls `notifyListeners()` when it changes; widgets that `watch` it rebuild.

The Android emulator is a separate virtual device. Inside it, `localhost` means the emulator itself, **not** your computer. Use `10.0.2.2` to reach your computer from the emulator.

| Running on | API base URL |
| ---------- | ------------ |
| Android emulator | `http://10.0.2.2:8000` |
| Windows / web | `http://localhost:8000` |

Android also blocks plain `http://` traffic by default. For local development you allow it in the **debug** manifest only; the cloud API uses `https://` in Sprint 6.

**Docs & tutorials:**

- [dio package](https://pub.dev/packages/dio) — `BaseOptions`, `get`, errors
- [Simple app state management](https://docs.flutter.dev/data-and-backend/state-mgmt/simple) — `ChangeNotifier` and Provider
- [Set up Android Emulator networking](https://developer.android.com/studio/run/emulator-networking) — why `10.0.2.2`
- [Android network security configuration](https://developer.android.com/privacy-and-security/security-config) — cleartext traffic rules

### Your task

Make the home screen call `GET /health` through the Flutter layers and show "API: ok", a loading indicator, or an error with a Retry button. This proves the whole stack is connected. Your deliverable is a working health status on the home screen.

### Instructions

1. Create `lib/config.dart` with `String defaultApiBaseUrl()` that returns `http://10.0.2.2:8000` when `defaultTargetPlatform == TargetPlatform.android && !kIsWeb`, otherwise `http://localhost:8000`.
2. Create `lib/api/api_client.dart` with an `ApiClient` class that owns a single `Dio(BaseOptions(baseUrl: ..., connectTimeout: Duration(seconds: 5)))`.
3. Create `lib/repositories/health_repository.dart` with `Future<String> fetchStatus()` that calls `GET /health` and returns the `status` field.
4. Create `lib/providers/health_provider.dart`: a `ChangeNotifier` with `isLoading`, `status`, `errorMessage`, and `Future<void> check()`. Catch `DioException` and set a friendly message such as "API unreachable".
5. In `app.dart`, wrap `MaterialApp` with `MultiProvider` that creates `ApiClient`, `HealthRepository`, and `HealthProvider` (call `check()` on creation). In `HomeScreen`, show a spinner, "API: ok", or the error plus a **Retry** button.
6. In `android/app/src/debug/AndroidManifest.xml`, add `android:usesCleartextTraffic="true"` to the `<application>` element.
7. Check your work: with the API running, start the app on your target and see "API: ok". Stop the API, tap Retry, and see the error. For web, run `flutter run -d chrome --web-port 5000` so the origin matches `CORS_ORIGINS`.

### Stay in scope

- Leave the auth interceptor and token header for S4-10.
- Leave a configurable API URL for S6-06 and `--dart-define` for S7-01.

### Hints

- Do not `import 'dart:io'` for `Platform` in shared code; it breaks the web build. Use `defaultTargetPlatform` and `kIsWeb` from `package:flutter/foundation.dart`.
- Start Uvicorn normally; the emulator reaches it through `10.0.2.2` without extra flags.

### Acceptance criteria

- [ ] The home screen shows "API: ok" when the backend runs, and an error with Retry when it does not
- [ ] Only `ApiClient` creates a `Dio` instance; the screen talks to `HealthProvider` only
- [ ] The base URL is chosen per platform in `config.dart`
- [ ] Cleartext HTTP is allowed in the debug manifest only

### Suggested paths

`app/lib/config.dart`, `app/lib/api/api_client.dart`, `app/lib/repositories/health_repository.dart`, `app/lib/providers/health_provider.dart`, `app/lib/screens/home_screen.dart`, `app/lib/app.dart`, `app/android/app/src/debug/AndroidManifest.xml`

### Commit

When this ticket is done, create a **new Git commit** for it. Do not mix unrelated tickets in the same commit. Put `S1-11` in the message, for example `S1-11: short summary`. Never commit `.env` or secrets.

---

## S1-12 — README runbook

| Field          | Value |
| -------------- | ----- |
| **Type**       | docs |
| **Week**       | 2 |
| **Priority**   | Must |
| **Estimate**   | S |
| **Depends on** | S1-08, S1-11 |

### New here: runbooks

A **runbook** is a step-by-step guide that gets someone from "fresh clone" to "running app" without asking you anything. If a classmate needs to message you to start your project, the runbook is incomplete. Teachers and future teammates read this file first.

Good runbooks list **prerequisites** with versions, give **copy-paste commands** (with Windows PowerShell variants), say what success looks like after each step, and include a short **troubleshooting** section for the problems you actually hit.

**Docs & tutorials:**

- [About READMEs (GitHub)](https://docs.github.com/en/repositories/managing-your-repositorys-settings-and-features/customizing-your-repository/about-readmes) — what readers expect
- [Basic writing and formatting syntax (GitHub)](https://docs.github.com/en/get-started/writing-on-github/getting-started-with-writing-and-formatting-on-github/basic-writing-and-formatting-syntax) — Markdown

### Your task

Rewrite the root `README.md` as a runbook that starts the database, backend, tests, and Flutter app from a fresh clone. Your deliverable is a README a classmate can follow alone.

### Instructions

1. Add sections: **About**, **Prerequisites** (Python 3.12+, Docker Desktop, Flutter SDK, Android Studio, Git), **Setup**, **Run the backend**, **Run the tests**, **Run the Flutter app**, **Troubleshooting**, **Project docs** (links to `docs/design/` and `docs/sprints/`).
2. Under Setup, include `Copy-Item .env.example .env` and `docker compose up -d db`.
3. Under Run the backend, include venv creation and activation (PowerShell and macOS/Linux), `pip install -r requirements.txt`, and `uvicorn app.main:app --reload`, plus the URLs to check.
4. Under Run the Flutter app, include `flutter pub get`, `flutter run`, the web command with `--web-port 5000`, and the `10.0.2.2` note.
5. Under Troubleshooting, add at least three real problems you met (for example port 5432 in use, PowerShell execution policy, emulator cannot reach the API).
6. Check your work: ask a classmate (or use a fresh folder yourself) to clone and follow the README without help. Fix every step where they got stuck.

### Stay in scope

- Leave the auth and game sections for later sprints; update the README when startup steps change.

### Hints

- Paste commands exactly as you ran them, then run them again from the README to be sure.

### Acceptance criteria

- [ ] A fresh clone reaches "API: ok" in the Flutter app by following only the README
- [ ] Commands include PowerShell variants where they differ
- [ ] Troubleshooting lists at least three real issues and fixes
- [ ] The README links to the design docs and sprint guide

### Suggested paths

`README.md`

### Commit

When this ticket is done, create a **new Git commit** for it. Do not mix unrelated tickets in the same commit. Put `S1-12` in the message, for example `S1-12: short summary`. Never commit `.env` or secrets.

---

## Stretch tickets

Optional extras after Must/Should. Same ticket shape; skip them if you are out of time.

## S1-S1 — Ruff linting and formatting

| Field          | Value |
| -------------- | ----- |
| **Type**       | chore |
| **Week**       | — |
| **Priority**   | Stretch |
| **Estimate**   | S |
| **Depends on** | S1-05 |

### New here: linters and formatters

A **linter** finds likely bugs and style problems (unused imports, undefined names). A **formatter** rewrites code into one consistent style so reviews focus on logic, not spaces. **Ruff** does both for Python and is very fast. Flutter already ships `flutter analyze` and `dart format`.

**Docs & tutorials:**

- [Ruff documentation](https://docs.astral.sh/ruff/) — `ruff check` and `ruff format`
- [Dart format](https://dart.dev/tools/dart-format) — formatting Dart code

### Your task

Add Ruff to the backend with a small config and document lint and format commands for both projects. Your deliverable is a clean `ruff check` run.

### Instructions

1. Add `ruff` to `backend/requirements.txt` and install it.
2. Add `[tool.ruff]` settings to `backend/pyproject.toml` (line length 100, rule sets `E`, `F`, `I`).
3. Run `ruff check --fix .` and `ruff format .` in `backend/`; fix remaining warnings.
4. Run `flutter analyze` and `dart format .` in `app/`.
5. Check your work: both linters report no issues. Add the commands to the README.

### Stay in scope

- Leave running Ruff in CI to S4-03 (add a step there if you did this ticket).

### Hints

- Commit formatting changes separately from logic changes so diffs stay readable.

### Acceptance criteria

- [ ] `ruff check .` passes in `backend/`
- [ ] `flutter analyze` passes in `app/`
- [ ] The README lists the lint and format commands

### Suggested paths

`backend/pyproject.toml`, `backend/requirements.txt`, `README.md`

### Commit

When this ticket is done, create a **new Git commit** for it. Do not mix unrelated tickets in the same commit. Put `S1-S1` in the message, for example `S1-S1: short summary`. Never commit `.env` or secrets.

---

## S1-S2 — VS Code workspace settings

| Field          | Value |
| -------------- | ----- |
| **Type**       | chore |
| **Week**       | — |
| **Priority**   | Stretch |
| **Estimate**   | S |
| **Depends on** | S1-05, S1-10 |

### New here: shared editor configuration

A `.vscode/` folder can hold **recommended extensions** (`extensions.json`) and **launch configurations** (`launch.json`) so anyone opening the repo can start the API or the Flutter app with F5 and debug with breakpoints. Share only settings that help everyone; keep personal preferences out.

**Docs & tutorials:**

- [VS Code — Debugging](https://code.visualstudio.com/docs/editor/debugging) — `launch.json`
- [Python in VS Code](https://code.visualstudio.com/docs/python/python-tutorial) — interpreter and debugging
- [Flutter in VS Code](https://docs.flutter.dev/tools/vs-code) — run and debug Flutter

### Your task

Add recommended extensions and two launch configurations: "Backend (Uvicorn)" and "Flutter app". Your deliverable is F5-to-run for both projects.

### Instructions

1. Create `.vscode/extensions.json` recommending the Python, Dart, and Flutter extensions.
2. Create `.vscode/launch.json` with a `debugpy` configuration that runs `uvicorn app.main:app --reload` with `cwd` set to `backend`, and a `dart` configuration with `cwd` set to `app`.
3. Make sure `.gitignore` still ignores personal files but not these two.
4. Check your work: set a breakpoint in `services/health.py`, start "Backend (Uvicorn)", call `/health`, and see the breakpoint hit.

### Stay in scope

- Do not commit personal settings such as themes or font sizes.

### Hints

- Select the interpreter in `backend/.venv` once with "Python: Select Interpreter".

### Acceptance criteria

- [ ] Both launch configurations start their app
- [ ] A backend breakpoint is hit when calling `/health`

### Suggested paths

`.vscode/extensions.json`, `.vscode/launch.json`

### Commit

When this ticket is done, create a **new Git commit** for it. Do not mix unrelated tickets in the same commit. Put `S1-S2` in the message, for example `S1-S2: short summary`. Never commit `.env` or secrets.

---

## Related

- Index: [../README.md](../README.md)
- Next tickets: [sprint-02-tickets.md](sprint-02-tickets.md) (database and accounts)
