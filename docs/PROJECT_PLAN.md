# FitArena Project Plan

## Schedule

The project follows the DEPI submission dates below.

| Work package | Industry deadline | DEPI deadline | Status |
|---|---:|---:|---|
| Project planning and management | 2 Oct 2026 | 16 Oct 2026 | Available |
| Literature review | 9 Oct 2026 | 16 Oct 2026 | Available |
| Requirements gathering | 9 Oct 2026 | 16 Oct 2026 | Available |
| System analysis and design | 9 Oct 2026 | 6 Nov 2026 | Available |
| Implementation and source execution | 16 Oct 2026 | 30 Nov 2026 | Available |
| Final presentation and testing reports | 16 Oct 2026 | 4 Dec 2026 | Presentation outline available |

## Gantt view

```mermaid
gantt
    title FitArena delivery plan
    dateFormat YYYY-MM-DD
    section Planning
    Proposal and scope              :done, plan, 2026-10-02, 14d
    Literature and requirements     :done, req, 2026-10-09, 7d
    section Design
    Architecture and contracts      :done, design, 2026-10-09, 28d
    section Implementation
    Flutter and Android pose MVP    :done, mobile, 2026-10-16, 45d
    FastAPI auth and database       :done, backend, 2026-10-16, 45d
    Rooms and workout submission    :done, rooms, 2026-10-30, 31d
    section Validation
    Automated tests and migration   :done, test, 2026-11-15, 15d
    Manual UAT and final reports    :active, final, 2026-11-30, 5d
```

The Gantt is a documentation plan. Exact team time spent should be verified from meeting records and commit history before claiming individual progress.

## Milestones and deliverables

| Milestone | Deliverable | Evidence |
|---|---|---|
| M1 Foundation | Repository, Flutter scaffold, backend health endpoint | [Foundation report](reports/REPORT-001-foundation.md) |
| M2 Shared contracts | Versioned models, JSON schemas and exercise reference | [Contract report](reports/REPORT-002-mvp-contracts.md) |
| M3 Mobile MVP | Responsive UI and workout flow | [Flutter report](reports/REPORT-003-flutter-workout-ui.md) |
| M4 Authentication | JWT, password security and database migration | [Backend reports](reports/) |
| M5 Workout and rooms | Device-reported workout and room submission APIs | [Multiplayer guide](../RUN_MULTIPLAYER.md) |
| M6 Final validation | Test plan, automated evidence and presentation | [Test plan](TEST_PLAN.md) |

## Team roles

Named team assignments must be confirmed by the team. The repository architecture supports these role areas:

| Role area | Responsibility |
|---|---|
| Project coordination | Scope, schedule, risk review and submission readiness |
| Mobile lead | Flutter UI, Android camera, pose integration and device testing |
| Backend lead | FastAPI, authentication, persistence and room/workout APIs |
| AI/ML lead | Pose integration, exercise geometry, evaluation limits and ML report |
| Contracts/documentation lead | Shared APIs, README, diagrams, test evidence and presentation |

## KPIs

KPI values should be measured, not assumed.

| KPI | Target or measurement |
|---|---|
| Automated test status | Report passed/failed test count |
| Backend health availability | HTTP 200 response during local startup validation |
| Android build status | Debug APK builds for the selected team device |
| Contract compatibility | Generated schemas match reviewed Pydantic/OpenAPI artifacts |
| Room submission integrity | One stored submission for duplicate retry |
| Pose counter validation | Synthetic state-machine cases pass |
| Documentation completeness | Every final checklist item has a repository artifact |
| ML accuracy | No value claimed until held-out real clips/users are evaluated |

## Risk assessment

| Risk | Likelihood | Impact | Mitigation |
|---|---|---|---|
| Camera viewpoint or occlusion | Medium | Rep detection misses or false states | Clear setup, missing-landmark handling and UAT |
| Fast or abnormal movement | Medium | Missed repetitions | Hysteresis, confidence disclosure and future tuning |
| LAN/network interruption | Medium | Submission failure | Retry, idempotency and error states |
| Token expiry | High in MVP | Expired sessions interrupt use | Re-login; add refresh and secure storage |
| Production secrets exposure | Low if controlled | Unauthorized access | Environment-only secrets and secret-scanning review |
| Migration misuse | Low | Data loss or wrong database target | Backup, opt-in flag and migration review |
| Scope expansion | Medium | Missed deadline | Freeze feature scope and reserve testing time |
| Unsupported ML accuracy claims | Medium | Academic/reviewer criticism | Explicitly classify as pretrained-model integration |
