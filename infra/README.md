# Infrastructure

The MVP uses local Docker for a development PostgreSQL container. Migration and
server startup are controlled by scripts and explicit environment settings.

- Database container: PostgreSQL 17.
- Application runtime: local Uvicorn/FastAPI process.
- Mobile development: Android debug build on a trusted LAN.
- CI: GitHub Actions runs backend, contract, lint and disposable-PostgreSQL checks.

A Docker Compose stack, Kubernetes manifests, production HTTPS, reverse proxy,
monitoring and hosted infrastructure are not configured in this MVP.
