# FitArena Requirements

## Stakeholder analysis

| Stakeholder | Need | Project response |
|---|---|---|
| End user | Easy and immediate workout feedback | Camera-based local rep and hold tracking |
| Friend group | Private competition | Invitation-code rooms and leaderboard snapshots |
| Mobile team | Maintainable Android app | Flutter feature modules and shared contracts |
| Backend team | Identity and authoritative room state | FastAPI, JWT, PostgreSQL and migrations |
| Instructor/evaluator | Evidence and honest ML scope | Architecture, test plan, reports and limitations |

## User stories

| ID | User story | Acceptance |
|---|---|---|
| US-01 | As a user, I can create an account. | Valid registration creates a user and token response. |
| US-02 | As a user, I can log in. | Valid credentials return a bearer token. |
| US-03 | As a user, I can track a squat. | A complete squat cycle creates one local repetition. |
| US-04 | As a user, I can track a push-up. | A complete push-up cycle creates one local repetition. |
| US-05 | As a user, I can track a plank. | A valid hold contributes hold milliseconds. |
| US-06 | As a room owner, I can create a room. | A 10-character invitation code is returned. |
| US-07 | As a member, I can join a room. | Valid code adds the authenticated user. |
| US-08 | As an owner, I can start a room. | Room status changes to active with at least two members. |
| US-09 | As a member, I can submit my workout. | One authenticated owned workout is linked to the active room. |
| US-10 | As a member, I can refresh room standings. | Server snapshot values appear in the mobile screen. |

## Functional requirements

| ID | Requirement | Status |
|---|---|---|
| FR-01 | Register and log in | Implemented |
| FR-02 | Request and validate JWT-protected routes | Implemented |
| FR-03 | Detect and count squat repetitions | Implemented |
| FR-04 | Detect and count push-up repetitions | Implemented |
| FR-05 | Track jumping-jack repetitions | Implemented |
| FR-06 | Track plank hold duration | Implemented |
| FR-07 | Store completed workouts | Implemented |
| FR-08 | Create and join private rooms | Implemented |
| FR-09 | Start and finish rooms | Implemented |
| FR-10 | Submit and deduplicate workout submissions | Implemented |
| FR-11 | Apply server snapshot revisions safely | Planned for WebSocket/live score phase |
| FR-12 | Verify pose events on the backend | Planned |

## Non-functional requirements

| Category | Requirement |
|---|---|
| Performance | Camera pose processing is local and the UI remains responsive during practice |
| Security | Passwords use Argon2id; JWT-protected routes require bearer authentication |
| Privacy | Pose frames are not uploaded or saved by the documented MVP flow |
| Reliability | Duplicate room submissions do not create duplicate records |
| Usability | Loading, empty, error and retry states are shown |
| Compatibility | Android debug builds require a reachable development backend |
| Maintainability | Flutter features, FastAPI routers and shared contracts remain modular |
| Testability | Unit, widget, contract and disposable-database suites are automated |
| Accessibility | Responsive layouts support narrow screens and enlarged text; full accessibility audit remains follow-up |

## Use-case descriptions

### Use case: Complete and submit a workout

**Actors:** authenticated user.

**Preconditions:** user is logged in and, for room submission, a room is active.

**Main flow:**

1. User selects an exercise.
2. User enables the camera.
3. MediaPipe produces pose landmarks.
4. The exercise engine counts repetitions or hold duration.
5. User finishes and reviews the summary.
6. The app creates a workout record.
7. The app optionally submits the workout to an active room.
8. The room snapshot updates after server confirmation.

**Alternative flows:**

- Missing landmarks: do not count until usable pose data returns.
- Network failure: show an error and provide retry.
- Duplicate retry: return or preserve the original submission.
- Non-member submission: reject with a membership error.
