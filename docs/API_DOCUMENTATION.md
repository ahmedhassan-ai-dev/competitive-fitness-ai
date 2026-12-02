# FitArena API Documentation

## Base URLs

- Development LAN: `http://PC_IP:8000`
- API prefix: `/api/v1`
- Interactive Swagger UI: `/docs`
- OpenAPI JSON: `/openapi.json`

The health-only `app.main:app` entry point does not expose authentication, workout or room routes. Use `app.main:create_configured_app`.

## Authentication

Protected routes require:

```text
Authorization: Bearer <access_token>
```

| Method | Path | Description | Success |
|---|---|---|---|
| POST | `/api/v1/auth/register` | Create an account | 201 |
| POST | `/api/v1/auth/token` | Log in and receive a JWT | 200 |

## Health

| Method | Path | Description | Success |
|---|---|---|---|
| GET | `/api/v1/health` | Check application health | 200 `{"status":"ok"}` |

## Exercises and workouts

| Method | Path | Description | Success |
|---|---|---|---|
| GET | `/api/v1/exercises` | List exercises and metrics | 200 |
| POST | `/api/v1/workouts` | Store a completed device-reported workout | 201 |
| GET | `/api/v1/workouts?limit=30` | List the authenticated user's recent workouts | 200 |

Example workout request:

```json
{
  "exercise": "squat",
  "reps": 12,
  "hold_ms": 0,
  "active_ms": 45000
}
```

Plank example:

```json
{
  "exercise": "plank",
  "reps": 0,
  "hold_ms": 28000,
  "active_ms": 32000
}
```

## Rooms

| Method | Path | Description | Success |
|---|---|---|---|
| POST | `/api/v1/rooms` | Create a private room | 201 |
| GET | `/api/v1/rooms` | List the authenticated user's rooms | 200 |
| POST | `/api/v1/rooms/join` | Join with a 10-character invitation code | 200 |
| GET | `/api/v1/rooms/{room_id}` | Read a room snapshot | 200 |
| POST | `/api/v1/rooms/{room_id}/start` | Owner starts an active room | 200 |
| POST | `/api/v1/rooms/{room_id}/finish` | Owner finishes an active room | 200 |
| POST | `/api/v1/rooms/{room_id}/submissions` | Link an owned workout to a room | 200 |

Example room request:

```json
{
  "title": "Weekend challenge",
  "max_players": 8
}
```

Example join request:

```json
{
  "invite_code": "ABCD234567"
}
```

Example submission request:

```json
{
  "workout_id": "00000000-0000-0000-0000-000000000000"
}
```

## Contract and trust boundaries

- `/api/v1/workouts` stores **device-reported** metrics.
- It does not verify pose landmarks or anti-cheat evidence.
- Room submissions use workout ownership and room membership.
- Duplicate submissions are deduplicated.
- Live room leaderboards currently refresh by mobile polling, not WebSocket.

## Error handling

The API uses application-specific JSON errors. Invalid authentication, forbidden room actions, missing resources and duplicate/conflicting state should be handled through the response status and message. Full client-specific error handling remains documented in the backend reports and contracts.
