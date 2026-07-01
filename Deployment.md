# Deployment

## Development Setup

### Prerequisites

- Podman (or Docker)
- podman-compose (or docker-compose)
- Git

### Quick Start

```bash
# Clone
git clone https://github.com/cheloim/perExp.git
cd perExp

# Create secrets
cp .env.example .env
# Edit .env with your values

# Start all services
podman-compose up -d

# Access
# Frontend: http://localhost:8082
# Backend:  http://localhost:8001
# API docs: http://localhost:8001/docs
```

### Services

| Service             | Image              | Port      | Memory | Purpose                |
| ------------------- | ------------------ | --------- | ------ | ---------------------- |
| `backend_dev`       | python:3.13-slim   | 8001:8000 | 512MB  | FastAPI + Telegram bot |
| `frontend_dev`      | node:20-alpine     | 8082:5173 | 256MB  | Vite dev server        |
| `celery_worker_dev` | python:3.13-slim   | -         | 512MB  | Background tasks       |
| `db`                | postgres:16-alpine | 5432      | 512MB  | Database               |
| `redis`             | redis:7-alpine     | 6379      | 128MB  | Cache + broker         |

### Hot Reload

Both backend and frontend support hot reload via volume mounts:

```yaml
# Backend: ./backend/app:/app/app
# Frontend: ./frontend/src:/app/src
```

Changes to `./backend/app/` are auto-reloaded by uvicorn.
Changes to `./frontend/src/` are auto-reloaded by Vite HMR.

### Useful Commands

```bash
# View logs
podman-compose logs -f backend_dev

# Restart a service
podman-compose restart backend_dev

# Rebuild after dependency changes
podman-compose build backend_dev && podman-compose up -d backend_dev

# Run migrations
podman-compose exec backend_dev alembic upgrade head

# Access database
podman-compose exec db psql -U postgres -d creditcard
```

## Production Setup

### Prerequisites

- Linux server (tested on Linode)
- Podman + podman-compose
- Domain with DNS configured
- GitHub account (for CI/CD)

### Architecture

```
Internet
    │
    ▼
┌─────────────────────────────────────┐
│  nginx reverse proxy (port 80/443)  │
│  ├─ :80 → 301 redirect to :443      │
│  └─ :443 SSL termination            │
└─────────────────────────────────────┘
    │
    ▼
┌─────────────────────────────────────┐
│  frontend nginx (port 80, internal) │
│  ├─ / → static React SPA            │
│  └─ /api → proxy to backend:8000    │
└─────────────────────────────────────┘
    │
    ▼
┌─────────────────────────────────────┐
│  backend (uvicorn, port 8000)       │
│  (internal only, no port mapping)   │
└─────────────────────────────────────┘
```

### Container Stack

| Service         | Image              | Ports       | Purpose                      |
| --------------- | ------------------ | ----------- | ---------------------------- |
| `nginx`         | nginx:alpine       | 80, 443     | SSL termination + reverse proxy |
| `frontend`      | custom (nginx)     | (internal)  | React SPA + API proxy        |
| `backend`       | custom (python)    | (internal)  | FastAPI + Telegram bot       |
| `celery_worker` | custom (python)    | -           | Background tasks             |
| `db`            | postgres:16-alpine | 5432        | Database                     |
| `redis`         | redis:7-alpine     | 6379        | Cache + broker               |

### SSL Certificates

SSL is handled by Let's Encrypt via certbot:

```bash
# Initial cert (run on server)
podman run --rm \
  -v /opt/creditcardanalyzer/certbot/conf:/etc/letsencrypt:Z \
  -v /opt/creditcardanalyzer/certbot/work:/var/lib/letsencrypt:Z \
  -v /opt/creditcardanalyzer/certbot/logs:/var/log/letsencrypt:Z \
  -p 80:80 \
  docker.io/certbot/certbot certonly --standalone \
  -d yourdomain.com \
  --email your@email.com \
  --agree-tos --non-interactive
```

- Certs stored at `/opt/creditcardanalyzer/certbot/conf/`
- Auto-renewal via systemd timer (`certbot-renew.timer`)
- Nginx mounts certs as `:ro,Z` (read-only + SELinux relabel)

### Idempotent Setup Steps

Each setup step in `deploy.yml` validates before acting:

| Step | Validation | Action |
|------|------------|--------|
| Podman | `command -v podman` | Install via dnf |
| podman-compose | `command -v podman-compose` | Install via pip |
| DNS | `dig +short $DOMAIN` matches server IP | Fail if not pointing here |
| SSL cert | `ls certbot/conf/live/.../fullchain.pem` | Run certbot container |
| Cert expiry | `openssl x509 -enddate` | Force renew if <14 days |
| Certbot timer | `ls /etc/systemd/system/certbot-renew.timer` | Create systemd timer |
| Firewall | `firewall-cmd --list-ports` | Open 80/443 |
| Env vars | `grep "^VAR=" .env` | Fail if required var missing |
| Config syntax | `podman-compose config --quiet` | Fail on YAML error |
| Nginx config | `nginx -t` inside container | Fail on config error |
| Image pull | `podman image inspect` | Fail if image not found |
| DB backup | Check file is non-empty | Fail if backup empty |
| Migrations | No `\|\| echo skipped` | Abort deploy on failure |
| Health check | 15 retries × 5s | Rollback on failure |

### Secrets Management

Production uses environment variables (decoded from base64):

```bash
# Decode secrets
echo $APP_SECRETS_B64 | base64 -d | python3 -c "
import json, sys
data = json.load(sys.stdin)
for k, v in data.items():
    print(f'{k}={v}')
" >> /opt/creditcardanalyzer/.env
```

### CI/CD Pipeline

GitHub Actions workflow (`.github/workflows/deploy.yml`) with 9 segmented jobs:

```
build-and-push
    │
    ▼
setup-server (install, DNS check, SSL, cert expiry, firewall)
    │
    ▼
write-config (nginx.conf, docker-compose.yml, .env, validate vars)
    │
    ▼
validate-config (podman-compose config, nginx -t)
    │
    ▼
pull-images (pull + verify images exist)
    │
    ▼
backup-db (pg_dump, compress, retain 12 days)
    │
    ▼
migrate (abort on failure)
    │
    ▼
restart-and-verify (down → up → health retry loop → rollback on fail)
    │
    ▼
cleanup-old-images (prune unused images)
```

| Job | Purpose | Key Validation |
|-----|---------|----------------|
| `build-and-push` | Build images | GHCR push success |
| `setup-server` | Infrastructure | DNS check, cert expiry |
| `write-config` | Config files | Required env vars |
| `validate-config` | Syntax check | compose config, nginx -t |
| `pull-images` | Get images | Image inspect |
| `backup-db` | Safety net | Non-empty backup file |
| `migrate` | Schema changes | Abort on failure |
| `restart-and-verify` | Go live | Retry loop + rollback |
| `cleanup-old-images` | Housekeeping | Prune old images |

**Required GitHub secrets/variables**:

| Type | Name | Description |
|------|------|-------------|
| Secret | `LINODE_SERVER_IP` | Server IP address |
| Secret | `LINODE_SSH_USER` | SSH username |
| Secret | `LINODE_SSH_KEY` | SSH private key |
| Secret | `GHCR_PAT` | GitHub PAT for GHCR login |
| Secret | `APP_SECRETS_B64` | Base64-encoded JSON with app secrets |
| Variable | `DOMAIN_NAME` | Production domain (e.g., `yourdomain.com`) |

### Health Checks

Deployment verifies the full stack with a retry loop:

- **15 attempts** × **5 seconds** sleep between retries
- Checks `https://yourdomain.com/api/docs` for HTTP 200
- On failure: **auto-rollback** to previous image tag
- Backup saved before migrations: `/opt/creditcardanalyzer/backups/db_YYYYMMDD_HHMMSS.sql.gz` (12 day retention)

### Celery Beat Schedule

| Schedule      | Task                          | Description                        |
| ------------- | ----------------------------- | ---------------------------------- |
| Daily 2:00 AM | `execute_due_installments`    | Execute pending scheduled expenses |
| Daily 3:30 AM | `cleanup_expired_import_jobs` | Delete import jobs older than 24h  |

### Investment Price Refresh

APScheduler runs every 15 minutes during BYMA trading hours:

- Days: Monday–Friday
- Hours: 11:00–17:00 (Argentina time)
- Skips Argentine public holidays

## Dockerfiles

### Backend (Multi-stage)

```dockerfile
# Build stage
FROM python:3.13-slim AS builder
WORKDIR /app
COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt

# Production stage
FROM python:3.13-slim
WORKDIR /app
COPY --from=builder /usr/local/lib/python3.13/site-packages /usr/local/lib/python3.13/site-packages
COPY . .
CMD ["uvicorn", "main:app", "--host", "0.0.0.0", "--port", "8000"]
```

### Frontend (Multi-stage)

```dockerfile
# Build stage
FROM node:20-alpine AS builder
WORKDIR /app
COPY package*.json .
RUN npm ci
COPY . .
RUN npm run build

# Production stage
FROM nginx:alpine
COPY --from=builder /app/dist /usr/share/nginx/html
COPY nginx.conf /etc/nginx/conf.d/default.conf
```

## Environment Variables

### Backend

| Variable                   | Description                  | Default                     |
| -------------------------- | ---------------------------- | --------------------------- |
| `DATABASE_URL`             | PostgreSQL connection string | -                           |
| `REDIS_URL`                | Redis connection string      | redis://localhost:6379/0    |
| `SECRET_KEY`               | JWT signing key              | -                           |
| `LLM_API_KEY`              | Gemini API key               | -                           |
| `INVESTMENTS_LLM_API_KEY`  | Investment LLM key           | (falls back to LLM_API_KEY) |
| `MESSAGES_BOT_LLM_API_KEY` | Telegram bot LLM key         | -                           |
| `TELEGRAM_BOT_TOKEN`       | Telegram bot token           | -                           |
| `RESEND_API_KEY`           | Email service key            | -                           |
| `GOOGLE_CLIENT_ID`         | Google OAuth client ID       | -                           |
| `GOOGLE_CLIENT_SECRET`     | Google OAuth client secret   | -                           |
| `FRONTEND_URL`             | Frontend base URL            | http://localhost:5173       |
| `CORS_ORIGINS`             | Allowed CORS origins         | http://localhost:5173,http://localhost:8082 |

### Frontend

| Variable       | Description     | Default               |
| -------------- | --------------- | --------------------- |
| `VITE_API_URL` | Backend API URL | http://localhost:8001 |
