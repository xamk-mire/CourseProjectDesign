# Sprint 3 tickets — Game sessions API

Backlog for Sprint 3 ([index](../README.md)). Copy tickets into your issue tracker if you like; keep the IDs (`S3-01`, …) in branch and PR titles.

## Your task for Sprint 3

Members can now sign in at the desk, and the rulebook is written. Sprint 3 sets up the **game tables** and hires a strict **referee**. A member opens a table and gets a short code, a second member sits down with that code, and the referee watches every move: right player, right turn, empty cell, game not over. When someone gets three in a row—or the board fills up—the referee records the result in the scorebook.

Week 1 builds the `games` and `moves` tables and the endpoints to **create**, **join**, and **view** a game. Week 2 adds **submitting moves**, finishing games, the **move history**, and tests for every way a move can be rejected. Sprint 4 then finishes the backend for **Milestone 1** (history and stats, one error format, CI, Bruno, API reference) while the Flutter app gets its login screens.

```text
             POST /api/games              POST /api/games/{code}/join        win or full board
 (none) ───────────────────────► waiting ─────────────────────────────► in_progress ─────────────► finished
                                  │ only X                               │ X and O take turns          result: x_won | o_won | draw
                                  │ visible to any logged-in user        │ visible to the two players only
```

**Teaching rules:**

- **The server is authoritative.** The client sends only `{"position": n}`. The server finds the player's symbol, checks the turn and the cell, writes the move, updates the board, and decides the result with `domain/rules.py`.
- **Games are addressed by `code`** in every URL. The integer `games.id` never appears in a response.
- **Access:** any logged-in user may view or join a `waiting` game. An `in_progress` or `finished` game, and its moves, are visible only to its two players. Everyone else gets **`404`**, never `403`—do not reveal that the game exists.
- **One move, one transaction:** inserting the `moves` row and updating `games.board`, `current_turn`, and the result happen in the same commit, with the game row **locked** (`SELECT … FOR UPDATE`) so two requests cannot both move at once.
- The creator is always **X** and moves first.

### Prerequisites from Sprint 2

- `alembic upgrade head` works and creates `users`.
- `POST /api/auth/register`, `POST /api/auth/login`, and `GET /api/auth/me` work; `get_current_user` lives in `api/deps.py`.
- `services/errors.py` defines `DomainError` and auth errors.
- `domain/rules.py` has `empty_board`, `other_symbol`, `apply_move`, `winner`, `outcome`, and `InvalidMoveError`, with passing unit tests.
- `tests/conftest.py` provides `db`, `client`, and `auth_headers` fixtures.

If those are missing, finish [Sprint 2 tickets](sprint-02-tickets.md) first.

### What success looks like

When you finish Sprint 3, you should be able to demo:

1. Alice creates a game and gets a code such as `K7Q2MD`; the game is `waiting`.
2. Bob joins with the code; the game is `in_progress`, and it is X's (Alice's) turn.
3. Bob tries to move first and gets `409` with `"code": "not_your_turn"`. Alice moves; then Alice tries to move again and is rejected the same way.
4. A move onto a taken cell returns `409` `cell_occupied`; `position: 9` returns `422`.
5. A third user, Carol, gets `404` when she tries to view the game.
6. The players finish the game; the response shows `status: finished`, the `result`, and `winner_id`; further moves return `409` `game_not_in_progress`.
7. `GET /api/games/{code}/moves` lists the moves in order.
8. `pytest` passes, including the game flow and rule violation tests.

That demo unlocks Sprint 4 (Milestone 1 and app login).

**Suggested demo flow:** in `/docs`, register alice, bob, and carol → authorize as alice → create → authorize as bob → join → wrong-turn move (409) → play to a win → extra move (409) → authorize as carol → view (404) → move history → run `pytest` in the terminal.

### New tools & technologies

| Tool / technology | Role in this sprint |
| ----------------- | ------------------- |
| **SQLAlchemy relationships** | `Game.player_x`, `Game.player_o`, `Game.moves` |
| **Row locking (`with_for_update`)** | Serializes concurrent moves on the same game |
| **Python `secrets`** | Random, unguessable game codes |
| **Domain exceptions** | One exception class per reason a request can be refused |

*(Carried forward: FastAPI, Pydantic, SQLAlchemy 2, Alembic, PyJWT, pytest, Docker Compose.)* See also the matching section in the [sprint index](../README.md).

### What you will learn

- Model related tables with foreign keys, unique constraints, and check constraints
- Keep business rules in services and pure rule functions, not in routes
- Implement authorization that hides other users' data with `404`
- Use a transaction and a row lock to keep game state consistent
- Test happy paths and rule violations through the API

### Backend layered architecture

```text
api/games.py
   → services/games.py, services/moves.py
      → repositories/game.py, repositories/move.py
         → models/game.py, models/move.py
services/moves.py → domain/rules.py      (pure referee)
services/errors.py                       (GameNotFoundError, NotYourTurnError, …)
schemas/game.py, schemas/move.py
```

| Put this here | Not here |
| ------------- | -------- |
| Queries such as "game by code, locked" | `repositories/` |
| "Is this user a player? Is it their turn?" | `services/` |
| "Is this a legal board move? Who won?" | `domain/rules.py` |
| Status codes and error JSON | `api/` |
| Response shapes, `your_symbol` | `schemas/` |

Do not check turn order in the router, and do not compute winners in the repository. The router should read like a table of contents: parse, call one service function, return a schema.

### Out of scope (intentionally later)

| Topic | When it arrives |
| ----- | --------------- |
| Player history and stats API | Sprint 4 (S4-01) |
| One global error format, CI, Bruno, API reference | Sprint 4 (S4-02 … S4-05) |
| Flutter screens for games | Sprint 5 |
| Real-time updates (WebSockets) | Stretch spike S5-S3; clients poll in core |
| Leaderboard | Stretch S4-S1 (API), S7-S3 (screen) |
| Open-games lobby list | Stretch S3-S1 |
| Forfeit or abandon a game | Stretch S3-S2 |
| Backend container | Sprint 5 |
| Cloud deploy | Sprint 6 |
| Undo moves, chat, spectators | **Do not build** |
| AI opponent | Stretch S7-S2 (optional Sprint 7) |

### Week-by-week map

| Week  | Focus | Ticket IDs | Checkpoint |
| ----- | ----- | ---------- | ---------- |
| **1** | Game tables, repositories, create, join, view | S3-01 … S3-07 | In `/docs`, Alice creates and Bob joins; both can view the game |
| **2** | Moves, game completion, move history, API tests, demo notes | S3-08 … S3-13 | A full game can be played in `/docs`; every rule violation has a passing test |

### How the tickets fit together

```text
Week 1                              Week 2
────────                            ────────
S3-01 Game and move models          S3-08 Submit move API
S3-02 Game and move repositories    S3-09 Game completion
S3-03 Game code generator           S3-10 Move history API
S3-04 Game service errors           S3-11 Game flow API tests
S3-05 Create game API               S3-12 Rule violation API tests
S3-06 Join game API                 S3-13 Sprint 3 demo notes
S3-07 Game state API
```

Do **Must** tickets first, then **Stretch** if you have time. This sprint has no **Should** tickets.

**How to read each ticket:** **New here** explains the concept and lists **Docs & tutorials**. **Your task** states the deliverable. **Instructions** walk through the work. **Stay in scope** keeps later work out of this ticket. **Commit** means create a new Git commit when the ticket is done (ticket ID in the message).

### Ticket index

| ID | Title | Week | Priority | Estimate |
| -- | ----- | ---- | -------- | -------- |
| [S3-01](#s3-01--game-and-move-models) | Game and move models | 1 | Must | L |
| [S3-02](#s3-02--game-and-move-repositories) | Game and move repositories | 1 | Must | M |
| [S3-03](#s3-03--game-code-generator) | Game code generator | 1 | Must | S |
| [S3-04](#s3-04--game-service-errors) | Game service errors | 1 | Must | S |
| [S3-05](#s3-05--create-game-api) | Create game API | 1 | Must | M |
| [S3-06](#s3-06--join-game-api) | Join game API | 1 | Must | M |
| [S3-07](#s3-07--game-state-api) | Game state API | 1 | Must | M |
| [S3-08](#s3-08--submit-move-api) | Submit move API | 2 | Must | L |
| [S3-09](#s3-09--game-completion) | Game completion | 2 | Must | M |
| [S3-10](#s3-10--move-history-api) | Move history API | 2 | Must | S |
| [S3-11](#s3-11--game-flow-api-tests) | Game flow API tests | 2 | Must | M |
| [S3-12](#s3-12--rule-violation-api-tests) | Rule violation API tests | 2 | Must | M |
| [S3-13](#s3-13--sprint-3-demo-notes) | Sprint 3 demo notes | 2 | Must | S |
| [S3-S1](#s3-s1--open-games-list) | Open games list | — | Stretch | S |
| [S3-S2](#s3-s2--forfeit-game) | Forfeit game | — | Stretch | M |

---

## S3-01 — Game and move models

| Field          | Value |
| -------------- | ----- |
| **Type**       | feature |
| **Week**       | 1 |
| **Priority**   | Must |
| **Estimate**   | L |
| **Depends on** | Sprint 2 complete |

### New here: foreign keys, relationships, and constraints

A **foreign key** column (`player_x_id`) stores the `id` of a row in another table (`users`). The database refuses values that do not exist. A SQLAlchemy **relationship** (`Game.player_x`) loads that related object for you. When a table has **two** foreign keys to the same table, you must tell each relationship which column it uses (`foreign_keys=[player_x_id]`).

**Constraints** let the database itself guard the rules you wrote in `docs/design/data-model.md`:

| Constraint | Example | Protects against |
| ---------- | ------- | ---------------- |
| `UNIQUE` | `games.code` | Two games with the same code |
| `UNIQUE (game_id, position)` | `moves` | Two moves on the same cell |
| `UNIQUE (game_id, move_number)` | `moves` | Two "move 3"s in one game |
| `CHECK` | `position BETWEEN 0 AND 8`, `status IN (...)` | Impossible values written by a bug |

Even if a service has a bug, these constraints stop corrupt data from being saved.

**Docs & tutorials:**

- [SQLAlchemy — Basic relationship patterns](https://docs.sqlalchemy.org/en/20/orm/basic_relationships.html) — one-to-many
- [SQLAlchemy — Handling multiple join paths](https://docs.sqlalchemy.org/en/20/orm/join_conditions.html#handling-multiple-join-paths) — two foreign keys to `users`
- [SQLAlchemy — Defining constraints and indexes](https://docs.sqlalchemy.org/en/20/core/constraints.html) — `UniqueConstraint`, `CheckConstraint`
- [PostgreSQL — Constraints](https://www.postgresql.org/docs/current/ddl-constraints.html) — what the database enforces

### Your task

Create the `Game` and `Move` models from the data model document and one Alembic migration for both tables. Every other ticket in this sprint stores data in them. Your deliverable is two models and a reviewed migration.

### Instructions

1. In `app/models/game.py`, define `Game` with the columns from `docs/design/data-model.md`: `id`, `code` (`String(6)`, unique, indexed), `status` (`String(12)`, default `"waiting"`), `player_x_id` (FK `users.id`, not null), `player_o_id` (FK `users.id`, nullable), `board` (`String(9)`, default nine `.`), `current_turn` (`String(1)`, default `"X"`), `result` (`String(6)`, nullable), `winner_id` (FK `users.id`, nullable), `created_at`, `updated_at` (`onupdate=func.now()`), `finished_at` (nullable).
2. Add `CheckConstraint`s for `status IN ('waiting','in_progress','finished')`, `current_turn IN ('X','O')`, and `result IS NULL OR result IN ('x_won','o_won','draw')`. Add Python constants (for example a `GameStatus` `StrEnum`) so code never repeats raw strings.
3. Add relationships `player_x`, `player_o`, `winner` (each with `foreign_keys=[...]`) and `moves` (`order_by="Move.move_number"`).
4. In `app/models/move.py`, define `Move`: `id`, `game_id` (FK `games.id`, `ondelete="CASCADE"`), `player_id` (FK `users.id`), `position`, `symbol` (`String(1)`), `move_number`, `created_at`, plus the two unique constraints and `CHECK (position BETWEEN 0 AND 8)`.
5. Import both models in `app/models/__init__.py`, run `alembic revision --autogenerate -m "create games and moves"`, read the file carefully (check constraints and foreign keys), and run `alembic upgrade head`.
6. Check your work: `\d games` and `\d moves` in `psql` show the constraints. Try `INSERT INTO moves (...) VALUES (..., 9, ...)` by hand and see it rejected.

### Stay in scope

- Leave queries to S3-02 and code generation to S3-03.
- Do not add a `spectators`, `chat`, or `rounds` table.

### Hints

- Autogenerate does not always pick up `CheckConstraint`s with a name; give each one a `name=` and confirm it is in the migration.

### Acceptance criteria

- [ ] `Game` and `Move` match the data model document, including nullability
- [ ] Unique and check constraints exist in the database, not only in Python
- [ ] Relationships work: `game.player_x.username`, `game.moves[0].position`
- [ ] `alembic downgrade -1` and `alembic upgrade head` both succeed

### Suggested paths

`backend/app/models/game.py`, `backend/app/models/move.py`, `backend/app/models/__init__.py`, `backend/alembic/versions/`

### Commit

When this ticket is done, create a **new Git commit** for it. Do not mix unrelated tickets in the same commit. Put `S3-01` in the message, for example `S3-01: short summary`. Never commit `.env` or secrets.

---

## S3-02 — Game and move repositories

| Field          | Value |
| -------------- | ----- |
| **Type**       | feature |
| **Week**       | 1 |
| **Priority**   | Must |
| **Estimate**   | M |
| **Depends on** | S3-01 |

### New here: the repository pattern and row locks

A **repository** is a small module of functions that talk to one table: get, list, add. Services call repositories, so the business code never contains SQL and tests can reason about one place for queries.

Some reads need a **row lock**. When two move requests for the same game arrive at the same time, both could read "it is X's turn" and both could write. `select(Game).where(...).with_for_update()` makes PostgreSQL hand the row to one transaction at a time; the second waits until the first commits and then sees the new state. You use this lock in S3-08.

| Function | Lock? | Used by |
| -------- | ----- | ------- |
| `get_by_code(db, code)` | No | view, move history |
| `get_by_code_for_update(db, code)` | Yes | join, submit move |
| `add(db, game)` | — | create |
| `list_finished_for_user(db, user_id)` | No | history (S4-01) |

**Docs & tutorials:**

- [SQLAlchemy — ORM querying guide (SELECT)](https://docs.sqlalchemy.org/en/20/orm/queryguide/select.html) — `select`, `where`, `scalars`
- [SQLAlchemy — `Select.with_for_update`](https://docs.sqlalchemy.org/en/20/core/selectable.html#sqlalchemy.sql.expression.Select.with_for_update) — row locking
- [PostgreSQL — Explicit locking](https://www.postgresql.org/docs/current/explicit-locking.html#LOCKING-ROWS) — what `FOR UPDATE` does

### Your task

Create `repositories/game.py` and `repositories/move.py` with the query functions this sprint needs. Your deliverable is a tested data-access layer for games and moves.

### Instructions

1. Create `app/repositories/game.py` with `get_by_code(db, code)`, `get_by_code_for_update(db, code)`, `code_exists(db, code)`, and `add(db, game)` (calls `db.add` and `db.flush()`; it does **not** commit).
2. Create `app/repositories/move.py` with `add(db, move)`, `list_for_game(db, game_id)` ordered by `move_number`, and `count_for_game(db, game_id)`.
3. Leave `list_finished_for_user` as a TODO for S4-01, or add it now if you prefer.
4. Add `tests/test_repositories.py` with one test that adds a game and finds it by code, and one that adds two moves and lists them in order.
5. Check your work: `pytest tests/test_repositories.py -v` passes.

### Stay in scope

- Leave the commit to the services; repositories only add, flush, and query.
- Do not put permission checks here; "can this user see the game?" is S3-07's service logic.

### Hints

- `db.scalars(stmt).first()` returns one object or `None`; `db.scalars(stmt).all()` returns a list.

### Acceptance criteria

- [ ] Repositories contain only queries and `add`/`flush`, no business rules and no `commit`
- [ ] `get_by_code_for_update` uses `with_for_update()`
- [ ] Moves are returned in `move_number` order
- [ ] Repository tests pass

### Suggested paths

`backend/app/repositories/game.py`, `backend/app/repositories/move.py`, `backend/tests/test_repositories.py`

### Commit

When this ticket is done, create a **new Git commit** for it. Do not mix unrelated tickets in the same commit. Put `S3-02` in the message, for example `S3-02: short summary`. Never commit `.env` or secrets.

---

## S3-03 — Game code generator

| Field          | Value |
| -------------- | ----- |
| **Type**       | feature |
| **Week**       | 1 |
| **Priority**   | Must |
| **Estimate**   | S |
| **Depends on** | S3-02 |

### New here: unguessable, human-friendly identifiers

Players type the game code on a phone keyboard, so it should be **short** and **unambiguous**. It should also be **random**, so nobody can guess other games' codes by counting. Python's `secrets` module gives cryptographically strong randomness; `random` does not.

Use an alphabet without look-alike characters (no `0`/`O`, `1`/`I`/`L`): `ABCDEFGHJKMNPQRSTUVWXYZ23456789`. Six characters from 31 symbols give about 887 million codes—collisions are rare, but you still check and retry.

**Docs & tutorials:**

- [Python — `secrets`](https://docs.python.org/3/library/secrets.html) — `secrets.choice`
- [OWASP — Insecure direct object references (testing guide)](https://owasp.org/www-project-web-security-testing-guide/latest/4-Web_Application_Security_Testing/05-Authorization_Testing/04-Testing_for_Insecure_Direct_Object_References) — why sequential ids are risky

### Your task

Write `generate_unique_code(db)` that returns a fresh 6-character code not used by any game. Your deliverable is a tested code generator used by S3-05.

### Instructions

1. In `app/services/codes.py`, define `CODE_ALPHABET` and `CODE_LENGTH = 6`, and a pure `random_code() -> str` using `secrets.choice`.
2. Add `generate_unique_code(db, max_attempts: int = 10) -> str` that calls `random_code()` until `repositories.game.code_exists` returns `False`, and raises `RuntimeError` after `max_attempts`.
3. Add `tests/test_codes.py`: codes are 6 characters, use only the alphabet, and 1000 generated codes contain no `0`, `O`, `1`, `I`, or `L`.
4. Check your work: `pytest tests/test_codes.py -v` passes.

### Stay in scope

- Leave creating the game row to S3-05.

### Hints

- To test the retry, monkeypatch `random_code` to return a taken code first and a free code second.

### Acceptance criteria

- [ ] Codes use `secrets`, the unambiguous alphabet, and length 6
- [ ] The generator checks the database and retries on collision
- [ ] Tests cover length, alphabet, and the retry

### Suggested paths

`backend/app/services/codes.py`, `backend/tests/test_codes.py`

### Commit

When this ticket is done, create a **new Git commit** for it. Do not mix unrelated tickets in the same commit. Put `S3-03` in the message, for example `S3-03: short summary`. Never commit `.env` or secrets.

---

## S3-04 — Game service errors

| Field          | Value |
| -------------- | ----- |
| **Type**       | chore |
| **Week**       | 1 |
| **Priority**   | Must |
| **Estimate**   | S |
| **Depends on** | Sprint 2 complete |

### New here: naming every way an action can fail

Before writing the game services, list every reason a request can be refused and give each one an **exception class**. Services raise them; routers turn them into HTTP responses (per route this week, through one global handler in S4-02). Each error carries a short machine-readable **code** that the Flutter app uses in Sprint 4 to show the right message.

| Exception | Code | HTTP | When |
| --------- | ---- | ---- | ---- |
| `GameNotFoundError` | `game_not_found` | 404 | No such code, or the user may not see this game |
| `GameNotJoinableError` | `game_not_joinable` | 409 | Game already has two players or is finished |
| `CannotJoinOwnGameError` | `cannot_join_own_game` | 409 | Creator tries to join as O |
| `GameNotInProgressError` | `game_not_in_progress` | 409 | Move in a `waiting` or `finished` game |
| `NotYourTurnError` | `not_your_turn` | 409 | Player moves out of turn |
| `CellOccupiedError` | `cell_occupied` | 409 | Target cell is not empty |

**Docs & tutorials:**

- [Python tutorial — User-defined exceptions](https://docs.python.org/3/tutorial/errors.html#user-defined-exceptions) — exception hierarchies
- [HTTP 409 Conflict (MDN)](https://developer.mozilla.org/en-US/docs/Web/HTTP/Reference/Status/409) — when to use it

### Your task

Extend `services/errors.py` with the game errors above, each with `code` and `status_code` class attributes. Your deliverable is the complete error vocabulary for the game API.

### Instructions

1. In `app/services/errors.py`, give `DomainError` class attributes `code: str = "domain_error"`, `status_code: int = 400`, and a default `message`.
2. Set `code` and `status_code` on the existing `UsernameTakenError` (`username_taken`, 409) and `InvalidCredentialsError` (`invalid_credentials`, 401).
3. Add the six game errors from the table with their codes, status codes, and a human-readable default message.
4. Add a section **Error codes** to `docs/design/api-contract.md` with the same table.
5. Check your work: in a Python shell, `NotYourTurnError().code` returns `"not_your_turn"` and `NotYourTurnError().status_code` returns `409`.

### Stay in scope

- Leave the global exception handler for S4-02; this week, routers catch errors themselves.
- Keep `fastapi` out of this module; `status_code` is a plain `int`.

### Hints

- Keep messages user-friendly; Sprint 4 may show them directly in a snack bar.

### Acceptance criteria

- [ ] All six game errors exist and subclass `DomainError`
- [ ] Every error has a `code` and an HTTP `status_code` attribute
- [ ] The API contract lists the error codes

### Suggested paths

`backend/app/services/errors.py`, `docs/design/api-contract.md`

### Commit

When this ticket is done, create a **new Git commit** for it. Do not mix unrelated tickets in the same commit. Put `S3-04` in the message, for example `S3-04: short summary`. Never commit `.env` or secrets.

---

## S3-05 — Create game API

| Field          | Value |
| -------------- | ----- |
| **Type**       | feature |
| **Week**       | 1 |
| **Priority**   | Must |
| **Estimate**   | M |
| **Depends on** | S3-03, S3-04 |

### New here: response schemas that depend on who is asking

The **game state** response is the most important JSON in the project: the Flutter app draws the whole game screen from it. It also contains one field that depends on the caller: `your_symbol` is `"X"` for player X, `"O"` for player O, and `null` for anyone else. That is why you build it from the `Game` **and** the current user.

```json
{
  "code": "K7Q2MD", "status": "waiting", "board": ".........", "current_turn": "X",
  "player_x": {"id": 1, "username": "alice"}, "player_o": null,
  "your_symbol": "X", "result": null, "winner_id": null,
  "created_at": "...", "updated_at": "...", "finished_at": null
}
```

**Docs & tutorials:**

- [FastAPI — Response model](https://fastapi.tiangolo.com/tutorial/response-model/) — `response_model` and status codes
- [Pydantic — Models](https://docs.pydantic.dev/latest/concepts/models/) — nested models and class methods
- [FastAPI — Bigger applications](https://fastapi.tiangolo.com/tutorial/bigger-applications/) — a new router

### Your task

Implement `POST /api/games` that creates a `waiting` game with the caller as player X and returns `201` with the game state. Your deliverable is the create endpoint and the `GameRead` schema used by every game endpoint.

### Instructions

1. In `app/schemas/game.py`, define `PlayerSummary` (`id`, `username`) and `GameRead` with the fields shown above. Add `@classmethod from_game(cls, game, user_id) -> GameRead` that fills `your_symbol`.
2. In `app/services/games.py`, add `create_game(db, user) -> Game`: generate a code (S3-03), create `Game(code=..., player_x_id=user.id)` with the defaults, add it via the repository, `db.commit()`, `db.refresh(game)`, and return it.
3. Create `app/api/games.py` with `router = APIRouter(prefix="/api/games", tags=["games"])` and `POST ""` (`status_code=201`, `response_model=GameRead`) that requires `get_current_user`. Register the router in `main.py`.
4. Add `tests/test_games.py` with `test_create_game_returns_waiting_game` checking `201`, `status == "waiting"`, `board == "........."`, `your_symbol == "X"`, and a 6-character `code`.
5. Check your work: in `/docs`, authorize as Alice and create a game. Without authorization you get `401`.

### Stay in scope

- Leave joining to S3-06 and viewing to S3-07.
- Do not accept any request body; the server decides everything about a new game.
- Do not return the integer `id`.

### Hints

- `db.refresh(game)` loads server defaults such as `created_at` so the response is complete.

### Acceptance criteria

- [ ] `POST /api/games` returns `201` and a `GameRead` with the caller as `player_x`
- [ ] The new game is `waiting`, has an empty board, and `current_turn` is `X`
- [ ] The response contains `code` but no integer `id`
- [ ] Unauthenticated requests get `401`

### Suggested paths

`backend/app/api/games.py`, `backend/app/services/games.py`, `backend/app/schemas/game.py`, `backend/app/main.py`, `backend/tests/test_games.py`

### Commit

When this ticket is done, create a **new Git commit** for it. Do not mix unrelated tickets in the same commit. Put `S3-05` in the message, for example `S3-05: short summary`. Never commit `.env` or secrets.

---

## S3-06 — Join game API

| Field          | Value |
| -------------- | ----- |
| **Type**       | feature |
| **Week**       | 1 |
| **Priority**   | Must |
| **Estimate**   | M |
| **Depends on** | S3-05 |

### New here: state transitions

A game moves through states: `waiting` → `in_progress` → `finished`. **Joining** is the only way to go from `waiting` to `in_progress`. A state transition must check the current state first—joining a game that already has two players must fail, even if two users press "Join" at the same second. That is why join reads the game **with a lock** (`get_by_code_for_update`).

| Situation | Result |
| --------- | ------ |
| Game is `waiting`, caller is not X | Caller becomes O, status `in_progress`, `200` |
| Caller is X | `409 cannot_join_own_game` |
| Game is `in_progress` or `finished` | `409 game_not_joinable` (or `404` if caller is not a player—see S3-07) |
| No such code | `404 game_not_found` |

**Docs & tutorials:**

- [FastAPI — Path parameters](https://fastapi.tiangolo.com/tutorial/path-params/) — `{code}` in the URL
- [SQLAlchemy — Session basics: committing](https://docs.sqlalchemy.org/en/20/orm/session_basics.html#committing) — one transaction per action

### Your task

Implement `POST /api/games/{code}/join` that makes the caller player O and starts the game. Your deliverable is the join endpoint with tests for success and each refusal.

### Instructions

1. In `services/games.py`, add `join_game(db, code, user) -> Game`. Load the game with `get_by_code_for_update`; raise `GameNotFoundError` if it is missing.
2. If `user.id == game.player_x_id`, raise `CannotJoinOwnGameError`. If `game.status != "waiting"`, raise `GameNotFoundError` when the caller is not a player, otherwise `GameNotJoinableError`.
3. Set `player_o_id = user.id` and `status = "in_progress"`, commit, refresh, and return the game.
4. In `api/games.py`, add `POST /{code}/join` returning `GameRead`. Catch the three errors and raise `HTTPException(status_code=err.status_code, detail=err.message)`.
5. Add tests: Bob joins Alice's game (`in_progress`, `your_symbol == "O"`); Alice joins her own game (409); Carol joins a full game (404); unknown code (404).
6. Check your work: in `/docs`, create a game as Alice, authorize as Bob, and join it.

### Stay in scope

- Leave matchmaking and open-game lists to stretch S3-S1.
- Do not let a third user replace player O.

### Hints

- Normalize the code with `.upper()` before looking it up, so `k7q2md` works too.

### Acceptance criteria

- [ ] Joining a `waiting` game makes the caller O and the status `in_progress`
- [ ] Self-join returns `409`; joining a started game you are not part of returns `404`
- [ ] Join loads the game with a row lock
- [ ] Tests cover success and all refusals

### Suggested paths

`backend/app/services/games.py`, `backend/app/api/games.py`, `backend/tests/test_games.py`

### Commit

When this ticket is done, create a **new Git commit** for it. Do not mix unrelated tickets in the same commit. Put `S3-06` in the message, for example `S3-06: short summary`. Never commit `.env` or secrets.

---

## S3-07 — Game state API

| Field          | Value |
| -------------- | ----- |
| **Type**       | feature |
| **Week**       | 1 |
| **Priority**   | Must |
| **Estimate**   | M |
| **Depends on** | S3-06 |

### New here: object-level authorization and 404 vs 403

Being logged in (authentication) is not enough; the server must also check that **this** user may see **this** game (authorization). Forgetting that check is the number-one API security bug, called **Broken Object Level Authorization** (BOLA).

Why `404` and not `403`? `403 Forbidden` tells an attacker "this game exists, you just cannot see it". `404 Not Found` reveals nothing. This project returns `404` for games the user may not see.

| Game status | Who may view |
| ----------- | ------------ |
| `waiting` | Any logged-in user (they need to see it to join) |
| `in_progress`, `finished` | Only `player_x` and `player_o` |

This endpoint is also what the Flutter app **polls** every 2 seconds in Sprint 4, so keep it fast: one query, no extra work.

**Docs & tutorials:**

- [OWASP API1:2023 Broken Object Level Authorization](https://owasp.org/API-Security/editions/2023/en/0xa1-broken-object-level-authorization/) — the risk and how to prevent it
- [HTTP 404 Not Found (MDN)](https://developer.mozilla.org/en-US/docs/Web/HTTP/Reference/Status/404) — meaning and use

### Your task

Implement `GET /api/games/{code}` that returns the game state to users allowed to see it and `404` to everyone else. Your deliverable is the view endpoint and a reusable access check.

### Instructions

1. In `services/games.py`, add `can_view(game, user_id) -> bool` implementing the table above, and `get_game_for_user(db, code, user) -> Game` that raises `GameNotFoundError` when the game is missing **or** `can_view` is `False`.
2. In `api/games.py`, add `GET /{code}` returning `GameRead.from_game(game, current_user.id)`.
3. Add tests: X and O can view an `in_progress` game; Carol gets `404` for it; Carol can view a `waiting` game and sees `your_symbol: null`; unknown code gives `404`.
4. Check your work: in `/docs`, view the game as Alice, Bob, and Carol and compare the responses.

### Stay in scope

- Leave move history to S3-10; this response contains only the board snapshot.
- Do not add caching or ETags; polling a small response is fine for this project.

### Hints

- Reuse `get_game_for_user` in S3-10 so the access rule lives in one place.

### Acceptance criteria

- [ ] `GET /api/games/{code}` returns `GameRead` for allowed users
- [ ] Non-participants get `404` for `in_progress` and `finished` games
- [ ] The access rule lives in a service function, not in the router
- [ ] Tests cover players, outsider, waiting game, and unknown code

### Suggested paths

`backend/app/services/games.py`, `backend/app/api/games.py`, `backend/tests/test_games.py`

### Commit

When this ticket is done, create a **new Git commit** for it. Do not mix unrelated tickets in the same commit. Put `S3-07` in the message, for example `S3-07: short summary`. Never commit `.env` or secrets.

---

## S3-08 — Submit move API

| Field          | Value |
| -------------- | ----- |
| **Type**       | feature |
| **Week**       | 2 |
| **Priority**   | Must |
| **Estimate**   | L |
| **Depends on** | S3-07, S2-10 |

### New here: validating actions on the server

This is the heart of the project. The client only says "I want position 4". The server checks everything in a fixed order and stops at the first problem:

```text
1. lock game row by code            → missing or not a player?  404 game_not_found
2. status == in_progress?           → no                        409 game_not_in_progress
3. caller's symbol == current_turn? → no                        409 not_your_turn
4. rules.apply_move(board, pos, sym)→ InvalidMoveError          409 cell_occupied
5. insert Move (move_number = count + 1), update board, flip current_turn, commit
```

The position range (0–8) is checked even earlier, by the Pydantic schema, so `position: 9` returns `422` before the service runs. Step 1 uses `get_by_code_for_update`: if two requests arrive together, the second waits for the first to commit and then fails step 3 correctly.

**Docs & tutorials:**

- [FastAPI — Body fields](https://fastapi.tiangolo.com/tutorial/body-fields/) — `Field(ge=0, le=8)`
- [SQLAlchemy — `Select.with_for_update`](https://docs.sqlalchemy.org/en/20/core/selectable.html#sqlalchemy.sql.expression.Select.with_for_update) — the lock
- [OWASP API Security Top 10 (2023)](https://owasp.org/API-Security/editions/2023/en/0x11-t10/) — server-side validation mindset

### Your task

Implement `POST /api/games/{code}/moves` that validates and applies a move and returns the updated game state. Your deliverable is the move endpoint with the validation order above.

### Instructions

1. In `app/schemas/move.py`, add `MoveCreate` with `position: int = Field(ge=0, le=8)`.
2. Create `app/services/moves.py` with `submit_move(db, code, user, position) -> Game` following steps 1–5. Compute the caller's symbol from `player_x_id`/`player_o_id`.
3. Call `rules.apply_move` for the board change and catch `InvalidMoveError` → raise `CellOccupiedError`. Use `rules.other_symbol` to flip the turn.
4. Insert the `Move` via `repositories.move.add` with `move_number = count_for_game(...) + 1`, then commit once.
5. In `api/games.py`, add `POST /{code}/moves` (`status_code=201`, `response_model=GameRead`). Map domain errors to `HTTPException` as in S3-06.
6. Check your work: in `/docs`, after Bob joins, Alice moves to 4 (board `"....X...."`, turn `O`), Bob moves to 0, Alice tries to move twice in a row and gets `409`.

### Stay in scope

- Leave win and draw detection to S3-09; for now the game simply continues.
- Leave the full test matrix to S3-11 and S3-12 (one happy-path test here is fine).
- Do not accept `symbol` or `board` in the request.

### Hints

- Do the turn check **before** calling `apply_move`, so a player who is out of turn always gets `not_your_turn`, even on an occupied cell.

### Acceptance criteria

- [ ] A valid move returns `201` with the updated board and flipped `current_turn`
- [ ] Checks run in the order above and raise the matching domain errors
- [ ] The move row and board update are committed together, with the game row locked
- [ ] Board logic comes from `domain/rules.py`; turn and player checks live in `services/moves.py`

### Suggested paths

`backend/app/services/moves.py`, `backend/app/schemas/move.py`, `backend/app/api/games.py`

### Commit

When this ticket is done, create a **new Git commit** for it. Do not mix unrelated tickets in the same commit. Put `S3-08` in the message, for example `S3-08: short summary`. Never commit `.env` or secrets.

---

## S3-09 — Game completion

| Field          | Value |
| -------------- | ----- |
| **Type**       | feature |
| **Week**       | 2 |
| **Priority**   | Must |
| **Estimate**   | M |
| **Depends on** | S3-08 |

### New here: deriving results from state

After each move, the board might show a win or a full board. The **rules module** already knows how to tell (`rules.outcome`). The service's job is to **record** that result in the same transaction as the move, so there is never a moment where the board shows three X's in a row but the game still says `in_progress`.

| `rules.outcome(board)` | `status` | `result` | `winner_id` | `finished_at` |
| ---------------------- | -------- | -------- | ----------- | ------------- |
| `None` | `in_progress` | `null` | `null` | `null` |
| `"x_won"` | `finished` | `x_won` | `player_x_id` | now |
| `"o_won"` | `finished` | `o_won` | `player_o_id` | now |
| `"draw"` | `finished` | `draw` | `null` | now |

Once `finished`, step 2 of S3-08 rejects every further move with `409 game_not_in_progress`.

**Docs & tutorials:**

- [Python — `datetime.now` with timezone](https://docs.python.org/3/library/datetime.html#datetime.datetime.now) — timezone-aware timestamps
- [SQLAlchemy — Session basics: committing](https://docs.sqlalchemy.org/en/20/orm/session_basics.html#committing) — all changes in one commit

### Your task

Extend `submit_move` to detect wins and draws and finish the game. Your deliverable is games that end correctly and refuse moves afterwards.

### Instructions

1. In `services/moves.py`, after applying the move, call `rules.outcome(new_board)`.
2. If it is not `None`, set `status = "finished"`, `result`, `winner_id` (per the table), and `finished_at = datetime.now(timezone.utc)` before the single commit.
3. Keep `current_turn` as it is when the game finishes; clients use `status` to know the game is over. Document this in the API contract.
4. Add tests: X wins on the top row; O wins on a diagonal; a nine-move draw ends with `result == "draw"` and `winner_id is None`.
5. Check your work: play a full game in `/docs`; the last move's response shows `finished` and the winner; one more move returns `409`.

### Stay in scope

- Leave history and stats to S4-01.
- Leave forfeits to stretch S3-S2.

### Hints

- Write a small test helper `play(client, code, headers_x, headers_o, positions)` that alternates players; S3-11 and S3-12 reuse it.

### Acceptance criteria

- [ ] Wins and draws set `status`, `result`, `winner_id`, and `finished_at` correctly
- [ ] Result fields are saved in the same commit as the winning move
- [ ] Moves after the game is finished return `409 game_not_in_progress`
- [ ] Win and draw detection uses `rules.outcome`, not new logic in the service

### Suggested paths

`backend/app/services/moves.py`, `backend/tests/test_moves.py`, `backend/tests/conftest.py`, `docs/design/api-contract.md`

### Commit

When this ticket is done, create a **new Git commit** for it. Do not mix unrelated tickets in the same commit. Put `S3-09` in the message, for example `S3-09: short summary`. Never commit `.env` or secrets.

---

## S3-10 — Move history API

| Field          | Value |
| -------------- | ----- |
| **Type**       | feature |
| **Week**       | 2 |
| **Priority**   | Must |
| **Estimate**   | S |
| **Depends on** | S3-08 |

### New here: nested resources

`/api/games/{code}/moves` is a **nested resource**: the moves belong to one game, so they live under the game's URL. The same access rule applies—if you cannot see the game, you cannot see its moves. Reusing `get_game_for_user` from S3-07 guarantees that.

```json
[
  {"move_number": 1, "position": 4, "symbol": "X", "player_id": 1, "created_at": "..."},
  {"move_number": 2, "position": 0, "symbol": "O", "player_id": 2, "created_at": "..."}
]
```

**Docs & tutorials:**

- [FastAPI — Response model: list of models](https://fastapi.tiangolo.com/tutorial/response-model/#list-of-models) — `response_model=list[MoveRead]`
- [SQLAlchemy — Basic relationship patterns](https://docs.sqlalchemy.org/en/20/orm/basic_relationships.html) — ordered collections

### Your task

Implement `GET /api/games/{code}/moves` returning the game's moves in order, with the same access rule as the game itself. Your deliverable is the move history endpoint.

### Instructions

1. In `schemas/move.py`, add `MoveRead` (`move_number`, `position`, `symbol`, `player_id`, `created_at`, `from_attributes=True`).
2. In `services/moves.py`, add `list_moves(db, code, user) -> list[Move]` that calls `games.get_game_for_user` first, then `repositories.move.list_for_game`.
3. In `api/games.py`, add `GET /{code}/moves` with `response_model=list[MoveRead]`.
4. Add tests: after three moves, both players get three entries in order; Carol gets `404`.
5. Check your work: call the endpoint in `/docs` mid-game and after the game ends.

### Stay in scope

- Leave a move-by-move replay screen out; it is not part of the project.

### Hints

- Do not return internal `id` or `game_id` values; the client does not need them.

### Acceptance criteria

- [ ] Moves are returned in `move_number` order
- [ ] The endpoint uses the same access rule as `GET /api/games/{code}`
- [ ] Outsiders get `404`

### Suggested paths

`backend/app/services/moves.py`, `backend/app/schemas/move.py`, `backend/app/api/games.py`, `backend/tests/test_moves.py`

### Commit

When this ticket is done, create a **new Git commit** for it. Do not mix unrelated tickets in the same commit. Put `S3-10` in the message, for example `S3-10: short summary`. Never commit `.env` or secrets.

---

## S3-11 — Game flow API tests

| Field          | Value |
| -------------- | ----- |
| **Type**       | test |
| **Week**       | 2 |
| **Priority**   | Must |
| **Estimate**   | M |
| **Depends on** | S3-09, S3-10 |

### New here: end-to-end API scenarios

Unit tests check one function. A **scenario test** walks through a whole user story through the API—the same steps your demo shows—and asserts the state after each step. If someone breaks the join logic later, this test fails with a clear message about which step went wrong.

Shared fixtures keep scenarios short:

```python
def test_full_game_x_wins(client, auth_headers, new_game):
    code, x, o = new_game()             # alice creates, bob joins
    play(client, code, x, o, [0, 3, 1, 4, 2])
    assert client.get(f"/api/games/{code}", headers=x).json()["result"] == "x_won"
```

**Docs & tutorials:**

- [pytest — How to use fixtures](https://docs.pytest.org/en/stable/how-to/fixtures.html) — factories and fixture composition
- [FastAPI — Testing](https://fastapi.tiangolo.com/tutorial/testing/) — calling endpoints with headers

### Your task

Write scenario tests for complete games from create to finish. Your deliverable is a readable test file that mirrors the Milestone 1 demo.

### Instructions

1. In `tests/conftest.py`, add a `new_game` factory fixture that registers two users, creates a game as the first, joins as the second, and returns `(code, headers_x, headers_o)`. Move the `play` helper from S3-09 here if needed.
2. In `tests/test_game_flow.py`, add: X wins; O wins; draw; and a test that after the game, both `GET /api/games/{code}` and `/moves` show the same final state to both players.
3. Assert intermediate states: after join, `status == "in_progress"` and `current_turn == "X"`; after each move, the turn flips.
4. Check your work: `pytest tests/test_game_flow.py -v` passes; run the whole suite with `pytest`.

### Stay in scope

- Leave error-case tests to S3-12.

### Hints

- Name tests after what a player would say: `test_x_wins_with_top_row`, not `test_game_3`.

### Acceptance criteria

- [ ] X-win, O-win, and draw scenarios pass through the API
- [ ] Intermediate states (status and turn) are asserted
- [ ] `new_game` and `play` helpers live in `conftest.py`

### Suggested paths

`backend/tests/test_game_flow.py`, `backend/tests/conftest.py`

### Commit

When this ticket is done, create a **new Git commit** for it. Do not mix unrelated tickets in the same commit. Put `S3-11` in the message, for example `S3-11: short summary`. Never commit `.env` or secrets.

---

## S3-12 — Rule violation API tests

| Field          | Value |
| -------------- | ----- |
| **Type**       | test |
| **Week**       | 2 |
| **Priority**   | Must |
| **Estimate**   | M |
| **Depends on** | S3-11 |

### New here: testing that bad things are refused

The brief says players must not be able to bypass the rules or touch each other's games. The only proof is a test for **every** refusal. These tests are your security net: if a refactor in Sprint 5 or 6 accidentally removes a check, CI goes red.

| Scenario | Expected |
| -------- | -------- |
| O moves first | `409 not_your_turn` |
| X moves twice | `409 not_your_turn` |
| Move on a taken cell | `409 cell_occupied` |
| `position` `-1` or `9`, or missing | `422` |
| Move before O joins | `409 game_not_in_progress` |
| Move after the game is finished | `409 game_not_in_progress` |
| Outsider moves, views, or lists moves | `404` |
| No token | `401` |

**Docs & tutorials:**

- [pytest — Parametrizing tests](https://docs.pytest.org/en/stable/how-to/parametrize.html) — one test, many invalid inputs
- [OWASP API1:2023 Broken Object Level Authorization](https://owasp.org/API-Security/editions/2023/en/0xa1-broken-object-level-authorization/) — what the outsider tests prove

### Your task

Write API tests for every row of the table above and assert that the board did not change after each refused move. Your deliverable is a complete rule violation test file.

### Instructions

1. Create `tests/test_rule_violations.py` using the `new_game` and `play` helpers.
2. Write one test per table row. For `422`, parametrize over `-1`, `9`, and a missing body.
3. After each refused move, fetch the game and assert the `board` and `current_turn` are unchanged.
4. Until S4-02 lands, assert only the status code. After S4-02, also assert the `code` field (come back and add it).
5. Check your work: `pytest tests/test_rule_violations.py -v` passes. Temporarily remove the turn check in `services/moves.py` and confirm tests fail; restore it.

### Stay in scope

- Leave concurrency stress tests out; the row lock is reviewed in code instead.

### Hints

- "Unchanged board" assertions catch the sneaky bug where a move is rejected **after** it was already written.

### Acceptance criteria

- [ ] Every scenario in the table has a passing test
- [ ] Refused moves leave the board and turn unchanged
- [ ] Outsider tests cover view, move, and move history
- [ ] Removing a rule check makes at least one test fail

### Suggested paths

`backend/tests/test_rule_violations.py`

### Commit

When this ticket is done, create a **new Git commit** for it. Do not mix unrelated tickets in the same commit. Put `S3-12` in the message, for example `S3-12: short summary`. Never commit `.env` or secrets.

---

## S3-13 — Sprint 3 demo notes

| Field          | Value |
| -------------- | ----- |
| **Type**       | docs |
| **Week**       | 2 |
| **Priority**   | Must |
| **Estimate**   | S |
| **Depends on** | S3-11, S3-12 |

### New here: demo notes as a checkpoint

A **demo note** is a short, repeatable script for showing the sprint's result: the steps, the expected status codes, and anything that surprised you. It proves the sprint is done, and next sprint's work starts from it. Sprint 4 turns these notes into the full Milestone 1 demo (S4-05), so write them so a classmate could follow them without you.

In `/docs`, the **Authorize** button stores a token for all requests. Switching user means logging in as the other user and authorizing again.

**Docs & tutorials:**

- [FastAPI — Interactive API docs](https://fastapi.tiangolo.com/tutorial/first-steps/#interactive-api-docs) — using `/docs`
- [FastAPI — OAuth2 with password and Bearer](https://fastapi.tiangolo.com/tutorial/security/simple-oauth2/) — how the Authorize button works

### Your task

Write the Sprint 3 demo notes for a full game played in `/docs`. Your deliverable is `docs/demos/sprint-03.md`.

### Instructions

1. Create `docs/demos/sprint-03.md` with **Prerequisites** (database up, `alembic upgrade head`, Uvicorn running) and the demo flow from "What success looks like".
2. For each step, write the request (method, path, body), the user it runs as, and the expected status code and `code` value.
3. Add a short **Notes** section: anything that behaved differently from `docs/design/api-contract.md`. Sprint 4 updates the API reference from this list.
4. Link the notes from the README under a **Demos** heading.
5. Check your work: follow the notes from a fresh database and every step behaves as written.

### Stay in scope

- Leave the Bruno collection to S4-04 and the API reference to S4-05.
- Do not add new endpoints while writing the demo.

### Hints

- Use three demo users (alice, bob, carol) with simple, made-up passwords that you use nowhere else.

### Acceptance criteria

- [ ] Every "What success looks like" step is in the notes with its expected status code
- [ ] Differences from the API contract are listed
- [ ] The README links to the notes

### Suggested paths

`docs/demos/sprint-03.md`, `README.md`

### Commit

When this ticket is done, create a **new Git commit** for it. Do not mix unrelated tickets in the same commit. Put `S3-13` in the message, for example `S3-13: short summary`. Never commit `.env` or secrets.

---

## Stretch tickets

Optional extras after Must/Should. Same ticket shape; skip them if you are out of time.

## S3-S1 — Open games list

| Field          | Value |
| -------------- | ----- |
| **Type**       | feature |
| **Week**       | — |
| **Priority**   | Stretch |
| **Estimate**   | S |
| **Depends on** | S3-07 |

### New here: filtering collections with query parameters

`GET /api/games?status=waiting` uses a **query parameter** to filter a collection. It lets players find an open game without sharing a code—a tiny step toward matchmaking.

**Docs & tutorials:**

- [FastAPI — Query parameters](https://fastapi.tiangolo.com/tutorial/query-params/) — optional filters
- [FastAPI — Query parameters and string validations](https://fastapi.tiangolo.com/tutorial/query-params-str-validations/) — limiting allowed values

### Your task

Implement `GET /api/games?status=waiting` returning up to 20 waiting games created by **other** users, newest first. Your deliverable is an open-games endpoint the home screen could use.

### Instructions

1. Add `list_waiting(db, exclude_user_id, limit)` to `repositories/game.py`.
2. Add `list_open_games(db, user)` to `services/games.py`; only `status=waiting` is supported (reject other values with `422` via a `Literal` type).
3. Add `GET ""` with the `status` query parameter to `api/games.py`, returning `list[GameRead]`.
4. Add tests: own games are excluded; in-progress games are excluded.
5. Check your work: create games as two users and list as a third.

### Stay in scope

- Do not list `in_progress` or `finished` games here—they are private to their players.

### Hints

- This endpoint must not weaken S3-07's access rule; it only returns games anyone could already view.

### Acceptance criteria

- [ ] Only other users' `waiting` games are returned
- [ ] Results are limited and newest first
- [ ] Private games never appear

### Suggested paths

`backend/app/repositories/game.py`, `backend/app/services/games.py`, `backend/app/api/games.py`, `backend/tests/test_games.py`

### Commit

When this ticket is done, create a **new Git commit** for it. Do not mix unrelated tickets in the same commit. Put `S3-S1` in the message, for example `S3-S1: short summary`. Never commit `.env` or secrets.

---

## S3-S2 — Forfeit game

| Field          | Value |
| -------------- | ----- |
| **Type**       | feature |
| **Week**       | — |
| **Priority**   | Stretch |
| **Estimate**   | M |
| **Depends on** | S3-09 |

### New here: extra state transitions

A **forfeit** ends an `in_progress` game early: the player who gives up loses, and the other player wins. It reuses the existing `result` values (`x_won` / `o_won`), so no schema change is needed—only a new transition from `in_progress` to `finished`.

**Docs & tutorials:**

- [FastAPI — Path operation configuration](https://fastapi.tiangolo.com/tutorial/path-operation-configuration/) — documenting a new action route
- [SQLAlchemy — `Select.with_for_update`](https://docs.sqlalchemy.org/en/20/core/selectable.html#sqlalchemy.sql.expression.Select.with_for_update) — lock before changing state

### Your task

Implement `POST /api/games/{code}/forfeit` that lets a player give up an `in_progress` game. Your deliverable is the forfeit action with tests.

### Instructions

1. Add `forfeit_game(db, code, user)` to `services/games.py`: lock the game, require the caller to be a player (`404` otherwise) and the game to be `in_progress` (`409 game_not_in_progress` otherwise).
2. Set `status = "finished"`, `result` to the **other** player's win, `winner_id`, and `finished_at`.
3. Add the route and tests: X forfeits → `o_won`; forfeiting a finished game → `409`; outsider → `404`.
4. Check your work: forfeit a game in Bruno; history shows a loss for the forfeiting player.

### Stay in scope

- Leave the Flutter "Give up" button out unless you have time after Sprint 4.

### Hints

- Reuse `can_view` and the lock helper; do not copy the access logic.

### Acceptance criteria

- [ ] Forfeit finishes the game with the opponent as winner
- [ ] Only players of an `in_progress` game can forfeit
- [ ] History and stats count forfeits as wins and losses

### Suggested paths

`backend/app/services/games.py`, `backend/app/api/games.py`, `backend/tests/test_games.py`

### Commit

When this ticket is done, create a **new Git commit** for it. Do not mix unrelated tickets in the same commit. Put `S3-S2` in the message, for example `S3-S2: short summary`. Never commit `.env` or secrets.

---

## Related

- Index: [../README.md](../README.md)
- Previous tickets: [sprint-02-tickets.md](sprint-02-tickets.md)
- Next tickets: [sprint-04-tickets.md](sprint-04-tickets.md) (Milestone 1 and app login)
