# FitArena Bug and Defect Report

## Report status

No formal defect list or resolution history was found in the repository. Before submission, the team should add actual device and test defects discovered during final validation.

## Defect report template

| Field | Content |
|---|---|
| Defect ID | Unique ID |
| Summary | Short defect title |
| Environment | Android version, device, app build and backend state |
| Reproduction steps | Ordered steps |
| Expected result | Verified intended behavior |
| Actual result | Observed behavior |
| Severity | Critical/High/Medium/Low |
| Evidence | Redacted screenshots or logs |
| Root cause | Confirmed cause |
| Resolution | Implemented fix |
| Retest result | Pass/fail |
| Follow-up | Remaining risk or issue |

## Known risks, not test defects

| Risk | Repository documentation |
|---|---|
| Fast or abnormal movement may be missed | [PROJECT_DOCUMENTATION.md](PROJECT_DOCUMENTATION.md) |
| Device-reported scores are not cheat-proof | [README.md](../README.md) |
| Token is memory-only and expires after 900 seconds | [USER_MANUAL.md](USER_MANUAL.md) |
| Local HTTP cannot be used for public deployment | [DEPLOYMENT.md](DEPLOYMENT.md) |
| No held-out pose accuracy benchmark | [LITERATURE_REVIEW.md](LITERATURE_REVIEW.md) |

Do not publish secrets, raw personal fitness videos, generated JWTs or database credentials in defect reports.
