# SkyRain Idle MMO (IdleRealm)

Monorepo scaffold — gameplay not implemented yet.

| Path | Stack |
|------|--------|
| [`frontend/`](./frontend) | Next.js 15 (App Router, Turbopack) |
| [`backend/`](./backend) | NestJS 11 + **MySQL/MariaDB** + Redis (optional) |
| [`docs/`](./docs) | GDD / TDD / SQL |
| [`images/`](./images) | Art assets |

Database (XAMPP / phpMyAdmin): **`mmo-game`**

## Quick start

```bash
# 1) Start MySQL in XAMPP Control Panel

# 2) Install + apply schema/seeds
pnpm install
pnpm db:apply          # → docs/database/SQL/mysql/* into mmo-game

# 3) Apps
pnpm dev:api           # http://localhost:4000/api/v1/health
pnpm dev:web           # http://localhost:3000

# Optional Redis later
pnpm dev:infra         # docker compose redis only
```

Env templates: `backend/.env.example` · `frontend/.env.example`

## SQL

| Path | Notes |
|------|--------|
| `docs/database/SQL/*.sql` | PostgreSQL design sources |
| `docs/database/SQL/mysql/*.sql` | **Apply these** on XAMPP (generated) |
| `python3 scripts/pg_to_mysql.py` | Regenerate MySQL dialect |

## Structure

```
backend/src/
  main.ts / worker.ts
  config/ database/ redis/ health/
  modules/{auth,character,idle,inventory,market,skills,combat,meta}

frontend/src/
  app/ components/ features/ hooks/ lib/ types/
```

Docs: [`docs/README.md`](./docs/README.md) · ADR: [`docs/adr/001-stack.md`](./docs/adr/001-stack.md).
