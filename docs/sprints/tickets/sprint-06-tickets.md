# Sprint 6 tickets — Cloud client, release, and final demo (Milestone 3)

Backlog for Sprint 6 ([index](../README.md)). Copy tickets into your issue tracker if you like; keep the IDs (`S6-01`, …) in branch and PR titles.

## Your task for Sprint 6

The kiosk is set up downtown: the backend runs on Render and the scorebook lives in Neon. Now the cafe **opens online for everyone**. Guests should be able to install the app, open it, and play—without editing settings, without your laptop running, and without being confused when the free-tier server needs a moment to wake up.

In Week 1 you bake the cloud URL into the app at **build time**, make the app **patient with slow cold starts**, produce an installable **Android APK** and a **Windows build**, and run a careful **end-to-end test** with two installed clients against the cloud. In Week 2 you look back and **write it all up**: a security review, the architecture document, the final deployment guide and README, a rehearsed demo script, and a tagged **v1.0.0 release** with the builds attached.

At the end you reach **Milestone 3**: a functioning native game application communicating with a cloud-hosted FastAPI backend and PostgreSQL database—the final demonstration from the project brief.

```text
flutter build apk     --release --dart-define=API_BASE_URL=https://<service>.onrender.com ──► app-release.apk ─┐
flutter build windows --release --dart-define=API_BASE_URL=https://<service>.onrender.com ──► Release\*.zip   ─┤
                                                                                                                ▼
                                       GitHub Release v1.0.0 ◄── tag   Two installed clients ──HTTPS──► Render ──► Neon
```

**Teaching rules:**

- **The API URL is configuration, not code.** Release builds get it from `--dart-define`; the settings override (if you built S5-05) still wins.
- **Never commit build outputs** (`build/`, `.apk`, `.zip`) to Git; attach them to the GitHub Release instead.
- **Retry only safe requests automatically.** `GET` requests may be retried after a network error; `POST` requests (create game, submit move) must not be repeated silently.
- **Docs describe what exists.** Every claim in the security review, architecture document, and README must match the code and the deployed service.

### Prerequisites from Sprint 5

- The backend runs on Render at an HTTPS URL, connected to Neon, with migrations applied by `scripts/start.sh`.
- The Bruno `cloud` environment (or documented `/docs` steps) plays a full game against the cloud.
- `docker compose up --build` runs the full local stack.
- `docs/deployment.md` exists as a draft.
- The Flutter app plays and shows history against the local backend; `flutter test` passes.

If those are missing, finish [Sprint 5 tickets](sprint-05-tickets.md) first.

### What success looks like

When you finish Sprint 6, you should be able to demo:

1. A release APK installed on the Android emulator and a Windows release build, both built with the cloud URL, with no settings changed.
2. Opening the app while the Render service is asleep shows "Waking up the server…" instead of an error, and then continues normally.
3. Two players register (or log in) on the two installed clients, create and join a game by code, and play to a win and a draw against the cloud.
4. Both players see the results in History.
5. The GitHub repository has a `v1.0.0` release with the APK and the Windows zip attached and release notes listing the brief's deliverables.
6. `docs/security.md`, `docs/architecture.md`, `docs/deployment.md`, and the README are complete and accurate.
7. You present the project in about 10 minutes following `docs/demo-script.md`.

**Suggested demo flow:** show the architecture diagram → open the release page → start the two installed clients (server waking up) → register and log in → create and join → play to a win → show History → show the CI runs and the Render dashboard → walk through `domain/rules.py` and `services/moves.py` → mention one security trade-off.

### New tools & technologies

| Tool / technology | Role in this sprint |
| ----------------- | ------------------- |
| **`--dart-define` / `String.fromEnvironment`** | Build-time configuration of the API URL |
| **Dio timeouts and retry** | Coping with cold starts and slow networks |
| **`flutter build apk` / `flutter build windows`** | Release builds |
| **`adb`** | Installing the APK on the emulator |
| **pytest-cov** | Coverage report for the backend tests |
| **pip-audit** | Checking Python dependencies for known vulnerabilities |
| **Mermaid (C4-style and sequence diagrams)** | Architecture documentation |
| **GitHub Releases and tags** | Publishing v1.0.0 with downloadable builds |

*(Carried forward: everything from Sprints 1–5.)* See also the matching section in the [sprint index](../README.md).

### What you will learn

- Configure a client app per environment at build time
- Make a client resilient to slow or sleeping servers without hiding real errors
- Build, install, and distribute Android and Windows release builds
- Plan and record an end-to-end test across real clients and a real cloud
- Review an application's security honestly, including accepted risks
- Document architecture, deployment, and decisions for someone new to the project
- Present a full-stack system clearly and handle a live demo going wrong

### Where the work goes

```text
app/lib/config.dart                    (S6-01)  build-time API URL
app/config/cloud.json                  (S6-01)  public cloud URL for --dart-define-from-file
app/lib/api/api_client.dart            (S6-02)  timeouts, retry for GET
app/lib/providers/health_provider.dart (S6-02)  warm-up
app/android/app/src/main/AndroidManifest.xml (S6-03)  INTERNET permission, app label
docs/testing/e2e-cloud.md              (S6-05)
docs/security.md                       (S6-06)
docs/architecture.md                   (S6-08)
docs/deployment.md                     (S6-09)
docs/demo-script.md                    (S6-11)
README.md                              (S6-10)
```

| Put this here | Not here |
| ------------- | -------- |
| The cloud URL (public) | `app/config/cloud.json` or the build command |
| Retry and timeout policy | `api/` layer, not individual screens |
| "Waking up" UI state | Providers and the auth gate |
| Release binaries | GitHub Release assets |
| Secrets | Still only `.env` and the Render dashboard |

### Out of scope (intentionally later)

| Topic | When it arrives |
| ----- | --------------- |
| Google Cloud Run deployment | Stretch S6-S1 |
| AI opponent | Stretch S6-S2 |
| Leaderboard screen | Stretch S6-S3 (needs S3-S1) |
| Publishing to Google Play or the Microsoft Store | **Never Must** |
| iOS and macOS builds | **Do not build** (no Apple hardware required by the course) |
| Paid hosting tiers to avoid cold starts | **Do not build** |

### Week-by-week map

| Week  | Focus | Ticket IDs | Checkpoint |
| ----- | ----- | ---------- | ---------- |
| **1** | Cloud URL, cold starts, release builds, end-to-end test | S6-01 … S6-05 | Two installed release builds play a full game against the cloud |
| **2** | Security, coverage, documentation, demo, release | S6-06 … S6-12 | Final demo rehearsed; v1.0.0 published with builds and complete docs |

### How the tickets fit together

```text
Week 1                                   Week 2
────────                                 ────────
S6-01 Build-time API URL                 S6-06 Security review
S6-02 Cold start and timeout handling    S6-07 Backend coverage and final test pass
S6-03 Android release APK                S6-08 Architecture document
S6-04 Windows release build              S6-09 Deployment guide
S6-05 Cloud end-to-end test              S6-10 Final README
                                         S6-11 Demo script and rehearsal
                                         S6-12 Version 1.0.0 release
```

Do **Must** tickets first, then **Should** (S6-07), then **Stretch** if you have time.

**How to read each ticket:** **New here** explains the concept and lists **Docs & tutorials**. **Your task** states the deliverable. **Instructions** walk through the work. **Stay in scope** keeps later work out of this ticket. **Commit** means create a new Git commit when the ticket is done (ticket ID in the message).

### Ticket index

| ID | Title | Week | Priority | Estimate |
| -- | ----- | ---- | -------- | -------- |
| [S6-01](#s6-01--build-time-api-url) | Build-time API URL | 1 | Must | S |
| [S6-02](#s6-02--cold-start-and-timeout-handling) | Cold start and timeout handling | 1 | Must | M |
| [S6-03](#s6-03--android-release-apk) | Android release APK | 1 | Must | M |
| [S6-04](#s6-04--windows-release-build) | Windows release build | 1 | Must | M |
| [S6-05](#s6-05--cloud-end-to-end-test) | Cloud end-to-end test | 1 | Must | M |
| [S6-06](#s6-06--security-review) | Security review | 2 | Must | M |
| [S6-07](#s6-07--backend-coverage-and-final-test-pass) | Backend coverage and final test pass | 2 | Should | S |
| [S6-08](#s6-08--architecture-document) | Architecture document | 2 | Must | M |
| [S6-09](#s6-09--deployment-guide) | Deployment guide | 2 | Must | M |
| [S6-10](#s6-10--final-readme) | Final README | 2 | Must | S |
| [S6-11](#s6-11--demo-script-and-rehearsal) | Demo script and rehearsal | 2 | Must | S |
| [S6-12](#s6-12--version-100-release) | Version 1.0.0 release | 2 | Must | S |
| [S6-S1](#s6-s1--google-cloud-run-deployment) | Google Cloud Run deployment | — | Stretch | L |
| [S6-S2](#s6-s2--ai-opponent) | AI opponent | — | Stretch | L |
| [S6-S3](#s6-s3--leaderboard-screen) | Leaderboard screen | — | Stretch | M |

---

## S6-01 — Build-time API URL

| Field          | Value |
| -------------- | ----- |
| **Type**       | feature |
| **Week**       | 1 |
| **Priority**   | Must |
| **Estimate**   | S |
| **Depends on** | Sprint 5 complete |

### New here: compile-time environment values

`--dart-define=API_BASE_URL=https://...` passes a value into the Dart compiler. In code, `const String.fromEnvironment('API_BASE_URL')` reads it; if you did not pass it, you get an empty string. The value is fixed inside the built app, so one command produces "the cloud build" and another "the local build" from the same code.

For longer configs, `--dart-define-from-file=config/cloud.json` reads the values from a JSON file. The cloud URL is **public**, so committing that file is fine—but never put secrets in it; anything compiled into an app can be extracted.

The final priority order for the URL:

| Source | Priority |
| ------ | -------- |
| Saved override from the settings screen (if S5-05 was built) | 1 |
| `API_BASE_URL` from `--dart-define` | 2 |
| Platform default (`10.0.2.2` / `localhost`) | 3 |

**Docs & tutorials:**

- [String.fromEnvironment constructor](https://api.dart.dev/stable/dart-core/String/String.fromEnvironment.html) — reading defines
- [Flutter CLI reference](https://docs.flutter.dev/reference/flutter-cli) — `--dart-define` and `--dart-define-from-file`
- [Set up Flutter flavors for Android](https://docs.flutter.dev/deployment/flavors) — background on per-environment builds

### Your task

Read `API_BASE_URL` at build time and use it in the URL resolution, with a committed `app/config/cloud.json`. Your deliverable is one command that runs or builds the app against the cloud.

### Instructions

1. In `lib/config.dart`, add `const String kApiBaseUrlFromEnv = String.fromEnvironment('API_BASE_URL');` and a function `String resolveApiBaseUrl(String? override)` that applies the priority table.
2. Use `resolveApiBaseUrl` wherever the base URL is chosen (`ApiClient` creation and `SettingsProvider` if present). "Reset to default" should now return to the `--dart-define` value when one exists.
3. Create `app/config/cloud.json` with `{"API_BASE_URL": "https://<your-service>.onrender.com"}` and `app/config/local.json` with the local default for desktop.
4. Add a unit test for `resolveApiBaseUrl` with and without an override (the define is empty in tests, so test the override and default branches).
5. Check your work: `flutter run --dart-define-from-file=config/cloud.json` on Windows or Chrome logs in against the cloud without touching settings. A plain `flutter run` still uses the local backend.

### Stay in scope

- Leave cold-start handling to S6-02 and release builds to S6-03 and S6-04.
- Do not put tokens, passwords, or keys into `--dart-define`.

### Hints

- For Chrome against the cloud, add your web origin (for example `http://localhost:5000`) to the Render `CORS_ORIGINS` variable.

### Acceptance criteria

- [ ] `API_BASE_URL` from `--dart-define` is used when no override is saved
- [ ] Priority order is implemented in one function with a test
- [ ] `config/cloud.json` contains only the public URL
- [ ] Running without defines still targets the local backend

### Suggested paths

`app/lib/config.dart`, `app/lib/api/api_client.dart`, `app/lib/providers/settings_provider.dart`, `app/config/cloud.json`, `app/config/local.json`, `app/test/config_test.dart`

### Commit

When this ticket is done, create a **new Git commit** for it. Do not mix unrelated tickets in the same commit. Put `S6-01` in the message, for example `S6-01: short summary`. Never commit `.env` or secrets.

---

## S6-02 — Cold start and timeout handling

| Field          | Value |
| -------------- | ----- |
| **Type**       | feature |
| **Week**       | 1 |
| **Priority**   | Must |
| **Estimate**   | M |
| **Depends on** | S6-01 |

### New here: timeouts, retries, and honest waiting

A free Render service that has been idle needs a while to start. With the Sprint 1 settings (5-second connect timeout), the first request fails and the user sees "Cannot reach the server". The fix is a combination of three things:

| Technique | Where | Rule |
| --------- | ----- | ---- |
| **Warm-up** | App start | Call `GET /health` with a long timeout (for example 90 s) and show "Waking up the server…" |
| **Timeouts** | `ApiClient` | Reasonable connect and receive timeouts so a dead network fails eventually |
| **Retry with backoff** | `ApiClient` | Retry `GET` requests up to 2 times after network errors (wait 1 s, then 3 s) |

Only `GET` is retried automatically. If a `POST /moves` timed out, the move may already be saved—retrying could send it twice. Instead, the game provider reloads the game to see the truth (as in S4-09).

**Docs & tutorials:**

- [dio package — BaseOptions](https://pub.dev/packages/dio) — `connectTimeout`, `receiveTimeout`
- [Render — Deploy for free](https://render.com/docs/free) — why free instances spin down
- [MDN — Idempotent methods](https://developer.mozilla.org/en-US/docs/Glossary/Idempotent) — why `GET` is safe to retry and `POST` is not

### Your task

Add a warm-up step at app start, sensible timeouts, and safe retries for `GET`. Your deliverable is an app that copes with a sleeping server instead of failing.

### Instructions

1. In `ApiClient`, set `connectTimeout: 15 s` and `receiveTimeout: 30 s`, and add a small retry interceptor that retries `GET` requests on connection errors and timeouts up to 2 times with 1 s and 3 s delays.
2. In `HealthProvider`, add `warmUp()` that calls `/health` with a per-request timeout of about 90 s and exposes `isWakingUp`.
3. In `AuthGate`, while `isWakingUp` is true and the request takes more than about 2 seconds, show a friendly screen: spinner plus "Waking up the server… this can take up to a minute." Run `warmUp()` before `AuthProvider.restore()`.
4. If warm-up finally fails, show `ErrorView` with Retry (S4-14).
5. During polling, if a request fails, double the polling interval up to 10 s; return to 2 s after a success.
6. Check your work: wait until Render spins the service down (or suspend and resume it in the dashboard), open the app with the cloud URL, and see the waking-up screen followed by the normal flow. Turn on airplane mode in the emulator and confirm you get a clear error, not an endless spinner.

### Stay in scope

- Do not retry `POST` requests automatically.
- Do not keep the server awake with scheduled pings; free-tier behaviour is accepted (**Do not build**).

### Hints

- Show the waking-up message only after a short delay, so a fast, already-awake server does not flash the screen.

### Acceptance criteria

- [ ] A sleeping server shows "Waking up the server…" and then continues normally
- [ ] Only `GET` requests are retried, with backoff and a limit
- [ ] A truly unreachable server ends in a clear error with Retry
- [ ] Polling slows down while failing and recovers afterwards

### Suggested paths

`app/lib/api/api_client.dart`, `app/lib/api/retry_interceptor.dart`, `app/lib/providers/health_provider.dart`, `app/lib/screens/auth_gate.dart`, `app/lib/providers/game_provider.dart`

### Commit

When this ticket is done, create a **new Git commit** for it. Do not mix unrelated tickets in the same commit. Put `S6-02` in the message, for example `S6-02: short summary`. Never commit `.env` or secrets.

---

## S6-03 — Android release APK

| Field          | Value |
| -------------- | ----- |
| **Type**       | chore |
| **Week**       | 1 |
| **Priority**   | Must |
| **Estimate**   | M |
| **Depends on** | S6-02 |

### New here: debug vs release builds on Android

A **debug** build is slow, large, and includes development helpers. A **release** build is optimized and is what users install. Two differences catch almost everyone:

| Difference | Effect | Fix |
| ---------- | ------ | --- |
| The `INTERNET` permission is added automatically only in debug | The release app cannot reach any server | Add `<uses-permission android:name="android.permission.INTERNET"/>` to `src/main/AndroidManifest.xml` |
| Cleartext HTTP was allowed only in the debug manifest (S1-11) | Release can use only `https://` | The cloud URL is HTTPS, so this is correct |

Release APKs must be **signed**. The Flutter template signs release builds with the debug key, which is fine for installing on your own emulator or sharing with your teacher. Publishing to Google Play would need your own upload key (**Never Must** here).

**Docs & tutorials:**

- [Build and release an Android app](https://docs.flutter.dev/deployment/android) — app name, permissions, signing, `flutter build apk`
- [Android — Declare app permissions](https://developer.android.com/guide/topics/permissions/overview) — the `INTERNET` permission
- [Android Debug Bridge (adb)](https://developer.android.com/tools/adb) — installing APKs

### Your task

Configure the Android app for release and build an APK that talks to the cloud backend. Your deliverable is `app-release.apk` installed and working on the emulator.

### Instructions

1. In `android/app/src/main/AndroidManifest.xml`, add the `INTERNET` permission and set `android:label="Tic-Tac-Toe"`.
2. In `android/app/build.gradle(.kts)`, change `applicationId` from `com.example...` to your own reverse domain (for example `fi.<yourname>.tictactoe`) and set `versionName` to `1.0.0` through `pubspec.yaml` (`version: 1.0.0+1`).
3. Build: `flutter build apk --release --dart-define-from-file=config/cloud.json`.
4. Uninstall any debug version from the emulator, then install: `adb install build/app/outputs/flutter-apk/app-release.apk` (or drag the file onto the emulator window).
5. Check your work: open the app from the emulator's app drawer (not from `flutter run`), see the waking-up screen if the server sleeps, register, and play a game against a second client.

### Stay in scope

- Leave the Windows build to S6-04 and the formal test run to S6-05.
- Do not commit the APK; it is attached to the release in S6-12.

### Hints

- If the release app shows "Cannot reach the server" immediately while the debug app works, check the `INTERNET` permission first.

### Acceptance criteria

- [ ] The release APK builds with the cloud URL
- [ ] The installed app reaches the cloud and plays a full game
- [ ] The app has its own `applicationId`, label, and version `1.0.0`
- [ ] The APK is not committed to Git

### Suggested paths

`app/android/app/src/main/AndroidManifest.xml`, `app/android/app/build.gradle.kts`, `app/pubspec.yaml`

### Commit

When this ticket is done, create a **new Git commit** for it. Do not mix unrelated tickets in the same commit. Put `S6-03` in the message, for example `S6-03: short summary`. Never commit `.env` or secrets.

---

## S6-04 — Windows release build

| Field          | Value |
| -------------- | ----- |
| **Type**       | chore |
| **Week**       | 1 |
| **Priority**   | Must |
| **Estimate**   | M |
| **Depends on** | S6-02 |

### New here: distributing a Windows desktop app

`flutter build windows --release` produces a folder, not a single file: `build\windows\x64\runner\Release\` contains the `.exe`, several `.dll` files, and a `data` folder. The app needs **the whole folder**. Zipping that folder is the simplest way to share it. On a computer without developer tools, the Microsoft Visual C++ Redistributable may be needed.

The window title and executable name come from `windows/runner/main.cpp` and `windows/runner/Runner.rc`; change them from the project name to "Tic-Tac-Toe".

**Docs & tutorials:**

- [Build and release a Windows desktop app](https://docs.flutter.dev/deployment/windows) — release builds and distribution
- [Microsoft Visual C++ Redistributable](https://learn.microsoft.com/en-us/cpp/windows/latest-supported-vc-redist) — runtime needed on other PCs

### Your task

Build the Windows release with the cloud URL and package it as a zip. Your deliverable is `tictactoe-windows-1.0.0.zip` that runs from any folder.

### Instructions

1. Set the window title in `windows/runner/main.cpp` and the product and file description in `windows/runner/Runner.rc` to "Tic-Tac-Toe".
2. Build: `flutter build windows --release --dart-define-from-file=config/cloud.json`.
3. Zip the contents of `build\windows\x64\runner\Release\`: `Compress-Archive -Path build\windows\x64\runner\Release\* -DestinationPath tictactoe-windows-1.0.0.zip`.
4. Extract the zip to a new folder outside the repository (for example your Desktop) and start the `.exe`.
5. Check your work: the extracted app shows the right window title, reaches the cloud, and plays a game against the emulator APK from S6-03.

### Stay in scope

- Leave MSIX installers and the Microsoft Store out (**Never Must**).
- Do not commit the zip; it is attached to the release in S6-12.

### Hints

- If you cannot build Windows apps on your machine, a Chrome client built with the cloud URL is an acceptable second client—write that down in S6-05.

### Acceptance criteria

- [ ] The Windows release runs from an extracted zip outside the repository
- [ ] It uses the cloud URL and plays a full game
- [ ] The window title says "Tic-Tac-Toe"
- [ ] The zip is not committed to Git

### Suggested paths

`app/windows/runner/main.cpp`, `app/windows/runner/Runner.rc`

### Commit

When this ticket is done, create a **new Git commit** for it. Do not mix unrelated tickets in the same commit. Put `S6-04` in the message, for example `S6-04: short summary`. Never commit `.env` or secrets.

---

## S6-05 — Cloud end-to-end test

| Field          | Value |
| -------------- | ----- |
| **Type**       | test |
| **Week**       | 1 |
| **Priority**   | Must |
| **Estimate**   | M |
| **Depends on** | S6-03, S6-04 |

### New here: manual end-to-end test plans

Automated tests prove the pieces work. An **end-to-end (E2E) test plan** proves the whole system works the way a real user meets it: installed apps, real network, real cloud. You write the plan as a table **before** testing, run it, and record pass or fail with notes. Bugs you find become fixes (with their own commits) before the release.

| Column | Example |
| ------ | ------- |
| ID | E2E-07 |
| Steps | "Bob taps a cell when it is Alice's turn" |
| Expected | "Nothing happens; banner says alice's turn" |
| Result | Pass / Fail + note |

**Docs & tutorials:**

- [Android Emulator — Network and airplane mode](https://developer.android.com/studio/run/emulator-extended-controls) — simulating network problems
- [Render — Logs](https://render.com/docs/logging) — matching client actions to server logs

### Your task

Write and run an E2E test plan with the APK and Windows build against the cloud, and fix what fails. Your deliverable is `docs/testing/e2e-cloud.md` with recorded results.

### Instructions

1. Create `docs/testing/e2e-cloud.md` with the environment (app versions, Render deploy commit, date) and a table of at least 15 cases covering: register, duplicate username, login, wrong password, auto-login after restart, logout, create, join with lowercase code, wrong code, wrong-turn tap, taken-cell tap, X win, draw, history and stats, app backgrounded and resumed mid-game, server asleep at launch, network off during a game.
2. Run every case with the APK (client A) and the Windows build (client B). Record results and short notes.
3. For each failure, open a GitHub issue, fix it in a separate commit (reference the issue), rebuild, and rerun the case.
4. Check your work: every case passes or has a written explanation accepted as a known limitation.

### Stay in scope

- Leave writing up security risks to S6-06; note security-looking problems here and link them.

### Hints

- Use fresh usernames for each run (for example `e2e1_alice`) so old data does not hide bugs.

### Acceptance criteria

- [ ] The plan has at least 15 cases covering the listed areas
- [ ] Every case has a recorded result with date and build information
- [ ] Failures were fixed or documented as known limitations

### Suggested paths

`docs/testing/e2e-cloud.md`

### Commit

When this ticket is done, create a **new Git commit** for it. Do not mix unrelated tickets in the same commit. Put `S6-05` in the message, for example `S6-05: short summary`. Never commit `.env` or secrets.

---

## S6-06 — Security review

| Field          | Value |
| -------------- | ----- |
| **Type**       | docs |
| **Week**       | 2 |
| **Priority**   | Must |
| **Estimate**   | M |
| **Depends on** | S6-05 |

### New here: threat-driven security reviews

A **security review** walks through the system asking "what could go wrong, and what stops it?" The **OWASP API Security Top 10** is a good checklist. The honest part matters most: every real system has **accepted risks**. Writing them down—with the reason and a mitigation idea—is better than pretending they do not exist.

| Area | Questions |
| ---- | --------- |
| Authentication | How are passwords stored? How long do tokens live? What if a token leaks? |
| Authorization | Can user A read or change user B's game? Where is that tested? |
| Input validation | What stops `position: 42` or a 10 000-character username? |
| Secrets | Where do `JWT_SECRET` and the database password live? Were they ever committed? |
| Transport | Is every cloud request HTTPS? |
| Client storage | What is stored on the device, and is it encrypted? |
| Abuse | What stops someone from guessing passwords quickly? |
| Dependencies | Do any packages have known vulnerabilities? |

**Docs & tutorials:**

- [OWASP API Security Top 10 (2023)](https://owasp.org/API-Security/editions/2023/en/0x11-t10/) — the checklist
- [OWASP Password Storage Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Password_Storage_Cheat_Sheet.html) — checking your hashing choice
- [pip-audit](https://pypi.org/project/pip-audit/) — scanning Python dependencies
- [Dart — `dart pub outdated`](https://dart.dev/tools/pub/cmd/pub-outdated) — checking Flutter dependencies

### Your task

Write `docs/security.md` covering every area in the table, mapping your protections to the OWASP API Top 10, and listing accepted risks. Fix any cheap problems you find. Your deliverable is an honest security document.

### Instructions

1. Run `pip-audit -r backend/requirements.txt` and `flutter pub outdated` in `app/`; upgrade packages with known vulnerabilities if it is safe, and record the results.
2. Search the Git history for secrets: `git log -p | Select-String -Pattern "JWT_SECRET=|postgresql://"`. If a real secret was ever committed, rotate it (new value in Render or Neon) and note that you did.
3. Write `docs/security.md` with one section per area in the table, each pointing to the code or test that implements the protection (for example the `404` rule in `services/games.py` and `tests/test_rule_violations.py`).
4. Add an **OWASP API Top 10** table: each item, whether it applies, and how it is handled.
5. Add **Accepted risks**: unencrypted token storage in `shared_preferences` (a production app would use `flutter_secure_storage`), no login rate limiting (mitigation: a library such as `slowapi`), no refresh tokens or token revocation, free-tier availability.
6. Check your work: a classmate reads the document and can find each referenced file and test.

### Stay in scope

- Implementing rate limiting is optional; documenting the risk is required.
- Do not include any secret values or real user data in the document.

### Hints

- Check that production responses never include stack traces: trigger a server error on Render and look at the response body.

### Acceptance criteria

- [ ] Every area in the table is covered with references to code or tests
- [ ] The OWASP API Top 10 mapping is complete
- [ ] Accepted risks include token storage and missing rate limiting, with mitigations
- [ ] Dependency audit results and any secret rotation are recorded

### Suggested paths

`docs/security.md`, `backend/requirements.txt`, `app/pubspec.yaml`

### Commit

When this ticket is done, create a **new Git commit** for it. Do not mix unrelated tickets in the same commit. Put `S6-06` in the message, for example `S6-06: short summary`. Never commit `.env` or secrets.

---

## S6-07 — Backend coverage and final test pass

| Field          | Value |
| -------------- | ----- |
| **Type**       | test |
| **Week**       | 2 |
| **Priority**   | Should |
| **Estimate**   | S |
| **Depends on** | S6-06 |

### New here: code coverage

**Coverage** measures which lines your tests executed. It does not prove the tests are good, but it shows **untested** code clearly. Aim high where bugs hurt most: `domain/rules.py`, `services/moves.py`, `services/games.py`. A coverage number is evidence for the brief's "automated tests and evidence of successful integration" deliverable.

**Docs & tutorials:**

- [pytest-cov documentation](https://pytest-cov.readthedocs.io/en/latest/) — `--cov` and reports
- [Coverage.py — Excluding code](https://coverage.readthedocs.io/en/latest/excluding.html) — what not to count

### Your task

Add coverage reporting to the backend tests and CI, and close the most important gaps. Your deliverable is a coverage report with at least 90% on `domain/` and `services/`.

### Instructions

1. Add `pytest-cov` to `requirements.txt`.
2. Run `pytest --cov=app --cov-report=term-missing` and note uncovered lines in `domain/` and `services/`.
3. Write tests for the important uncovered branches (for example the code generator's retry limit or history with no games).
4. Change the CI test step to `pytest --cov=app --cov-report=term-missing` so the report appears in every run.
5. Record the final numbers in `docs/testing/coverage.md` along with the Flutter test count from `flutter test`.
6. Check your work: `domain/` and `services/` reach at least 90%; CI is green.

### Stay in scope

- Do not chase 100% on `main.py` or scripts; focus on logic.

### Hints

- Use the `term-missing` output to jump straight to the line numbers without tests.

### Acceptance criteria

- [ ] Coverage runs locally and in CI
- [ ] `domain/` and `services/` are at least 90% covered
- [ ] Final backend and Flutter test results are recorded

### Suggested paths

`backend/requirements.txt`, `.github/workflows/backend-ci.yml`, `backend/tests/`, `docs/testing/coverage.md`

### Commit

When this ticket is done, create a **new Git commit** for it. Do not mix unrelated tickets in the same commit. Put `S6-07` in the message, for example `S6-07: short summary`. Never commit `.env` or secrets.

---

## S6-08 — Architecture document

| Field          | Value |
| -------------- | ----- |
| **Type**       | docs |
| **Week**       | 2 |
| **Priority**   | Must |
| **Estimate**   | M |
| **Depends on** | S6-05 |

### New here: explaining a system at several zoom levels

Good architecture docs start wide and zoom in, like a map. The **C4 model** names the levels: **context** (who uses the system and what it talks to), **containers** (apps and databases), and **components** (the main parts inside one container). A **sequence diagram** then shows one important flow step by step. Add a short list of **key decisions** with the reasons—that is what examiners and future teammates ask about.

| Diagram | Shows |
| ------- | ----- |
| Context | Players, Flutter app, cloud backend |
| Container | Flutter app, FastAPI on Render, PostgreSQL on Neon, GitHub Actions |
| Component (backend) | `api` → `services` → `repositories` → `models`, plus `domain/rules.py` |
| Component (Flutter) | screens → providers → repositories → `ApiClient` |
| Sequence | One move: tap → POST → lock → validate → commit → other client polls |

**Docs & tutorials:**

- [The C4 model](https://c4model.com/) — context, container, component
- [Mermaid flowcharts](https://mermaid.js.org/syntax/flowchart.html) — boxes and arrows
- [Mermaid sequence diagrams](https://mermaid.js.org/syntax/sequenceDiagram.html) — the move flow

### Your task

Write `docs/architecture.md` with the five diagrams and a key decisions section. Your deliverable is the architecture documentation required by the brief.

### Instructions

1. Create `docs/architecture.md` with an overview paragraph and the context and container diagrams in Mermaid.
2. Add the backend and Flutter component diagrams with one sentence per layer explaining its responsibility.
3. Add a sequence diagram for "Alice makes a move and Bob sees it", including the row lock and Bob's next poll.
4. Link the data model (`docs/design/data-model.md`) and API reference (`docs/api.md`) instead of repeating them.
5. Add **Key decisions** with a short reason for each: polling instead of WebSockets, JWT access tokens, `404` for other users' games, short game codes, the pure rules module, Render + Neon, `shared_preferences` for the token.
6. Check your work: all diagrams render on GitHub, and each layer name matches a real folder.

### Stay in scope

- Leave step-by-step deployment instructions to S6-09.

### Hints

- If you built the WebSockets spike (S4-S3), link its write-up in the polling decision.

### Acceptance criteria

- [ ] Context, container, two component diagrams, and the move sequence diagram render on GitHub
- [ ] Layer names and paths match the code
- [ ] Key decisions list the reasons and trade-offs

### Suggested paths

`docs/architecture.md`

### Commit

When this ticket is done, create a **new Git commit** for it. Do not mix unrelated tickets in the same commit. Put `S6-08` in the message, for example `S6-08: short summary`. Never commit `.env` or secrets.

---

## S6-09 — Deployment guide

| Field          | Value |
| -------------- | ----- |
| **Type**       | docs |
| **Week**       | 2 |
| **Priority**   | Must |
| **Estimate**   | M |
| **Depends on** | S6-03, S6-04 |

### New here: operations documentation

A deployment guide answers more than "how did we deploy once?" It also covers **operations**: how to redeploy, roll back a bad release, rotate a leaked secret, build clients for the cloud, and shut everything down when the course ends. Render keeps previous deploys, so a **rollback** is a click—if someone knows where to click.

**Docs & tutorials:**

- [Render — Rollbacks](https://render.com/docs/rollbacks) — returning to a previous deploy
- [Neon — Manage roles and passwords](https://neon.com/docs/manage/roles) — resetting a database password
- [Render — Environment variables and secrets](https://render.com/docs/configure-environment-variables) — updating secrets

### Your task

Finish `docs/deployment.md` so someone can deploy the backend from zero, build the clients for the cloud, and operate the service. Your deliverable is the final deployment guide required by the brief.

### Instructions

1. Revise the Sprint 5 draft so it reads top to bottom from zero: accounts, Neon, Render, environment variables (names only), first deploy, verification with `/health` and the Bruno `cloud` environment.
2. Add **Building the clients**: the exact `flutter build apk` and `flutter build windows` commands with `--dart-define-from-file=config/cloud.json`, and where the outputs land.
3. Add **Operations**: redeploy, rollback, rotating `JWT_SECRET` (logs everyone out) and the Neon password, reading logs, and what cold starts look like.
4. Add **Teardown**: how to suspend or delete the Render service and Neon project after the course.
5. Check your work: a classmate follows the guide on their own Render and Neon accounts (or reviews it step by step) and finds no missing step.

### Stay in scope

- Leave Google Cloud Run to stretch S6-S1, documented in a separate file.

### Hints

- Include screenshots of the key Render settings, cropped so no secret values are visible.

### Acceptance criteria

- [ ] A new person can deploy from zero by following the guide
- [ ] Client build commands for the cloud are included
- [ ] Redeploy, rollback, secret rotation, and teardown are documented
- [ ] No secret values appear anywhere

### Suggested paths

`docs/deployment.md`, `docs/images/`

### Commit

When this ticket is done, create a **new Git commit** for it. Do not mix unrelated tickets in the same commit. Put `S6-09` in the message, for example `S6-09: short summary`. Never commit `.env` or secrets.

---

## S6-10 — Final README

| Field          | Value |
| -------------- | ----- |
| **Type**       | docs |
| **Week**       | 2 |
| **Priority**   | Must |
| **Estimate**   | S |
| **Depends on** | S6-08, S6-09 |

### New here: the README as the front door

By now the README has grown sprint by sprint. The final version is the **front door** of the project: in one minute a visitor should know what it is, see it working, and know where to click next. Details move to `docs/`; the README links to them.

**Docs & tutorials:**

- [About READMEs (GitHub)](https://docs.github.com/en/repositories/managing-your-repositorys-settings-and-features/customizing-your-repository/about-readmes) — what belongs there
- [Basic writing and formatting syntax (GitHub)](https://docs.github.com/en/get-started/writing-on-github/getting-started-with-writing-and-formatting-on-github/basic-writing-and-formatting-syntax) — images, tables, links

### Your task

Restructure the README into a clear front page with screenshots, quick start, and a docs index. Your deliverable is the final README.

### Instructions

1. Order the sections: title and one-line pitch, CI badges, screenshot (two clients side by side), **Features**, **Architecture** (one small diagram + link to `docs/architecture.md`), **Download** (link to the v1.0.0 release, filled in by S6-12), **Quick start (local)**, **Cloud backend**, **Tests**, **Documentation** index, **Known limitations**, **Course context**.
2. Move long explanations into the matching `docs/` files and link them.
3. Make sure every command still works from a fresh clone.
4. Check your work: a classmate who has never seen the project explains what it does and how to run it after reading only the README.

### Stay in scope

- Leave release notes to S6-12.

### Hints

- Keep the quick start to the shortest path: Compose for the backend, one `flutter run` for the app.

### Acceptance criteria

- [ ] The README has all listed sections in a logical order
- [ ] It links to every document in `docs/`
- [ ] All commands work from a fresh clone
- [ ] Known limitations are listed

### Suggested paths

`README.md`, `docs/images/`

### Commit

When this ticket is done, create a **new Git commit** for it. Do not mix unrelated tickets in the same commit. Put `S6-10` in the message, for example `S6-10: short summary`. Never commit `.env` or secrets.

---

## S6-11 — Demo script and rehearsal

| Field          | Value |
| -------------- | ----- |
| **Type**       | docs |
| **Week**       | 2 |
| **Priority**   | Must |
| **Estimate**   | S |
| **Depends on** | S6-10 |

### New here: demos that survive reality

Live demos fail at the worst moment: the server is asleep, the emulator is slow, the network drops. A **demo script** lists what you will say and click, minute by minute, and a **fallback plan** says what you do when something breaks. Rehearsing with a timer is the only way to know it fits.

| Risk | Fallback |
| ---- | -------- |
| Render is asleep | Open the app 2 minutes before you start (warm-up) |
| Cloud is down | Switch to `docker compose up` and the local build |
| Emulator will not start | Use the Windows build plus Chrome |
| Everything fails | Short screen recording made during rehearsal |

**Docs & tutorials:**

- [Flutter CLI reference](https://docs.flutter.dev/reference/flutter-cli) — commands you may need under pressure
- [Render — Logs](https://render.com/docs/logging) — showing live server activity during the demo

### Your task

Write `docs/demo-script.md` for a 10-minute presentation, record a fallback video, and rehearse at least twice. Your deliverable is a timed, rehearsed demo plan.

### Instructions

1. Write `docs/demo-script.md` with timed sections: problem and goal (1 min), architecture (2 min), live two-client game on the cloud (3 min), history and CI (1 min), code highlights—`domain/rules.py`, `services/moves.py`, the auth interceptor (2 min), lessons learned and limitations (1 min).
2. Add a **Before the demo** checklist (warm the server, log in both clients, close notifications, zoom the IDE font) and the fallback table.
3. Record a 2–3 minute screen video of a full game between two clients against the cloud; store it outside the repository (for example a course drive) and link it.
4. Rehearse twice with a timer; adjust the script to fit 10 minutes.
5. Check your work: a rehearsal runs from start to finish in 10 minutes or less without improvising.

### Stay in scope

- Do not add new features during demo week; fix only bugs found in rehearsal.

### Hints

- Use two pre-registered demo accounts so you do not type passwords in front of the audience.

### Acceptance criteria

- [ ] `docs/demo-script.md` is timed and fits 10 minutes
- [ ] A fallback plan and a recorded backup video exist
- [ ] At least two rehearsals are done

### Suggested paths

`docs/demo-script.md`

### Commit

When this ticket is done, create a **new Git commit** for it. Do not mix unrelated tickets in the same commit. Put `S6-11` in the message, for example `S6-11: short summary`. Never commit `.env` or secrets.

---

## S6-12 — Version 1.0.0 release

| Field          | Value |
| -------------- | ----- |
| **Type**       | chore |
| **Week**       | 2 |
| **Priority**   | Must |
| **Estimate**   | S |
| **Depends on** | S6-11 |

### New here: tags and GitHub Releases

A **Git tag** marks one commit as a version, for example `v1.0.0`. A **GitHub Release** is a page built on a tag with release notes and downloadable **assets** (your APK and Windows zip). Using **semantic versioning** (`MAJOR.MINOR.PATCH`) tells people what changed: `1.0.0` means "first complete version".

The release notes are also the place to prove you delivered what the brief asked for.

| Brief deliverable | Where it is |
| ----------------- | ----------- |
| 1. Repository with backend and Flutter source | `backend/`, `app/` |
| 2. REST API with documented endpoints | `docs/api.md`, `/docs` |
| 3. Database model and migrations | `docs/design/data-model.md`, `backend/alembic/` |
| 4. Installable Android or Windows app | Release assets |
| 5. Cloud-hosted backend and database | Render URL, Neon |
| 6. Automated tests and integration evidence | CI runs, `docs/testing/` |
| 7. Setup, architecture, deployment docs | `README.md`, `docs/architecture.md`, `docs/deployment.md` |
| 8. Two-client demonstration | `docs/demo-script.md`, recorded video |

**Docs & tutorials:**

- [Managing releases in a repository (GitHub)](https://docs.github.com/en/repositories/releasing-projects-on-github/managing-releases-in-a-repository) — creating a release with assets
- [Git — Tagging](https://git-scm.com/book/en/v2/Git-Basics-Tagging) — annotated tags
- [Semantic Versioning](https://semver.org/) — what version numbers mean

### Your task

Tag `v1.0.0`, publish a GitHub Release with the APK and Windows zip, and include the deliverables table in the release notes. Your deliverable is the published v1.0.0 release.

### Instructions

1. Make sure `main` is green in CI, Render runs the latest commit, and `pubspec.yaml` says `1.0.0+1`. Set the FastAPI `version` to `1.0.0`.
2. Rebuild the APK and Windows zip from this exact commit (S6-03 and S6-04 commands). Rename them `tictactoe-1.0.0.apk` and `tictactoe-windows-1.0.0.zip`.
3. Create an annotated tag: `git tag -a v1.0.0 -m "Version 1.0.0"` and `git push origin v1.0.0`.
4. On GitHub, create a release from the tag with notes: features, how to install each build, the cloud URL, known limitations, and the deliverables table above with links. Attach both files.
5. Update the README **Download** section to link the release.
6. Check your work: download both assets from the release page on a different machine or folder, install them, and play one game against the cloud.

### Stay in scope

- Do not commit the binaries to the repository; they live only on the release.

### Hints

- If you find a bug after tagging, fix it and release `v1.0.1`—do not move an existing tag.

### Acceptance criteria

- [ ] Tag `v1.0.0` points at a commit with green CI
- [ ] The release has the APK and Windows zip attached
- [ ] Release notes include install steps, limitations, and the deliverables table
- [ ] The downloaded builds play against the cloud

### Suggested paths

`README.md`, `app/pubspec.yaml`, `backend/app/main.py`

### Commit

When this ticket is done, create a **new Git commit** for it. Do not mix unrelated tickets in the same commit. Put `S6-12` in the message, for example `S6-12: short summary`. Never commit `.env` or secrets.

---

## Stretch tickets

Optional extras after Must/Should. Same ticket shape; skip them if you are out of time.

## S6-S1 — Google Cloud Run deployment

| Field          | Value |
| -------------- | ----- |
| **Type**       | chore |
| **Week**       | — |
| **Priority**   | Stretch |
| **Estimate**   | L |
| **Depends on** | S6-09 |

### New here: containers on Google Cloud

**Cloud Run** runs your container image on Google Cloud and scales it to zero when idle—similar to Render, but with more control and more setup. Images are stored in **Artifact Registry**, and secrets can come from **Secret Manager**. The brief lists Cloud Run (with Cloud SQL) as the alternative to Render and Neon. You can keep using Neon as the database to keep the comparison simple.

Cloud Run requires a billing account. Check the current free tier and set a **budget alert** before deploying anything.

**Docs & tutorials:**

- [Cloud Run — Deploy a Python service](https://cloud.google.com/run/docs/quickstarts/build-and-deploy/deploy-python-service) — quickstart
- [Cloud Run — Configure secrets](https://cloud.google.com/run/docs/configuring/services/secrets) — Secret Manager integration
- [Cloud SQL — Connect from Cloud Run](https://cloud.google.com/sql/docs/postgres/connect-run) — if you also try Cloud SQL
- [Cloud Billing — Create budgets](https://cloud.google.com/billing/docs/how-to/budgets) — avoiding surprise costs

### Your task

Deploy the same backend image to Cloud Run (with Neon or Cloud SQL) and compare it with Render. Your deliverable is a second working deployment and `docs/deployment-cloud-run.md`.

### Instructions

1. Create a Google Cloud project, enable billing with a budget alert, and enable Cloud Run, Artifact Registry, and Secret Manager.
2. Store `JWT_SECRET` and `DATABASE_URL` in Secret Manager.
3. Deploy from the `backend/` folder (`gcloud run deploy --source backend ...`) or push the image to Artifact Registry and deploy it. Map the secrets to environment variables and set `APP_ENV=production`.
4. Verify `/health` and run the Bruno collection with a `cloudrun` environment.
5. Write `docs/deployment-cloud-run.md` with the steps and a comparison table (setup effort, cold starts, cost, control) against Render.
6. Check your work: the Flutter app, run with a `--dart-define` pointing to Cloud Run, plays a game.

### Stay in scope

- Keep Render as the primary deployment for the final demo.
- Delete or scale down the Cloud Run service after testing.

### Hints

- Cloud Run also passes `PORT`, so `scripts/start.sh` works unchanged.

### Acceptance criteria

- [ ] The backend runs on Cloud Run with secrets from Secret Manager
- [ ] A budget alert is configured
- [ ] The comparison document is written

### Suggested paths

`docs/deployment-cloud-run.md`, `api-collection/environments/cloudrun.bru`

### Commit

When this ticket is done, create a **new Git commit** for it. Do not mix unrelated tickets in the same commit. Put `S6-S1` in the message, for example `S6-S1: short summary`. Never commit `.env` or secrets.

---

## S6-S2 — AI opponent

| Field          | Value |
| -------------- | ----- |
| **Type**       | feature |
| **Week**       | — |
| **Priority**   | Stretch |
| **Estimate**   | L |
| **Depends on** | S6-05 |

### New here: minimax

**Minimax** is a classic game-playing algorithm: it tries every possible future move, assumes both players play perfectly, and picks the move with the best guaranteed outcome. Tic-Tac-Toe is small enough to search completely, so a minimax player **never loses**. As a pure function on the board string, it fits next to `domain/rules.py`.

**Docs & tutorials:**

- [Minimax (Wikipedia)](https://en.wikipedia.org/wiki/Minimax) — the algorithm
- [Python — `functools.lru_cache`](https://docs.python.org/3/library/functools.html#functools.lru_cache) — caching board evaluations

### Your task

Add a computer opponent that plays O using minimax, and a "Play vs computer" button in the app. Your deliverable is a single-player mode that reuses the existing game flow.

### Instructions

1. Create `app/domain/ai.py` with a pure `best_move(board: str, symbol: str) -> int` using minimax and `rules.py`. Unit-test that it blocks an immediate win, takes an immediate win, and never loses against every possible human sequence.
2. Create a bot user (for example username `computer`, unusable password) through a migration or seed step.
3. Add `POST /api/games?opponent=computer` that creates an `in_progress` game with the bot as O. In `services/moves.py`, after a human move in such a game that does not finish it, apply the bot's move in the same transaction.
4. In Flutter, add **Play vs computer** to the home screen; the existing game screen works unchanged.
5. Check your work: play several games; the computer never loses; history shows them.

### Stay in scope

- Do not add difficulty levels unless everything else is done.
- Keep all bot logic on the server; the client stays a thin view.

### Hints

- Make sure the bot user cannot log in: store a hash of a random value nobody knows.

### Acceptance criteria

- [ ] `best_move` is pure and fully tested
- [ ] The bot moves in the same transaction as the human move
- [ ] The app can start and finish a game against the computer

### Suggested paths

`backend/app/domain/ai.py`, `backend/app/services/moves.py`, `backend/app/services/games.py`, `backend/app/api/games.py`, `backend/tests/test_ai.py`, `app/lib/screens/home_screen.dart`, `app/lib/repositories/game_repository.dart`

### Commit

When this ticket is done, create a **new Git commit** for it. Do not mix unrelated tickets in the same commit. Put `S6-S2` in the message, for example `S6-S2: short summary`. Never commit `.env` or secrets.

---

## S6-S3 — Leaderboard screen

| Field          | Value |
| -------------- | ----- |
| **Type**       | feature |
| **Week**       | — |
| **Priority**   | Stretch |
| **Estimate**   | M |
| **Depends on** | S3-S1, S4-15 |

### New here: reusing patterns

By now you have built the full screen pattern several times: model, repository, provider, screen with loading, error, and empty states. The leaderboard is the same pattern on a new endpoint (`GET /api/leaderboard` from S3-S1)—a good test of whether your structure makes new screens cheap.

**Docs & tutorials:**

- [DataTable class](https://api.flutter.dev/flutter/material/DataTable-class.html) — tabular data
- [Work with long lists (Flutter cookbook)](https://docs.flutter.dev/cookbook/lists/long-lists) — the list alternative

### Your task

Add a leaderboard screen that shows the top 10 players. Your deliverable is a screen reachable from home.

### Instructions

1. Add `LeaderboardEntry` to `lib/models/`, `fetchLeaderboard()` to a new `lib/repositories/leaderboard_repository.dart`, and a `LeaderboardProvider`.
2. Create `lib/screens/leaderboard_screen.dart` with rank, username, wins, draws, losses; highlight the current user's row.
3. Handle loading, error, and empty states with the existing widgets; add pull to refresh.
4. Add a **Leaderboard** button on the home screen and the route.
5. Check your work: after several games between accounts, the ranking matches the backend data.

### Stay in scope

- Do not compute rankings in the client; the server already does.

### Hints

- Reuse `ErrorView` and the empty-state style from the history screen.

### Acceptance criteria

- [ ] The leaderboard shows server rankings with the current user highlighted
- [ ] Loading, error, and empty states are handled
- [ ] The screen follows the same layering as the history screen

### Suggested paths

`app/lib/models/leaderboard_entry.dart`, `app/lib/repositories/leaderboard_repository.dart`, `app/lib/providers/leaderboard_provider.dart`, `app/lib/screens/leaderboard_screen.dart`, `app/lib/screens/home_screen.dart`

### Commit

When this ticket is done, create a **new Git commit** for it. Do not mix unrelated tickets in the same commit. Put `S6-S3` in the message, for example `S6-S3: short summary`. Never commit `.env` or secrets.

---

## Related

- Index: [../README.md](../README.md)
- Previous tickets: [sprint-05-tickets.md](sprint-05-tickets.md)
