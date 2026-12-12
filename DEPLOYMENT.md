# Deployment Guide

This Blog API deploys to **Vercel** (FastAPI serverless) with **Neon Postgres**.

## Live endpoints

After production deploy:

- API: https://blog-api-victor-delis-projects.vercel.app
- Docs: https://blog-api-victor-delis-projects.vercel.app/docs
- Health: https://blog-api-victor-delis-projects.vercel.app/health

Custom domain (pending Cloudflare DNS): `https://blog-api.deradelis.dev`  
Short `*.vercel.app` aliases like `blog-api-live` / `blog-api-omega-liard` currently resolve to unreachable edge IPs from some networks; use the team production URL or the custom domain once DNS is applied.

GitHub Actions runs tests and lint on every push/PR. Vercel deploys automatically when `master`/`main` updates (repo is linked in the Vercel project).

## Quick deploy (CLI)

### Prerequisites

- Vercel CLI (`npm i -g vercel`) and login
- Linked project: `vercel link --yes --project blog-api`
- Neon resource connected (sets `DATABASE_URL`)

### Environment variables

Required (Neon usually injects `DATABASE_URL` automatically):

| Variable | Notes |
| --- | --- |
| `DATABASE_URL` | Neon pooled Postgres URL |
| `SECRET_KEY` | Strong random secret |
| `ALGORITHM` | `HS256` |
| `ACCESS_TOKEN_EXPIRE_MINUTES` | `30` |
| `DEBUG` | `false` in production |
| `API_V1_STR` | `/api/v1` |
| `PROJECT_NAME` | `Blog API` |

```bash
# Example: add SECRET_KEY for production
echo "your-secret" | vercel env add SECRET_KEY --environment production --sensitive --yes
```

### Deploy

```bash
vercel deploy --prod --yes
```

### Local check against Vercel env

```bash
vercel env pull .env.local
uvicorn app.main:app --reload
# or
vercel dev
```

## How Vercel serves this app

1. `api/index.py` exports the FastAPI `app` from `app.main`
2. `vercel.json` routes all traffic to that Python function
3. `.python-version` pins Python 3.11
4. SQLAlchemy uses `NullPool` for serverless-safe connections

## GitHub workflow

`.github/workflows/ci.yml` runs:

1. **test** — pytest against Postgres 15
2. **lint** — flake8, black, isort
3. **vercel-config** — verifies `vercel.json`, `api/index.py`, and `.python-version`

Production hosting is handled by Vercel’s Git integration (not a separate deploy job).

## Docker / local alternative

Docker Compose still works for local full-stack runs:

```bash
docker-compose up --build
```

## Optional: Northflank / container hosts

`northflank.yaml` and the `Dockerfile` remain available if you prefer a long-running container instead of serverless. Prefer Vercel + Neon for the live portfolio demo.
