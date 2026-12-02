# FitArena Project Documentation

## 1. Project Planning

**Project:** FitArena  
**Project type:** Android-first competitive fitness MVP / Computer Science graduation project  
**Track:** Microsoft Machine Learning Engineer

### Problem statement

Friends need a simple way to measure and compare fitness activities while completing workouts on mobile devices. The MVP combines on-device pose tracking with private rooms and persistent results.

### Objectives

- Provide a responsive Flutter Android workout experience.
- Detect squat, push-up, jumping-jack and plank activity on-device.
- Count repetitions or hold duration and preserve a local session summary.
- Authenticate users and store device-reported workouts in PostgreSQL.
- Create and manage private rooms with invitation codes and leaderboard snapshots.
- Keep shared mobile/backend data models versioned and reviewable.

### Scope

The implementation supports a local/development deployment. It does not claim production anti-cheat verification, server-verified pose events, production hosting or commercial scale.

### Roles

The repository is organized for independent Mobile, Backend, AI/ML and shared-contract owners. Formal named team assignments, lecturer review notes and final grades are not stored in the repository.

### 14-day delivery tracks

1. Repository and foundation.
2. Versioned contracts and exercise reference engine.
3. Flutter workout UI and Android pose spike.
4. FastAPI authentication and PostgreSQL.
5. Workout and friends-room integration.
6. Automated testing and disposable PostgreSQL validation.
7. Final presentation, report and demo.

## 2. Requirements

### Stakeholders

- End users: register, track workouts and join rooms.
- Friends/groups: create or join private competitions.
- Development team: maintain the mobile app, backend and contracts.
- Instructor/evaluator: review implementation, tests and documentation.

### Functional requirements

| ID | Requirement | Status |
|---|---|---|
| FR-01 | Register and log in with an authenticated account | Implemented |
| FR-02 | Track Squat and Push-up reps with MediaPipe | Implemented |
| FR-03 | Track Jumping Jack reps and Plank hold duration | Implemented |
| FR-04 | Store completed workout records | Implemented |
| FR-05 | Create a private room and invite a friend | Implemented |
| FR-06 | Start and finish a room as its owner | Implemented |
| FR-07 | Submit a workout once and prevent duplicate submission | Implemented |
| FR-08 | Poll and display room member results | Implemented |
| FR-09 | Validate shared models in a versioned contract | Implemented |
| FR-10 | Provide live server-verified rep scoring | Planned |
| FR-11 | Persist and securely refresh login sessions | Planned |

### Non-functional requirements

- **Android-first:** Material 3 UI and Android CameraX/MediaPipe integration.
- **Privacy:** cameras and pose inference run locally; frames are not uploaded or saved by the documented MVP flow.
- **Security:** passwords use Argon2id, JWTs use HS256, room/workout operations require authentication, and secrets are environment-provided.
- **Reliability:** API/database operations use transactional commits and duplicate room-submission protection.
- **Usability:** responsive layouts, loading/empty/error states and keyboard-aware screens.
- **Maintainability:** modular Flutter features, FastAPI routers, shared contracts and migration files.
- **Testability:** unit, widget, contract and disposable-PostgreSQL test suites.

### Known constraints

- JWT access tokens expire after 900 seconds and are memory-only in the mobile app.
- Exercise results are device-reported and are not cryptographic or server-verified proof.
- Mobile pose accuracy depends on camera placement, visibility and movement quality.
- LAN HTTP is development-only; release mobile builds require HTTPS.

## 3. System Analysis and Design

### Use cases

- User registers or logs in.
- User starts a workout and enables the camera.
- The app identifies landmarks, counts repetitions or hold time, and produces a summary.
- User creates/joins a room and shares an invitation code.
- Room owner starts or finishes the competition.
- A member submits a completed workout to the active room.
- Members view refreshed per-exercise totals and overall placement ranks.

### Architecture

```mermaid
flowchart LR
    U[User] --> F[Flutter Android UI]
    F --> C[CameraX]
    C --> P[MediaPipe Pose]
    P --> E[Exercise state machines]
    E --> S[Local workout summary]
    F --> A[FastAPI]
    A --> AUTH[JWT and Argon2id]
    A --> W[Workouts]
    A --> R[Rooms]
    W --> DB[(PostgreSQL)]
    R --> DB
```

The native Android camera/pose pipeline is separated from the Python exercise reference engine. Python reference code is not executed on Android.

### Component diagram

- `apps/mobile`: presentation, API client, camera and pose/counting.
- `services/backend`: application factory, auth, workouts, rooms and database.
- `packages/contracts`: versioned wire models and generated schemas.
- `packages/exercise_engine`: deterministic offline Python reference.
- `ml`: datasets, evaluation and research placeholders; no private/large model is committed.
- `docs`: architecture decisions and milestone reports.
- `scripts`: local LAN backend startup.

### Database design

Current migrations include users, workout records and friends-room entities.

```mermaid
erDiagram
    USERS ||--o{ WORKOUT_RECORDS : creates
    USERS ||--o{ ROOM_MEMBERS : joins
    CHALLENGE_ROOMS ||--o{ ROOM_MEMBERS : contains
    CHALLENGE_ROOMS ||--o{ ROOM_SUBMISSIONS : receives
    WORKOUT_RECORDS ||--o| ROOM_SUBMISSIONS : may-submit

    USERS {
        uuid user_id PK
        varchar username
        text password_hash
        timestamptz created_at
    }
    WORKOUT_RECORDS {
        uuid workout_id PK
        uuid user_id FK
        varchar exercise
        varchar metric
        int reps
        int hold_ms
        int active_ms
        varchar source
    }
    CHALLENGE_ROOMS {
        uuid room_id PK
        uuid owner_id FK
        varchar invite_code
        varchar status
        int max_players
    }
    ROOM_MEMBERS {
        uuid room_id FK
        uuid user_id FK
    }
    ROOM_SUBMISSIONS {
        uuid room_id FK
        uuid workout_id FK
        uuid user_id FK
    }
```

The authoritative migration files are under `services/backend/alembic/versions/`; inspect and review them before deployment.

### Data flow

```text
Camera frame
  -> Android pose landmarks
  -> normalized exercise features
  -> repetition/hold state machine
  -> local workout result
  -> authenticated POST /api/v1/workouts
  -> PostgreSQL workout record
  -> room submission
  -> leaderboard snapshot
```

### Key sequence

```mermaid
sequenceDiagram
    actor A as Player
    participant M as Mobile app
    participant B as FastAPI
    participant D as PostgreSQL

    A->>M: Log in
    M->>B: POST auth
    B->>D: Verify/create user
    B-->>M: JWT
    A->>M: Finish workout
    M->>B: POST workout with JWT
    B->>D: Insert device-reported workout
    B-->>M: Workout ID and metrics
    A->>M: Submit to room
    M->>B: POST room submission
    B->>D: Check ownership, room and duplicate
    B-->>M: Updated room snapshot
    M-->>A: Refreshed leaderboard
```

### Room state model

```mermaid
stateDiagram-v2
    [*] --> Waiting
    Waiting --> Active: 2+ members, owner starts
    Active --> Completed: owner finishes
    Waiting --> [*]: not automatic
    Completed --> [*]
```

## 4. UI and UX

- Material 3, Android-first responsive layout.
- Brand assets are under `apps/mobile/assets/branding/`.
- Pages include Welcome, authentication, Home, workout setup/practice/summary, and room management.
- Loading, empty, error and retry states are used for room/API operations.
- Core layouts support small screens and enlarged text.
- Exact TalkBack/comprehensive accessibility acceptance testing remains follow-up work.

Wireframes and the team device screenshots are not committed as private/generated files. The running app is the source of current UI behavior.

## 5. Deployment

### Development deployment

- Flutter/Dart Android application.
- Docker-hosted PostgreSQL 17.
- FastAPI/Uvicorn on the development computer.
- Windows LAN HTTP, private/trusted network only.
- Migration opt-in with the repository script and explicit database review.

### Production requirements

- HTTPS with a trusted certificate.
- Restricted PostgreSQL network access and migration/runtime roles.
- Secure persistent token storage and refresh/revocation.
- Server-side pose-event validation and anti-replay controls.
- Secrets via deployment environment, never source control.
- Monitoring, backups and release pipeline.

No public deployed URL or production executable is claimed because none is configured in the repository.

## 6. Implementation and Source

See [CONTRIBUTING.md](../CONTRIBUTING.md) for workflow and [AGENTS.md](../AGENTS.md) for repository rules.

- Feature branches and pull requests are expected.
- Contract-breaking changes require a major version and coordinated rollout.
- `main` is the reviewed integration branch.
- Generated build outputs and private credentials must not be committed.
- CI runs backend, shared package, contract and disposable PostgreSQL validation.

## 7. API Documentation

- Health: `GET /api/v1/health`
- Authentication:
  - `POST /api/v1/auth/register`
  - `POST /api/v1/auth/token`
- Workouts:
  - `GET /api/v1/exercises`
  - `POST /api/v1/workouts`
  - `GET /api/v1/workouts?limit=30`
- Rooms:
  - `POST /api/v1/rooms`
  - `GET /api/v1/rooms`
  - `POST /api/v1/rooms/join`
  - `GET /api/v1/rooms/{room_id}`
  - `POST /api/v1/rooms/{room_id}/start`
  - `POST /api/v1/rooms/{room_id}/finish`
  - `POST /api/v1/rooms/{room_id}/submissions`

The configured application exposes Swagger/OpenAPI at `/docs` and `/openapi.json`.

## 8. Testing

See [TEST_PLAN.md](TEST_PLAN.md). Existing suites cover:

- Shared contract models and generated schemas.
- FastAPI authentication, users and migrations.
- Disposable PostgreSQL integration.
- Workout and room API behavior.
- Flutter widget flows, responsive layouts and pose counters.

## 9. Final Deliverables

- Source repository.
- Android debug APK build instructions.
- FastAPI and PostgreSQL implementation.
- Versioned API/JSON contracts.
- Installation and run documentation.
- Automated test suites.
- Architecture and milestone reports.
- Presentation outline and machine-learning slide plan.
- Presentation infographic.
- End-user manual and multiplayer demo guide.

See [Documentation index](README.md) for the complete submission map.
