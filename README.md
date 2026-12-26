# SQLGuard

**Ask your database anything. Safely.**

Schema-aware Text-to-SQL analytics platform. Natural-language questions become structured SQL, then pass AST validation, schema checks, complexity/cost analysis, and read-only execution before any result is shown.

This repository is a modular monolith: **Next.js + FastAPI + PostgreSQL + Redis**. It is not a chatbot glued to a database.

> Built a schema-aware Text-to-SQL analytics platform that converts natural-language questions into SQL and safely executes them through AST-based validation, read-only database permissions, query-cost controls, and automatic error correction.

---

## What you can do

1. Register and log in (Argon2id, JWT access + httpOnly refresh).
2. Attach the **ecommerce_demo** SQLite catalog (or your own Postgres/MySQL/SQLite).
3. Ask questions in the query console. Every pipeline step is visible.
4. Destructive language produces SQL that guardrails **block** — the executor is never called.
5. Unknown columns (demo: `revenue`) are corrected using `quantity * unit_price` and revalidated.

`DEFAULT_LLM_PROVIDER=mock` is **DEMO MODE**. It is labeled in the UI. It is not a production model and not an accuracy claim.

---

## Architecture

```mermaid
flowchart LR
    Browser[Next.js UI] --> API[FastAPI]
    API --> AppDB[(PostgreSQL or SQLite app DB)]
    API --> Redis[(Redis)]
    API --> UserDB[(User Postgres / MySQL / SQLite)]
    API --> LLM[Mock / OpenAI / Gemini / Anthropic]
```

Docs:

| Doc | Contents |
|---|---|
| [docs/architecture.md](docs/architecture.md) | Source of truth |
| [docs/api.md](docs/api.md) | HTTP contracts |
| [docs/security.md](docs/security.md) | Defense in depth |
| [docs/text-to-sql.md](docs/text-to-sql.md) | Retrieval, generation, correction |
| [docs/evaluation.md](docs/evaluation.md) | ≥100-question benchmark |

---

## Tech stack

| Layer | Choice |
|---|---|
| Frontend | Next.js 15, TypeScript, Tailwind CSS |
| Backend | Python, FastAPI, SQLGlot, SQLAlchemy |
| App data | PostgreSQL 16 + pgvector (Compose); SQLite fallback locally |
| Cache / limits | Redis 7 (optional locally) |
| Run | Docker Compose, or local uvicorn + next |

---

## Prerequisites

- Docker Desktop **or** Python 3.12+ and Node.js 20+
- Copy environment file before starting

```bash
cp .env.example .env
```

On Windows PowerShell:

```powershell
Copy-Item .env.example .env
```

---

## Docker setup

```bash
docker compose up --build
```

| Service | URL |
|---|---|
| Frontend | http://localhost:3000 |
| API | http://localhost:8000 |
| OpenAPI | http://localhost:8000/docs |
| Postgres | localhost:5432 |
| Redis | localhost:6379 |

If 3000 or 8000 are already in use, bind other ports (`--port 8010`, `next dev --port 3010`) and set `NEXT_PUBLIC_API_URL` plus `CORS_ORIGINS`.

Stop with `docker compose down`.

---

## Local development (without Docker for the apps)

**Backend**

```powershell
cd backend
py -m venv .venv
.\.venv\Scripts\Activate.ps1
pip install -r requirements.txt
$env:DATABASE_URL = "sqlite:///./sqlguard.db"
$env:AUTO_CREATE_TABLES = "true"
$env:CORS_ORIGINS = "http://localhost:3000,http://localhost:3010"
py -m uvicorn app.main:app --reload --port 8000
```

**Frontend** (second terminal)

```powershell
cd frontend
npm install
$env:NEXT_PUBLIC_API_URL = "http://localhost:8000"
npm run dev
```

Then open `/register`, attach the demo database, and go to **Query console**.

`GET /health` is 200 if the process is up. `GET /ready` is 503 when Postgres or Redis is missing — that is expected without Docker.

---

## Tests

```powershell
cd backend
.\.venv\Scripts\Activate.ps1
py -m pytest
py -m pytest tests/integration/test_smoke.py -q
```

```powershell
cd frontend
npm run lint
npm run typecheck
npm run build
```

The latest QA pass is in [docs/final-audit.md](docs/final-audit.md). Docker Compose is the production-shaped stack; this Windows machine does not have Docker or Redis running, so local verification uses SQLite for the app DB and DEMO MODE for the LLM.

---

## Environment variables

See [.env.example](.env.example).

| Variable | Role |
|---|---|
| `DATABASE_URL` | Application PostgreSQL (or sqlite for local-only) |
| `SECRET_KEY` | JWT signing |
| `CREDENTIAL_ENCRYPTION_KEY` | Fernet key for user-DB passwords |
| `REDIS_URL` | Redis |
| `CORS_ORIGINS` | Frontend origin(s) |
| `DEFAULT_LLM_PROVIDER` | `mock` until paid keys exist |
| `RATE_LIMIT_ENABLED` | In-process limits (disable in tests) |
| `NEXT_PUBLIC_API_URL` | Browser API base |

Never put database passwords or LLM keys in frontend env vars other than the public API URL.

---

## Production deployment

SQLGuard is **not** production-ready on a machine that lacks PostgreSQL, Redis, and a real LLM key. Compose files exist so a host **with Docker** can run the intended stack.

### 1. Configure secrets

```bash
cp .env.example .env
```

Set at least:

| Variable | Production value |
|---|---|
| `APP_ENV` | `production` |
| `DEBUG` | `false` |
| `SECRET_KEY` | long random string |
| `CREDENTIAL_ENCRYPTION_KEY` | long random string (Fernet) |
| `DATABASE_URL` | PostgreSQL DSN |
| `REDIS_URL` | Redis DSN |
| `CORS_ORIGINS` | real frontend origin |
| `NEXT_PUBLIC_API_URL` | public API URL (baked into the frontend image) |
| `DEFAULT_LLM_PROVIDER` | `openai`, `gemini`, or `anthropic` **plus** the matching API key |

`DEFAULT_LLM_PROVIDER=mock` remains **DEMO MODE**. Do not advertise it as production AI.

### 2. Docker Compose (required for Postgres + Redis on a clean host)

```bash
docker compose up --build -d
docker compose ps
curl http://localhost:8000/health
curl http://localhost:8000/ready
```

`GET /ready` must be 200 before you treat the deployment as healthy. If Redis or Postgres is down, `/ready` is 503 on purpose.

Apply migrations (Compose backend already runs `alembic upgrade head` on start):

```bash
docker compose exec backend alembic upgrade head
```

### 3. Verify a read-only database role (Postgres)

Application guardrails are not enough. Create a read-only role on the **user analytics** database and store it in the connection’s read-only username/password fields:

```sql
CREATE ROLE sqlguard_readonly LOGIN PASSWORD 'replace-me';
GRANT CONNECT ON DATABASE your_db TO sqlguard_readonly;
GRANT USAGE ON SCHEMA public TO sqlguard_readonly;
GRANT SELECT ON ALL TABLES IN SCHEMA public TO sqlguard_readonly;
ALTER DEFAULT PRIVILEGES IN SCHEMA public GRANT SELECT ON TABLES TO sqlguard_readonly;
```

Then, using those credentials (not the app owner):

```sql
DELETE FROM some_table;  -- must fail
UPDATE some_table SET id = id;  -- must fail
DROP TABLE some_table;  -- must fail
```

Until this is run against a live Postgres, read-only **role** enforcement is unverified.

### 4. Verify a paid LLM (when keys exist)

See [docs/llm-provider-verification.md](docs/llm-provider-verification.md).

### 5. Commands after deploy

```bash
cd backend && python -m pytest tests/integration/test_smoke.py tests/security -q
cd frontend && npm run lint && npm run typecheck && npm run build
```

Frontend image: `frontend/Dockerfile` (standalone Next.js). Backend image: `backend/Dockerfile` (Alembic then uvicorn on port 8000).

### Local development without Docker

Use SQLite + `AUTO_CREATE_TABLES=true` as documented above. Redis absence is expected: the API stays up and rate limits fall back to memory; `/ready` stays 503.

---

## Security model

Authentication → authorization → input validation → untrusted LLM output → AST parse → SELECT allowlist → schema validation → complexity/cost → read-only credentials → timeouts → row limits → audit → rate limiting.

Details: [docs/security.md](docs/security.md).

---

## License

[MIT](LICENSE)
