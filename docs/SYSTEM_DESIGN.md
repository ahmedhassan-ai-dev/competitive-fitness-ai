# FitArena System Analysis and Design

## Problem statement

Users need local, understandable fitness movement analysis and friends need measurable private challenges. The system must combine Android computer vision, a persistent API and shared wire contracts without overstating pose or anti-cheat accuracy.

## Software architecture

```mermaid
flowchart LR
    A[Flutter Android UI] --> B[CameraX]
    B --> C[MediaPipe Pose]
    C --> D[Normalized landmarks]
    D --> E[Exercise state machine]
    E --> F[Local workout result]
    A --> G[FastAPI REST API]
    G --> H[JWT and Argon2id]
    G --> I[Workout service]
    G --> J[Room service]
    I --> K[(PostgreSQL)]
    J --> K
```

The architecture is modular, not a microservice deployment. Shared schemas coordinate Flutter and FastAPI.

## Component diagram

```mermaid
flowchart TB
    subgraph Mobile
        UI[Flutter UI]
        CAM[CameraX]
        MP[MediaPipe]
        ENG[Exercise state machines]
        API[Fitness API client]
    end
    subgraph Backend
        FAST[FastAPI]
        AUTH[Authentication]
        WORK[Workout routes]
        ROOM[Room routes]
        DB[(PostgreSQL)]
    end
    subgraph Shared
        CON[Versioned contracts]
        REF[Python reference engine]
    end
    UI --> CAM --> MP --> ENG
    ENG --> UI
    UI --> API --> FAST
    FAST --> AUTH
    FAST --> WORK
    FAST --> ROOM
    WORK --> DB
    ROOM --> DB
    CON --> API
    CON --> FAST
    REF --> ENG
```

## Logical data model

```mermaid
erDiagram
    USERS ||--o{ WORKOUT_RECORDS : owns
    USERS ||--o{ ROOM_MEMBERS : joins
    CHALLENGE_ROOMS ||--o{ ROOM_MEMBERS : contains
    CHALLENGE_ROOMS ||--o{ ROOM_SUBMISSIONS : receives
    WORKOUT_RECORDS ||--o| ROOM_SUBMISSIONS : references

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
        timestamptz created_at
    }
    CHALLENGE_ROOMS {
        uuid room_id PK
        uuid owner_id FK
        varchar title
        varchar invite_code
        varchar status
        int max_players
        timestamptz started_at
        timestamptz finished_at
    }
    ROOM_MEMBERS {
        uuid room_id PK,FK
        uuid user_id PK,FK
        varchar display_name
    }
    ROOM_SUBMISSIONS {
        uuid room_id FK
        uuid workout_id PK,FK
        uuid user_id FK
    }
```

Authoritative migrations are in `services/backend/alembic/versions/`.

## Data flow diagram

```mermaid
flowchart LR
    U[User] -->|Camera| C[Camera frame]
    C -->|Frames| MP[MediaPipe landmarks]
    MP -->|Normalized joints| EX[Exercise engine]
    EX -->|Workout summary| M[Flutter app]
    M -->|Bearer request| API[FastAPI]
    API -->|Validated record| DB[(PostgreSQL)]
    DB -->|Snapshot| API
    API -->|Room leaderboard| M
```

## Sequence diagram

```mermaid
sequenceDiagram
    actor User
    participant App as Flutter app
    participant Api as FastAPI
    participant Db as PostgreSQL
    participant Camera as CameraX and MediaPipe

    User->>App: Choose exercise and start
    App->>Camera: Request camera
    Camera-->>App: Landmark frames
    App->>App: Count repetitions or hold duration
    User->>App: Finish workout
    App->>Api: POST workout with bearer token
    Api->>Db: Insert device-reported record
    Db-->>Api: Workout ID
    Api-->>App: Workout response
    App->>Api: POST room submission
    Api->>Db: Check membership and ownership
    Db-->>Api: Updated snapshot
    Api-->>App: Room view
```

## Activity diagram

```mermaid
flowchart TD
    A[Start workout] --> B[Enable camera]
    B --> C{Pose usable?}
    C -->|No| D[Show missing-pose feedback]
    D --> C
    C -->|Yes| E[Calculate exercise features]
    E --> F{Complete movement?}
    F -->|No| C
    F -->|Yes| G[Update local count]
    G --> H{Finish workout?}
    H -->|No| C
    H -->|Yes| I[Create workout summary]
    I --> J{Submit to room?}
    J -->|No| K[Return to home]
    J -->|Yes| L[Post to room API]
    L --> M{Success?}
    M -->|Yes| N[Show submitted]
    M -->|No| O[Show retry]
```

## Room state diagram

```mermaid
stateDiagram-v2
    [*] --> Waiting
    Waiting --> Active: Owner starts with at least two members
    Active --> Completed: Owner finishes
    Completed --> [*]
    Waiting --> Waiting: Member joins
    Active --> Active: Member submits workout
```

## Class diagram

```mermaid
classDiagram
    class PoseFrame {
        +timestamp_ms
        +landmarks
    }
    class ExerciseEngine {
        <<interface>>
        +process(PoseFrame) EngineOutput
        +reset()
    }
    class ReferenceEngine {
        +process(PoseFrame) EngineOutput
        +reset()
    }
    class WorkoutRecord {
        +UUID workout_id
        +exercise
        +reps
        +hold_ms
        +active_ms
        +source
    }
    class ChallengeRoom {
        +UUID room_id
        +status
        +invite_code
        +max_players
    }
    class RoomMember {
        +UUID room_id
        +UUID user_id
    }
    class RoomSubmission {
        +UUID room_id
        +UUID workout_id
        +UUID user_id
    }
    ExerciseEngine <|.. ReferenceEngine
    ChallengeRoom *-- RoomMember
    ChallengeRoom o-- RoomSubmission
    WorkoutRecord o-- RoomSubmission
```

## Deployment diagram

```mermaid
flowchart LR
    subgraph Android device
        Flutter[Flutter application]
        Camera[CameraX]
        Pose[MediaPipe Lite model]
    end
    subgraph Development PC
        Uvicorn[FastAPI and Uvicorn]
        Docker[Docker Desktop]
        PG[(PostgreSQL 17)]
    end
    Flutter -->|LAN HTTP debug| Uvicorn
    Camera --> Pose --> Flutter
    Uvicorn --> PG
    Docker --> PG
```

Production deployment requires HTTPS, a hosted API, restricted database access and controlled secrets.

## UI wireframe overview

The current implementation uses responsive Material 3 screens. The main navigation and states are:

```text
Welcome
  ├── Register
  ├── Log in
  └── Explore demo

Home
  ├── Start workout
  │     ├── Exercise selection
  │     ├── Preparation
  │     ├── Practice / camera
  │     └── Summary
  └── Challenges
        ├── Create room
        ├── Join room
        └── Room details / leaderboard
```

UI guidelines:

- Android-first Material 3 layout.
- DEPI/FitArena branding with readable contrast.
- Loading, empty, error and retry states.
- Scrollable pages on narrow screens and enlarged text.
- No success-shaped result after network failure.
- Camera permission requested only after explicit user action.

Design source: the running Flutter application and [Mobile README](../apps/mobile/README.md).
