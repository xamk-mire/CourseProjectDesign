# Cloud Multiplayer Tic-Tac-Toe — Your Sprint Guide

Welcome. This is your roadmap for building the **Cloud Multiplayer Tic-Tac-Toe** game—a board-game cafe you open in stages: first the building and the floor plan, then the membership desk, then the game tables with a strict referee, then the front room where players sit down, then a portable kiosk you can set up downtown, then the downtown rent and the cafe guidebook, and optionally a grand opening with installable builds. When you are done with the core, two players on two devices log in, share a game code, and play the same Tic-Tac-Toe game against a cloud-hosted FastAPI backend and PostgreSQL database.

Work through the sprints in order. Each sprint's **ticket backlog** tells you **what to build**, **why it matters**, and **which tickets to pick up** week by week.

The project brief is in [../initial-project-summary.md](../initial-project-summary.md). Remember its main goal: you are **not** building a visually complex game. You are learning how a native app, a server-side API, a relational database, and cloud services work together.

## What you are building

| Layer    | Your tools |
| -------- | ---------- |
| Frontend | Flutter, Dart, Material Design 3, Dio (HTTP), Provider (state), shared_preferences (local storage). Targets: Android emulator first, Windows desktop and Chrome/Edge (web) as alternatives |
| Backend  | Python, FastAPI, Pydantic, SQLAlchemy 2, Alembic, PyJWT, pwdlib (bcrypt), pytest |
| Database | PostgreSQL (Docker locally, Neon in the cloud), DBeaver or pgAdmin for inspection |
| Cloud    | Render (backend web service, deployed from GitHub), Neon PostgreSQL. Google Cloud Run is a stretch alternative |
| Ops      | Git, GitHub, GitHub Actions (CI), Docker Desktop, Docker Compose, Bruno or Postman |

```text
 Flutter client A ─┐                         ┌──────────────────────────┐
 (Android emulator)│  HTTPS / REST + JWT     │  FastAPI backend         │      ┌──────────────┐
                   ├────────────────────────►│  api → services →        │─────►│  PostgreSQL  │
 Flutter client B ─┘  polls GET /api/games/  │  repositories → models   │ SQL  │  (Docker /   │
 (Windows or web)     {code} every ~2 s      │  domain/rules.py (pure)  │      │   Neon)      │
                                             └──────────────────────────┘      └──────────────┘
```

The server owns the truth: the clients only **ask** to make a move, and the backend decides whether the move is legal, updates the board, and detects wins and draws. Both clients see the new state the next time they poll.

The ticket files under **`tickets/`** are your week-by-week work. Keep the current sprint's backlog open while you implement.

## Your calendar (core = Sprints 1–6 → 14 weeks; Sprint 7 optional → +2 weeks)

Sprints 1–6 are **core**. Sprint 7 is **optional**: release builds, hardening, and deeper docs. Pick up Stretch tickets only after the Must and Should tickets in that sprint are done. Priorities in Sprint 7 apply only within that sprint.

| Sprint | Weeks | Tickets | You will focus on |
| ------ | ----- | ------- | ----------------- |
| 1 | 1–2 | [sprint-01-tickets.md](tickets/sprint-01-tickets.md) | Design and walking skeleton |
| 2 | 3–4 | [sprint-02-tickets.md](tickets/sprint-02-tickets.md) | Database and accounts (JWT) |
| 3 | 5–6 | [sprint-03-tickets.md](tickets/sprint-03-tickets.md) | Game sessions API |
| 4 | 7–8 | [sprint-04-tickets.md](tickets/sprint-04-tickets.md) | API finish and app login — **Milestone 1** |
| 5 | 9–11 | [sprint-05-tickets.md](tickets/sprint-05-tickets.md) | Containers and Flutter game client — **Milestone 2** |
| 6 | 12–14 | [sprint-06-tickets.md](tickets/sprint-06-tickets.md) | Cloud deploy and documentation — **Milestone 3** |
| 7 | 15–16 (optional) | [sprint-07-tickets.md](tickets/sprint-07-tickets.md) | Release builds and hardening |

```text
Core:     Sprint 1 → Sprint 2 → Sprint 3 → Sprint 4 → Sprint 5 → Sprint 6
Stretch:                        └ open games      └ leaderboard API  └ WebSockets  └ Cloud Run blueprint
Optional:                                                                        → Sprint 7 (release, security, Cloud Run, AI)
```

**Milestones compared with the brief.** The project brief places the three milestones at weeks 4, 8, and 12. This plan puts them at the end of weeks **7**, **11**, and **14**, because user accounts with JWT are part of the core scope and several sprints get more than two weeks.

| Milestone | Brief | This plan | What it proves |
| --------- | ----- | --------- | -------------- |
| 1 — Backend | Week 4 | End of Sprint 4 week 1 (week 7) | REST API with game rules, PostgreSQL, automated tests, CI |
| 2 — Flutter application | Week 8 | End of Sprint 5 (week 11) | Two clients play one game against the local Compose backend |
| 3 — Cloud deployment | Week 12 | End of Sprint 6 (week 14) | Two clients play against the cloud backend and database; docs are complete. An installable build is optional (Sprint 7) |

## How to use tickets

Tickets live in `docs/sprints/tickets/`, one file per sprint. If your team uses GitHub Issues or a GitHub Project board, copy each ticket into an issue and keep the ID in the title.

| Field      | Meaning for you |
| ---------- | --------------- |
| ID         | `S{sprint}-{number}` — e.g. `S1-03` |
| Stretch ID | `S{sprint}-S{n}` — optional extras, e.g. `S1-S1` |
| Type       | `feature`, `chore`, `docs`, or `test` |
| Week       | Week inside that sprint (Sprint 3 week 1 = course week 5) |
| Priority   | **Must** — needed for the sprint demo. **Should** — do it unless you are blocked; you may defer it with a written reason. **Stretch** — nice to have after everything else |
| Estimate   | S (an hour or two) / M (half a day) / L (a day or more) — rough size only |

Each ticket expands on **New here** (concept + **Docs & tutorials**), **Your task**, **Instructions**, **Stay in scope**, **Hints**, **Acceptance criteria**, **Suggested paths**, and **Commit**. Prefer one commit per ticket. Put the ID in the commit message and PR title, e.g. `S3-08: submit move API`.

## Target folder layout

```text
tictactoe/                          # your repository root
  README.md                         # runbook: how to start everything (Sprint 1; polished in Sprint 6)
  .gitignore
  .env.example                      # copy to .env (never commit .env)
  docker-compose.yml                # db (Sprint 1), api (Sprint 5)
  .github/workflows/
    backend-ci.yml                  # Sprint 4
  backend/
    requirements.txt
    Dockerfile                      # Sprint 5
    alembic.ini
    alembic/versions/               # migrations (Sprint 2 onward)
    scripts/start.sh                # Sprint 5
    app/
      main.py                       # FastAPI app, routers, middleware
      core/config.py                # Settings (pydantic-settings)
      core/security.py              # password hashing, JWT (Sprint 2)
      db/base.py, db/session.py     # SQLAlchemy Base, engine, get_db (Sprint 2)
      models/                       # user.py, game.py, move.py
      schemas/                      # Pydantic request/response models
      repositories/                 # database queries only
      services/                     # use cases and business rules
      api/                          # routers: health, auth, games, players; deps.py
      domain/rules.py               # pure Tic-Tac-Toe rules (no FastAPI, no SQLAlchemy)
    tests/                          # pytest
  app/                              # Flutter project (package name tictactoe_app)
    pubspec.yaml
    lib/
      main.dart, app.dart, config.dart
      api/                          # Dio client, interceptor, ApiException
      models/                       # User, Game, Move, PlayerHistory
      storage/                      # token and settings storage (shared_preferences)
      repositories/                 # one per backend area: auth, games, history
      providers/                    # ChangeNotifiers: auth, game, history, settings
      screens/                      # login, register, home, game, history, settings
      widgets/                      # board, status banner, error view
    test/
    config/                         # cloud.json for --dart-define (optional Sprint 7)
  docs/
    design/                         # requirements, data model, API contract (Sprint 1)
    architecture.md                 # Sprint 6 (extended in Sprint 7)
    deployment.md                   # Sprint 6 (operations extended in Sprint 7)
    deliverables.md                 # Sprint 6
    demo.md                         # Sprint 6 (release rehearsal in Sprint 7)
    sprints/                        # this guide
```

**Backend layering rule:** call inward only — `api` → `services` → `repositories` → `models`/`db`. Routers parse the request and shape the response; services hold the use cases; repositories hold the SQL; `domain/rules.py` holds pure game logic that any layer may call and that never imports FastAPI or SQLAlchemy.

**Flutter layering rule:** `screens`/`widgets` → `providers` → `repositories` → `api`. Widgets never call Dio directly; they read state from a provider and call provider methods.

## Working together

You may do this project alone or in a small team. The rules are the same either way.

- Branch per week or per ticket, e.g. `sprint-01/compose-db` or `S3-08-submit-move`.
- A new commit per ticket with the ticket ID in the message.
- A PR at the end of the week with a short note: what to run and what to click. Working alone? Open the PR anyway and review your own diff before merging.
- In a team, split by **ticket**, not by layer: the person who builds an API ticket should also write its tests. Agree on the API contract (S1-03) before frontend and backend work happen in parallel.
- Never commit real secrets. Keep `.env` gitignored and update `.env.example` whenever you add a setting.

## Starting the app (from Sprint 1 onward)

Prerequisites: Git, Python 3.12+, Docker Desktop, Flutter SDK, Android Studio (for the emulator), VS Code.

```powershell
# 1. Configuration
Copy-Item .env.example .env            # macOS/Linux: cp .env.example .env

# 2. Database
docker compose up -d db

# 3. Backend
cd backend
python -m venv .venv
.\.venv\Scripts\Activate.ps1           # macOS/Linux: source .venv/bin/activate
pip install -r requirements.txt
alembic upgrade head                   # from Sprint 2 onward
uvicorn app.main:app --reload          # http://localhost:8000/health and /docs

# 4. Flutter client (new terminal)
cd app
flutter pub get
flutter run                            # pick the Android emulator, Windows, or Chrome
flutter run -d chrome --web-port 5000  # web: the port must match CORS_ORIGINS
```

From Sprint 5 onward you can also run the database and the API together with `docker compose up --build`.

## Cross-cutting decisions

**Accounts and auth (from Sprint 2).** Players register with a username and password. The backend stores only a bcrypt **hash** of the password (via `pwdlib`). `POST /api/auth/login` returns a short-lived **JWT access token** signed with `JWT_SECRET`; the client sends it as `Authorization: Bearer <token>` on every request. There are no refresh tokens: when the token expires, the user logs in again. The Flutter app keeps the token in `shared_preferences` because that is the storage package in the course stack. That storage is **not encrypted**; a production app would use `flutter_secure_storage`. The optional Sprint 7 security review (S7-06) asks you to write this trade-off down; the core Sprint 6 deliverables checklist (S6-12) also lists it as a known limitation.

**Game identity and access (from Sprint 3).** Every game has a short, human-friendly 6-character `code` (for example `K7Q2MD`) that appears in URLs such as `/api/games/{code}`. The integer primary key never leaves the backend. Any logged-in user can view and join a game that is still `waiting`. Once a game has two players, only those two can view it or its moves; everybody else gets **`404 Not Found`**, as if the game did not exist. Only the player whose turn it is can submit a move.

**The server is authoritative.** The client sends only `{"position": 4}`. The backend decides the symbol, checks the turn, checks the cell, writes the move, updates the board, and detects the result using `domain/rules.py`. A client can never send a whole board.

**Updates by polling (from Sprint 5).** The Flutter game screen calls `GET /api/games/{code}` about every 2 seconds while the screen is open, and stops when the game is finished or the screen closes. WebSockets are a stretch spike (S5-S3), not core.

**Configuration.** All settings come from environment variables read by `app/core/config.py` (pydantic-settings): `DATABASE_URL`, `JWT_SECRET`, `JWT_ALGORITHM`, `ACCESS_TOKEN_EXPIRE_MINUTES`, `CORS_ORIGINS`, `APP_ENV`. Locally they come from `.env`; on Render they are set in the dashboard. The Flutter app gets its API URL from a platform default (Sprint 1), a saved override on the settings screen (Sprint 6), and optionally `--dart-define=API_BASE_URL=...` for release builds (Sprint 7).

**Free-tier hosting.** Render's free web services sleep when idle and take a while to wake up, and Neon's free tier has storage and compute limits. Check the current limits and terms before you deploy. The Sprint 6 demo guide includes warming up `/health` before the demo. Optional Sprint 7 adds friendly "server is waking up" handling in the app.

## When is a sprint "done"?

1. **You can demo it** — a classmate can follow your "What success looks like" steps without secret knowledge.
2. **It starts** — the database, backend, and Flutter app run the way your README describes.
3. **Tickets** — every **Must** ticket is done, or you wrote down why it was deferred.
4. **Tests** — `pytest` passes (from Sprint 1) and `flutter test` passes (from Sprint 4).
5. **Docs** — the root `README.md` is updated if startup steps changed.
6. **Ready for next** — prerequisites for the next sprint's tickets are met.

## Skills you will practice

| Sprint | Weeks | Skills |
| ------ | ----- | ------ |
| 1 | 1–2 | Requirements, ER modelling, API contract design, Git hygiene, FastAPI basics, environment config, Docker Compose, Flutter project setup, HTTP from Dart |
| 2 | 3–4 | SQLAlchemy 2 ORM, Alembic migrations, password hashing, JWT auth, FastAPI dependencies, pytest fixtures, pure-function unit testing |
| 3 | 5–6 | Domain modelling, server-side validation, authorization, transactions and row locks, REST game API testing |
| 4 | 7–8 | Read models and stats, REST error design, GitHub Actions CI, Flutter layering, Provider, Dio interceptors, forms |
| 5 | 9–11 | Dockerfiles, multi-service Compose, custom widgets, polling with timers, widget and provider tests, two-client demos |
| 6 | 12–14 | Production configuration, managed PostgreSQL, PaaS deployment, cloud smoke testing, run-time client settings, architecture and deployment docs, deliverables and demos |
| 7 (optional) | 15–16 | Build-time configuration, release builds, resilience to slow networks, security review, operations docs, tagging a release |

## Start here

Open **[Sprint 1 tickets](tickets/sprint-01-tickets.md)** and pick up the Week 1 work.
