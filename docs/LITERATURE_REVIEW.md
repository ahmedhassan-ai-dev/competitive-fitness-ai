# Literature and Technology Review

## Purpose

This review explains the technologies selected for the FitArena prototype and distinguishes documented capabilities from project implementation claims.

## MediaPipe pose estimation

MediaPipe Pose provides pretrained pose-landmark estimation for live camera applications. FitArena uses MediaPipe Pose Landmarker Lite in Android to obtain normalized body landmarks. The app does not train or fine-tune this model.

Academic and project presentation use:

- Primary capability: computer vision pose estimation.
- Project use: landmark extraction from each supported camera frame.
- Downstream use: joint-angle features and exercise state machines.
- Limitation: viewpoint, lighting, occlusion and movement can affect output.

## Flutter and Android

Flutter provides the cross-platform application UI and Dart state, while Android native code uses CameraX and MediaPipe Tasks. The project follows an Android-first MVP scope.

## FastAPI and authentication

FastAPI supplies the REST API. Passwords are hashed using Argon2id and access tokens use HS256 JWT claims for the protected routes.

Security limitations:

- Current access tokens expire after 900 seconds.
- Persistent secure storage and refresh/revocation are not implemented.
- Local HTTP is for trusted development networks only.

## PostgreSQL and migrations

PostgreSQL stores users, workout records and room entities. SQLAlchemy provides ORM access and Alembic provides migration control. The migration process is explicit rather than automatic at application startup.

## Exercise state-machine approach

FitArena uses geometry and temporal hysteresis rather than a custom workout classifier:

1. Select required anatomical landmarks.
2. Calculate the angle at the relevant joint.
3. Confirm a top or bottom position over consecutive frames.
4. Emit one repetition after a complete top-bottom-top transition.

This approach is explainable and testable, but it is not a scientifically validated form-quality model.

## Evaluation and held-out data

The repository contains synthetic pose traces and unit tests. It does not contain a personal dataset or measured accuracy over held-out users/clips.

Therefore, documentation should state:

> FitArena is a pretrained-model computer vision integration with geometric movement analysis. It does not claim a trained workout classifier or measured model accuracy.

## Official references

- MediaPipe Pose Landmarker: https://ai.google.dev/edge/mediapipe/solutions/vision/pose_landmarker
- Flutter: https://docs.flutter.dev/
- Android CameraX: https://developer.android.com/media/camera/camerax
- FastAPI: https://fastapi.tiangolo.com/
- SQLAlchemy: https://docs.sqlalchemy.org/
- Alembic: https://alembic.sqlalchemy.org/
- PostgreSQL: https://www.postgresql.org/docs/
- Docker: https://docs.docker.com/

## Instructor review status

Formal lecturer feedback, suggested improvements and final grading criteria were not supplied in the repository at the time of documentation. The team must attach the actual approved notes before final submission.

Until those notes are provided, use the following neutral review criteria:

| Area | Evidence |
|---|---|
| Documentation | Project proposal, plan, requirements, design, tests and reports |
| Implementation | Repository source, buildable Flutter app and configured FastAPI backend |
| Testing | Automated suites, disposable PostgreSQL validation and UAT plan |
| Presentation | ML-focused presentation outline and DEPI infographic |
| Honesty and scope | Explicit pretrained-model classification and documented limitations |
