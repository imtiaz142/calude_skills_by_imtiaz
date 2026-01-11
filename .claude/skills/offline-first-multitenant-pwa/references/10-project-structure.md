# Project Structure & Development Workflow

## Recommended Project Structure

### Frontend (Next.js)

```
frontend/
├── public/
│   ├── manifest.json           # PWA manifest
│   ├── sw.js                   # Generated service worker
│   └── icons/                  # PWA icons
├── src/
│   ├── app/                    # Next.js App Router
│   │   ├── (auth)/             # Auth route group
│   │   │   ├── login/
│   │   │   └── register/
│   │   ├── (dashboard)/        # Protected route group
│   │   │   ├── layout.tsx      # Dashboard layout with sidebar
│   │   │   ├── page.tsx        # Dashboard home
│   │   │   ├── products/
│   │   │   ├── reports/
│   │   │   └── settings/
│   │   ├── offline/
│   │   │   └── page.tsx        # Offline fallback page
│   │   ├── layout.tsx          # Root layout
│   │   └── providers.tsx       # Global providers
│   ├── components/
│   │   ├── ui/                 # Reusable UI components
│   │   │   ├── Button.tsx
│   │   │   ├── Input.tsx
│   │   │   ├── Modal.tsx
│   │   │   └── ...
│   │   ├── dashboard/          # Dashboard-specific components
│   │   │   ├── KPICard.tsx
│   │   │   ├── SalesChart.tsx
│   │   │   └── ActivityFeed.tsx
│   │   ├── sync/               # Sync status components
│   │   │   ├── SyncIndicator.tsx
│   │   │   ├── SyncStatusBar.tsx
│   │   │   └── ConflictResolver.tsx
│   │   └── layout/
│   │       ├── Sidebar.tsx
│   │       ├── Header.tsx
│   │       └── OfflineIndicator.tsx
│   ├── hooks/
│   │   ├── useNetworkStatus.ts
│   │   ├── usePermission.ts
│   │   ├── usePrinter.ts
│   │   ├── useDataSearch.ts
│   │   └── useDashboardData.ts
│   ├── lib/
│   │   ├── db.ts               # Dexie database schema
│   │   ├── data-service.ts     # CRUD operations
│   │   ├── sync/
│   │   │   ├── queue-manager.ts
│   │   │   ├── delta-sync.ts
│   │   │   ├── conflict-resolver.ts
│   │   │   └── auto-sync.ts
│   │   ├── auth/
│   │   │   ├── offline-auth.ts
│   │   │   └── permissions.ts
│   │   ├── crypto/
│   │   │   ├── encryption.ts
│   │   │   └── encrypted-store.ts
│   │   ├── bluetooth/
│   │   │   ├── thermal-printer.ts
│   │   │   ├── escpos-builder.ts
│   │   │   └── print-queue.ts
│   │   ├── export/
│   │   │   ├── csv.ts
│   │   │   ├── excel.ts
│   │   │   └── pdf.ts
│   │   └── utils/
│   │       ├── date.ts
│   │       ├── format.ts
│   │       └── validation.ts
│   ├── stores/
│   │   ├── auth-store.ts       # Zustand auth store
│   │   ├── sync-store.ts       # Sync status store
│   │   └── ui-store.ts         # UI state store
│   ├── sw.ts                   # Service worker source
│   ├── types/
│   │   ├── database.ts
│   │   ├── sync.ts
│   │   └── api.ts
│   └── test/
│       ├── setup.ts
│       ├── mocks/
│       └── fixtures/
├── e2e/
│   ├── offline.spec.ts
│   ├── sync.spec.ts
│   └── auth.spec.ts
├── next.config.ts
├── tailwind.config.ts
├── vitest.config.ts
├── playwright.config.ts
└── package.json
```

### Backend (Python FastAPI)

```
backend/
├── app/
│   ├── __init__.py
│   ├── main.py                 # FastAPI app entry
│   ├── config.py               # Configuration
│   ├── database.py             # Database setup
│   ├── middleware/
│   │   ├── __init__.py
│   │   ├── tenant.py           # Tenant context middleware
│   │   ├── auth.py             # JWT auth middleware
│   │   └── csrf.py             # CSRF protection
│   ├── models/
│   │   ├── __init__.py
│   │   ├── base.py             # Base model with mixins
│   │   ├── tenant.py
│   │   ├── user.py
│   │   ├── data.py
│   │   └── audit.py
│   ├── schemas/
│   │   ├── __init__.py
│   │   ├── auth.py
│   │   ├── sync.py
│   │   ├── user.py
│   │   └── common.py
│   ├── api/
│   │   ├── __init__.py
│   │   ├── deps.py             # Shared dependencies
│   │   ├── auth.py
│   │   ├── sync.py
│   │   ├── users.py
│   │   ├── tenants.py
│   │   └── reports.py
│   ├── services/
│   │   ├── __init__.py
│   │   ├── sync.py
│   │   ├── audit.py
│   │   └── export.py
│   └── utils/
│       ├── __init__.py
│       ├── security.py
│       └── helpers.py
├── alembic/
│   ├── versions/
│   └── env.py
├── tests/
│   ├── __init__.py
│   ├── conftest.py
│   ├── test_auth.py
│   ├── test_sync.py
│   └── test_tenant_isolation.py
├── scripts/
│   ├── seed.py
│   └── migrate.py
├── alembic.ini
├── requirements.txt
├── Dockerfile
└── docker-compose.yml
```

## Environment Configuration

### Frontend (.env.local)

```bash
# API Configuration
NEXT_PUBLIC_API_URL=http://localhost:8000
NEXT_PUBLIC_WS_URL=ws://localhost:8000

# PWA Configuration
NEXT_PUBLIC_APP_NAME="My PWA App"
NEXT_PUBLIC_APP_SHORT_NAME="MyPWA"

# Feature Flags
NEXT_PUBLIC_ENABLE_BLUETOOTH=true
NEXT_PUBLIC_ENABLE_PUSH_NOTIFICATIONS=true

# Analytics (optional)
NEXT_PUBLIC_GA_ID=
```

### Backend (.env)

```bash
# Database
DATABASE_URL=postgresql+asyncpg://user:password@localhost:5432/app
DATABASE_POOL_SIZE=10
DATABASE_MAX_OVERFLOW=20

# Security
JWT_SECRET=your-secret-key-here
JWT_ALGORITHM=HS256
ACCESS_TOKEN_EXPIRE_MINUTES=30
REFRESH_TOKEN_EXPIRE_DAYS=7

# Application
DEBUG=true
CORS_ORIGINS=http://localhost:3000
ALLOWED_HOSTS=localhost,127.0.0.1

# Redis (for caching/sessions)
REDIS_URL=redis://localhost:6379

# External Services (optional)
TWILIO_ACCOUNT_SID=
TWILIO_AUTH_TOKEN=
WHATSAPP_API_KEY=
```

## Development Setup

### Initial Setup Script

```bash
#!/bin/bash
# setup.sh

echo "Setting up development environment..."

# Frontend
echo "Setting up frontend..."
cd frontend
npm install
cp .env.example .env.local
echo "Frontend setup complete."

# Backend
echo "Setting up backend..."
cd ../backend
python -m venv venv
source venv/bin/activate
pip install -r requirements.txt
cp .env.example .env

# Database
echo "Setting up database..."
docker-compose up -d db
sleep 5  # Wait for DB to start
alembic upgrade head
python scripts/seed.py

echo "Setup complete!"
echo "Run 'npm run dev' in frontend/ and 'uvicorn app.main:app --reload' in backend/"
```

### Docker Compose (Development)

```yaml
# docker-compose.yml
version: "3.8"

services:
  frontend:
    build:
      context: ./frontend
      dockerfile: Dockerfile.dev
    ports:
      - "3000:3000"
    volumes:
      - ./frontend:/app
      - /app/node_modules
    environment:
      - NEXT_PUBLIC_API_URL=http://localhost:8000
    depends_on:
      - backend

  backend:
    build:
      context: ./backend
      dockerfile: Dockerfile.dev
    ports:
      - "8000:8000"
    volumes:
      - ./backend:/app
    environment:
      - DATABASE_URL=postgresql+asyncpg://user:password@db:5432/app
    depends_on:
      - db
      - redis

  db:
    image: postgres:15
    ports:
      - "5432:5432"
    environment:
      POSTGRES_USER: user
      POSTGRES_PASSWORD: password
      POSTGRES_DB: app
    volumes:
      - pgdata:/var/lib/postgresql/data

  redis:
    image: redis:7-alpine
    ports:
      - "6379:6379"

volumes:
  pgdata:
```

## CI/CD Pipeline

### GitHub Actions

```yaml
# .github/workflows/main.yml
name: CI/CD

on:
  push:
    branches: [main, develop]
  pull_request:
    branches: [main]

jobs:
  lint:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with:
          node-version: "20"
      - run: cd frontend && npm ci && npm run lint

  test-frontend:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with:
          node-version: "20"
      - run: cd frontend && npm ci && npm run test

  test-backend:
    runs-on: ubuntu-latest
    services:
      postgres:
        image: postgres:15
        env:
          POSTGRES_USER: test
          POSTGRES_PASSWORD: test
          POSTGRES_DB: test
        ports:
          - 5432:5432
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-python@v5
        with:
          python-version: "3.11"
      - run: |
          cd backend
          pip install -r requirements.txt
          pytest tests/ -v

  e2e:
    runs-on: ubuntu-latest
    needs: [test-frontend, test-backend]
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with:
          node-version: "20"
      - run: cd frontend && npm ci
      - run: npx playwright install --with-deps
      - run: npm run test:e2e

  deploy-staging:
    runs-on: ubuntu-latest
    needs: [lint, test-frontend, test-backend, e2e]
    if: github.ref == 'refs/heads/develop'
    steps:
      - uses: actions/checkout@v4
      - name: Deploy to Staging
        run: |
          # Deploy commands here

  deploy-production:
    runs-on: ubuntu-latest
    needs: [lint, test-frontend, test-backend, e2e]
    if: github.ref == 'refs/heads/main'
    steps:
      - uses: actions/checkout@v4
      - name: Deploy to Production
        run: |
          # Deploy commands here
```

## Deployment Architecture

### Production Setup

```
┌─────────────────────────────────────────────────────────────────┐
│                         CDN (Cloudflare)                        │
│                    Static assets + Edge caching                 │
└─────────────────────────────────────────────────────────────────┘
                                │
                ┌───────────────┴───────────────┐
                ▼                               ▼
┌───────────────────────────┐   ┌───────────────────────────────┐
│   Vercel (Next.js PWA)    │   │   Cloud Run / Railway         │
│   - SSR/SSG               │   │   (FastAPI Backend)           │
│   - Edge Functions        │   │   - Auto-scaling              │
│   - Service Worker served │   │   - Health checks             │
└───────────────────────────┘   └───────────────────────────────┘
                                                │
                        ┌───────────────────────┼───────────────┐
                        ▼                       ▼               ▼
                ┌─────────────┐         ┌─────────────┐ ┌─────────────┐
                │ PostgreSQL  │         │    Redis    │ │   S3/R2     │
                │  (Supabase  │         │  (Upstash)  │ │  (Storage)  │
                │   or Neon)  │         │             │ │             │
                └─────────────┘         └─────────────┘ └─────────────┘
```

### Vercel Configuration

```json
// vercel.json
{
  "buildCommand": "npm run build",
  "outputDirectory": ".next",
  "framework": "nextjs",
  "headers": [
    {
      "source": "/sw.js",
      "headers": [
        {
          "key": "Cache-Control",
          "value": "public, max-age=0, must-revalidate"
        },
        {
          "key": "Service-Worker-Allowed",
          "value": "/"
        }
      ]
    }
  ]
}
```

## Database Migrations

### Alembic Setup

```python
# alembic/env.py
from logging.config import fileConfig
from sqlalchemy import engine_from_config, pool
from alembic import context
from app.database import Base
from app.models import *  # Import all models
from app.config import settings

config = context.config
config.set_main_option("sqlalchemy.url", settings.DATABASE_URL.replace("+asyncpg", ""))

if config.config_file_name is not None:
    fileConfig(config.config_file_name)

target_metadata = Base.metadata

def run_migrations_online():
    connectable = engine_from_config(
        config.get_section(config.config_ini_section),
        prefix="sqlalchemy.",
        poolclass=pool.NullPool,
    )

    with connectable.connect() as connection:
        context.configure(
            connection=connection,
            target_metadata=target_metadata
        )

        with context.begin_transaction():
            context.run_migrations()

run_migrations_online()
```

### Migration Commands

```bash
# Create new migration
alembic revision --autogenerate -m "Add audit_logs table"

# Apply migrations
alembic upgrade head

# Rollback one migration
alembic downgrade -1

# Show migration history
alembic history
```

## Monitoring & Logging

### Frontend Error Tracking

```typescript
// src/lib/error-tracking.ts
export function initErrorTracking() {
  // Catch unhandled errors
  window.addEventListener("error", (event) => {
    logError({
      type: "uncaught",
      message: event.message,
      filename: event.filename,
      lineno: event.lineno,
      colno: event.colno,
    });
  });

  // Catch unhandled promise rejections
  window.addEventListener("unhandledrejection", (event) => {
    logError({
      type: "unhandledrejection",
      message: event.reason?.message || String(event.reason),
    });
  });
}

async function logError(error: Record<string, unknown>) {
  // Store locally if offline
  if (!navigator.onLine) {
    await db.table("_errors").add({
      ...error,
      timestamp: Date.now(),
      synced: false,
    });
    return;
  }

  // Send to error tracking service
  try {
    await fetch("/api/errors", {
      method: "POST",
      headers: { "Content-Type": "application/json" },
      body: JSON.stringify(error),
    });
  } catch {
    // Queue for later
  }
}
```

### Backend Logging

```python
# app/utils/logging.py
import logging
import json
from datetime import datetime
from fastapi import Request

class JSONFormatter(logging.Formatter):
    def format(self, record):
        log_record = {
            "timestamp": datetime.utcnow().isoformat(),
            "level": record.levelname,
            "message": record.getMessage(),
            "module": record.module,
            "function": record.funcName,
            "line": record.lineno,
        }
        if hasattr(record, "extra"):
            log_record.update(record.extra)
        return json.dumps(log_record)

def setup_logging():
    logger = logging.getLogger("app")
    handler = logging.StreamHandler()
    handler.setFormatter(JSONFormatter())
    logger.addHandler(handler)
    logger.setLevel(logging.INFO)
    return logger

logger = setup_logging()

# Request logging middleware
async def log_requests(request: Request, call_next):
    start_time = datetime.utcnow()
    response = await call_next(request)
    duration = (datetime.utcnow() - start_time).total_seconds()

    logger.info(
        "Request completed",
        extra={
            "method": request.method,
            "path": request.url.path,
            "status_code": response.status_code,
            "duration_seconds": duration,
            "tenant_id": request.headers.get("X-Tenant-ID"),
        }
    )

    return response
```

## Best Practices Summary

1. **Separate concerns** - Keep frontend/backend in separate directories
2. **Use TypeScript** - Full type safety across the stack
3. **Environment variables** - Never commit secrets
4. **Database migrations** - Always use versioned migrations
5. **Docker for development** - Consistent environment
6. **CI/CD from day one** - Automated testing and deployment
7. **Monitoring** - Log errors, track performance
8. **Documentation** - Keep README updated
9. **Security** - Follow OWASP guidelines
10. **Testing** - Aim for 80%+ coverage on critical paths
