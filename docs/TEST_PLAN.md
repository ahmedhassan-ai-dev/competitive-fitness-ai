# FitArena Test Plan

## 1. Scope

The test plan covers authentication, contracts, workout tracking, room lifecycle, mobile UI and database migration behavior. It does not claim held-out pose accuracy, penetration testing or production load validation.

## 2. Test Levels

| Level | Location | Purpose |
|---|---|---|
| Unit | Python and Flutter test directories | Individual functions, models and widgets |
| Contract | `packages/contracts/tests` | Wire shape, JSON schema, OpenAPI and semantic rules |
| Integration | `services/backend/integration_tests` | Disposable PostgreSQL/auth/migration behavior |
| Widget/device | `apps/mobile/test` | Navigation, responsive UI and Android pose/counter behavior |
| Manual end-to-end | Two Android phones + LAN backend | Account, room, workout and leaderboard flow |

## 3. Automated Cases

| Area | Key coverage | Evidence |
|---|---|---|
| Contracts | Auth/workout/room schemas, unknown fields, replay and lifecycle rules | Contract test suite |
| Authentication | Register/login, Argon2id, JWT claims, expiry and protected routes | Backend auth tests |
| Database | ORM/migration consistency, upgrade/downgrade/re-upgrade | Disposable PostgreSQL runner |
| Workouts | Ownership, metric validation, creation and history | Workout route tests |
| Rooms | Create/join/start/finish, membership, duplicate submission and owner rules | Room route tests |
| Mobile UI | Welcome, auth forms, workout flow, responsive layouts and room states | Flutter widget tests |
| Pose | Squat/push-up reps, missing landmarks and additional exercise trackers | Flutter pose/tracker tests |
| CI | Ruff, pytest, contracts and Docker/PostgreSQL gate | `.github/workflows/backend-ci.yml` |

## 4. Commands

Run Flutter checks from `apps/mobile`:

```powershell
flutter analyze --no-pub
flutter test --no-pub
dart format --output=none --set-exit-if-changed lib test
flutter build apk --debug
```

Run backend and contract checks from the repository root:

```powershell
& .\services\backend\.venv\Scripts\python.exe -m pytest -c services/backend/pyproject.toml -q
& .\services\backend\.venv\Scripts\python.exe -m ruff check --config services/backend/pyproject.toml services/backend/app services/backend/tests services/backend/alembic services/backend/testing services/backend/integration_tests packages/contracts packages/exercise_engine
& .\services\backend\.venv\Scripts\python.exe -m ruff format --check --config services/backend/pyproject.toml services/backend/app services/backend/tests services/backend/alembic services/backend/testing services/backend/integration_tests
```

Run the disposable PostgreSQL suite from `services/backend`:

```powershell
& .\.venv\Scripts\python.exe -m testing.postgres
```

These commands require the dependencies and services documented in the main README.

## 5. Manual User-Acceptance Test

| ID | Scenario | Steps | Expected result |
|---|---|---|---|
| UAT-01 | Registration | Create an account on a physical device | Account is created and JWT login succeeds |
| UAT-02 | Login | Log in with valid credentials | Home screen opens |
| UAT-03 | Invalid login | Submit wrong credentials | Generic authentication error is shown |
| UAT-04 | Squat tracking | Enable camera, perform several deep squats | Reps are counted only when the movement cycles |
| UAT-05 | Push-up tracking | Enable camera, perform push-ups in a clear side view | Reps are counted with the visible landmarks |
| UAT-06 | Pose failure | Occlude or hide required joints | Confidence/missing-pose feedback is shown and no false motion is assumed |
| UAT-07 | Room create | Create a room on Phone A | Room status and invite code are shown |
| UAT-08 | Room join | Join from Phone B | Both phones show two members |
| UAT-09 | Unauthorized room action | Attempt owner-only action on a non-owner account | HTTP 403/error and unchanged room state |
| UAT-10 | Start room | Owner starts after two members join | Room becomes active |
| UAT-11 | Workout submit | Complete and submit a workout | Workout is owned, persisted once and reflected in room totals |
| UAT-12 | Duplicate submit | Retry or tap submit twice | One workout submission is stored; retry remains safe |
| UAT-13 | Network loss | Disconnect backend or Wi-Fi during submission | Error/retry state is shown; no success is fabricated |
| UAT-14 | Finish room | Owner finishes an active room | Room becomes completed and new submissions are rejected |
| UAT-15 | Refresh | Open room details after changes | Snapshot reflects server values within the 4-second refresh |

## 6. Entry and Exit Criteria

### Entry

- Environment settings are present.
- Docker/PostgreSQL is running.
- Backend migrations have been reviewed and applied.
- Flutter dependencies and Android SDK are available.

### Exit

- Automated suites pass or failures are documented.
- Manual UAT cases are recorded with pass/fail evidence.
- No real credentials or private data are in source control.
- Remaining pose accuracy, security and deployment risks are explicitly noted.

## 7. Defect Reporting

For each defect, record:

- Reproduction steps.
- Environment/device/backend version.
- Expected and actual behavior.
- Screenshots or logs with secrets removed.
- Severity and proposed fix.
- Retest result.

At submission, no unresolved defect report or bug-resolution history is embedded in the repository. The team should attach current local evidence to the final report.
