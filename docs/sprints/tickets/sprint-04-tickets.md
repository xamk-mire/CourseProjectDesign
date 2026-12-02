# Sprint 4 tickets — Flutter game client (Milestone 2)

Backlog for Sprint 4 ([index](../README.md)). Copy tickets into your issue tracker if you like; keep the IDs (`S4-01`, …) in branch and PR titles.

## Your task for Sprint 4

The back room of the cafe is finished: the membership desk works, the tables are set, and the referee knows every rule. But guests still have to shout their moves through a hatch (Bruno and `/docs`). Sprint 4 builds the **front room**—the Flutter app where players sign in, open or join a table, see the board, tap a cell, and read the **scorebook** on the wall.

This sprint gets **three weeks**. Week 1 is about **accounts in the app**: data models, error handling, storing the JWT, an interceptor that adds it to every request, and login and register screens. Week 2 is about **playing**: the home screen to create or join a game, a game provider, the board widget, submitting moves, and **polling** so each client sees the other's moves. Week 3 is about **polish and proof**: a clear status banner, loading and error states, the history and stats screen, tests, and the two-client demo.

At the end you reach **Milestone 2**: a working Tic-Tac-Toe game where two clients—for example the Android emulator and a Windows or Chrome window—play the same session against the locally running backend.

```text
LoginScreen / RegisterScreen ─► AuthProvider ─► AuthRepository ─┐
HomeScreen (create / join)  ─► GameRepository ──────────────────┤
GameScreen + BoardWidget    ─► GameProvider (Timer every 2 s) ─► GameRepository ─┼─► ApiClient (Dio + AuthInterceptor) ─► FastAPI
HistoryScreen               ─► HistoryProvider ─► HistoryRepository ─┘
TokenStorage (shared_preferences) ◄── AuthProvider, AuthInterceptor
```

**Teaching rules:**

- **Widgets never call Dio or repositories directly.** They read state from a provider and call provider methods.
- **The board on screen is always the server's board.** Do not draw an X before the server confirms the move; disable the board while a move is being sent instead.
- **One `Dio` instance** (inside `ApiClient`) is shared by all repositories, so the interceptor applies everywhere.
- **Every `Timer` is cancelled** when the game ends or the screen closes. A forgotten timer keeps polling forever.
- **Error messages come from the server's `code`** and are mapped to user text in one place (`lib/api/api_exception.dart`).

### Prerequisites from Sprint 3

- All game endpoints work: create, join, view, move, move history, player history.
- Errors use `{"detail": ..., "code": ...}` with the codes listed in `docs/api.md`.
- `GET /api/auth/me` returns the user's `id`, which the history endpoint needs.
- CI is green; the Bruno collection (or `/docs`) can play a full game.
- The Flutter app from Sprint 1 runs and shows "API: ok" on at least one target.

If those are missing, finish [Sprint 3 tickets](sprint-03-tickets.md) first.

### What success looks like

When you finish Sprint 4, you should be able to demo:

1. On the Android emulator, register `alice` and land on the home screen. Close and reopen the app: still logged in.
2. On a second client (Windows or Chrome), log in as `bob`.
3. Alice taps **New game** and sees "Waiting for opponent" with the game code.
4. Bob types the code and taps **Join**; both screens show the board within about 2 seconds, and Alice's banner says "Your turn".
5. They take turns by tapping cells. Tapping when it is not your turn does nothing; each move appears on the other screen within about 2 seconds.
6. When the game ends, both banners show the result ("You won!", "You lost", or "Draw") and polling stops.
7. Both players open **History** and see the finished game and updated stats.
8. Stopping the backend shows a clear error with a Retry button instead of a crash. `flutter test` passes.

That demo unlocks Sprint 5 (containers and first cloud deploy).

**Suggested demo flow:** start database and API → emulator: register alice → Windows/Chrome: log in bob → alice: New game → bob: Join with code → play to a win → both: History → stop API → see error → restart API → Retry.

### New tools & technologies

| Tool / technology | Role in this sprint |
| ----------------- | ------------------- |
| **Dio interceptors** | Add `Authorization: Bearer` to requests; react to `401` |
| **shared_preferences** | Persist the JWT between app launches |
| **Provider (`ChangeNotifierProvider`, `MultiProvider`)** | Auth, game, and history state |
| **Flutter `Form` and `TextFormField`** | Login, register, and join inputs with validation |
| **`GridView`** | The 3×3 board |
| **`dart:async` `Timer`** | Polling the game state |
| **`AppLifecycleListener`** | Pausing polling when the app goes to the background |
| **flutter_test + mocktail** | Widget tests and provider tests with fake repositories |

*(Carried forward: Flutter, Dart, Material 3, Dio, Provider, the backend from Sprints 1–3.)* See also the matching section in the [sprint index](../README.md).

### What you will learn

- Structure a Flutter app in layers: screens, providers, repositories, API client
- Parse JSON into Dart model classes
- Keep a user logged in with a stored token and an HTTP interceptor
- Build validated forms and reusable widgets
- Poll a server safely with timers and lifecycle awareness
- Show loading, empty, and error states instead of blank screens
- Test widgets and providers without a running backend

### Flutter layered architecture

```text
lib/screens/*.dart, lib/widgets/*.dart
   → lib/providers/{auth,game,history}_provider.dart
      → lib/repositories/{auth,game,history}_repository.dart
         → lib/api/api_client.dart (+ auth_interceptor.dart, api_exception.dart)
lib/models/{user,game,move,player_history}.dart   (plain data + fromJson)
lib/storage/token_storage.dart                    (shared_preferences)
```

| Put this here | Not here |
| ------------- | -------- |
| `Dio` calls, URL paths, JSON → model | `repositories/` |
| Turning `DioException` into `ApiException` | `api/` |
| State (`isLoading`, `game`, `error`), timers, "can I tap now?" | `providers/` |
| Layout, taps, snack bars, navigation | `screens/`, `widgets/` |
| Field definitions and `fromJson` | `models/` |

Do not put `Dio` or URLs in a screen. Do not put `BuildContext` or widgets in a provider.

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
| Containerized backend | Sprint 5 |
| Settings screen (API URL override, theme) | Sprint 5 (S5-04, S5-05) |
| Build-time API URL with `--dart-define` | Sprint 6 (S6-01) |
| Slow cloud cold starts and timeouts | Sprint 6 (S6-02) |
| Release APK and Windows build | Sprint 6 (S6-03, S6-04) |
| Leaderboard screen | Stretch S6-S3 |
| WebSockets | Stretch spike S4-S3 |
| Encrypted token storage (`flutter_secure_storage`) | **Never Must** (trade-off documented in S6-06) |
| Animations, sounds, custom game art | **Never Must** |

### Week-by-week map

| Week  | Focus | Ticket IDs | Checkpoint |
| ----- | ----- | ---------- | ---------- |
| **1** | Models, errors, token storage, auth, login and register | S4-01 … S4-06 | Register and log in on the emulator; still logged in after restart; logout works |
| **2** | Create and join, game provider, board, moves, polling | S4-07 … S4-12 | Two clients play a full game against the local backend |
| **3** | Status banner, UI states, history, tests, demo | S4-13 … S4-17 | Milestone 2 demo including history; `flutter test` green |

### How the tickets fit together

```text
Week 1                              Week 2                              Week 3
────────                            ────────                            ────────
S4-01 Data models                   S4-07 Game repository               S4-13 Game status banner
S4-02 API errors                    S4-08 Home screen create and join   S4-14 Loading error and empty states
S4-03 Token storage                 S4-09 Game provider                 S4-15 History and stats screen
S4-04 Auth repository and provider  S4-10 Board widget                  S4-16 Widget and provider tests
S4-05 Auth interceptor              S4-11 Game screen and moves         S4-17 Two-client demo write-up
S4-06 Login and register screens    S4-12 Polling the game state
```

Do **Must** tickets first (this sprint has no **Should** tickets), then **Stretch** if you have time.

**How to read each ticket:** **New here** explains the concept and lists **Docs & tutorials**. **Your task** states the deliverable. **Instructions** walk through the work. **Stay in scope** keeps later work out of this ticket. **Commit** means create a new Git commit when the ticket is done (ticket ID in the message).

### Ticket index

| ID | Title | Week | Priority | Estimate |
| -- | ----- | ---- | -------- | -------- |
| [S4-01](#s4-01--data-models) | Data models | 1 | Must | M |
| [S4-02](#s4-02--api-errors) | API errors | 1 | Must | S |
| [S4-03](#s4-03--token-storage) | Token storage | 1 | Must | S |
| [S4-04](#s4-04--auth-repository-and-provider) | Auth repository and provider | 1 | Must | M |
| [S4-05](#s4-05--auth-interceptor) | Auth interceptor | 1 | Must | M |
| [S4-06](#s4-06--login-and-register-screens) | Login and register screens | 1 | Must | M |
| [S4-07](#s4-07--game-repository) | Game repository | 2 | Must | S |
| [S4-08](#s4-08--home-screen-create-and-join) | Home screen create and join | 2 | Must | M |
| [S4-09](#s4-09--game-provider) | Game provider | 2 | Must | M |
| [S4-10](#s4-10--board-widget) | Board widget | 2 | Must | M |
| [S4-11](#s4-11--game-screen-and-moves) | Game screen and moves | 2 | Must | M |
| [S4-12](#s4-12--polling-the-game-state) | Polling the game state | 2 | Must | M |
| [S4-13](#s4-13--game-status-banner) | Game status banner | 3 | Must | S |
| [S4-14](#s4-14--loading-error-and-empty-states) | Loading error and empty states | 3 | Must | M |
| [S4-15](#s4-15--history-and-stats-screen) | History and stats screen | 3 | Must | M |
| [S4-16](#s4-16--widget-and-provider-tests) | Widget and provider tests | 3 | Must | M |
| [S4-17](#s4-17--two-client-demo-write-up) | Two-client demo write-up | 3 | Must | S |
| [S4-S1](#s4-s1--flutter-ci-job) | Flutter CI job | — | Stretch | S |
| [S4-S2](#s4-s2--copy-and-share-game-code) | Copy and share game code | — | Stretch | S |
| [S4-S3](#s4-s3--websockets-spike) | WebSockets spike | — | Stretch | L |

---

## S4-01 — Data models

| Field          | Value |
| -------------- | ----- |
| **Type**       | feature |
| **Week**       | 1 |
| **Priority**   | Must |
| **Estimate**   | M |
| **Depends on** | Sprint 3 complete |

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

- Leave `PlayerHistory` for S4-15.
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

When this ticket is done, create a **new Git commit** for it. Do not mix unrelated tickets in the same commit. Put `S4-01` in the message, for example `S4-01: short summary`. Never commit `.env` or secrets.

---

## S4-02 — API errors

| Field          | Value |
| -------------- | ----- |
| **Type**       | feature |
| **Week**       | 1 |
| **Priority**   | Must |
| **Estimate**   | S |
| **Depends on** | S4-01 |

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

- Leave `401` handling (logout) to S4-05.
- Leave UI display of errors to the screens (S4-06, S4-08, S4-14).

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

When this ticket is done, create a **new Git commit** for it. Do not mix unrelated tickets in the same commit. Put `S4-02` in the message, for example `S4-02: short summary`. Never commit `.env` or secrets.

---

## S4-03 — Token storage

| Field          | Value |
| -------------- | ----- |
| **Type**       | feature |
| **Week**       | 1 |
| **Priority**   | Must |
| **Estimate**   | S |
| **Depends on** | S4-01 |

### New here: key-value storage on the device

**shared_preferences** stores small values (strings, numbers, booleans) on the device: in Android's preferences file, the Windows app data folder, or browser local storage on the web. It survives app restarts, which is what keeps the user logged in.

It is **not encrypted**. Anyone with access to the unlocked device or the browser's dev tools could read the token. For this course that is an accepted trade-off (the stack names shared_preferences, and tokens expire); a production app would use `flutter_secure_storage`. You will write this down in the Sprint 6 security review.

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

- Leave storing the username or settings out; S5-04 adds settings storage.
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

When this ticket is done, create a **new Git commit** for it. Do not mix unrelated tickets in the same commit. Put `S4-03` in the message, for example `S4-03: short summary`. Never commit `.env` or secrets.

---

## S4-04 — Auth repository and provider

| Field          | Value |
| -------------- | ----- |
| **Type**       | feature |
| **Week**       | 1 |
| **Priority**   | Must |
| **Estimate**   | M |
| **Depends on** | S4-02, S4-03 |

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

Create `AuthRepository` (register, login, me) and `AuthProvider` (status, user, restore, login, register, logout). Your deliverable is the auth logic the screens in S4-06 use.

### Instructions

1. Create `lib/repositories/auth_repository.dart` with `register(username, password)` (JSON body to `/api/auth/register`), `login(username, password) -> String` (form body to `/api/auth/login`, returns `access_token`), and `me() -> User`. Wrap calls with `guard`.
2. Create `lib/providers/auth_provider.dart` with `enum AuthStatus { unknown, authenticated, unauthenticated }`, fields `status`, `user`, `isBusy`, `errorMessage`.
3. Add `restore()`: if no stored token → `unauthenticated`; otherwise call `me()` → `authenticated`, or on `ApiException` with `statusCode == 401` clear the token → `unauthenticated`. On a network error keep the token and show the error (the server may just be down).
4. Add `login()` (calls repo, saves token, loads `me()`), `register()` (register then login), and `logout()` (clear token, `user = null`, `unauthenticated`). Set `errorMessage` from `ApiException.message` on failure.
5. Register `AuthRepository` and `AuthProvider` in the `MultiProvider` in `app.dart`; call `restore()` on creation.
6. Check your work: temporarily print `status` changes in debug mode, register and log in from a test button or the existing home screen, then remove the temporary code.

### Stay in scope

- Leave adding the `Authorization` header to S4-05 (for now `me()` can pass the header manually or wait for S4-05).
- Leave the screens to S4-06.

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

When this ticket is done, create a **new Git commit** for it. Do not mix unrelated tickets in the same commit. Put `S4-04` in the message, for example `S4-04: short summary`. Never commit `.env` or secrets.

---

## S4-05 — Auth interceptor

| Field          | Value |
| -------------- | ----- |
| **Type**       | feature |
| **Week**       | 1 |
| **Priority**   | Must |
| **Estimate**   | M |
| **Depends on** | S4-04 |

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
5. Remove any manual header code from S4-04.
6. Check your work: log in, then set `ACCESS_TOKEN_EXPIRE_MINUTES=1` on the backend, restart it, log in again, wait two minutes, and trigger a request (for example restart the app): you are sent to the login screen.

### Stay in scope

- Leave refresh tokens out; they are not part of this project.
- Leave timeout and retry handling for slow cloud starts to S6-02.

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

When this ticket is done, create a **new Git commit** for it. Do not mix unrelated tickets in the same commit. Put `S4-05` in the message, for example `S4-05: short summary`. Never commit `.env` or secrets.

---

## S4-06 — Login and register screens

| Field          | Value |
| -------------- | ----- |
| **Type**       | feature |
| **Week**       | 1 |
| **Priority**   | Must |
| **Estimate**   | M |
| **Depends on** | S4-05 |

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

- Leave the create and join controls on the home screen to S4-08.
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

When this ticket is done, create a **new Git commit** for it. Do not mix unrelated tickets in the same commit. Put `S4-06` in the message, for example `S4-06: short summary`. Never commit `.env` or secrets.

---

## S4-07 — Game repository

| Field          | Value |
| -------------- | ----- |
| **Type**       | feature |
| **Week**       | 2 |
| **Priority**   | Must |
| **Estimate**   | S |
| **Depends on** | S4-05 |

### New here: one repository per backend area

A **repository** in Flutter is the client-side mirror of the backend's routers: one method per endpoint, returning model objects or throwing `ApiException`. Providers depend on the repository, not on Dio—so in tests (S4-16) you can hand a provider a fake repository and test it without a server.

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
- Leave `HistoryRepository` to S4-15.

### Hints

- Keep the methods thin—no state, no caching. State belongs in providers.

### Acceptance criteria

- [ ] All four methods return `Game` or throw `ApiException`
- [ ] No widget or provider builds game URLs itself
- [ ] The repository is available through Provider

### Suggested paths

`app/lib/repositories/game_repository.dart`, `app/lib/app.dart`

### Commit

When this ticket is done, create a **new Git commit** for it. Do not mix unrelated tickets in the same commit. Put `S4-07` in the message, for example `S4-07: short summary`. Never commit `.env` or secrets.

---

## S4-08 — Home screen create and join

| Field          | Value |
| -------------- | ----- |
| **Type**       | feature |
| **Week**       | 2 |
| **Priority**   | Must |
| **Estimate**   | M |
| **Depends on** | S4-06, S4-07 |

### New here: navigation with arguments

The home screen is the lobby: **New game** or **Join with a code**. Both end by opening the game screen for one specific game. Named routes can carry an **argument**: `Navigator.pushNamed(context, '/game', arguments: code)`, and the game screen reads it with `ModalRoute.of(context)!.settings.arguments`.

The join field should help the user: force upper case, limit to 6 characters, and validate the length before calling the server. Server errors still matter—`game_not_found`, `game_not_joinable`, and `cannot_join_own_game` each get a clear message from S4-02.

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
4. Register the `'/game'` route in `app.dart` with a placeholder `GameScreen` that shows the code (S4-11 completes it).
5. Keep the Sprint 1 API status as a small line at the bottom of the screen, or remove it if you prefer.
6. Check your work: Alice creates a game and sees the placeholder with the code; Bob joins it; Bob trying a wrong code sees "No game with that code".

### Stay in scope

- Leave a list of open games out (that is backend stretch S3-S2).
- Leave the history button until S4-15 adds the screen.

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

When this ticket is done, create a **new Git commit** for it. Do not mix unrelated tickets in the same commit. Put `S4-08` in the message, for example `S4-08: short summary`. Never commit `.env` or secrets.

---

## S4-09 — Game provider

| Field          | Value |
| -------------- | ----- |
| **Type**       | feature |
| **Week**       | 2 |
| **Priority**   | Must |
| **Estimate**   | M |
| **Depends on** | S4-07 |

### New here: screen-scoped state

`AuthProvider` lives for the whole app. A `GameProvider` should live only as long as **one game screen**: created when the screen opens, disposed when it closes. Create it with `ChangeNotifierProvider(create: ...)` inside the game route, and Provider calls `dispose()` for you when the screen is popped. That is where S4-12 will stop the polling timer.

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
5. Check your work: you test this provider properly in S4-16; for now, wire it into the placeholder game screen and print `game.board` after `load()`.

### Stay in scope

- Leave the timer and polling to S4-12.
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

When this ticket is done, create a **new Git commit** for it. Do not mix unrelated tickets in the same commit. Put `S4-09` in the message, for example `S4-09: short summary`. Never commit `.env` or secrets.

---

## S4-10 — Board widget

| Field          | Value |
| -------------- | ----- |
| **Type**       | feature |
| **Week**       | 2 |
| **Priority**   | Must |
| **Estimate**   | M |
| **Depends on** | S4-01 |

### New here: presentational widgets

A **presentational widget** draws what it is given and reports taps through callbacks; it knows nothing about providers or the network. That makes it reusable (the history screen could show a final board) and easy to test (S4-16).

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

- Use `Theme.of(context).colorScheme` instead of hard-coded colors so the dark theme in S5-04 works automatically.

### Acceptance criteria

- [ ] The board renders any 9-character board string correctly
- [ ] Taps call `onCellTap` with the right index only for empty cells when enabled
- [ ] The board stays square and readable on phone, desktop, and web
- [ ] Cells have semantic labels

### Suggested paths

`app/lib/widgets/board_widget.dart`

### Commit

When this ticket is done, create a **new Git commit** for it. Do not mix unrelated tickets in the same commit. Put `S4-10` in the message, for example `S4-10: short summary`. Never commit `.env` or secrets.

---

## S4-11 — Game screen and moves

| Field          | Value |
| -------------- | ----- |
| **Type**       | feature |
| **Week**       | 2 |
| **Priority**   | Must |
| **Estimate**   | M |
| **Depends on** | S4-08, S4-09, S4-10 |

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

Complete `GameScreen` so a player can see the game and make moves. Your deliverable is a playable game screen (refresh manually until polling lands in S4-12).

### Instructions

1. In `lib/screens/game_screen.dart`, read the code from the route arguments and wrap the body in `ChangeNotifierProvider(create: (ctx) => GameProvider(ctx.read<GameRepository>(), code)..load())`.
2. Show a spinner while `isLoading` and `game == null`.
3. Show the players line: `"${playerX.username} (X) vs ${playerO?.username ?? '…'} (O)"`, and the game code in the app bar.
4. Show `BoardWidget` with `enabled: game.isMyTurn && !isSubmitting` and `onCellTap: provider.submitMove`.
5. When `errorMessage` changes, show it in a `SnackBar` (for example with a post-frame callback) and call `clearError()`.
6. Add a temporary refresh `IconButton` that calls `load()` (S4-12 replaces it with polling).
7. Check your work: with two clients, play a full game by tapping cells and pressing refresh to see the opponent's moves.

### Stay in scope

- Leave the status banner to S4-13 and error and empty views to S4-14.
- Leave automatic updates to S4-12.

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

When this ticket is done, create a **new Git commit** for it. Do not mix unrelated tickets in the same commit. Put `S4-11` in the message, for example `S4-11: short summary`. Never commit `.env` or secrets.

---

## S4-12 — Polling the game state

| Field          | Value |
| -------------- | ----- |
| **Type**       | feature |
| **Week**       | 2 |
| **Priority**   | Must |
| **Estimate**   | M |
| **Depends on** | S4-11 |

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
6. Remove the temporary refresh button from S4-11.
7. Check your work: play a full game across two clients without touching refresh. Watch the Uvicorn log: requests arrive every 2 seconds per client while playing, and stop when the game ends or you leave the screen.

### Stay in scope

- Leave WebSockets to stretch S4-S3.
- Leave "Reconnecting…" UI for poll failures to S4-14.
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

When this ticket is done, create a **new Git commit** for it. Do not mix unrelated tickets in the same commit. Put `S4-12` in the message, for example `S4-12: short summary`. Never commit `.env` or secrets.

---

## S4-13 — Game status banner

| Field          | Value |
| -------------- | ----- |
| **Type**       | feature |
| **Week**       | 3 |
| **Priority**   | Must |
| **Estimate**   | S |
| **Depends on** | S4-12 |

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

- Leave history to S4-15; the banner only describes the current game.

### Hints

- Write the unit tests for `statusText` now if you like; S4-16 requires them.

### Acceptance criteria

- [ ] Every row in the table shows the right text for both players
- [ ] The text logic is a pure function, not inside `build`
- [ ] Finished games show a way back to the lobby

### Suggested paths

`app/lib/models/game_status_text.dart`, `app/lib/widgets/game_status_banner.dart`, `app/lib/screens/game_screen.dart`

### Commit

When this ticket is done, create a **new Git commit** for it. Do not mix unrelated tickets in the same commit. Put `S4-13` in the message, for example `S4-13: short summary`. Never commit `.env` or secrets.

---

## S4-14 — Loading error and empty states

| Field          | Value |
| -------------- | ----- |
| **Type**       | feature |
| **Week**       | 3 |
| **Priority**   | Must |
| **Estimate**   | M |
| **Depends on** | S4-13 |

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

- Leave cold-start messages for the cloud ("server is waking up") to S6-02.
- Leave the history screen's empty state to S4-15.

### Hints

- Test on the slowest target you have; emulators make loading states visible.

### Acceptance criteria

- [ ] First-load errors show `ErrorView` with a working Retry
- [ ] Poll failures keep the board visible and show a reconnecting hint
- [ ] No unhandled exception reaches the Flutter error screen when the API is down

### Suggested paths

`app/lib/widgets/error_view.dart`, `app/lib/screens/game_screen.dart`, `app/lib/screens/home_screen.dart`, `app/lib/providers/game_provider.dart`

### Commit

When this ticket is done, create a **new Git commit** for it. Do not mix unrelated tickets in the same commit. Put `S4-14` in the message, for example `S4-14: short summary`. Never commit `.env` or secrets.

---

## S4-15 — History and stats screen

| Field          | Value |
| -------------- | ----- |
| **Type**       | feature |
| **Week**       | 3 |
| **Priority**   | Must |
| **Estimate**   | M |
| **Depends on** | S4-13 |

### New here: list screens and pull to refresh

The history screen is the cafe's **scorebook**: your totals at the top and your finished games below. It uses the endpoint from S3-13, `GET /api/players/{player_id}/history`, with the `id` from `AuthProvider.user`.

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

- Leave the leaderboard screen to stretch S6-S3.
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

When this ticket is done, create a **new Git commit** for it. Do not mix unrelated tickets in the same commit. Put `S4-15` in the message, for example `S4-15: short summary`. Never commit `.env` or secrets.

---

## S4-16 — Widget and provider tests

| Field          | Value |
| -------------- | ----- |
| **Type**       | test |
| **Week**       | 3 |
| **Priority**   | Must |
| **Estimate**   | M |
| **Depends on** | S4-15 |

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
2. `test/models/game_status_text_test.dart`: one test per row of the S4-13 table.
3. `test/providers/game_provider_test.dart` with a mocked `GameRepository`: `load()` sets `game`; `submitMove` is ignored when not your turn; a successful move replaces `game`; a failed move sets `errorMessage` and reloads.
4. `test/widgets/board_widget_test.dart`: tapping an empty cell calls `onCellTap` with its index; tapping a filled cell or any cell when `enabled: false` does not.
5. `test/screens/login_screen_test.dart`: pressing **Log in** with empty fields shows validation messages (provide a mocked `AuthProvider` or repository).
6. Check your work: `flutter test` passes; `flutter analyze` reports no issues.

### Stay in scope

- Leave integration tests on a device out of scope.
- Leave running Flutter tests in CI to stretch S4-S1.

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

When this ticket is done, create a **new Git commit** for it. Do not mix unrelated tickets in the same commit. Put `S4-16` in the message, for example `S4-16: short summary`. Never commit `.env` or secrets.

---

## S4-17 — Two-client demo write-up

| Field          | Value |
| -------------- | ----- |
| **Type**       | docs |
| **Week**       | 3 |
| **Priority**   | Must |
| **Estimate**   | S |
| **Depends on** | S4-16 |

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

- Leave cloud instructions to Sprint 5 (S5-11) and Sprint 6 (S6-09).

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

When this ticket is done, create a **new Git commit** for it. Do not mix unrelated tickets in the same commit. Put `S4-17` in the message, for example `S4-17: short summary`. Never commit `.env` or secrets.

---

## Stretch tickets

Optional extras after Must/Should. Same ticket shape; skip them if you are out of time.

## S4-S1 — Flutter CI job

| Field          | Value |
| -------------- | ----- |
| **Type**       | chore |
| **Week**       | — |
| **Priority**   | Stretch |
| **Estimate**   | S |
| **Depends on** | S4-16, S3-15 |

### New here: CI for the client

The backend already has CI (S3-15). A second workflow for `app/` runs `flutter analyze` and `flutter test` on every change to the Flutter code, so a broken widget test cannot be merged.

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

- Leave building APKs in CI out; release builds are done locally in S6-03.

### Hints

- Pin the Flutter version to the one you use locally (`flutter --version`) to avoid surprise analyzer changes.

### Acceptance criteria

- [ ] The Flutter workflow runs on app changes and passes
- [ ] The README shows both CI badges

### Suggested paths

`.github/workflows/flutter-ci.yml`, `README.md`

### Commit

When this ticket is done, create a **new Git commit** for it. Do not mix unrelated tickets in the same commit. Put `S4-S1` in the message, for example `S4-S1: short summary`. Never commit `.env` or secrets.

---

## S4-S2 — Copy and share game code

| Field          | Value |
| -------------- | ----- |
| **Type**       | feature |
| **Week**       | — |
| **Priority**   | Stretch |
| **Estimate**   | S |
| **Depends on** | S4-13 |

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

When this ticket is done, create a **new Git commit** for it. Do not mix unrelated tickets in the same commit. Put `S4-S2` in the message, for example `S4-S2: short summary`. Never commit `.env` or secrets.

---

## S4-S3 — WebSockets spike

| Field          | Value |
| -------------- | ----- |
| **Type**       | feature |
| **Week**       | — |
| **Priority**   | Stretch |
| **Estimate**   | L |
| **Depends on** | S4-12 |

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

When this ticket is done, create a **new Git commit** for it. Do not mix unrelated tickets in the same commit. Put `S4-S3` in the message, for example `S4-S3: short summary`. Never commit `.env` or secrets.

---

## Related

- Index: [../README.md](../README.md)
- Previous tickets: [sprint-03-tickets.md](sprint-03-tickets.md)
- Next tickets: [sprint-05-tickets.md](sprint-05-tickets.md) (containers and first cloud deploy)
