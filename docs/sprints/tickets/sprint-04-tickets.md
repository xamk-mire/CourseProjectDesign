# Sprint 4 tickets — Milestone 1 and app login

Backlog for Sprint 4 ([index](../README.md)). Copy tickets into your issue tracker if you like; keep the IDs (`S4-01`, …) in branch and PR titles.

## Your task for Sprint 4

The game tables are set and the referee knows every rule. Before the doors open, the back room needs its last fittings: a **scorebook on the wall** (player history and stats), one clear way for the referee to say "no" (a consistent **error format**), an **inspector** who checks everything on every change (CI), and a written **house manual** (the API reference). Then the cafe starts building its **front room**: in the Flutter app, members can sign up, sign in, and stay signed in.

Week 1 finishes the backend and reaches **Milestone 1**: a working REST API with server-side game logic, PostgreSQL, and automated tests running in CI. Week 2 starts the Flutter client's **accounts** layer: data models, error handling, storing the JWT, an interceptor that adds it to every request, and login and register screens.

```text
Week 1 (backend, Milestone 1)                          Week 2 (Flutter accounts)
──────────────────────────────                         ─────────────────────────
GET /api/players/{id}/history  ─► stats                LoginScreen / RegisterScreen ─► AuthProvider ─► AuthRepository
DomainError ─► global handler ─► {"detail","code"}                                          │
GitHub Actions: postgres:16 + alembic + pytest         TokenStorage (shared_preferences) ◄──┤
Bruno collection, docs/api.md                          ApiClient (Dio + AuthInterceptor) ─► FastAPI
```

**Teaching rules:**

- **Every error has the same shape:** `{"detail": "...", "code": "..."}`. The Flutter app maps `code` to user text in one place (`lib/api/api_exception.dart`).
- **History is read from the same tables.** No new table is needed for stats.
- **CI is the referee for your code:** a red build on `main` is fixed before anything else.
- **Widgets never call Dio or repositories directly.** They read state from a provider and call provider methods.
- **One `Dio` instance** (inside `ApiClient`) is shared by all repositories, so the interceptor applies everywhere.

### Prerequisites from Sprint 3

- Create, join, view, move, and move history endpoints work, with the `404` rule for other users' games.
- `services/errors.py` has one exception class per refusal, each with a `code`.
- Game flow and rule violation tests pass with `pytest`.
- `docs/demos/sprint-03.md` describes a full game in `/docs`.
- The Flutter app from Sprint 1 runs and shows "API: ok" on at least one target.

If those are missing, finish [Sprint 3 tickets](sprint-03-tickets.md) first.

### What success looks like

When you finish Sprint 4, you should be able to demo:

1. After a finished game, `GET /api/players/{id}/history` shows the game from each player's point of view and their win, loss, and draw totals.
2. Every refused request returns `{"detail": ..., "code": ...}`: a wrong password gives `401` `invalid_credentials`, a wrong-turn move gives `409` `not_your_turn`.
3. A push to GitHub runs migrations and all tests in GitHub Actions, and the run is green.
4. The Milestone 1 demo in `docs/demos/sprint-04-milestone-1.md` plays a full game top to bottom (with Bruno, or `/docs` if you skipped S4-04).
5. On the Android emulator, register `alice` and land on the home screen showing "Logged in as alice". Close and reopen the app: still logged in.
6. Log out returns to the login screen; logging in with a wrong password shows the server's error message.
7. `flutter test` passes (models, API errors, token storage).

That demo unlocks Sprint 5 (containers and the Flutter game client).

**Suggested demo flow:** run the Milestone 1 demo (register → log in → create → join → wrong-turn 409 → play to a win → history and stats) → show the green CI run on GitHub → emulator: register alice → restart app (still logged in) → log out → wrong password → log in.

### New tools & technologies

| Tool / technology | Role in this sprint |
| ----------------- | ------------------- |
| **FastAPI exception handlers** | One place that turns domain errors into JSON responses |
| **GitHub Actions** | Runs migrations and pytest on every push and PR |
| **Bruno** (or Postman) | Saved API requests for manual testing and demos |
| **Dio interceptors** | Add `Authorization: Bearer` to requests; react to `401` |
| **shared_preferences** | Persist the JWT between app launches |
| **Provider (`ChangeNotifierProvider`, `MultiProvider`)** | Auth state |
| **Flutter `Form` and `TextFormField`** | Login and register inputs with validation |

*(Carried forward: FastAPI, SQLAlchemy 2, Alembic, pytest, Flutter, Dart, Material 3, Dio, Provider.)* See also the matching section in the [sprint index](../README.md).

### What you will learn

- Build a read model (history and stats) from existing tables
- Design REST errors with status codes and machine-readable error codes
- Run tests automatically in CI with a PostgreSQL service container
- Document an API you actually built
- Structure a Flutter app in layers: screens, providers, repositories, API client
- Parse JSON into Dart model classes
- Keep a user logged in with a stored token and an HTTP interceptor

### Architecture this sprint

```text
Backend (week 1)
api/players.py → services/history.py → repositories/game.py
app/main.py: @app.exception_handler(DomainError) → {"detail", "code"}
.github/workflows/backend-ci.yml, api-collection/, docs/api.md

Flutter (week 2)
lib/screens/{login,register}_screen.dart, lib/screens/auth_gate.dart
   → lib/providers/auth_provider.dart
      → lib/repositories/auth_repository.dart
         → lib/api/api_client.dart (+ auth_interceptor.dart, api_exception.dart)
lib/models/{user,game,move,player_history}.dart   (plain data + fromJson)
lib/storage/token_storage.dart                    (shared_preferences)
```

| Put this here | Not here |
| ------------- | -------- |
| Status codes and error JSON | `app/main.py` handler, not every route |
| `Dio` calls, URL paths, JSON → model | `repositories/` |
| Turning `DioException` into `ApiException` | `api/` |
| Auth state (`status`, `isBusy`, `errorMessage`) | `providers/` |
| Layout, taps, snack bars, navigation | `screens/`, `widgets/` |

Do not put `Dio` or URLs in a screen. Do not put `BuildContext` or widgets in a provider.

### Out of scope (intentionally later)

| Topic | When it arrives |
| ----- | --------------- |
| Containerized backend | Sprint 5 (S5-01 … S5-03) |
| Create, join, board, moves, polling, history screen in the app | Sprint 5 |
| Settings screen (API URL override, theme) | Sprint 6 (S6-06, S6-07) |
| Cloud deployment | Sprint 6 |
| Build-time API URL, release builds | Optional Sprint 7 (S7-01, S7-03, S7-04) |
| Leaderboard screen | Stretch S7-S3 (optional Sprint 7) |
| Encrypted token storage (`flutter_secure_storage`) | **Never Must** (trade-off documented in S6-12) |

### Week-by-week map

| Week  | Focus | Ticket IDs | Checkpoint |
| ----- | ----- | ---------- | ---------- |
| **1** | History and stats, error format, CI, Bruno, API reference | S4-01 … S4-05 | **Milestone 1** demo runs; CI is green on GitHub |
| **2** | Models, errors, token storage, auth, login and register, demo notes | S4-06 … S4-12 | Register and log in on the emulator; still logged in after restart; logout works |

### How the tickets fit together

```text
Week 1                                   Week 2
────────                                 ────────
S4-01 Player history and stats API       S4-06 Data models
S4-02 Consistent error responses         S4-07 API errors
S4-03 Backend CI with GitHub Actions     S4-08 Token storage
S4-04 Bruno API collection               S4-09 Auth repository and provider
S4-05 API reference and Milestone 1 demo S4-10 Auth interceptor
                                         S4-11 Login and register screens
                                         S4-12 Sprint 4 demo notes
```

Do **Must** tickets first, then **Should** (S4-04), then **Stretch** if you have time.

**How to read each ticket:** **New here** explains the concept and lists **Docs & tutorials**. **Your task** states the deliverable. **Instructions** walk through the work. **Stay in scope** keeps later work out of this ticket. **Commit** means create a new Git commit when the ticket is done (ticket ID in the message).

### Ticket index

| ID | Title | Week | Priority | Estimate |
| -- | ----- | ---- | -------- | -------- |
| [S4-01](#s4-01--player-history-and-stats-api) | Player history and stats API | 1 | Must | M |
| [S4-02](#s4-02--consistent-error-responses) | Consistent error responses | 1 | Must | M |
| [S4-03](#s4-03--backend-ci-with-github-actions) | Backend CI with GitHub Actions | 1 | Must | M |
| [S4-04](#s4-04--bruno-api-collection) | Bruno API collection | 1 | Should | M |
| [S4-05](#s4-05--api-reference-and-milestone-1-demo) | API reference and Milestone 1 demo | 1 | Must | M |
| [S4-06](#s4-06--data-models) | Data models | 2 | Must | M |
| [S4-07](#s4-07--api-errors) | API errors | 2 | Must | S |
| [S4-08](#s4-08--token-storage) | Token storage | 2 | Must | S |
| [S4-09](#s4-09--auth-repository-and-provider) | Auth repository and provider | 2 | Must | M |
| [S4-10](#s4-10--auth-interceptor) | Auth interceptor | 2 | Must | M |
| [S4-11](#s4-11--login-and-register-screens) | Login and register screens | 2 | Must | M |
| [S4-12](#s4-12--sprint-4-demo-notes) | Sprint 4 demo notes | 2 | Must | S |
| [S4-S1](#s4-s1--leaderboard-api) | Leaderboard API | — | Stretch | M |

---

## S4-01 — Player history and stats API

| Field          | Value |
| -------------- | ----- |
| **Type**       | feature |
| **Week**       | 1 |
| **Priority**   | Must |
| **Estimate**   | M |
| **Depends on** | S3-11 |

### New here: read models and aggregation

The history screen in Sprint 4 needs a different shape than the game state: a list of finished games **from one player's point of view** ("you won against bob") plus totals. This is a **read model**—a response built for one screen. You compute it from the same tables; no new table is needed.

```json
{
  "player": {"id": 1, "username": "alice"},
  "stats": {"played": 5, "wins": 3, "losses": 1, "draws": 1},
  "games": [
    {"code": "K7Q2MD", "opponent": {"id": 2, "username": "bob"},
     "your_symbol": "X", "outcome": "win", "finished_at": "..."}
  ]
}
```

Keep the "turn rows into stats" step a **pure function** (`summarize(games, user_id)`) so it is easy to unit test. Access rule: a user may read only **their own** history; another `player_id` returns `404`.

**Docs & tutorials:**

- [SQLAlchemy — ORM querying guide](https://docs.sqlalchemy.org/en/20/orm/queryguide/select.html) — `or_` filters and ordering
- [SQLAlchemy — Relationship loading techniques](https://docs.sqlalchemy.org/en/20/orm/queryguide/relationships.html) — `selectinload` to avoid one query per game
- [FastAPI — Query parameters](https://fastapi.tiangolo.com/tutorial/query-params/) — an optional `limit`

### Your task

Implement `GET /api/players/{player_id}/history` returning the caller's finished games and win/loss/draw stats. Your deliverable is the history endpoint the Sprint 4 history screen uses.

### Instructions

1. In `repositories/game.py`, add `list_finished_for_user(db, user_id, limit)` returning finished games where the user is X or O, newest `finished_at` first, with players loaded via `selectinload`.
2. In `app/schemas/history.py`, add `PlayerStats`, `HistoryEntry` (`code`, `opponent`, `your_symbol`, `outcome` = `win`/`loss`/`draw`, `finished_at`), and `PlayerHistory`.
3. Add `PlayerNotFoundError` (code `player_not_found`, status `404`) to `services/errors.py`. In `app/services/history.py`, add a pure `summarize(games, user_id) -> tuple[PlayerStats, list[HistoryEntry]]` and `get_history(db, player_id, user, limit=50) -> PlayerHistory` that raises `PlayerNotFoundError` when `player_id != user.id`.
4. Create `app/api/players.py` with `router = APIRouter(prefix="/api/players", tags=["players"])` and `GET /{player_id}/history`. Register it in `main.py`.
5. Add tests: after one win and one draw, Alice sees `played 2, wins 1, draws 1`; Bob sees `losses 1, draws 1`; Alice asking for Bob's id gets `404`; unfinished games are not listed.
6. Check your work: call the endpoint in `/docs` for your user id from `/api/auth/me`.

### Stay in scope

- Leave the leaderboard (all players ranked) to stretch S4-S1.
- Do not add a stats table; compute from `games`.

### Hints

- Without `selectinload`, listing 50 games triggers 100 extra queries for player names—watch the logs with `echo=True` once to see it.

### Acceptance criteria

- [ ] The endpoint returns only finished games where the caller played, newest first
- [ ] Stats match the listed games
- [ ] Asking for another player's history returns `404`
- [ ] Stats computation is a pure function with a unit test

### Suggested paths

`backend/app/api/players.py`, `backend/app/services/history.py`, `backend/app/schemas/history.py`, `backend/app/repositories/game.py`, `backend/app/services/errors.py`, `backend/tests/test_history.py`

### Commit

When this ticket is done, create a **new Git commit** for it. Do not mix unrelated tickets in the same commit. Put `S4-01` in the message, for example `S4-01: short summary`. Never commit `.env` or secrets.

---

## S4-02 — Consistent error responses

| Field          | Value |
| -------------- | ----- |
| **Type**       | feature |
| **Week**       | 1 |
| **Priority**   | Must |
| **Estimate**   | M |
| **Depends on** | S4-01 |

### New here: global exception handlers

Right now each route catches domain errors and builds an `HTTPException`. That is repetitive, and it is easy to forget one. FastAPI lets you register an **exception handler**: one function that turns every `DomainError` into a JSON response. Routes become shorter, and every error has the same shape.

```json
{"detail": "It is not your turn.", "code": "not_your_turn"}
```

`detail` matches FastAPI's default shape (so `422` and `401` responses still look familiar); `code` is the stable, machine-readable part that the Flutter app switches on in S4-07. Never change a code once the client uses it.

**Docs & tutorials:**

- [FastAPI — Install custom exception handlers](https://fastapi.tiangolo.com/tutorial/handling-errors/#install-custom-exception-handlers) — `@app.exception_handler`
- [RFC 9457 — Problem Details for HTTP APIs](https://www.rfc-editor.org/rfc/rfc9457) — background on structured error bodies

### Your task

Add one exception handler for `DomainError`, remove the per-route `try`/`except` blocks, and document the error format. Your deliverable is a consistent error format across the API.

### Instructions

1. In `app/schemas/error.py`, define `ErrorResponse` (`detail: str`, `code: str`).
2. In `app/main.py`, register `@app.exception_handler(DomainError)` that returns `JSONResponse(status_code=exc.status_code, content={"detail": exc.message, "code": exc.code})`. For `InvalidCredentialsError`, also add the `WWW-Authenticate: Bearer` header.
3. Remove the `try`/`except` blocks from `api/auth.py`, `api/games.py`, `api/players.py`, and `api/deps.py`; let domain errors propagate.
4. Add `responses={404: {"model": ErrorResponse}, 409: {"model": ErrorResponse}}` to the game routes so `/docs` shows the error shape.
5. Update S3-12's tests to assert `response.json()["code"]` for every `404` and `409`.
6. Check your work: the full test suite passes, and an out-of-turn move in `/docs` shows the new body.

### Stay in scope

- Leave `422` validation errors in FastAPI's default format; the Flutter app treats them as "invalid input".
- Do not expose stack traces or SQL errors in responses.

### Hints

- Search for `HTTPException` in `app/`; after this ticket it should appear only where no domain error fits.

### Acceptance criteria

- [ ] Every `DomainError` produces `{"detail": ..., "code": ...}` with the right status
- [ ] Routers no longer catch domain errors themselves
- [ ] Error codes are asserted in the rule violation tests
- [ ] `/docs` shows `ErrorResponse` for game routes

### Suggested paths

`backend/app/main.py`, `backend/app/schemas/error.py`, `backend/app/api/games.py`, `backend/app/api/auth.py`, `backend/app/api/players.py`, `backend/app/api/deps.py`, `backend/tests/test_rule_violations.py`

### Commit

When this ticket is done, create a **new Git commit** for it. Do not mix unrelated tickets in the same commit. Put `S4-02` in the message, for example `S4-02: short summary`. Never commit `.env` or secrets.

---

## S4-03 — Backend CI with GitHub Actions

| Field          | Value |
| -------------- | ----- |
| **Type**       | chore |
| **Week**       | 1 |
| **Priority**   | Must |
| **Estimate**   | M |
| **Depends on** | S3-12 |

### New here: continuous integration

**Continuous integration (CI)** runs your tests automatically on every push and pull request, on a clean machine. It catches "works on my machine" problems—a missing package in `requirements.txt`, a migration that only works on your database—before they reach `main`.

A **GitHub Actions workflow** is a YAML file in `.github/workflows/`. A **service container** starts PostgreSQL next to the job, so your tests run against a real database just like locally.

```text
push / PR → checkout → setup Python → pip install → create test DB → alembic upgrade head → pytest
                         services: postgres:16
```

CI has no `.env` file; settings come from the workflow's `env:` block, and `JWT_SECRET` can be a throwaway test value.

**Docs & tutorials:**

- [GitHub Actions quickstart](https://docs.github.com/en/actions/writing-workflows/quickstart) — first workflow
- [Building and testing Python](https://docs.github.com/en/actions/use-cases-and-examples/building-and-testing/building-and-testing-python) — `setup-python`, pip cache
- [Creating PostgreSQL service containers](https://docs.github.com/en/actions/use-cases-and-examples/using-containerized-services/creating-postgresql-service-containers) — the `services:` block

### Your task

Create `.github/workflows/backend-ci.yml` that runs migrations and the full pytest suite against PostgreSQL on every push and PR. Your deliverable is a green CI badge in the README.

### Instructions

1. Create the workflow with triggers `push` and `pull_request`, filtered to `paths: ["backend/**", ".github/workflows/backend-ci.yml"]`.
2. Add a `postgres:16` service with `POSTGRES_USER`, `POSTGRES_PASSWORD`, `POSTGRES_DB=tictactoe`, port `5432:5432`, and health check options.
3. Set job `env`: `DATABASE_URL`, `TEST_DATABASE_URL` (database `tictactoe_test`), `JWT_SECRET`, `CORS_ORIGINS='["http://localhost:5000"]'`, `APP_ENV=test`. Use `defaults.run.working-directory: backend`.
4. Steps: `actions/checkout`, `actions/setup-python` (3.12, `cache: pip`), `pip install -r requirements.txt`, create the test database with `psql` (`PGPASSWORD=... psql -h localhost -U ... -c "CREATE DATABASE tictactoe_test;"`), `alembic upgrade head`, `pytest -v`.
5. Push, open the **Actions** tab, and fix failures until green. Add the status badge to the README.
6. Check your work: break a test on a branch and open a PR; CI fails. Fix it; CI passes.

### Stay in scope

- Leave the Flutter CI job to stretch S5-S1.
- Leave deployment from CI to Sprint 5 (stretch S6-S2).
- Do not store real secrets in the workflow; the test `JWT_SECRET` is not used anywhere else.

### Hints

- If `alembic upgrade head` fails only in CI, a migration depends on something that exists only in your local database—fix the migration, not the CI.

### Acceptance criteria

- [ ] CI runs on push and PR for backend changes
- [ ] CI applies all migrations to an empty database, then runs all tests
- [ ] The README shows the CI status badge
- [ ] No real secrets appear in the workflow file

### Suggested paths

`.github/workflows/backend-ci.yml`, `README.md`

### Commit

When this ticket is done, create a **new Git commit** for it. Do not mix unrelated tickets in the same commit. Put `S4-03` in the message, for example `S4-03: short summary`. Never commit `.env` or secrets.

---

## S4-04 — Bruno API collection

| Field          | Value |
| -------------- | ----- |
| **Type**       | chore |
| **Week**       | 1 |
| **Priority**   | Should |
| **Estimate**   | M |
| **Depends on** | S4-01 |

### New here: API clients and environments

**Bruno** (or Postman) saves HTTP requests so you can replay a whole flow with a few clicks. Bruno stores each request as a plain text `.bru` file, so the collection lives in Git next to the code. **Environments** hold variables such as `baseUrl`; you add a `cloud` environment in S6-05. Small **scripts** can copy values from one response into variables, for example saving Alice's token after login.

```javascript
// post-response script on "Login alice"
bru.setVar("aliceToken", res.body.access_token);
```

**Docs & tutorials:**

- [Bruno documentation](https://docs.usebruno.com/) — collections, environments, scripts
- [Postman — Learning center](https://learning.postman.com/docs/) — the same ideas if you prefer Postman

### Your task

Create a Bruno collection in `api-collection/` that plays the full Milestone 1 demo with two users. Your deliverable is a collection anyone can run against their local API.

### Instructions

1. Create a collection in `api-collection/` with a `local` environment: `baseUrl = http://localhost:8000`, plus empty variables `aliceToken`, `bobToken`, `carolToken`, `gameCode`.
2. Add requests in order: Health; Register alice, bob, carol; Login alice, bob, carol (save tokens with a script; login uses form-urlencoded body); Create game (save `gameCode`); Join as bob; Bob moves first (expect 409); a sequence of moves to an X win; Extra move (expect 409); Carol views game (expect 404); Move history; Alice history.
3. Add simple assertions (`res.status`) to each request.
4. Document how to open and run the collection in the README.
5. Check your work: reset your database (`docker compose down -v`, start, `alembic upgrade head`), start the API, and run the whole collection; all assertions pass.

### Stay in scope

- Leave the `cloud` environment for S6-05.
- Do not commit real passwords for real accounts; use demo passwords only.

### Hints

- Register requests fail with `409` on a second run; either reset the database first or accept `201 or 409` in their assertions.

### Acceptance criteria

- [ ] The collection is committed in `api-collection/`
- [ ] Running it top to bottom reproduces the Milestone 1 demo
- [ ] Tokens and the game code flow between requests through variables

### Suggested paths

`api-collection/`, `README.md`

### Commit

When this ticket is done, create a **new Git commit** for it. Do not mix unrelated tickets in the same commit. Put `S4-04` in the message, for example `S4-04: short summary`. Never commit `.env` or secrets.

---

## S4-05 — API reference and Milestone 1 demo

| Field          | Value |
| -------------- | ----- |
| **Type**       | docs |
| **Week**       | 1 |
| **Priority**   | Must |
| **Estimate**   | M |
| **Depends on** | S4-02, S4-03 |

### New here: documenting an API you actually built

Your Sprint 1 contract was a plan. Now the API exists, and some details changed (error codes, `your_symbol`, history shape). FastAPI's `/docs` is always accurate for **shapes**, but it does not explain **rules**: who may see a game, why `404` instead of `403`, what happens on a draw. A short hand-written reference explains those, and Sprint 4 builds the client from it.

**Docs & tutorials:**

- [FastAPI — Metadata and docs URLs](https://fastapi.tiangolo.com/tutorial/metadata/) — descriptions and tags in OpenAPI
- [FastAPI — Path operation configuration](https://fastapi.tiangolo.com/tutorial/path-operation-configuration/) — `summary` and `description` per route

### Your task

Turn the API contract into an accurate API reference and write the Milestone 1 demo script. Your deliverable is `docs/api.md`, `docs/demos/sprint-03-milestone-1.md`, and route summaries in `/docs`.

### Instructions

1. Copy `docs/design/api-contract.md` to `docs/api.md` and update it to match the real API: every endpoint, request, response, status code, and error code. Keep the contract file as the original design.
2. Add a **Rules** section: game states, who may view and join, move validation order, and what happens when a game ends.
3. Add `summary=` and a one-line `description=` to every route so `/docs` reads well.
4. Write `docs/demos/sprint-03-milestone-1.md` following "What success looks like" step by step, using the Bruno collection (or `/docs` if you skipped S4-04), with the expected status codes.
5. Update the README: link `docs/api.md`, mention the new endpoints, and the CI badge from S4-03.
6. Check your work: a classmate runs the demo from your write-up without help and every step behaves as documented.

### Stay in scope

- Leave architecture and deployment docs to Sprint 6 (S7-08, S7-09).

### Hints

- Paste one real response per endpoint from `/docs` instead of writing JSON by hand.

### Acceptance criteria

- [ ] `docs/api.md` matches the running API, including error codes
- [ ] The Rules section explains access and move validation
- [ ] Every route has a summary in `/docs`
- [ ] The Milestone 1 demo write-up runs from a fresh clone

### Suggested paths

`docs/api.md`, `docs/demos/sprint-03-milestone-1.md`, `backend/app/api/games.py`, `backend/app/api/players.py`, `backend/app/api/auth.py`, `README.md`

### Commit

When this ticket is done, create a **new Git commit** for it. Do not mix unrelated tickets in the same commit. Put `S4-05` in the message, for example `S4-05: short summary`. Never commit `.env` or secrets.

---

## S4-06 — Data models

| Field          | Value |
| -------------- | ----- |
| **Type**       | feature |
| **Week**       | 2 |
| **Priority**   | Must |
| **Estimate**   | M |
| **Depends on** | S4-02 |

### New here: JSON and Dart model classes

The API returns JSON, which Dart decodes into `Map<String, dynamic>`. Passing maps around invites typos (`game['curent_turn']` is silently `null`). A **model class** with typed `final` fields and a `fromJson` factory turns the map into a real object once, at the edge of the app. The rest of the code uses `game.currentTurn`, and the compiler catches mistakes.

```dart
class Game {
  final String code;
  final String status;          // waiting | in_progress | finished
  final String board;           // 9 chars, '.' = empty
  final String? yourSymbol;     // 'X', 'O', or null
  bool get isMyTurn => status == 'in_progress' && yourSymbol == currentTurn;
  ...
  factory Game.fromJson(Map<String, dynamic> json) => ...;
}
```

Small **computed getters** (`isMyTurn`, `isFinished`, `cellAt(i)`) keep game logic out of widgets.

**Docs & tutorials:**

- [JSON and serialization (Flutter)](https://docs.flutter.dev/data-and-backend/serialization/json) — manual `fromJson` vs code generation
- [Dart — Classes and constructors](https://dart.dev/language/constructors) — factory constructors
- [Dart — Null safety](https://dart.dev/null-safety) — nullable fields such as `playerO`

### Your task

Create `User`, `Game`, and `Move` model classes matching `docs/api.md`, with `fromJson` and helper getters. Every repository returns these types. Your deliverable is a tested model layer.

### Instructions

1. Create `lib/models/user.dart` with `User(id, username)` and `fromJson`. Use it for `player_x`, `player_o`, and `/api/auth/me`.
2. Create `lib/models/game.dart` with all `GameRead` fields from `docs/api.md` (`code`, `status`, `board`, `currentTurn`, `playerX`, `playerO`, `yourSymbol`, `result`, `winnerId`, `createdAt`, `updatedAt`, `finishedAt`). Parse dates with `DateTime.parse`.
3. Add getters to `Game`: `isWaiting`, `isInProgress`, `isFinished`, `isMyTurn`, `cellAt(int i)` (returns `''`, `'X'`, or `'O'`), and `opponent` (the other player relative to `yourSymbol`, or `null`).
4. Create `lib/models/move.dart` with `Move(moveNumber, position, symbol, playerId, createdAt)`.
5. Add `test/models/game_test.dart` that parses a real JSON response copied from `/docs` and checks `isMyTurn` for X and O.
6. Check your work: `flutter test test/models` passes.

### Stay in scope

- Leave `PlayerHistory` for S5-12.
- Do not add `toJson` for `Game`; the client never sends a game.

### Hints

- Keep snake_case only inside `fromJson` (`json['current_turn']`); use camelCase everywhere else in Dart.

### Acceptance criteria

- [ ] `User`, `Game`, and `Move` parse real API responses without errors
- [ ] Nullable API fields are nullable in Dart
- [ ] `Game` exposes `isMyTurn`, `isFinished`, `cellAt`, and `opponent`
- [ ] A model unit test passes

### Suggested paths

`app/lib/models/user.dart`, `app/lib/models/game.dart`, `app/lib/models/move.dart`, `app/test/models/game_test.dart`

### Commit

When this ticket is done, create a **new Git commit** for it. Do not mix unrelated tickets in the same commit. Put `S4-06` in the message, for example `S4-06: short summary`. Never commit `.env` or secrets.

---

## S4-07 — API errors

| Field          | Value |
| -------------- | ----- |
| **Type**       | feature |
| **Week**       | 2 |
| **Priority**   | Must |
| **Estimate**   | S |
| **Depends on** | S4-06 |

### New here: translating transport errors into app errors

Dio throws a `DioException` for every failure: no network, timeout, `404`, `409`, and so on. Screens should not care about Dio. You convert each failure **once**, in the API layer, into your own `ApiException` with three fields the UI can use:

| Field | Example | Used for |
| ----- | ------- | -------- |
| `statusCode` | `409` | Logic (for example `401` → log out) |
| `code` | `not_your_turn` | Choosing the message |
| `message` | "It is not your turn." | What the user sees |

Network problems get their own code (`network_error`) so the UI can say "Cannot reach the server" and offer Retry.

**Docs & tutorials:**

- [dio package — Handling errors](https://pub.dev/packages/dio#handling-errors) — `DioException` types and `response`
- [Dart — Exceptions](https://dart.dev/language/error-handling) — throwing and catching custom exceptions

### Your task

Create `ApiException` with a factory that converts any `DioException`, plus a single map from error codes to user messages. Every repository throws only `ApiException`. Your deliverable is consistent error handling for the whole app.

### Instructions

1. Create `lib/api/api_exception.dart` with `class ApiException implements Exception { final int? statusCode; final String code; final String message; }`.
2. Add `factory ApiException.fromDio(DioException e)`: connection errors and timeouts → `code: 'network_error'`; a response body with `code` and `detail` → use them; `422` → `code: 'invalid_input'`; anything else → `code: 'unknown_error'`.
3. Add a `const Map<String, String> _messages` with friendly text for `network_error`, `invalid_credentials`, `username_taken`, `game_not_found`, `game_not_joinable`, `cannot_join_own_game`, `game_not_in_progress`, `not_your_turn`, `cell_occupied`, `player_not_found`, and `invalid_input`; use it for `message` (fall back to the server's `detail`).
4. Add a helper in `api_client.dart`: `Future<T> guard<T>(Future<T> Function() call)` that catches `DioException` and rethrows `ApiException.fromDio`.
5. Add `test/api/api_exception_test.dart` covering a network error, a `409` with a code, and a `422`.
6. Check your work: `flutter test test/api` passes.

### Stay in scope

- Leave `401` handling (logout) to S4-10.
- Leave UI display of errors to the screens (S4-11, S5-05, S5-11).

### Hints

- Build fake `DioException`s in tests with `DioException(requestOptions: RequestOptions(path: '/x'), response: Response(...))`.

### Acceptance criteria

- [ ] All Dio failures become `ApiException` in one factory
- [ ] Every server error code from `docs/api.md` has a user message
- [ ] Network failures are distinguishable from server errors
- [ ] Unit tests pass

### Suggested paths

`app/lib/api/api_exception.dart`, `app/lib/api/api_client.dart`, `app/test/api/api_exception_test.dart`

### Commit

When this ticket is done, create a **new Git commit** for it. Do not mix unrelated tickets in the same commit. Put `S4-07` in the message, for example `S4-07: short summary`. Never commit `.env` or secrets.

---

## S4-08 — Token storage

| Field          | Value |
| -------------- | ----- |
| **Type**       | feature |
| **Week**       | 2 |
| **Priority**   | Must |
| **Estimate**   | S |
| **Depends on** | S4-06 |

### New here: key-value storage on the device

**shared_preferences** stores small values (strings, numbers, booleans) on the device: in Android's preferences file, the Windows app data folder, or browser local storage on the web. It survives app restarts, which is what keeps the user logged in.

It is **not encrypted**. Anyone with access to the unlocked device or the browser's dev tools could read the token. For this course that is an accepted trade-off (the stack names shared_preferences, and tokens expire); a production app would use `flutter_secure_storage`. You will write this down in the Sprint 6 deliverables checklist (S6-12) and, if you do the optional sprint, in the Sprint 7 security review (S7-06).

Wrap the package in your own `TokenStorage` class so the rest of the app never knows which storage is used—and so you could swap it later in one file.

**Docs & tutorials:**

- [Store key-value data on disk (Flutter cookbook)](https://docs.flutter.dev/cookbook/persistence/key-value) — reading and writing
- [shared_preferences package](https://pub.dev/packages/shared_preferences) — API and platform notes
- [flutter_secure_storage package](https://pub.dev/packages/flutter_secure_storage) — the secure alternative, for comparison

### Your task

Create `TokenStorage` with `load`, `save`, and `clear`, keeping the token in memory after loading. Auth and the interceptor depend on it. Your deliverable is a small, tested storage wrapper.

### Instructions

1. In `app/`, run `flutter pub add shared_preferences`.
2. Create `lib/storage/token_storage.dart` with `class TokenStorage` holding `String? _token`, a getter `token`, and methods `Future<void> load()`, `Future<void> save(String token)`, and `Future<void> clear()` using the key `'access_token'`.
3. In `main.dart`, call `WidgetsFlutterBinding.ensureInitialized()`, create `TokenStorage`, `await load()`, and pass it into `TicTacToeApp` so providers can use it.
4. Add `test/storage/token_storage_test.dart` using `SharedPreferences.setMockInitialValues({})` to test save, load, and clear.
5. Check your work: `flutter test test/storage` passes.

### Stay in scope

- Leave storing the username or settings out; S6-06 adds settings storage.
- Do not log the token, even in debug prints.

### Hints

- Keeping the token in memory means the interceptor can read it synchronously on every request.

### Acceptance criteria

- [ ] `TokenStorage` is the only code that touches `shared_preferences` for the token
- [ ] The token survives an app restart
- [ ] `clear()` removes it from memory and from storage
- [ ] Tests pass

### Suggested paths

`app/lib/storage/token_storage.dart`, `app/lib/main.dart`, `app/test/storage/token_storage_test.dart`, `app/pubspec.yaml`

### Commit

When this ticket is done, create a **new Git commit** for it. Do not mix unrelated tickets in the same commit. Put `S4-08` in the message, for example `S4-08: short summary`. Never commit `.env` or secrets.

---

## S4-09 — Auth repository and provider

| Field          | Value |
| -------------- | ----- |
| **Type**       | feature |
| **Week**       | 2 |
| **Priority**   | Must |
| **Estimate**   | M |
| **Depends on** | S4-07, S4-08 |

### New here: app-wide auth state

The app has one question it asks everywhere: "who is logged in?" An `AuthProvider` answers it. It has three states:

| `AuthStatus` | Meaning | Screen |
| ------------ | ------- | ------ |
| `unknown` | App just started, checking the stored token | Splash spinner |
| `authenticated` | Token valid, `user` loaded | Home |
| `unauthenticated` | No token or it was rejected | Login |

On startup, `restore()` reads the stored token and calls `GET /api/auth/me`. If that works, the user is logged in without typing anything. If it returns `401` (token expired), the token is cleared. **Logging out** just clears the token—JWTs have no server-side session to end.

The repository does the HTTP work. Remember: login sends a **form**, not JSON.

**Docs & tutorials:**

- [Simple app state management](https://docs.flutter.dev/data-and-backend/state-mgmt/simple) — `ChangeNotifier` and `notifyListeners`
- [dio package](https://pub.dev/packages/dio) — `Options(contentType: Headers.formUrlEncodedContentType)`
- [Flutter app architecture guide](https://docs.flutter.dev/app-architecture/guide) — repositories and view models

### Your task

Create `AuthRepository` (register, login, me) and `AuthProvider` (status, user, restore, login, register, logout). Your deliverable is the auth logic the screens in S4-11 use.

### Instructions

1. Create `lib/repositories/auth_repository.dart` with `register(username, password)` (JSON body to `/api/auth/register`), `login(username, password) -> String` (form body to `/api/auth/login`, returns `access_token`), and `me() -> User`. Wrap calls with `guard`.
2. Create `lib/providers/auth_provider.dart` with `enum AuthStatus { unknown, authenticated, unauthenticated }`, fields `status`, `user`, `isBusy`, `errorMessage`.
3. Add `restore()`: if no stored token → `unauthenticated`; otherwise call `me()` → `authenticated`, or on `ApiException` with `statusCode == 401` clear the token → `unauthenticated`. On a network error keep the token and show the error (the server may just be down).
4. Add `login()` (calls repo, saves token, loads `me()`), `register()` (register then login), and `logout()` (clear token, `user = null`, `unauthenticated`). Set `errorMessage` from `ApiException.message` on failure.
5. Register `AuthRepository` and `AuthProvider` in the `MultiProvider` in `app.dart`; call `restore()` on creation.
6. Check your work: temporarily print `status` changes in debug mode, register and log in from a test button or the existing home screen, then remove the temporary code.

### Stay in scope

- Leave adding the `Authorization` header to S4-10 (for now `me()` can pass the header manually or wait for S4-10).
- Leave the screens to S4-11.

### Hints

- Set `isBusy = true` and `notifyListeners()` before awaiting, so buttons can show a spinner.

### Acceptance criteria

- [ ] `AuthRepository` sends register as JSON and login as a form
- [ ] `AuthProvider` exposes `status`, `user`, `isBusy`, `errorMessage`
- [ ] `restore()` logs in silently with a valid stored token and clears an expired one
- [ ] `logout()` clears the stored token

### Suggested paths

`app/lib/repositories/auth_repository.dart`, `app/lib/providers/auth_provider.dart`, `app/lib/app.dart`

### Commit

When this ticket is done, create a **new Git commit** for it. Do not mix unrelated tickets in the same commit. Put `S4-09` in the message, for example `S4-09: short summary`. Never commit `.env` or secrets.

---

## S4-10 — Auth interceptor

| Field          | Value |
| -------------- | ----- |
| **Type**       | feature |
| **Week**       | 2 |
| **Priority**   | Must |
| **Estimate**   | M |
| **Depends on** | S4-09 |

### New here: HTTP interceptors

An **interceptor** is code that runs on every request or response passing through Dio. Two jobs fit perfectly:

| Hook | Job |
| ---- | --- |
| `onRequest` | If a token is stored, add `Authorization: Bearer <token>` |
| `onError` | If the response is `401` (and the request was not the login itself), the session is over: tell `AuthProvider` to log out |

Without this, every repository method would add the header by hand, and an expired token would leave the user stuck on screens that fail silently.

**Docs & tutorials:**

- [dio package — Interceptors](https://pub.dev/packages/dio#interceptors) — `Interceptor`, `onRequest`, `onError`
- [MDN — Authorization header](https://developer.mozilla.org/en-US/docs/Web/HTTP/Reference/Headers/Authorization) — the Bearer scheme

### Your task

Create `AuthInterceptor` that adds the Bearer header and triggers logout on `401`. Your deliverable is automatic authentication for every API call.

### Instructions

1. Create `lib/api/auth_interceptor.dart` with `class AuthInterceptor extends Interceptor` taking `TokenStorage` and a `void Function() onUnauthorized` callback.
2. In `onRequest`, add the header when `tokenStorage.token != null`, then `handler.next(options)`.
3. In `onError`, if `err.response?.statusCode == 401` and the path is not `/api/auth/login`, call `onUnauthorized()`; always pass the error on with `handler.next(err)`.
4. In `ApiClient`, add the interceptor to the single `Dio` instance. Wire `onUnauthorized` to `AuthProvider.logout` in `app.dart` (create the provider first, then set the callback, to avoid a circular constructor).
5. Remove any manual header code from S4-09.
6. Check your work: log in, then set `ACCESS_TOKEN_EXPIRE_MINUTES=1` on the backend, restart it, log in again, wait two minutes, and trigger a request (for example restart the app): you are sent to the login screen.

### Stay in scope

- Leave refresh tokens out; they are not part of this project.
- Leave timeout and retry handling for slow cloud starts to S7-02.

### Hints

- Never add the token to the URL or log the full headers.

### Acceptance criteria

- [ ] Every request carries the Bearer header when logged in
- [ ] A `401` on any request except login logs the user out
- [ ] Repositories contain no manual `Authorization` code
- [ ] Only one `Dio` instance exists in the app

### Suggested paths

`app/lib/api/auth_interceptor.dart`, `app/lib/api/api_client.dart`, `app/lib/app.dart`

### Commit

When this ticket is done, create a **new Git commit** for it. Do not mix unrelated tickets in the same commit. Put `S4-10` in the message, for example `S4-10: short summary`. Never commit `.env` or secrets.

---

## S4-11 — Login and register screens

| Field          | Value |
| -------------- | ----- |
| **Type**       | feature |
| **Week**       | 2 |
| **Priority**   | Must |
| **Estimate**   | M |
| **Depends on** | S4-10 |

### New here: forms, validation, and an auth gate

A Flutter **`Form`** groups `TextFormField`s. Each field has a `validator` that returns an error string or `null`. Calling `formKey.currentState!.validate()` runs all validators and shows messages under the fields. Validate on the client for **fast feedback**, but remember the server validates again—client checks are for convenience, not security.

Use the **same rules as the backend**: username 3–20 characters of letters, digits, or `_`; password 8–72 characters.

An **auth gate** is a widget at the root that picks the first screen from `AuthProvider.status`: spinner, login, or home. Because it `watch`es the provider, logging in or out switches screens automatically—no manual navigation needed.

**Docs & tutorials:**

- [Build a form with validation (Flutter cookbook)](https://docs.flutter.dev/cookbook/forms/validation) — `Form`, `GlobalKey<FormState>`, validators
- [Material 3 text fields](https://api.flutter.dev/flutter/material/TextField-class.html) — `obscureText`, `decoration`
- [Display a snackbar](https://docs.flutter.dev/cookbook/design/snackbars) — showing errors

### Your task

Build `LoginScreen`, `RegisterScreen`, and an `AuthGate` that shows the right screen for the auth status. Your deliverable is a complete sign-up and sign-in flow in the app.

### Instructions

1. Create `lib/screens/login_screen.dart` with a `Form`: username, password (`obscureText: true`), a **Log in** button that shows a progress indicator while `auth.isBusy`, and a link to register. Show `auth.errorMessage` under the button.
2. Create `lib/screens/register_screen.dart` with username, password, and confirm-password fields (must match), and a **Create account** button that calls `auth.register(...)`.
3. Create `lib/screens/auth_gate.dart` that `watch`es `AuthProvider` and returns a centered spinner (`unknown`), `LoginScreen` (`unauthenticated`), or `HomeScreen` (`authenticated`).
4. In `app.dart`, make `'/'` point to `AuthGate` and add `'/register'`.
5. Add a **Log out** icon button to the `HomeScreen` app bar that calls `auth.logout()`, and show "Logged in as {username}".
6. Check your work: register on the emulator, land on home, restart the app (still logged in), log out (back to login), log in with a wrong password (error shown), log in correctly.

### Stay in scope

- Leave the create and join controls on the home screen to S5-05.
- Do not add "forgot password"; it is not part of the project.

### Hints

- After a successful register, pop the register screen so the auth gate shows home underneath.

### Acceptance criteria

- [ ] Login and register validate input with the same rules as the backend
- [ ] Server errors (wrong password, username taken) appear on screen
- [ ] The auth gate shows the correct screen for each status and reacts to logout
- [ ] Buttons are disabled and show progress while a request runs

### Suggested paths

`app/lib/screens/login_screen.dart`, `app/lib/screens/register_screen.dart`, `app/lib/screens/auth_gate.dart`, `app/lib/screens/home_screen.dart`, `app/lib/app.dart`

### Commit

When this ticket is done, create a **new Git commit** for it. Do not mix unrelated tickets in the same commit. Put `S4-11` in the message, for example `S4-11: short summary`. Never commit `.env` or secrets.

---

## S4-12 — Sprint 4 demo notes

| Field          | Value |
| -------------- | ----- |
| **Type**       | docs |
| **Week**       | 2 |
| **Priority**   | Must |
| **Estimate**   | S |
| **Depends on** | S4-11 |

### New here: documenting a client app for someone else

A backend demo is a list of requests. A **client** demo also needs the setup around it: which device to start, which command to run, and where the app expects the API (`10.0.2.2` on the emulator, `localhost` on desktop). Writing that down now saves an hour of confusion in Sprint 5, when a second client joins.

**Docs & tutorials:**

- [Flutter CLI reference](https://docs.flutter.dev/reference/flutter-cli) — `flutter devices`, `flutter run -d`, `flutter test`
- [Run apps on the Android Emulator](https://developer.android.com/studio/run/emulator) — starting the emulator

### Your task

Write the Sprint 4 demo notes for the login flow in the app and update the README's Flutter section. Your deliverable is `docs/demos/sprint-04.md`.

### Instructions

1. Create `docs/demos/sprint-04.md` with **Prerequisites** (database, API, emulator), the commands to start the app, and the app steps from "What success looks like" (steps 5–7).
2. Add two screenshots (login with a validation error, home with "Logged in as …") to `docs/images/`.
3. Add a **Known limitations** section: the token is stored unencrypted in `shared_preferences`, and the home screen has no game controls yet.
4. Update the README's Flutter section: how to run the app against the local backend, how to run `flutter test`, and a link to the demo notes.
5. Check your work: a classmate follows the notes on their machine, registers, restarts the app, and is still logged in.

### Stay in scope

- Leave the two-client game demo to S5-14.
- Do not document cloud URLs yet; the backend is still local.

### Hints

- If the emulator cannot reach the API, check that Uvicorn is running and that the app uses `http://10.0.2.2:8000` (S1-11).

### Acceptance criteria

- [ ] The notes let a classmate run the login flow from a fresh clone
- [ ] Screenshots show validation and the logged-in home screen
- [ ] Known limitations are listed honestly
- [ ] The README links to the notes

### Suggested paths

`docs/demos/sprint-04.md`, `docs/images/`, `README.md`

### Commit

When this ticket is done, create a **new Git commit** for it. Do not mix unrelated tickets in the same commit. Put `S4-12` in the message, for example `S4-12: short summary`. Never commit `.env` or secrets.

---

## Stretch tickets

Optional extras after Must/Should. Same ticket shape; skip them if you are out of time.

## S4-S1 — Leaderboard API

| Field          | Value |
| -------------- | ----- |
| **Type**       | feature |
| **Week**       | — |
| **Priority**   | Stretch |
| **Estimate**   | M |
| **Depends on** | S4-01 |

### New here: aggregate queries with GROUP BY

A **leaderboard** ranks all players by wins. Doing that in Python would load every game; doing it in SQL with `GROUP BY` and `COUNT` lets PostgreSQL return just the top rows. SQLAlchemy writes these with `func.count()`, `case()`, and `group_by()`.

**Docs & tutorials:**

- [SQLAlchemy — Working with SQL functions](https://docs.sqlalchemy.org/en/20/tutorial/data_select.html#working-with-sql-functions) — `func.count`, `group_by`
- [PostgreSQL — Aggregate functions](https://www.postgresql.org/docs/current/functions-aggregate.html) — `count`, `FILTER`

### Your task

Implement `GET /api/leaderboard` returning the top 10 players by wins with their wins, draws, losses, and games played. Your deliverable is a leaderboard endpoint for the optional screen in S7-S3.

### Instructions

1. Add `app/schemas/leaderboard.py` with `LeaderboardEntry` (`rank`, `username`, `wins`, `draws`, `losses`, `played`).
2. Add `repositories/leaderboard.py` with one aggregate query over finished games (count wins via `winner_id`, draws via `result = 'draw'`).
3. Add `services/leaderboard.py` that assigns ranks (ties by fewer losses, then username) and `api/leaderboard.py` with `GET /api/leaderboard` (logged-in users only).
4. Add a test with three players and known results.
5. Check your work: call the endpoint after a few games in Bruno.

### Stay in scope

- Leave the Flutter leaderboard screen to S7-S3.
- Do not add a cached stats table.

### Hints

- Players with zero finished games can be left out.

### Acceptance criteria

- [ ] `GET /api/leaderboard` returns at most 10 ranked entries
- [ ] Counts are computed in one SQL query
- [ ] Only usernames and counts are exposed

### Suggested paths

`backend/app/api/leaderboard.py`, `backend/app/services/leaderboard.py`, `backend/app/repositories/leaderboard.py`, `backend/app/schemas/leaderboard.py`, `backend/tests/test_leaderboard.py`

### Commit

When this ticket is done, create a **new Git commit** for it. Do not mix unrelated tickets in the same commit. Put `S4-S1` in the message, for example `S4-S1: short summary`. Never commit `.env` or secrets.

---

## Related

- Index: [../README.md](../README.md)
- Previous tickets: [sprint-03-tickets.md](sprint-03-tickets.md)
- Next tickets: [sprint-05-tickets.md](sprint-05-tickets.md) (containers and the Flutter game client)
