# Sprint 2 tickets — Database and accounts

Backlog for Sprint 2 ([index](../README.md)). Copy tickets into your issue tracker if you like; keep the IDs (`S2-01`, …) in branch and PR titles.

## Your task for Sprint 2

The cafe building stands and the lights are on. Before anyone can sit at a table, you need a **membership desk**: a place where people sign up, show their card, and get recognised when they come back. Sprint 2 builds that desk.

In Week 1 you connect FastAPI to PostgreSQL with **SQLAlchemy 2**, manage the schema with **Alembic** migrations, create the `users` table, set up a **test database** for pytest, and add **registration** with safely hashed passwords. In Week 2 you add **login** with **JWT access tokens**, a `get_current_user` dependency that protects endpoints, and `GET /api/auth/me`.

You also write the cafe's **rulebook**: `domain/rules.py`, a pure Python module that knows how Tic-Tac-Toe works—applying a move, finding a winner, detecting a draw—with no web or database code in it. It is easy to test on its own, and Sprint 3's game API calls it as its referee.

```text
POST /api/auth/register ─► api/auth.py ─► services/auth.py ─► repositories/user.py ─► users table
POST /api/auth/login    ─► api/auth.py ─► services/auth.py ─► core/security.py (verify hash, sign JWT)
GET  /api/auth/me       ─► api/deps.py get_current_user (decode JWT) ─► user

domain/rules.py  (pure functions, unit-tested; used by Sprint 3)
```

**Teaching rules:**

- Store only `password_hash`, never the password. Never log or return either.
- The JWT `sub` claim holds the user's `id` as a string. Nothing else secret goes into the token—tokens are signed, not encrypted.
- Login failures always say "Incorrect username or password", whether the username exists or not.
- `domain/rules.py` never imports FastAPI, SQLAlchemy, or anything from `app.models`.

### Prerequisites from Sprint 1

- `docker compose up -d db` starts a healthy PostgreSQL container with credentials from `.env`.
- `GET /health` works through `api` → `services` → `schemas`.
- `core/config.py` loads settings from the root `.env`; `.env.example` is committed.
- `pytest` runs in `backend/`.
- `docs/design/data-model.md` and `docs/design/api-contract.md` exist.

If those are missing, finish [Sprint 1 tickets](sprint-01-tickets.md) first.

### What success looks like

When you finish Sprint 2, you should be able to demo:

1. `alembic upgrade head` creates the `users` table in the local database.
2. In `/docs`, `POST /api/auth/register` creates a user; registering the same username again returns `409`.
3. The **Authorize** button in `/docs` logs you in; `GET /api/auth/me` then returns your `id` and `username`.
4. Calling `/api/auth/me` without a token, or with a broken one, returns `401`.
5. Inspecting the `users` table (with `psql`, or with DBeaver or pgAdmin from S2-12) shows a bcrypt hash, not the password.
6. `pytest` passes, including auth API tests and the game rules unit tests.

That demo unlocks Sprint 3 (game sessions API).

**Suggested demo flow:** `alembic upgrade head` → register in `/docs` → register again (409) → Authorize → `/api/auth/me` → open `users` in `psql` or DBeaver → `pytest -v`.

### New tools & technologies

| Tool / technology | Role in this sprint |
| ----------------- | ------------------- |
| **SQLAlchemy 2** | ORM: Python classes mapped to tables, sessions for queries |
| **psycopg 3** | PostgreSQL driver used by SQLAlchemy (`postgresql+psycopg://`) |
| **Alembic** | Versioned schema migrations |
| **pwdlib (bcrypt)** | Password hashing and verification |
| **PyJWT** | Creating and verifying JWT access tokens |
| **python-multipart** | Lets FastAPI read the login form |
| **FastAPI dependencies** | `Depends(get_db)`, `Depends(get_current_user)` |
| **pytest fixtures** | Test database, test client, helper users |
| **DBeaver or pgAdmin** | Look inside the database |

*(Carried forward: FastAPI, Pydantic, pydantic-settings, Docker Compose, pytest.)* See also the matching section in the [sprint index](../README.md).

### What you will learn

- Map a table to a Python class with SQLAlchemy 2's typed `Mapped[...]` style
- Create and apply migrations with Alembic instead of editing the database by hand
- Hash and verify passwords safely
- Issue and verify JWTs and protect endpoints with a dependency
- Isolate tests with a separate test database and dependency overrides
- Write pure functions and test them with parametrized pytest cases

### Backend layered architecture

```text
api/auth.py, api/deps.py  →  services/auth.py  →  repositories/user.py  →  models/user.py, db/session.py
core/security.py   (hashing + JWT helpers, used by services/auth.py)
services/errors.py (domain exceptions such as UsernameTakenError; api maps them to HTTP codes)
domain/rules.py    (pure game rules; no imports from app.*)
```

| Put this here | Not here |
| ------------- | -------- |
| `select(User).where(...)`, `session.add(...)` | `repositories/` |
| "Is the username taken? Hash the password, create the user" | `services/` |
| `HTTPException`, status codes, `Depends` | `api/` |
| Hash and token functions | `core/security.py` |
| Board logic | `domain/rules.py` |

Do not raise `HTTPException` in services—raise a domain exception from `services/errors.py` and translate it in the router. Do not write SQL in routers.

### Out of scope (intentionally later)

| Topic | When it arrives |
| ----- | --------------- |
| `games` and `moves` tables | Sprint 3 |
| Game endpoints and authorization rules for games | Sprint 3 |
| Login and register screens in Flutter | Sprint 4 |
| Refresh tokens, password reset, email | **Do not build** |
| Social login (Google, GitHub) | **Never Must** |
| Login rate limiting | Optional Sprint 7 security review (S7-06; noted as a risk) |

### Week-by-week map

| Week  | Focus | Ticket IDs | Checkpoint |
| ----- | ----- | ---------- | ---------- |
| **1** | Database access, migrations, users, test DB, registration | S2-01 … S2-06 | `POST /api/auth/register` works in `/docs` and in a test |
| **2** | Login, protected routes, auth tests, game rules, docs | S2-07 … S2-13 | Full demo: Authorize in `/docs` → `/api/auth/me`; all tests green |

### How the tickets fit together

```text
Week 1                                   Week 2
────────                                 ────────
S2-01 SQLAlchemy engine and session      S2-07 JWT login API
S2-02 Alembic setup                      S2-08 Current user dependency and me endpoint
S2-03 User model and first migration     S2-09 Auth API tests
S2-04 Test database fixtures             S2-10 Game rules module
S2-05 Password hashing                   S2-11 Game rules unit tests
S2-06 Registration API                   S2-12 Database inspection with DBeaver or pgAdmin
                                         S2-13 Auth docs and Sprint 2 demo
```

Do **Must** tickets first, then **Should** (S2-12), then **Stretch** if you have time.

**How to read each ticket:** **New here** explains the concept and lists **Docs & tutorials**. **Your task** states the deliverable. **Instructions** walk through the work. **Stay in scope** keeps later work out of this ticket. **Commit** means create a new Git commit when the ticket is done (ticket ID in the message).

### Ticket index

| ID | Title | Week | Priority | Estimate |
| -- | ----- | ---- | -------- | -------- |
| [S2-01](#s2-01--sqlalchemy-engine-and-session) | SQLAlchemy engine and session | 1 | Must | M |
| [S2-02](#s2-02--alembic-setup) | Alembic setup | 1 | Must | M |
| [S2-03](#s2-03--user-model-and-first-migration) | User model and first migration | 1 | Must | M |
| [S2-04](#s2-04--test-database-fixtures) | Test database fixtures | 1 | Must | M |
| [S2-05](#s2-05--password-hashing) | Password hashing | 1 | Must | S |
| [S2-06](#s2-06--registration-api) | Registration API | 1 | Must | M |
| [S2-07](#s2-07--jwt-login-api) | JWT login API | 2 | Must | M |
| [S2-08](#s2-08--current-user-dependency-and-me-endpoint) | Current user dependency and me endpoint | 2 | Must | M |
| [S2-09](#s2-09--auth-api-tests) | Auth API tests | 2 | Must | M |
| [S2-10](#s2-10--game-rules-module) | Game rules module | 2 | Must | M |
| [S2-11](#s2-11--game-rules-unit-tests) | Game rules unit tests | 2 | Must | S |
| [S2-12](#s2-12--database-inspection-with-dbeaver-or-pgadmin) | Database inspection with DBeaver or pgAdmin | 2 | Should | S |
| [S2-13](#s2-13--auth-docs-and-sprint-2-demo) | Auth docs and Sprint 2 demo | 2 | Must | S |
| [S2-S1](#s2-s1--readiness-check-with-database) | Readiness check with database | — | Stretch | S |
| [S2-S2](#s2-s2--demo-users-seed-script) | Demo users seed script | — | Stretch | S |

---

## S2-01 — SQLAlchemy engine and session

| Field          | Value |
| -------------- | ----- |
| **Type**       | feature |
| **Week**       | 1 |
| **Priority**   | Must |
| **Estimate**   | M |
| **Depends on** | Sprint 1 complete |

### New here: ORMs, engines, and sessions

An **ORM** (object-relational mapper) lets you work with database rows as Python objects. **SQLAlchemy 2** is the standard Python ORM. Three pieces matter:

| Piece | What it is | Lives in |
| ----- | ---------- | -------- |
| **Engine** | The connection pool to PostgreSQL, created once from `DATABASE_URL` | `db/session.py` |
| **Session** | A unit of work: you add and query objects, then `commit()` or `rollback()` | created per request |
| **Base** | The parent class of all models; holds the table metadata Alembic reads | `db/base.py` |

In FastAPI you hand out one session per request with a **dependency**: a generator that `yield`s a session and closes it afterwards. Routes receive it with `db: Session = Depends(get_db)` and pass it down to services and repositories.

The URL scheme tells SQLAlchemy which driver to use: `postgresql+psycopg://user:password@localhost:5432/tictactoe` uses **psycopg 3**.

**Docs & tutorials:**

- [SQLAlchemy 2 — ORM Quick Start](https://docs.sqlalchemy.org/en/20/orm/quickstart.html) — models, engine, session
- [SQLAlchemy — Engine configuration](https://docs.sqlalchemy.org/en/20/core/engines.html) — database URLs
- [SQLAlchemy — Session basics](https://docs.sqlalchemy.org/en/20/orm/session_basics.html) — commit, rollback, lifecycle
- [FastAPI — Dependencies with yield](https://fastapi.tiangolo.com/tutorial/dependencies/dependencies-with-yield/) — per-request resources

### Your task

Add `DATABASE_URL` to settings and create the engine, session factory, `Base`, and `get_db` dependency. Every model and repository from now on uses them. Your deliverable is a database layer the app can connect through.

### Instructions

1. Add `sqlalchemy` and `psycopg[binary]` to `backend/requirements.txt` and install them.
2. Add `database_url: str` to `Settings` in `core/config.py`. Make sure `.env.example` has `DATABASE_URL=postgresql+psycopg://tictactoe:tictactoe@localhost:5432/tictactoe`.
3. Create `app/db/__init__.py` and `app/db/base.py` with `class Base(DeclarativeBase): pass`.
4. Create `app/db/session.py` with `engine = create_engine(get_settings().database_url, pool_pre_ping=True)`, `SessionLocal = sessionmaker(bind=engine, autoflush=False, expire_on_commit=False)`, and a `get_db()` generator that yields a session and closes it in `finally`.
5. Check your work: with the database running, open a Python shell in `backend/` and run `from app.db.session import engine; engine.connect().close()`—no error. Stop the database and try again—you get a connection error.

### Stay in scope

- Leave Alembic for S2-02 and the first model for S2-03.
- Leave the test database for S2-04.
- Do not call `Base.metadata.create_all()` in the app; Alembic owns the schema.

### Hints

- `pool_pre_ping=True` drops dead connections automatically—useful with Neon in Sprint 6.

### Acceptance criteria

- [ ] `DATABASE_URL` is read from settings, not hard-coded
- [ ] `db/base.py` defines `Base`; `db/session.py` defines `engine`, `SessionLocal`, and `get_db`
- [ ] `get_db` always closes the session
- [ ] The app still starts and `/health` still works

### Suggested paths

`backend/app/db/base.py`, `backend/app/db/session.py`, `backend/app/core/config.py`, `backend/requirements.txt`, `.env.example`

### Commit

When this ticket is done, create a **new Git commit** for it. Do not mix unrelated tickets in the same commit. Put `S2-01` in the message, for example `S2-01: short summary`. Never commit `.env` or secrets.

---

## S2-02 — Alembic setup

| Field          | Value |
| -------------- | ----- |
| **Type**       | chore |
| **Week**       | 1 |
| **Priority**   | Must |
| **Estimate**   | M |
| **Depends on** | S2-01 |

### New here: database migrations

A **migration** is a small, versioned script that changes the database schema: create a table, add a column, add an index. **Alembic** keeps these scripts in `alembic/versions/` and records in the database which one ran last (`alembic_version` table). Everyone runs `alembic upgrade head` to reach the same schema—on your laptop, in CI, and on Neon in Sprint 6.

**Autogenerate** compares your SQLAlchemy models with the database and drafts a migration for you. It is a draft: always read it before applying it.

| Command | Effect |
| ------- | ------ |
| `alembic revision --autogenerate -m "..."` | Draft a new migration from model changes |
| `alembic upgrade head` | Apply all pending migrations |
| `alembic downgrade -1` | Undo the last migration |
| `alembic current` | Show the current version |

**Docs & tutorials:**

- [Alembic tutorial](https://alembic.sqlalchemy.org/en/latest/tutorial.html) — init, revision, upgrade
- [Alembic autogenerate](https://alembic.sqlalchemy.org/en/latest/autogenerate.html) — what it detects and what it misses

### Your task

Initialize Alembic in `backend/`, make it read the database URL from your settings, and point it at `Base.metadata`. Your deliverable is a working `alembic upgrade head` (with no migrations yet).

### Instructions

1. Add `alembic` to `requirements.txt`, install it, and run `alembic init alembic` in `backend/`.
2. In `alembic/env.py`, set the URL from settings: `config.set_main_option("sqlalchemy.url", get_settings().database_url)`. Leave the `sqlalchemy.url` line in `alembic.ini` empty so no password is committed.
3. In `alembic/env.py`, set `target_metadata = Base.metadata`. Add a comment-free import of `app.models` so models are registered (you create the package in S2-03; create an empty `app/models/__init__.py` now).
4. Check your work: run `alembic upgrade head` and `alembic current`. No error; the `alembic_version` table now exists in the database.

### Stay in scope

- Leave the first real migration for S2-03.
- Do not put the database password in `alembic.ini`.

### Hints

- Always run Alembic from `backend/` so it finds `alembic.ini` and `app/`.

### Acceptance criteria

- [ ] `alembic/` and `alembic.ini` are committed without any credentials
- [ ] `env.py` takes the URL from `Settings` and uses `Base.metadata`
- [ ] `alembic upgrade head` runs without errors

### Suggested paths

`backend/alembic.ini`, `backend/alembic/env.py`, `backend/app/models/__init__.py`, `backend/requirements.txt`

### Commit

When this ticket is done, create a **new Git commit** for it. Do not mix unrelated tickets in the same commit. Put `S2-02` in the message, for example `S2-02: short summary`. Never commit `.env` or secrets.

---

## S2-03 — User model and first migration

| Field          | Value |
| -------------- | ----- |
| **Type**       | feature |
| **Week**       | 1 |
| **Priority**   | Must |
| **Estimate**   | M |
| **Depends on** | S2-02 |

### New here: typed SQLAlchemy models

SQLAlchemy 2 models use **type annotations** to declare columns. `Mapped[str]` is a required column; `Mapped[str | None]` is nullable. `mapped_column(...)` adds details such as length, uniqueness, and defaults.

```python
class User(Base):
    __tablename__ = "users"
    id: Mapped[int] = mapped_column(primary_key=True)
    username: Mapped[str] = mapped_column(String(20), unique=True, index=True)
```

Let the **database** set timestamps with `server_default=func.now()`, so every row gets a time even if a script inserts it outside the app.

**Docs & tutorials:**

- [SQLAlchemy — Declaring mapped classes](https://docs.sqlalchemy.org/en/20/orm/declarative_tables.html) — `Mapped` and `mapped_column`
- [Alembic autogenerate](https://alembic.sqlalchemy.org/en/latest/autogenerate.html) — generating the migration

### Your task

Create the `User` model matching `docs/design/data-model.md` and generate and apply its migration. Registration and login depend on this table. Your deliverable is a `users` table created by Alembic.

### Instructions

1. Create `app/models/user.py` with `User`: `id` (int primary key), `username` (`String(20)`, unique, indexed, not null), `password_hash` (`String(255)`, not null), `created_at` (`DateTime(timezone=True)`, `server_default=func.now()`).
2. Import `User` in `app/models/__init__.py` so Alembic sees it.
3. Run `alembic revision --autogenerate -m "create users table"`.
4. Open the new file in `alembic/versions/`. Check that it creates `users` with the unique index on `username`, and that `downgrade()` drops it.
5. Run `alembic upgrade head`.
6. Check your work: `docker compose exec db psql -U tictactoe -d tictactoe -c "\d users"` shows the four columns and the unique index. Run `alembic downgrade -1` and `alembic upgrade head` again; both succeed.

### Stay in scope

- Leave `games` and `moves` for S3-01.
- Do not add an `email`, `is_admin`, or profile columns; they are not in the data model.

### Hints

- If autogenerate produces an empty migration, the model was not imported before `target_metadata` was read—check `app/models/__init__.py`.

### Acceptance criteria

- [ ] `models/user.py` matches the data model document
- [ ] One migration creates `users`; its `downgrade()` drops it
- [ ] `username` is unique at the database level
- [ ] `alembic upgrade head` works on an empty database

### Suggested paths

`backend/app/models/user.py`, `backend/app/models/__init__.py`, `backend/alembic/versions/`

### Commit

When this ticket is done, create a **new Git commit** for it. Do not mix unrelated tickets in the same commit. Put `S2-03` in the message, for example `S2-03: short summary`. Never commit `.env` or secrets.

---

## S2-04 — Test database fixtures

| Field          | Value |
| -------------- | ----- |
| **Type**       | test |
| **Week**       | 1 |
| **Priority**   | Must |
| **Estimate**   | M |
| **Depends on** | S2-03 |

### New here: fixtures and dependency overrides

Tests must never touch your development data. You use a separate **test database** (`tictactoe_test`) in the same PostgreSQL container. A **pytest fixture** is a function that prepares something a test needs and cleans it up afterwards; tests receive it by naming it as a parameter.

FastAPI lets tests swap a dependency: `app.dependency_overrides[get_db] = override` makes every route use the test session instead of the real one.

```text
conftest.py
  engine fixture (session scope)  → create all tables once, drop at the end
  db fixture (function scope)     → fresh session; tables emptied after each test
  client fixture                  → TestClient with get_db overridden
```

For tests it is fine to build tables with `Base.metadata.create_all()`. Migrations are checked separately in CI (S4-03) with `alembic upgrade head`.

**Docs & tutorials:**

- [pytest — How to use fixtures](https://docs.pytest.org/en/stable/how-to/fixtures.html) — scope, yield, conftest
- [FastAPI — Testing dependencies with overrides](https://fastapi.tiangolo.com/advanced/testing-dependencies/) — `dependency_overrides`

### Your task

Create the test database and a `conftest.py` with `db` and `client` fixtures that give each test a clean database. Every backend test from now on uses them. Your deliverable is an isolated, repeatable test setup.

### Instructions

1. Create the test database once: `docker compose exec db createdb -U tictactoe tictactoe_test`. Write this command in the README Troubleshooting or Setup section.
2. Add `test_database_url: str` to `Settings` and `TEST_DATABASE_URL=postgresql+psycopg://tictactoe:tictactoe@localhost:5432/tictactoe_test` to `.env.example`.
3. Create `backend/tests/conftest.py` with a session-scoped `engine` fixture that creates all tables from `Base.metadata` on the test URL and drops them at the end.
4. Add a function-scoped `db` fixture that yields a session and afterwards deletes all rows from every table (loop over `reversed(Base.metadata.sorted_tables)`).
5. Add a `client` fixture that sets `app.dependency_overrides[get_db]` to yield the test session, yields a `TestClient(app)`, and clears the overrides afterwards.
6. Check your work: write a temporary test that inserts a `User` through `db`, and a second one that asserts the `users` table is empty. Both pass, in any order. Keep or delete the temporary tests.

### Stay in scope

- Leave auth helper fixtures (registered user, auth headers) for S2-09.
- Leave CI configuration for S4-03.

### Hints

- If a test hangs, a session was left open; make sure every fixture closes what it opens.
- Keep `test_health.py` working—it does not need the database.

### Acceptance criteria

- [ ] Tests use `TEST_DATABASE_URL`, never `DATABASE_URL`
- [ ] Each test starts with empty tables
- [ ] `client` routes use the test session through `dependency_overrides`
- [ ] `pytest` passes and your development data is untouched

### Suggested paths

`backend/tests/conftest.py`, `backend/app/core/config.py`, `.env.example`, `README.md`

### Commit

When this ticket is done, create a **new Git commit** for it. Do not mix unrelated tickets in the same commit. Put `S2-04` in the message, for example `S2-04: short summary`. Never commit `.env` or secrets.

---

## S2-05 — Password hashing

| Field          | Value |
| -------------- | ----- |
| **Type**       | feature |
| **Week**       | 1 |
| **Priority**   | Must |
| **Estimate**   | S |
| **Depends on** | S2-01 |

### New here: password hashes

A **hash** is a one-way scramble: you can check whether a password matches a hash, but you cannot turn the hash back into the password. If your database leaks, attackers get hashes, not passwords. **bcrypt** is a slow-on-purpose hash with a built-in random **salt**, so the same password gives a different hash each time and guessing is expensive.

You use **pwdlib** with its bcrypt hasher. (Older tutorials use `passlib`, which is no longer maintained.)

| Function | Input | Output |
| -------- | ----- | ------ |
| `hash_password(plain)` | `"secret123"` | `"$2b$12$..."` |
| `verify_password(plain, hashed)` | password + stored hash | `True` / `False` |

**Docs & tutorials:**

- [pwdlib documentation](https://frankie567.github.io/pwdlib/) — `PasswordHash` and hashers
- [OWASP Password Storage Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Password_Storage_Cheat_Sheet.html) — why slow hashes and salts

### Your task

Add `hash_password` and `verify_password` to `core/security.py` with a unit test. Registration (S2-06) and login (S2-07) use them. Your deliverable is a tested hashing helper.

### Instructions

1. Add `pwdlib[bcrypt]` to `requirements.txt` and install it.
2. Create `app/core/security.py` with a module-level `password_hash = PasswordHash((BcryptHasher(),))`, `def hash_password(plain: str) -> str`, and `def verify_password(plain: str, hashed: str) -> bool`.
3. Create `tests/test_security.py` with tests: a hash is not equal to the plain password; `verify_password` returns `True` for the right password and `False` for a wrong one; hashing the same password twice gives two different hashes.
4. Check your work: `pytest tests/test_security.py -v` passes.

### Stay in scope

- Leave JWT functions for S2-07 (same file).
- Do not add password strength rules beyond the length check in S2-06.

### Hints

- bcrypt only uses the first 72 bytes of a password. Limit passwords to 72 characters in the schema (S2-06).

### Acceptance criteria

- [ ] `core/security.py` exposes `hash_password` and `verify_password`
- [ ] Hashes use bcrypt via pwdlib
- [ ] Unit tests cover match, mismatch, and salting

### Suggested paths

`backend/app/core/security.py`, `backend/tests/test_security.py`, `backend/requirements.txt`

### Commit

When this ticket is done, create a **new Git commit** for it. Do not mix unrelated tickets in the same commit. Put `S2-05` in the message, for example `S2-05: short summary`. Never commit `.env` or secrets.

---

## S2-06 — Registration API

| Field          | Value |
| -------------- | ----- |
| **Type**       | feature |
| **Week**       | 1 |
| **Priority**   | Must |
| **Estimate**   | M |
| **Depends on** | S2-03, S2-04, S2-05 |

### New here: request validation and domain errors

**Pydantic** validates request bodies before your code runs. With `Field(min_length=3, max_length=20, pattern=...)`, a bad username is rejected with `422` automatically. Use separate schemas for input (`RegisterRequest`, with the password) and output (`UserRead`, **without** any password field).

Services should not know about HTTP. When the username is taken, the service raises a **domain exception** (`UsernameTakenError`) from `services/errors.py`; the router catches it and returns `409 Conflict`. Sprint 3 adds game errors to the same file.

```text
api/auth.py  register()  → services/auth.py register_user()  → repositories/user.py get_by_username(), create()
             catches UsernameTakenError → 409
```

**Docs & tutorials:**

- [FastAPI — Request body](https://fastapi.tiangolo.com/tutorial/body/) — Pydantic models as input
- [Pydantic — Fields](https://docs.pydantic.dev/latest/concepts/fields/) — length and pattern constraints
- [FastAPI — Handling errors](https://fastapi.tiangolo.com/tutorial/handling-errors/) — `HTTPException`

### Your task

Implement `POST /api/auth/register` that validates input, hashes the password, stores the user, and returns `201` with `UserRead`. Your deliverable is a layered registration endpoint with its own test.

### Instructions

1. Create `app/schemas/auth.py` with `RegisterRequest`: `username` (3–20 chars, pattern `^[A-Za-z0-9_]+$`) and `password` (8–72 chars). Create `app/schemas/user.py` with `UserRead` (`id`, `username`, `created_at`, `model_config = ConfigDict(from_attributes=True)`).
2. Create `app/repositories/user.py` with `get_by_username(db, username)`, `get_by_id(db, user_id)`, and `create(db, username, password_hash)`. Repositories only query and add; the service commits.
3. Create `app/services/errors.py` with a base `DomainError(Exception)` and `UsernameTakenError(DomainError)`.
4. Create `app/services/auth.py` with `register_user(db, data) -> User`: raise `UsernameTakenError` if the name exists, otherwise hash the password, create the user, `db.commit()`, and return it.
5. Create `app/api/auth.py` with `router = APIRouter(prefix="/api/auth", tags=["auth"])` and `POST /register` (`status_code=201`, `response_model=UserRead`). Catch `UsernameTakenError` and raise `HTTPException(409, "Username already taken")`. Register the router in `main.py`.
6. Add `tests/test_auth.py` with `test_register_creates_user` (201, no password in the body) and `test_register_duplicate_returns_409`.
7. Check your work: register in `/docs`, then register the same name again and get `409`. `pytest` passes.

### Stay in scope

- Leave login and tokens for S2-07 and `/me` for S2-08.
- Do not return the hash or the password anywhere.

### Hints

- Two requests at the same moment could both pass the "exists?" check; the unique index from S2-03 is the real guarantee. Catching `IntegrityError` in the service and raising `UsernameTakenError` is a good extra.

### Acceptance criteria

- [ ] `POST /api/auth/register` returns `201` and `UserRead` without password fields
- [ ] Duplicate usernames return `409`; invalid usernames or short passwords return `422`
- [ ] The stored password is a bcrypt hash
- [ ] Code follows `api` → `services` → `repositories`; no `HTTPException` in services

### Suggested paths

`backend/app/api/auth.py`, `backend/app/services/auth.py`, `backend/app/services/errors.py`, `backend/app/repositories/user.py`, `backend/app/schemas/auth.py`, `backend/app/schemas/user.py`, `backend/tests/test_auth.py`

### Commit

When this ticket is done, create a **new Git commit** for it. Do not mix unrelated tickets in the same commit. Put `S2-06` in the message, for example `S2-06: short summary`. Never commit `.env` or secrets.

---

## S2-07 — JWT login API

| Field          | Value |
| -------------- | ----- |
| **Type**       | feature |
| **Week**       | 2 |
| **Priority**   | Must |
| **Estimate**   | M |
| **Depends on** | S2-06 |

### New here: JSON Web Tokens

A **JWT** is a signed string with three parts: header, payload, signature. The payload holds **claims**, such as `sub` (subject = user id) and `exp` (expiry time). The server signs it with `JWT_SECRET`; anyone can **read** the payload, but nobody can **change** it without breaking the signature. That is why you never put secrets in a token.

After login, the client sends `Authorization: Bearer <token>` on every request. The server checks the signature and expiry—no session table needed.

FastAPI's **OAuth2 password flow** expects login data as a **form** (`username`, `password`), not JSON. Using it makes the **Authorize** button in `/docs` work for free.

| Setting | Example | Meaning |
| ------- | ------- | ------- |
| `JWT_SECRET` | long random string | Signing key; different in every environment |
| `JWT_ALGORITHM` | `HS256` | Signature algorithm |
| `ACCESS_TOKEN_EXPIRE_MINUTES` | `60` | Token lifetime |

**Docs & tutorials:**

- [FastAPI — OAuth2 with password and JWT](https://fastapi.tiangolo.com/tutorial/security/oauth2-jwt/) — the full pattern
- [PyJWT usage examples](https://pyjwt.readthedocs.io/en/stable/usage.html) — `encode`, `decode`, `exp`
- [Introduction to JWT](https://jwt.io/introduction) — structure and claims

### Your task

Implement `POST /api/auth/login` that checks the password and returns a signed access token. Your deliverable is a working login that `/docs` can use to authorize.

### Instructions

1. Add `pyjwt` and `python-multipart` to `requirements.txt`. Add `jwt_secret`, `jwt_algorithm = "HS256"`, and `access_token_expire_minutes = 60` to `Settings`, and the three variables to `.env.example` (with a placeholder secret).
2. Generate a local secret: `python -c "import secrets; print(secrets.token_urlsafe(32))"` and put it in your `.env`.
3. In `core/security.py`, add `create_access_token(user_id: int) -> str` (claims `sub=str(user_id)`, `exp=now + expiry`) and `decode_access_token(token: str) -> int` that raises on an invalid or expired token.
4. Add `TokenResponse` (`access_token`, `token_type = "bearer"`) to `schemas/auth.py`, and `InvalidCredentialsError` to `services/errors.py`.
5. In `services/auth.py`, add `authenticate(db, username, password) -> str` that returns a token or raises `InvalidCredentialsError` for an unknown user **or** a wrong password.
6. In `api/auth.py`, add `POST /login` taking `form: OAuth2PasswordRequestForm = Depends()`. Map `InvalidCredentialsError` to `401` with detail "Incorrect username or password" and header `WWW-Authenticate: Bearer`.
7. Check your work: log in through `/docs`, copy the token, and paste it into [jwt.io](https://jwt.io) to see `sub` and `exp` (never paste production tokens there).

### Stay in scope

- Leave the `get_current_user` dependency and `/me` for S2-08.
- Do not add refresh tokens or logout endpoints; logging out is the client forgetting its token (S4-09).

### Hints

- Use timezone-aware times: `datetime.now(timezone.utc)`.

### Acceptance criteria

- [ ] `POST /api/auth/login` returns `{"access_token": ..., "token_type": "bearer"}` for valid credentials
- [ ] Wrong password and unknown user both return the same `401` message
- [ ] The secret, algorithm, and lifetime come from settings
- [ ] The token payload contains only `sub` and `exp`

### Suggested paths

`backend/app/core/security.py`, `backend/app/services/auth.py`, `backend/app/services/errors.py`, `backend/app/api/auth.py`, `backend/app/schemas/auth.py`, `backend/app/core/config.py`, `.env.example`

### Commit

When this ticket is done, create a **new Git commit** for it. Do not mix unrelated tickets in the same commit. Put `S2-07` in the message, for example `S2-07: short summary`. Never commit `.env` or secrets.

---

## S2-08 — Current user dependency and me endpoint

| Field          | Value |
| -------------- | ----- |
| **Type**       | feature |
| **Week**       | 2 |
| **Priority**   | Must |
| **Estimate**   | M |
| **Depends on** | S2-07 |

### New here: protecting routes with a dependency

A **dependency** is a function FastAPI runs before your route. `get_current_user` reads the `Authorization` header (through `OAuth2PasswordBearer`), decodes the token, loads the user, and either returns the `User` or stops the request with `401`. Any route that adds `current_user: User = Depends(get_current_user)` is now protected.

This is the gatekeeper for all of Sprint 3: every game endpoint uses it, and the game rules compare `current_user.id` with the players in the game.

**Docs & tutorials:**

- [FastAPI — Get current user](https://fastapi.tiangolo.com/tutorial/security/get-current-user/) — the dependency pattern
- [FastAPI — Dependencies](https://fastapi.tiangolo.com/tutorial/dependencies/) — how `Depends` works

### Your task

Create `get_current_user` in `api/deps.py` and the protected `GET /api/auth/me`. Your deliverable is a reusable auth dependency and an endpoint that returns the logged-in user.

### Instructions

1. In `services/auth.py`, add `get_user_from_token(db, token) -> User` that decodes the token, loads the user by id, and raises `InvalidCredentialsError` if anything fails (bad signature, expired, user deleted).
2. Create `app/api/deps.py` with `oauth2_scheme = OAuth2PasswordBearer(tokenUrl="/api/auth/login")` and `get_current_user(token = Depends(oauth2_scheme), db = Depends(get_db)) -> User`. Map `InvalidCredentialsError` to `401` with `WWW-Authenticate: Bearer`.
3. In `api/auth.py`, add `GET /me` with `response_model=UserRead` that returns `current_user`.
4. Check your work: in `/docs`, `/api/auth/me` returns `401` before you click **Authorize**, and your user after. A token with one character changed returns `401`.

### Stay in scope

- Leave game authorization (participant checks) for Sprint 3.
- Do not decode JWTs inside routes; always use the dependency.

### Hints

- Set a short `ACCESS_TOKEN_EXPIRE_MINUTES` (like `1`) temporarily to see expiry in action, then set it back.

### Acceptance criteria

- [ ] `api/deps.py` provides `get_current_user`
- [ ] `GET /api/auth/me` returns the current user for a valid token
- [ ] Missing, malformed, tampered, and expired tokens return `401`
- [ ] Token decoding lives in `core/security.py`, user loading in services and repositories

### Suggested paths

`backend/app/api/deps.py`, `backend/app/api/auth.py`, `backend/app/services/auth.py`

### Commit

When this ticket is done, create a **new Git commit** for it. Do not mix unrelated tickets in the same commit. Put `S2-08` in the message, for example `S2-08: short summary`. Never commit `.env` or secrets.

---

## S2-09 — Auth API tests

| Field          | Value |
| -------------- | ----- |
| **Type**       | test |
| **Week**       | 2 |
| **Priority**   | Must |
| **Estimate**   | M |
| **Depends on** | S2-08 |

### New here: testing auth flows and helper fixtures

API tests call endpoints the way a client would and assert on status codes and bodies. For auth you test both the **happy path** (register → login → me) and the **unhappy paths** (wrong password, no token, bad token). Unhappy paths are where security bugs hide.

Helper fixtures keep later tests short. Sprint 3 needs two logged-in players in almost every test, so build that helper now:

```python
def test_me(client, auth_headers):
    headers = auth_headers("alice")
    assert client.get("/api/auth/me", headers=headers).status_code == 200
```

**Docs & tutorials:**

- [FastAPI — Testing](https://fastapi.tiangolo.com/tutorial/testing/) — sending forms and headers
- [pytest — Factories as fixtures](https://docs.pytest.org/en/stable/how-to/fixtures.html#factories-as-fixtures) — fixtures that return a function

### Your task

Add an `auth_headers` factory fixture and tests for login and `/me`. Sprint 3's game tests reuse the fixture. Your deliverable is a complete auth test suite.

### Instructions

1. In `tests/conftest.py`, add `auth_headers` that returns a function: given a username, it registers the user (password `password123`), logs in with `data={"username": ..., "password": ...}`, and returns `{"Authorization": f"Bearer {token}"}`.
2. In `tests/test_auth.py`, add tests: login success returns a token; wrong password returns `401`; unknown user returns `401` with the same message; `/me` with headers returns the user; `/me` without headers returns `401`; `/me` with a garbage token returns `401`.
3. Add one test that the register response has no `password` or `password_hash` key.
4. Check your work: `pytest -v` shows all auth tests passing.

### Stay in scope

- Leave game tests for S3-11 and S3-12.

### Hints

- Login uses `data=` (form), not `json=`. Using `json=` gives `422`.

### Acceptance criteria

- [ ] `auth_headers` fixture exists and is used by the `/me` tests
- [ ] Happy path and at least four unhappy paths are tested
- [ ] No test depends on another test's data

### Suggested paths

`backend/tests/conftest.py`, `backend/tests/test_auth.py`

### Commit

When this ticket is done, create a **new Git commit** for it. Do not mix unrelated tickets in the same commit. Put `S2-09` in the message, for example `S2-09: short summary`. Never commit `.env` or secrets.

---

## S2-10 — Game rules module

| Field          | Value |
| -------------- | ----- |
| **Type**       | feature |
| **Week**       | 2 |
| **Priority**   | Must |
| **Estimate**   | M |
| **Depends on** | Sprint 1 complete |

### New here: pure functions and domain logic

A **pure function** only uses its inputs and returns a value—no database, no HTTP, no global state. Given the same board, it always gives the same answer. That makes the game rules trivial to test and safe to reuse anywhere.

The rules work on the 9-character board from `docs/design/data-model.md` (`.` is empty, positions 0–8):

```text
 0 | 1 | 2
---+---+---
 3 | 4 | 5        "XOX.O...." → X at 0 and 2, O at 1 and 4
---+---+---
 6 | 7 | 8
```

There are eight winning lines: three rows, three columns, two diagonals. A draw is a full board with no winner.

**Docs & tutorials:**

- [Python tutorial — Defining functions](https://docs.python.org/3/tutorial/controlflow.html#defining-functions) — functions and type hints
- [Python — Built-in exceptions](https://docs.python.org/3/library/exceptions.html) — subclassing `ValueError`

### Your task

Write `app/domain/rules.py` with functions to create a board, apply a move, find the winner, and compute the outcome. Sprint 3's move service calls these as its referee. Your deliverable is a pure rules module.

### Instructions

1. Create `app/domain/__init__.py` and `app/domain/rules.py` with constants `EMPTY = "."`, `SYMBOLS = ("X", "O")`, and `WIN_LINES` (the eight index triples).
2. Add `InvalidMoveError(ValueError)`.
3. Add `empty_board() -> str` returning nine `.` characters, and `other_symbol(symbol: str) -> str`.
4. Add `apply_move(board: str, position: int, symbol: str) -> str` that raises `InvalidMoveError` if the position is outside 0–8, the cell is not empty, or the symbol is not `X`/`O`, and otherwise returns the **new** board string.
5. Add `winner(board: str) -> str | None` and `outcome(board: str) -> str | None` returning `"x_won"`, `"o_won"`, `"draw"`, or `None` while the game continues.
6. Check your work: in a Python shell, `outcome(apply_move("XX.OO....", 2, "X"))` returns `"x_won"`.

### Stay in scope

- Leave turn order and "is this user a player?" checks for the service in S3-08; this module knows symbols, not users.
- Leave tests to S2-11.
- Do not import anything from `app.models`, `app.db`, `sqlalchemy`, or `fastapi`.

### Hints

- Strings are immutable: build the new board with `board[:position] + symbol + board[position + 1:]`.

### Acceptance criteria

- [ ] `domain/rules.py` contains `empty_board`, `other_symbol`, `apply_move`, `winner`, `outcome`, and `InvalidMoveError`
- [ ] `apply_move` never changes its input and rejects out-of-range, occupied, or bad-symbol moves
- [ ] The module has no imports from FastAPI, SQLAlchemy, or `app.*`

### Suggested paths

`backend/app/domain/__init__.py`, `backend/app/domain/rules.py`

### Commit

When this ticket is done, create a **new Git commit** for it. Do not mix unrelated tickets in the same commit. Put `S2-10` in the message, for example `S2-10: short summary`. Never commit `.env` or secrets.

---

## S2-11 — Game rules unit tests

| Field          | Value |
| -------------- | ----- |
| **Type**       | test |
| **Week**       | 2 |
| **Priority**   | Must |
| **Estimate**   | S |
| **Depends on** | S2-10 |

### New here: parametrized tests

`@pytest.mark.parametrize` runs one test function with many inputs. It fits rules perfectly: one test for "every winning line is detected", fed with all eight lines; one for "these boards are draws"; one for "these moves are invalid". If a case fails, pytest shows exactly which input broke.

```python
@pytest.mark.parametrize("line", WIN_LINES)
def test_each_line_wins_for_x(line): ...
```

**Docs & tutorials:**

- [pytest — Parametrizing tests](https://docs.pytest.org/en/stable/how-to/parametrize.html) — `parametrize` and ids
- [pytest — Assertions about expected exceptions](https://docs.pytest.org/en/stable/how-to/assert.html#assertions-about-expected-exceptions) — `pytest.raises`

### Your task

Cover `domain/rules.py` with parametrized unit tests. These tests need no database and run in milliseconds. Your deliverable is a thorough rules test file.

### Instructions

1. Create `tests/test_rules.py`.
2. Test every winning line for both `X` and `O` using `parametrize` over `WIN_LINES`.
3. Test at least two full-board draws return `"draw"` and an in-progress board returns `None`.
4. Test `apply_move` raises `InvalidMoveError` for position `-1`, position `9`, an occupied cell, and symbol `"Z"`.
5. Test `apply_move` returns a new string and leaves the original unchanged.
6. Check your work: `pytest tests/test_rules.py -v` passes and runs without the database (stop the container to confirm).

### Stay in scope

- Leave API-level rule tests (turn order, finished games) for S3-12.

### Hints

- Build test boards from strings like `"XXXOO...."` so each case is readable on one line.

### Acceptance criteria

- [ ] All eight lines are tested for both symbols
- [ ] Draw, in-progress, and all invalid-move cases are tested
- [ ] The tests pass with the database stopped

### Suggested paths

`backend/tests/test_rules.py`

### Commit

When this ticket is done, create a **new Git commit** for it. Do not mix unrelated tickets in the same commit. Put `S2-11` in the message, for example `S2-11: short summary`. Never commit `.env` or secrets.

---

## S2-12 — Database inspection with DBeaver or pgAdmin

| Field          | Value |
| -------------- | ----- |
| **Type**       | docs |
| **Week**       | 2 |
| **Priority**   | Should |
| **Estimate**   | S |
| **Depends on** | S2-06 |

### New here: graphical database clients

A **database client** such as DBeaver or pgAdmin connects to PostgreSQL and lets you browse tables, run SQL, and see exactly what your code wrote. It is the fastest way to debug "did the row really get saved?" and to show your teacher that passwords are hashed.

Connect with the same values as in `.env`: host `localhost`, port `5432`, database `tictactoe`, your user and password.

**Docs & tutorials:**

- [DBeaver documentation](https://dbeaver.com/docs/dbeaver/) — creating a connection
- [pgAdmin documentation](https://www.pgadmin.org/docs/) — registering a server

### Your task

Connect a database client to the local PostgreSQL and write a short how-to. Your deliverable is `docs/database-access.md` plus a screenshot of the `users` table with hashed passwords.

### Instructions

1. Install DBeaver Community or pgAdmin.
2. Create a connection to `localhost:5432`, database `tictactoe`, with the credentials from your `.env`.
3. Open the `users` table and the `alembic_version` table.
4. Write `docs/database-access.md` with the connection steps, a screenshot (without visible passwords), and three useful SQL queries (for example `SELECT id, username, created_at FROM users ORDER BY id;`).
5. Check your work: a classmate can connect by following your doc.

### Stay in scope

- Do not change data by hand in the client; use the API or migrations.

### Hints

- Close idle client connections before `docker compose down -v`, or the client will show errors.

### Acceptance criteria

- [ ] `docs/database-access.md` explains how to connect
- [ ] The screenshot shows bcrypt hashes in `password_hash`
- [ ] No real passwords appear in the doc or screenshot

### Suggested paths

`docs/database-access.md`, `docs/images/`

### Commit

When this ticket is done, create a **new Git commit** for it. Do not mix unrelated tickets in the same commit. Put `S2-12` in the message, for example `S2-12: short summary`. Never commit `.env` or secrets.

---

## S2-13 — Auth docs and Sprint 2 demo

| Field          | Value |
| -------------- | ----- |
| **Type**       | docs |
| **Week**       | 2 |
| **Priority**   | Must |
| **Estimate**   | S |
| **Depends on** | S2-09, S2-11 |

### New here: keeping the runbook honest

Every time startup steps change, the README must change too. This sprint added migrations, a test database, and a JWT secret—three things a fresh clone will trip over if they are not documented. A short **demo write-up** also proves the sprint is done: it lists exactly what to run and what to expect.

**Docs & tutorials:**

- [FastAPI — Security intro](https://fastapi.tiangolo.com/tutorial/security/) — vocabulary for explaining your auth design
- [About READMEs (GitHub)](https://docs.github.com/en/repositories/managing-your-repositorys-settings-and-features/customizing-your-repository/about-readmes) — keeping docs useful

### Your task

Update the README for Sprint 2 and write the Sprint 2 demo notes. Your deliverable is a runbook that works from a fresh clone, plus `docs/demos/sprint-02.md`.

### Instructions

1. In the README backend section, add `alembic upgrade head` after `pip install`, the test database `createdb` command, and how to generate `JWT_SECRET`.
2. Add a short **Authentication** section: register and login endpoints, the `Bearer` header, token lifetime, and how to use **Authorize** in `/docs`.
3. Create `docs/demos/sprint-02.md` with the demo flow from "What success looks like" as numbered steps with expected results.
4. Check your work: delete your local database volume (`docker compose down -v`), follow the README from the top, and run the demo. Everything works.

### Stay in scope

- Leave the API reference for games to S4-05.

### Hints

- Run the demo exactly as written; fix the doc whenever you had to do something it does not say.

### Acceptance criteria

- [ ] README includes migrations, test database setup, and `JWT_SECRET` generation
- [ ] README explains how to authenticate in `/docs`
- [ ] `docs/demos/sprint-02.md` lets a classmate run the full demo

### Suggested paths

`README.md`, `docs/demos/sprint-02.md`

### Commit

When this ticket is done, create a **new Git commit** for it. Do not mix unrelated tickets in the same commit. Put `S2-13` in the message, for example `S2-13: short summary`. Never commit `.env` or secrets.

---

## Stretch tickets

Optional extras after Must/Should. Same ticket shape; skip them if you are out of time.

## S2-S1 — Readiness check with database

| Field          | Value |
| -------------- | ----- |
| **Type**       | feature |
| **Week**       | — |
| **Priority**   | Stretch |
| **Estimate**   | S |
| **Depends on** | S2-01 |

### New here: liveness vs readiness

**Liveness** (`/health`) says "the process is running". **Readiness** says "the process can do real work"—for this app, it can reach the database. Hosting platforms use readiness to avoid sending traffic to an instance whose database is down.

**Docs & tutorials:**

- [Render — Health checks](https://render.com/docs/health-checks) — how a platform uses a health path
- [SQLAlchemy — Working with engines and connections](https://docs.sqlalchemy.org/en/20/core/connections.html) — running `SELECT 1`

### Your task

Add `GET /health/ready` that runs `SELECT 1` and returns `200` with `{"status": "ready"}` or `503` with `{"status": "unavailable"}`. Your deliverable is a layered readiness endpoint with a test.

### Instructions

1. Add a `check_database(db)` function to `services/health.py` that executes `select(1)` and returns `True` or `False` (catch `SQLAlchemyError`).
2. Add `GET /health/ready` in `api/health.py` using `Depends(get_db)`; return `503` when the check fails.
3. Add a test that the endpoint returns `200` with the test database.
4. Check your work: stop the database container; the endpoint returns `503` and `/health` still returns `200`.

### Stay in scope

- Keep `/health` as the simple liveness check; Render uses it in S6-04.
- Do not leak error messages or connection strings in the response.

### Hints

- Keep the response body tiny; it may be called every few seconds.

### Acceptance criteria

- [ ] `/health/ready` returns `200` when the database is up and `503` when it is down
- [ ] `/health` is unchanged
- [ ] No connection details appear in the response

### Suggested paths

`backend/app/api/health.py`, `backend/app/services/health.py`, `backend/tests/test_health.py`

### Commit

When this ticket is done, create a **new Git commit** for it. Do not mix unrelated tickets in the same commit. Put `S2-S1` in the message, for example `S2-S1: short summary`. Never commit `.env` or secrets.

---

## S2-S2 — Demo users seed script

| Field          | Value |
| -------------- | ----- |
| **Type**       | chore |
| **Week**       | — |
| **Priority**   | Stretch |
| **Estimate**   | S |
| **Depends on** | S2-06 |

### New here: seed scripts

A **seed script** fills a database with known data, so demos and manual tests start from the same state every time. It should be **idempotent**: running it twice does not create duplicates.

**Docs & tutorials:**

- [Python — `__main__` and running modules](https://docs.python.org/3/library/__main__.html) — `python -m app.scripts.seed`
- [SQLAlchemy — Session basics](https://docs.sqlalchemy.org/en/20/orm/session_basics.html) — using a session outside FastAPI

### Your task

Write `app/scripts/seed.py` that creates demo users `alice` and `bob` if they do not exist. Your deliverable is a one-command demo setup.

### Instructions

1. Create `app/scripts/__init__.py` and `app/scripts/seed.py`.
2. Open a `SessionLocal()` session and, for each demo user, call the auth service's `register_user` only if `repositories.user.get_by_username` returns nothing.
3. Read the demo password from an environment variable `DEMO_PASSWORD` (add it to `.env.example` with a placeholder); refuse to run if `APP_ENV` is `production`.
4. Check your work: run `python -m app.scripts.seed` twice; the second run creates nothing; both users can log in.

### Stay in scope

- Leave demo games for later; S3 tests and the S4-05 demo create games through the API.

### Hints

- Reuse the service instead of inserting rows directly, so passwords are hashed the same way.

### Acceptance criteria

- [ ] The script is idempotent
- [ ] It refuses to run in production
- [ ] No password is hard-coded in the script

### Suggested paths

`backend/app/scripts/seed.py`, `.env.example`

### Commit

When this ticket is done, create a **new Git commit** for it. Do not mix unrelated tickets in the same commit. Put `S2-S2` in the message, for example `S2-S2: short summary`. Never commit `.env` or secrets.

---

## Related

- Index: [../README.md](../README.md)
- Previous tickets: [sprint-01-tickets.md](sprint-01-tickets.md)
- Next tickets: [sprint-03-tickets.md](sprint-03-tickets.md) (game sessions API)
