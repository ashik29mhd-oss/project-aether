# PROJECT AETHER — V1 starter

A multilingual AI assistant starter with a FastAPI backend, Firebase Authentication, OpenAI Agents SDK, PostgreSQL conversation storage, a Next.js PWA starter, and a native Kotlin/Jetpack Compose Android starter.

## Important status

This is starter code, not a deployed service or production-ready system. Do not launch publicly until Firebase, OpenAI, PostgreSQL, HTTPS, rate limits, abuse controls, privacy/terms, backups, monitoring, and independent security testing are complete.

Public MCP execution, file uploads, external write actions, and autonomous actions are intentionally disabled in V1.

## Architecture

`PWA / Android → FastAPI → Firebase ID-token verification → OpenAI Agent → PostgreSQL`

The OpenAI API key stays on the backend. The backend derives each user ID from the verified Firebase token and scopes conversation access to that identity.

## Repository layout

- `services/api/` — FastAPI backend
- `apps/web/` — Next.js PWA starter
- `apps/android/` — Kotlin Android starter
- `scripts/` — trusted operator scripts
- `docker-compose.yml` — local PostgreSQL and API

## Required configuration

Copy `.env.example` to `.env` and configure:
- `OPENAI_API_KEY`
- `OPENAI_MODEL`
- `DATABASE_URL`
- `FIREBASE_ADMIN_CREDENTIALS`

Never commit secrets, Firebase service-account JSON, signing keys, or real user data.

## Local development

Prerequisites: Python 3.11+, Node.js 20+, Java 17/Android Studio, Docker, Firebase project, OpenAI API key, PostgreSQL.

Start local services:
```bash
cp .env.example .env
docker compose up --build
```

API health check: `http://localhost:8080/health`.

Run the PWA:
```bash
cd apps/web
cp .env.example .env.local
npm install
npm run dev
```

Configure the Firebase web app values in `.env.local` first.

Open `apps/android` in Android Studio, add Firebase `google-services.json` locally, configure the API base URL, sync Gradle, and run on a device/emulator. Do not commit `google-services.json`.

## Owner admin

Use the trusted operator script `scripts/set_owner_admin.py` with the owner's Firebase UID and a service-account credential stored outside the repository. Never expose admin-claim assignment through a public endpoint.

## API routes

- `GET /health`
- `GET /v1/me`
- `POST /v1/chat`
- `GET /v1/conversations`
- `GET /v1/conversations/{conversation_id}`
- `GET /v1/admin/overview` (owner claim required)
- `DELETE /v1/me` (deletes app conversation data only; Firebase identity deletion is not included)

## Before public launch

- Add Alembic migrations; do not rely on startup `create_all` in production.
- Implement per-user/per-IP rate limits and daily/monthly spending caps.
- Restrict CORS to exact production origins.
- Configure database backups, retention, monitoring, and incident response.
- Publish privacy, terms, acceptable-use, and deletion procedures.
- Add abuse reporting/moderation and test tenant isolation.
- Complete security and load testing.
- Build/sign Android with a protected signing key.
- Deploy API and web app with secrets in Google Secret Manager.

See [SECURITY.md](SECURITY.md) for security notes.
