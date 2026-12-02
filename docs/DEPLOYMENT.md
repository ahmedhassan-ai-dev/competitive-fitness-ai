# FitArena Deployment and Execution Guide

## Development requirements

- Git.
- Docker Desktop with Linux containers.
- Python 3.12 or 3.13.
- Flutter SDK and Android SDK.
- JDK 17.
- Android device or emulator.
- PostgreSQL 17 through Docker or an existing PostgreSQL installation.

## Database setup

Start or create the development database container:

```powershell
docker start fitness-db
```

If the container does not exist, use the reviewed setup command in the main README.

Back up existing data before migrations.

## Environment configuration

Create `services/backend/.env.local` with explicit environment values:

```dotenv
APP_ENV=development
DATABASE_URL=postgresql+psycopg://fitness:URL_ENCODED_PASSWORD@127.0.0.1:5432/fitness
JWT_SECRET=LOCALLY_GENERATED_RANDOM_SECRET
JWT_ISSUER=competitive-fitness-local
JWT_AUDIENCE=competitive-fitness-mobile
JWT_ALGORITHM=HS256
ACCESS_TOKEN_TTL_SECONDS=900
```

Never commit `.env.local` or real credentials.

## Backend migration and startup

From the repository root:

```powershell
.\scripts\run-backend-lan.ps1 -Migrate
.\scripts\run-backend-lan.ps1
```

Test:

```powershell
Invoke-RestMethod http://127.0.0.1:8000/api/v1/health
```

## Android execution

From `apps/mobile`:

```powershell
flutter pub get
flutter run -d DEVICE_ID --debug --dart-define="FITNESS_API_BASE_URL=http://PC_IP:8000"
```

Build an APK:

```powershell
flutter build apk --debug --dart-define="FITNESS_API_BASE_URL=http://PC_IP:8000"
```

The current local HTTP URL is development-only. A release build must use HTTPS.

## Deployment topology

- Android application: build on a developer workstation or CI.
- API: Uvicorn/FastAPI in a development or production process.
- Database: PostgreSQL on an isolated private network.
- CI: GitHub Actions for tests and disposable PostgreSQL validation.

## Production readiness gaps

- Add HTTPS and trusted certificates.
- Add refresh tokens and revocation.
- Use secure persistent token storage.
- Restrict PostgreSQL network access and migration credentials.
- Add server-side pose-event verification.
- Add monitoring, backups and incident procedures.
- Add load testing and hosted deployment.

No public production deployment or deployed URL is claimed in the repository.
