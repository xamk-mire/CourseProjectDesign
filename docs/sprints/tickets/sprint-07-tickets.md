# Sprint 7 tickets — Optional: release builds and hardening

Backlog for the **optional** Sprint 7 ([index](../README.md)). Copy tickets into your issue tracker if you like; keep the IDs (`S7-01`, …) in branch and PR titles.

**This sprint is optional.** The core project ends with Milestone 3 in Sprint 6. Do Sprint 7 only if your course gives you the extra two weeks, or if you want installable builds and a tagged release. The **Must**, **Should**, and **Stretch** priorities below apply **within this sprint only**: if you start Sprint 7, do its Must tickets first.

## Your task for Sprint 7

The cafe is open downtown: the backend runs on Render, the scorebook lives in Neon, and two players can play from `flutter run` clients pointed at the cloud. Now the cafe gets a **grand opening**. Guests should be able to install the app, open it, and play—without editing settings, without your laptop running, and without being confused when the free-tier server needs a moment to wake up.

In Week 1 you bake the cloud URL into the app at **build time**, make the app **patient with slow cold starts**, produce an installable **Android APK** and a **Windows build**, and run a careful **end-to-end test** with two installed clients against the cloud. In Week 2 you **harden and polish**: a security review, a coverage report, deeper architecture and operations docs that extend the Sprint 6 ones, a README with a download section, a rehearsed release demo, and a tagged **v1.0.0 release** with the builds attached.

```text
flutter build apk     --release --dart-define=API_BASE_URL=https://<service>.onrender.com ──► app-release.apk ─┐
flutter build windows --release --dart-define=API_BASE_URL=https://<service>.onrender.com ──► Release\*.zip   ─┤
                                                                                                                ▼
                                       GitHub Release v1.0.0 ◄── tag   Two installed clients ──HTTPS──► Render ──► Neon
```

**Teaching rules:**

- **The API URL is configuration, not code.** Release builds get it from `--dart-define`; the settings override from S6-07 still wins.
- **Never commit build outputs** (`build/`, `.apk`, `.zip`) to Git; attach them to the GitHub Release instead.
- **Retry only safe requests automatically.** `GET` requests may be retried after a network error; `POST` requests (create game, submit move) must not be repeated silently.
- **Extend the core docs; do not fork them.** The Sprint 7 docs tickets add sections to the Sprint 6 documents instead of writing parallel versions.

### Prerequisites from Sprint 6

- The backend runs on Render at an HTTPS URL, connected to Neon, with migrations applied by `scripts/start.sh`.
- The settings screen points a client at the cloud, and two clients play a full game against it.
- `README.md`, `docs/deployment.md`, `docs/architecture.md`, `docs/deliverables.md`, and `docs/demo.md` exist.
- `flutter test` and `pytest` pass; CI is green.

If those are missing, finish [Sprint 6 tickets](sprint-06-tickets.md) first.

### What success looks like

When you finish Sprint 7, you should be able to demo:

1. A release APK installed on the Android emulator and a Windows release build, both built with the cloud URL, with no settings changed.
2. Opening the app while the Render service is asleep shows "Waking up the server…" instead of an error, and then continues normally.
3. Two players register (or log in) on the two installed clients, create and join a game by code, and play to a win and a draw against the cloud.
4. `docs/testing/e2e-cloud.md` records a passing end-to-end run, and `docs/security.md` lists protections and accepted risks.
5. The GitHub repository has a `v1.0.0` release with the APK and the Windows zip attached, and `docs/deliverables.md` marks the installable build as delivered.
6. `docs/architecture.md`, `docs/deployment.md`, and the README include the Sprint 7 extensions.
7. You present the release in about 10 minutes following the rehearsal section of `docs/demo.md`.

**Suggested demo flow:** show the architecture diagrams → open the release page → start the two installed clients (server waking up) → register and log in → create and join → play to a win → show History → show the CI runs and the Render dashboard → walk through `domain/rules.py` and `services/moves.py` → mention one security trade-off.

### New tools & technologies

| Tool / technology | Role in this sprint |
| ----------------- | ------------------- |
| **`--dart-define` / `String.fromEnvironment`** | Build-time configuration of the API URL |
| **Dio timeouts and retry** | Coping with cold starts and slow networks |
| **`flutter build apk` / `flutter build windows`** | Release builds |
| **`adb`** | Installing the APK on the emulator |
| **pytest-cov** | Coverage report for the backend tests |
| **pip-audit** | Checking Python dependencies for known vulnerabilities |
| **Mermaid (C4-style and sequence diagrams)** | Detailed architecture documentation |
| **GitHub Releases and tags** | Publishing v1.0.0 with downloadable builds |

*(Carried forward: everything from Sprints 1–6.)* See also the matching section in the [sprint index](../README.md).

### What you will learn

- Configure a client app per environment at build time
- Make a client resilient to slow or sleeping servers without hiding real errors
- Build, install, and distribute Android and Windows release builds
- Plan and record an end-to-end test across real clients and a real cloud
- Review an application's security honestly, including accepted risks
- Document operations: releases, rollback, secret rotation, teardown
- Present a release and handle a live demo going wrong

### Where the work goes

```text
app/lib/config.dart                    (S7-01)  build-time API URL
app/config/cloud.json                  (S7-01)  public cloud URL for --dart-define-from-file
app/lib/api/api_client.dart            (S7-02)  timeouts, retry for GET
app/lib/providers/health_provider.dart (S7-02)  warm-up
app/android/app/src/main/AndroidManifest.xml (S7-03)  INTERNET permission, app label
docs/testing/e2e-cloud.md              (S7-05)
docs/security.md                       (S7-06)
docs/testing/coverage.md               (S7-07)
docs/architecture.md                   (S7-08)  extends S6-09
docs/deployment.md                     (S7-09)  extends S6-08
README.md                              (S7-10)  extends S6-10
docs/demo.md                           (S7-11)  extends S6-13
docs/deliverables.md                   (S7-12)  updates S6-12
```

| Put this here | Not here |
| ------------- | -------- |
| The cloud URL (public) | `app/config/cloud.json` or the build command |
| Retry and timeout policy | `api/` layer, not individual screens |
| "Waking up" UI state | Providers and the auth gate |
| Release binaries | GitHub Release assets |
| Secrets | Still only `.env` and the Render dashboard |

### Out of scope

| Topic | When it arrives |
| ----- | --------------- |
| Google Cloud Run deployment | Stretch S7-S1 |
| AI opponent | Stretch S7-S2 |
| Leaderboard screen | Stretch S7-S3 (needs S4-S1) |
| Publishing to Google Play or the Microsoft Store | **Never Must** |
| iOS and macOS builds | **Do not build** (no Apple hardware required by the course) |
| Paid hosting tiers to avoid cold starts | **Do not build** |

### Week-by-week map

| Week  | Focus | Ticket IDs | Checkpoint |
| ----- | ----- | ---------- | ---------- |
| **1** | Cloud URL, cold starts, release builds, end-to-end test | S7-01 … S7-05 | Two installed release builds play a full game against the cloud |
| **2** | Security, coverage, documentation extensions, release demo, release | S7-06 … S7-12 | Release demo rehearsed; v1.0.0 published with builds |

### How the tickets fit together

```text
Week 1                                   Week 2
────────                                 ────────
S7-01 Build-time API URL                 S7-06 Security review
S7-02 Cold start and timeout handling    S7-07 Backend coverage and final test pass
S7-03 Android release APK                S7-08 Detailed architecture
S7-04 Windows release build              S7-09 Release and operations guide
S7-05 Cloud end-to-end test              S7-10 README release polish
                                         S7-11 Release demo rehearsal
                                         S7-12 Version 1.0.0 release
```

Do **Must** tickets first, then **Should** (S7-07), then **Stretch** if you have time.

**How to read each ticket:** **New here** explains the concept and lists **Docs & tutorials**. **Your task** states the deliverable. **Instructions** walk through the work. **Stay in scope** keeps later work out of this ticket. **Commit** means create a new Git commit when the ticket is done (ticket ID in the message).

### Ticket index

| ID | Title | Week | Priority | Estimate |
| -- | ----- | ---- | -------- | -------- |
| [S7-01](#s7-01--build-time-api-url) | Build-time API URL | 1 | Must | S |
| [S7-02](#s7-02--cold-start-and-timeout-handling) | Cold start and timeout handling | 1 | Must | M |
| [S7-03](#s7-03--android-release-apk) | Android release APK | 1 | Must | M |
| [S7-04](#s7-04--windows-release-build) | Windows release build | 1 | Must | M |
| [S7-05](#s7-05--cloud-end-to-end-test) | Cloud end-to-end test | 1 | Must | M |
| [S7-06](#s7-06--security-review) | Security review | 2 | Must | M |
| [S7-07](#s7-07--backend-coverage-and-final-test-pass) | Backend coverage and final test pass | 2 | Should | S |
| [S7-08](#s7-08--detailed-architecture) | Detailed architecture | 2 | Must | M |
| [S7-09](#s7-09--release-and-operations-guide) | Release and operations guide | 2 | Must | M |
| [S7-10](#s7-10--readme-release-polish) | README release polish | 2 | Must | S |
| [S7-11](#s7-11--release-demo-rehearsal) | Release demo rehearsal | 2 | Must | S |
| [S7-12](#s7-12--version-100-release) | Version 1.0.0 release | 2 | Must | S |
| [S7-S1](#s7-s1--google-cloud-run-deployment) | Google Cloud Run deployment | — | Stretch | L |
| [S7-S2](#s7-s2--ai-opponent) | AI opponent | — | Stretch | L |
| [S7-S3](#s7-s3--leaderboard-screen) | Leaderboard screen | — | Stretch | M |

---

## S7-01 — Build-time API URL

| Field          | Value |
| -------------- | ----- |
| **Type**       | feature |
| **Week**       | 1 |
| **Priority**   | Must |
| **Estimate**   | S |
| **Depends on** | Sprint 6 complete |

### New here: compile-time environment values

`--dart-define=API_BASE_URL=https://...` passes a value into the Dart compiler. In code, `const String.fromEnvironment('API_BASE_URL')` reads it; if you did not pass it, you get an empty string. The value is fixed inside the built app, so one command produces "the cloud build" and another "the local build" from the same code.

For longer configs, `--dart-define-from-file=config/cloud.json` reads the values from a JSON file. The cloud URL is **public**, so committing that file is fine—but never put secrets in it; anything compiled into an app can be extracted.

The final priority order for the URL:

| Source | Priority |
| ------ | -------- |
| Saved override from the settings screen (if S6-07 was built) | 1 |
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

- Leave cold-start handling to S7-02 and release builds to S7-03 and S7-04.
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

When this ticket is done, create a **new Git commit** for it. Do not mix unrelated tickets in the same commit. Put `S7-01` in the message, for example `S7-01: short summary`. Never commit `.env` or secrets.

---

## S7-02 — Cold start and timeout handling

| Field          | Value |
| -------------- | ----- |
| **Type**       | feature |
| **Week**       | 1 |
| **Priority**   | Must |
| **Estimate**   | M |
| **Depends on** | S7-01 |

### New here: timeouts, retries, and honest waiting

A free Render service that has been idle needs a while to start. With the Sprint 1 settings (5-second connect timeout), the first request fails and the user sees "Cannot reach the server". The fix is a combination of three things:

| Technique | Where | Rule |
| --------- | ----- | ---- |
| **Warm-up** | App start | Call `GET /health` with a long timeout (for example 90 s) and show "Waking up the server…" |
| **Timeouts** | `ApiClient` | Reasonable connect and receive timeouts so a dead network fails eventually |
| **Retry with backoff** | `ApiClient` | Retry `GET` requests up to 2 times after network errors (wait 1 s, then 3 s) |

Only `GET` is retried automatically. If a `POST /moves` timed out, the move may already be saved—retrying could send it twice. Instead, the game provider reloads the game to see the truth (as in S5-06).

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
4. If warm-up finally fails, show `ErrorView` with Retry (S5-11).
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

When this ticket is done, create a **new Git commit** for it. Do not mix unrelated tickets in the same commit. Put `S7-02` in the message, for example `S7-02: short summary`. Never commit `.env` or secrets.

---

## S7-03 — Android release APK

| Field          | Value |
| -------------- | ----- |
| **Type**       | chore |
| **Week**       | 1 |
| **Priority**   | Must |
| **Estimate**   | M |
| **Depends on** | S7-02 |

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

- Leave the Windows build to S7-04 and the formal test run to S7-05.
- Do not commit the APK; it is attached to the release in S7-12.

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

When this ticket is done, create a **new Git commit** for it. Do not mix unrelated tickets in the same commit. Put `S7-03` in the message, for example `S7-03: short summary`. Never commit `.env` or secrets.

---

## S7-04 — Windows release build

| Field          | Value |
| -------------- | ----- |
| **Type**       | chore |
| **Week**       | 1 |
| **Priority**   | Must |
| **Estimate**   | M |
| **Depends on** | S7-02 |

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
5. Check your work: the extracted app shows the right window title, reaches the cloud, and plays a game against the emulator APK from S7-03.

### Stay in scope

- Leave MSIX installers and the Microsoft Store out (**Never Must**).
- Do not commit the zip; it is attached to the release in S7-12.

### Hints

- If you cannot build Windows apps on your machine, a Chrome client built with the cloud URL is an acceptable second client—write that down in S7-05.

### Acceptance criteria

- [ ] The Windows release runs from an extracted zip outside the repository
- [ ] It uses the cloud URL and plays a full game
- [ ] The window title says "Tic-Tac-Toe"
- [ ] The zip is not committed to Git

### Suggested paths

`app/windows/runner/main.cpp`, `app/windows/runner/Runner.rc`

### Commit

When this ticket is done, create a **new Git commit** for it. Do not mix unrelated tickets in the same commit. Put `S7-04` in the message, for example `S7-04: short summary`. Never commit `.env` or secrets.

---

## S7-05 — Cloud end-to-end test

| Field          | Value |
| -------------- | ----- |
| **Type**       | test |
| **Week**       | 1 |
| **Priority**   | Must |
| **Estimate**   | M |
| **Depends on** | S7-03, S7-04 |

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

- Leave writing up security risks to S7-06; note security-looking problems here and link them.

### Hints

- Use fresh usernames for each run (for example `e2e1_alice`) so old data does not hide bugs.

### Acceptance criteria

- [ ] The plan has at least 15 cases covering the listed areas
- [ ] Every case has a recorded result with date and build information
- [ ] Failures were fixed or documented as known limitations

### Suggested paths

`docs/testing/e2e-cloud.md`

### Commit

When this ticket is done, create a **new Git commit** for it. Do not mix unrelated tickets in the same commit. Put `S7-05` in the message, for example `S7-05: short summary`. Never commit `.env` or secrets.

---

## S7-06 — Security review

| Field          | Value |
| -------------- | ----- |
| **Type**       | docs |
| **Week**       | 2 |
| **Priority**   | Must |
| **Estimate**   | M |
| **Depends on** | S7-05 |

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

When this ticket is done, create a **new Git commit** for it. Do not mix unrelated tickets in the same commit. Put `S7-06` in the message, for example `S7-06: short summary`. Never commit `.env` or secrets.

---

## S7-07 — Backend coverage and final test pass

| Field          | Value |
| -------------- | ----- |
| **Type**       | test |
| **Week**       | 2 |
| **Priority**   | Should |
| **Estimate**   | S |
| **Depends on** | S7-06 |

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

When this ticket is done, create a **new Git commit** for it. Do not mix unrelated tickets in the same commit. Put `S7-07` in the message, for example `S7-07: short summary`. Never commit `.env` or secrets.

---

## S7-08 — Detailed architecture

| Field          | Value |
| -------------- | ----- |
| **Type**       | docs |
| **Week**       | 2 |
| **Priority**   | Must |
| **Estimate**   | M |
| **Depends on** | S6-09, S7-05 |

### New here: explaining a system at several zoom levels

The Sprint 6 overview (S6-09) shows the parts and layers. The **C4 model** adds a consistent set of zoom levels: **context** (who uses the system and what it talks to), **containers** (apps and databases), and **components** (the main parts inside one container). Extra **sequence diagrams** show the flows people ask about after the move flow: logging in and joining a game.

| Diagram | Shows |
| ------- | ----- |
| Context | Players, the Flutter app, the cloud backend |
| Container | Flutter app (release builds), FastAPI on Render, PostgreSQL on Neon, GitHub Actions, GitHub Releases |
| Component (backend) | Routers, services, repositories, `domain/rules.py`, the error handler |
| Sequence: login | Form → `POST /api/auth/login` → JWT → `TokenStorage` → interceptor |
| Sequence: join | Code → `POST /api/games/{code}/join` → lock → `in_progress` → creator's next poll |

**Docs & tutorials:**

- [The C4 model](https://c4model.com/) — context, container, component
- [Mermaid C4 diagrams](https://mermaid.js.org/syntax/c4.html) — C4 syntax (or use flowcharts)
- [Mermaid sequence diagrams](https://mermaid.js.org/syntax/sequenceDiagram.html) — login and join flows

### Your task

Extend `docs/architecture.md` with C4 context, container, and backend component views and two more sequence diagrams. Your deliverable is a detailed architecture section added to the Sprint 6 document.

### Instructions

1. Add a **Detailed views** section to `docs/architecture.md` below the Sprint 6 content, with a C4 **context** and **container** diagram.
2. Add a backend **component** diagram that names the routers, services, repositories, the rules module, and the global error handler.
3. Add sequence diagrams for **login** (including where the token is stored) and **joining a game** (including the row lock and the creator's next poll).
4. Extend **Key decisions** with the Sprint 7 choices: build-time URL with a settings override, `GET`-only retries, release builds signed with the debug key, and `shared_preferences` for the token (link `docs/security.md`).
5. Check your work: all diagrams render on GitHub, and the Sprint 6 diagrams still match the code.

### Stay in scope

- Do not duplicate the Sprint 6 diagrams; extend or link them.
- Leave operations and release steps to S7-09.

### Hints

- If Mermaid's C4 syntax renders badly on GitHub, draw the same boxes with a flowchart and label the levels.

### Acceptance criteria

- [ ] Context, container, and backend component diagrams render on GitHub
- [ ] Login and join sequence diagrams are added
- [ ] Key decisions include the Sprint 7 choices with reasons

### Suggested paths

`docs/architecture.md`

### Commit

When this ticket is done, create a **new Git commit** for it. Do not mix unrelated tickets in the same commit. Put `S7-08` in the message, for example `S7-08: short summary`. Never commit `.env` or secrets.

---

## S7-09 — Release and operations guide

| Field          | Value |
| -------------- | ----- |
| **Type**       | docs |
| **Week**       | 2 |
| **Priority**   | Must |
| **Estimate**   | M |
| **Depends on** | S6-08, S7-04 |

### New here: operations documentation

The Sprint 6 deployment instructions (S6-08) answer "how do we deploy from zero?" An operations guide answers what comes after: how to **build the clients** for the cloud, **redeploy**, **roll back** a bad release, **rotate** a leaked secret, and **shut everything down** when the course ends. Render keeps previous deploys, so a rollback is a click—if someone knows where to click.

**Docs & tutorials:**

- [Render — Rollbacks](https://render.com/docs/rollbacks) — returning to a previous deploy
- [Neon — Manage roles and passwords](https://neon.com/docs/manage/roles) — resetting a database password
- [Render — Environment variables and secrets](https://render.com/docs/configure-environment-variables) — updating secrets

### Your task

Extend `docs/deployment.md` with release build commands, operations, and teardown. Your deliverable is a deployment guide that covers the whole life of the service.

### Instructions

1. Add **Building the clients**: the exact `flutter build apk` and `flutter build windows` commands with `--dart-define-from-file=config/cloud.json` (S7-01), and where the outputs land.
2. Add **Operations**: redeploy, rollback, rotating `JWT_SECRET` (logs everyone out) and the Neon password, reading logs, and what cold starts look like in the app after S7-02.
3. Add **Teardown**: how to suspend or delete the Render service and Neon project after the course.
4. Update the Sprint 6 sections where Sprint 7 changed something (for example, release builds no longer need the settings screen).
5. Check your work: a classmate follows the build and rollback steps (or reviews them step by step) and finds no missing step.

### Stay in scope

- Leave Google Cloud Run to stretch S7-S1, documented in a separate file.
- Do not rewrite the Sprint 6 setup sections; extend them.

### Hints

- Include screenshots of the key Render settings, cropped so no secret values are visible.

### Acceptance criteria

- [ ] Client build commands for the cloud are included
- [ ] Redeploy, rollback, secret rotation, and teardown are documented
- [ ] The Sprint 6 sections still read correctly with the additions
- [ ] No secret values appear anywhere

### Suggested paths

`docs/deployment.md`, `docs/images/`

### Commit

When this ticket is done, create a **new Git commit** for it. Do not mix unrelated tickets in the same commit. Put `S7-09` in the message, for example `S7-09: short summary`. Never commit `.env` or secrets.

---

## S7-10 — README release polish

| Field          | Value |
| -------------- | ----- |
| **Type**       | docs |
| **Week**       | 2 |
| **Priority**   | Must |
| **Estimate**   | S |
| **Depends on** | S6-10, S7-09 |

### New here: a README that sells the release

The Sprint 6 README (S6-10) gets a newcomer running from source. With installable builds, most visitors do not want the source at all—they want to **download and play**. A screenshot near the top shows the result instantly, and a **Download** section next to it turns the README into the release's landing page.

**Docs & tutorials:**

- [About READMEs (GitHub)](https://docs.github.com/en/repositories/managing-your-repositorys-settings-and-features/customizing-your-repository/about-readmes) — what belongs there
- [Basic writing and formatting syntax (GitHub)](https://docs.github.com/en/get-started/writing-on-github/getting-started-with-writing-and-formatting-on-github/basic-writing-and-formatting-syntax) — images, tables, links

### Your task

Add a screenshot, badges, and a **Download** section to the README without breaking the Sprint 6 setup instructions. Your deliverable is a README that presents the release.

### Instructions

1. Add a screenshot of two clients side by side directly under the title, and CI badges for every workflow.
2. Add **Download** after the pitch: links to the v1.0.0 release (filled in by S7-12), install steps for the APK and the Windows zip, and the note that the builds talk to the cloud.
3. Add **Known limitations** as a short list linking `docs/deliverables.md` and `docs/security.md`.
4. Check that the Sprint 6 **Quick start** and **Running the tests** sections still work from a fresh clone.
5. Check your work: a classmate who has never seen the project explains what it does and how to install it after reading only the README.

### Stay in scope

- Leave release notes to S7-12.
- Do not move the setup instructions out of the README.

### Hints

- Keep images small (under about 300 KB) and store them in `docs/images/`.

### Acceptance criteria

- [ ] A screenshot and badges appear at the top
- [ ] The Download section explains how to install both builds
- [ ] The Sprint 6 setup instructions still work

### Suggested paths

`README.md`, `docs/images/`

### Commit

When this ticket is done, create a **new Git commit** for it. Do not mix unrelated tickets in the same commit. Put `S7-10` in the message, for example `S7-10: short summary`. Never commit `.env` or secrets.

---

## S7-11 — Release demo rehearsal

| Field          | Value |
| -------------- | ----- |
| **Type**       | docs |
| **Week**       | 2 |
| **Priority**   | Must |
| **Estimate**   | S |
| **Depends on** | S6-13, S7-10 |

### New here: rehearsing with a timer

The Sprint 6 demo guide (S6-13) runs from `flutter run` clients. A release demo uses the **installed** builds instead, and it usually has a fixed slot (about 10 minutes). **Timed sections** keep you from spending eight minutes on setup, and a short **recorded video** made during rehearsal is the last fallback if everything breaks.

| Section | Time |
| ------- | ---- |
| Problem and goal | 1 min |
| Architecture | 2 min |
| Live two-client game on installed builds | 3 min |
| History and CI | 1 min |
| Code highlights: `domain/rules.py`, `services/moves.py`, the auth interceptor | 2 min |
| Lessons learned and limitations | 1 min |

**Docs & tutorials:**

- [Flutter CLI reference](https://docs.flutter.dev/reference/flutter-cli) — commands you may need under pressure
- [Render — Logs](https://render.com/docs/logging) — showing live server activity during the demo

### Your task

Add a timed **Release demo** section to `docs/demo.md` using the installed builds, record a backup video, and rehearse twice. Your deliverable is a timed, rehearsed release demo.

### Instructions

1. Add **Release demo** to `docs/demo.md` with the timed sections above, using the installed APK as client A and the Windows build as client B.
2. Update **Before the demo** for the installed builds: open the app 2 minutes early (it shows "Waking up the server…" after S7-02), close notifications, zoom the IDE font.
3. Record a 2–3 minute screen video of a full game between the two installed clients; store it outside the repository (for example a course drive) and link it.
4. Rehearse twice with a timer and adjust the sections to fit 10 minutes.
5. Check your work: a rehearsal runs from start to finish in 10 minutes or less without improvising.

### Stay in scope

- Keep the Sprint 6 demo steps; the release demo is an added section.
- Do not add new features during demo week; fix only bugs found in rehearsal.

### Hints

- Use two pre-registered demo accounts so you do not type passwords in front of the audience.

### Acceptance criteria

- [ ] `docs/demo.md` has a timed release demo that fits 10 minutes
- [ ] A recorded backup video exists and is linked
- [ ] At least two rehearsals are done

### Suggested paths

`docs/demo.md`

### Commit

When this ticket is done, create a **new Git commit** for it. Do not mix unrelated tickets in the same commit. Put `S7-11` in the message, for example `S7-11: short summary`. Never commit `.env` or secrets.

---

## S7-12 — Version 1.0.0 release

| Field          | Value |
| -------------- | ----- |
| **Type**       | chore |
| **Week**       | 2 |
| **Priority**   | Must |
| **Estimate**   | S |
| **Depends on** | S6-12, S7-11 |

### New here: tags and GitHub Releases

A **Git tag** marks one commit as a version, for example `v1.0.0`. A **GitHub Release** is a page built on a tag with release notes and downloadable **assets** (your APK and Windows zip). Using **semantic versioning** (`MAJOR.MINOR.PATCH`) tells people what changed: `1.0.0` means "first complete version".

The deliverables checklist from S6-12 already maps the brief to evidence. With a release, deliverable 4 (an installable Android or Windows app) moves from "optional" to **delivered**, with the release page as its evidence.

**Docs & tutorials:**

- [Managing releases in a repository (GitHub)](https://docs.github.com/en/repositories/releasing-projects-on-github/managing-releases-in-a-repository) — creating a release with assets
- [Git — Tagging](https://git-scm.com/book/en/v2/Git-Basics-Tagging) — annotated tags
- [Semantic Versioning](https://semver.org/) — what version numbers mean

### Your task

Tag `v1.0.0`, publish a GitHub Release with the APK and Windows zip, and update the deliverables checklist. Your deliverable is the published v1.0.0 release.

### Instructions

1. Make sure `main` is green in CI, Render runs the latest commit, and `pubspec.yaml` says `1.0.0+1`. Set the FastAPI `version` to `1.0.0`.
2. Rebuild the APK and Windows zip from this exact commit (S7-03 and S7-04 commands). Rename them `tictactoe-1.0.0.apk` and `tictactoe-windows-1.0.0.zip`.
3. Create an annotated tag: `git tag -a v1.0.0 -m "Version 1.0.0"` and `git push origin v1.0.0`.
4. On GitHub, create a release from the tag with notes: features, how to install each build, the cloud URL, known limitations, and a link to `docs/deliverables.md`. Attach both files.
5. In `docs/deliverables.md`, mark deliverable 4 as delivered with a link to the release, and add `docs/testing/e2e-cloud.md` and `docs/testing/coverage.md` (if you did S7-07) to deliverable 6.
6. Fill in the README **Download** link (S7-10).
7. Check your work: download both assets from the release page on a different machine or folder, install them, and play one game against the cloud.

### Stay in scope

- Do not commit the binaries to the repository; they live only on the release.

### Hints

- If you find a bug after tagging, fix it and release `v1.0.1`—do not move an existing tag.

### Acceptance criteria

- [ ] Tag `v1.0.0` points at a commit with green CI
- [ ] The release has the APK and Windows zip attached
- [ ] Release notes include install steps, limitations, and a link to the deliverables checklist
- [ ] `docs/deliverables.md` marks the installable build as delivered
- [ ] The downloaded builds play against the cloud

### Suggested paths

`README.md`, `docs/deliverables.md`, `app/pubspec.yaml`, `backend/app/main.py`

### Commit

When this ticket is done, create a **new Git commit** for it. Do not mix unrelated tickets in the same commit. Put `S7-12` in the message, for example `S7-12: short summary`. Never commit `.env` or secrets.

---

## Stretch tickets

Optional extras after Must/Should. Same ticket shape; skip them if you are out of time.

## S7-S1 — Google Cloud Run deployment

| Field          | Value |
| -------------- | ----- |
| **Type**       | chore |
| **Week**       | — |
| **Priority**   | Stretch |
| **Estimate**   | L |
| **Depends on** | S7-09 |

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

When this ticket is done, create a **new Git commit** for it. Do not mix unrelated tickets in the same commit. Put `S7-S1` in the message, for example `S7-S1: short summary`. Never commit `.env` or secrets.

---

## S7-S2 — AI opponent

| Field          | Value |
| -------------- | ----- |
| **Type**       | feature |
| **Week**       | — |
| **Priority**   | Stretch |
| **Estimate**   | L |
| **Depends on** | S7-05 |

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

When this ticket is done, create a **new Git commit** for it. Do not mix unrelated tickets in the same commit. Put `S7-S2` in the message, for example `S7-S2: short summary`. Never commit `.env` or secrets.

---

## S7-S3 — Leaderboard screen

| Field          | Value |
| -------------- | ----- |
| **Type**       | feature |
| **Week**       | — |
| **Priority**   | Stretch |
| **Estimate**   | M |
| **Depends on** | S4-S1, S5-12 |

### New here: reusing patterns

By now you have built the full screen pattern several times: model, repository, provider, screen with loading, error, and empty states. The leaderboard is the same pattern on a new endpoint (`GET /api/leaderboard` from S4-S1)—a good test of whether your structure makes new screens cheap.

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

When this ticket is done, create a **new Git commit** for it. Do not mix unrelated tickets in the same commit. Put `S7-S3` in the message, for example `S7-S3: short summary`. Never commit `.env` or secrets.

---

## Related

- Index: [../README.md](../README.md)
- Previous tickets: [sprint-06-tickets.md](sprint-06-tickets.md)
