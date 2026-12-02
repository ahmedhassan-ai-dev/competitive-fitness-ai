# FitArena Project Proposal

## Project title

FitArena: AI-Powered Competitive Fitness Platform

## Track

Microsoft Machine Learning Engineer

## Summary

FitArena is an Android-first fitness application that uses the pretrained MediaPipe Pose Landmarker Lite model to estimate body landmarks from camera frames. It converts landmark motion into squat, push-up, jumping-jack and plank measurements, stores completed workout records and supports private multiplayer rooms.

## Objectives

1. Provide an accessible Android workout experience.
2. Apply on-device computer vision to body-pose analysis.
3. Count repetitions or measure valid hold duration locally.
4. Authenticate users and preserve workout history.
5. Support private friend rooms and leaderboard snapshots.
6. Keep shared APIs, schemas and exercise logic versioned.

## Scope

### Included

- Flutter Android UI.
- Android CameraX capture and MediaPipe pose landmarks.
- Local geometric angle calculation and exercise state machines.
- FastAPI authentication, workout history and private rooms.
- PostgreSQL persistence and Alembic migrations.
- Shared contract models and automated tests.

### Not included in the current MVP

- Custom pose-model training or fine-tuning.
- A labeled held-out exercise dataset.
- Measured production pose accuracy.
- Server-side verification of every submitted pose event.
- WebSocket live score updates.
- Production HTTPS hosting and secure token refresh/revocation.

## Target users

- Individual Android fitness users.
- Friends and small private groups.
- Developers and evaluators reviewing an applied ML system.

## Success criteria

- The Android application builds and runs.
- The backend health route is testable.
- Authentication and protected workout/room routes operate against PostgreSQL.
- MediaPipe landmarks are extracted from supported recorded or live frames.
- Squat/push-up movement produces deterministic local rep events.
- Automated tests pass and limitations are disclosed.

## Main limitation

Workout submissions are device-reported. They are suitable for a friendly MVP demonstration, not a cheat-resistant or scientifically validated leaderboard.
