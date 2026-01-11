# Multi-Tenant Backend Architecture (Python)

## Multi-Tenancy Patterns

### Pattern Comparison

| Pattern | Isolation | Complexity | Cost | Use Case |
|---------|-----------|------------|------|----------|
| **Shared DB + tenant_id** | Low | Low | Lowest | Small tenants, startups |
| **Schema-per-tenant** | Medium | Medium | Medium | Compliance, medium scale |
| **Database-per-tenant** | High | High | Highest | Enterprise, strict isolation |
| **Row-Level Security** | Medium | Low | Low | PostgreSQL, best balance |

## FastAPI Backend Setup

### Project Structure

```
backend/
├── app/
│   ├── __init__.py
│   ├── main.py
│   ├── config.py
│   ├── database.py
│   ├── middleware/
│   │   ├── __init__.py
│   │   ├── tenant.py
│   │   └── auth.py
│   ├── models/
│   │   ├── __init__.py
│   │   ├── base.py
│   │   ├── tenant.py
│   │   ├── user.py
│   │   └── audit.py
│   ├── schemas/
│   │   ├── __init__.py
│   │   ├── sync.py
│   │   └── auth.py
│   ├── api/
│   │   ├── __init__.py
│   │   ├── deps.py
│   │   ├── auth.py
│   │   ├── sync.py
│   │   └── tenants.py
│   └── services/
│       ├── __init__.py
│       ├── sync.py
│       └── audit.py
├── alembic/
├── tests/
├── requirements.txt
└── Dockerfile
```

### Main Application

```python
# app/main.py
from fastapi import FastAPI
from fastapi.middleware.cors import CORSMiddleware
from contextlib import asynccontextmanager

from app.database import engine, Base
from app.middleware.tenant import TenantMiddleware
from app.api import auth, sync, tenants

@asynccontextmanager
async def lifespan(app: FastAPI):
    # Startup
    async with engine.begin() as conn:
        await conn.run_sync(Base.metadata.create_all)
    yield
    # Shutdown
    await engine.dispose()

app = FastAPI(
    title="Offline-First Multi-Tenant API",
    lifespan=lifespan
)

# CORS
app.add_middleware(
    CORSMiddleware,
    allow_origins=["*"],  # Configure for production
    allow_credentials=True,
    allow_methods=["*"],
    allow_headers=["*"],
)

# Tenant middleware
app.add_middleware(TenantMiddleware)

# Routes
app.include_router(auth.router, prefix="/api/auth", tags=["auth"])
app.include_router(sync.router, prefix="/api/sync", tags=["sync"])
app.include_router(tenants.router, prefix="/api/tenants", tags=["tenants"])
```

### Database Configuration

```python
# app/database.py
from sqlalchemy.ext.asyncio import create_async_engine, AsyncSession
from sqlalchemy.orm import sessionmaker, declarative_base
from app.config import settings

engine = create_async_engine(
    settings.DATABASE_URL,
    echo=settings.DEBUG,
    pool_pre_ping=True,
    pool_size=10,
    max_overflow=20,
)

AsyncSessionLocal = sessionmaker(
    engine,
    class_=AsyncSession,
    expire_on_commit=False
)

Base = declarative_base()

async def get_db():
    async with AsyncSessionLocal() as session:
        try:
            yield session
        finally:
            await session.close()
```

## Tenant Middleware

```python
# app/middleware/tenant.py
from fastapi import Request, HTTPException
from starlette.middleware.base import BaseHTTPMiddleware
from typing import Optional

class TenantContext:
    """Thread-local tenant context"""
    _tenant_id: Optional[str] = None

    @classmethod
    def set(cls, tenant_id: str):
        cls._tenant_id = tenant_id

    @classmethod
    def get(cls) -> Optional[str]:
        return cls._tenant_id

    @classmethod
    def clear(cls):
        cls._tenant_id = None

class TenantMiddleware(BaseHTTPMiddleware):
    EXEMPT_PATHS = {"/api/auth/login", "/api/auth/register", "/health", "/docs", "/openapi.json"}

    async def dispatch(self, request: Request, call_next):
        # Skip tenant check for exempt paths
        if request.url.path in self.EXEMPT_PATHS:
            return await call_next(request)

        # Extract tenant from header or subdomain
        tenant_id = self._extract_tenant(request)

        if not tenant_id:
            raise HTTPException(
                status_code=400,
                detail="X-Tenant-ID header required"
            )

        # Set tenant context
        TenantContext.set(tenant_id)

        try:
            response = await call_next(request)
            return response
        finally:
            TenantContext.clear()

    def _extract_tenant(self, request: Request) -> Optional[str]:
        # Try header first
        tenant_id = request.headers.get("X-Tenant-ID")
        if tenant_id:
            return tenant_id

        # Try subdomain
        host = request.headers.get("host", "")
        if "." in host:
            subdomain = host.split(".")[0]
            if subdomain not in ("www", "api"):
                return subdomain

        return None
```

## Models with Multi-Tenancy

### Base Model with Tenant Filtering

```python
# app/models/base.py
from sqlalchemy import Column, String, DateTime, Boolean, event
from sqlalchemy.ext.declarative import declared_attr
from sqlalchemy.sql import func
from app.database import Base
from app.middleware.tenant import TenantContext
import uuid

class TenantMixin:
    """Mixin for tenant-scoped models"""

    @declared_attr
    def tenant_id(cls):
        return Column(String(36), nullable=False, index=True)

class TimestampMixin:
    """Mixin for timestamp fields"""
    created_at = Column(DateTime(timezone=True), server_default=func.now())
    updated_at = Column(DateTime(timezone=True), server_default=func.now(), onupdate=func.now())

class SoftDeleteMixin:
    """Mixin for soft delete"""
    deleted_at = Column(DateTime(timezone=True), nullable=True)
    is_deleted = Column(Boolean, default=False)

class BaseModel(Base, TenantMixin, TimestampMixin, SoftDeleteMixin):
    """Base model with all common fields"""
    __abstract__ = True

    id = Column(String(36), primary_key=True, default=lambda: str(uuid.uuid4()))
    version = Column(Integer, default=1)

# Auto-set tenant_id on insert
@event.listens_for(BaseModel, "before_insert", propagate=True)
def set_tenant_id(mapper, connection, target):
    if hasattr(target, "tenant_id") and not target.tenant_id:
        target.tenant_id = TenantContext.get()
```

### Data Model

```python
# app/models/data.py
from sqlalchemy import Column, String, JSON, Integer
from app.models.base import BaseModel

class DataRecord(BaseModel):
    __tablename__ = "data_records"

    type = Column(String(100), nullable=False, index=True)
    data = Column(JSON, nullable=False, default={})
    sync_status = Column(String(20), default="synced")  # synced, pending, conflict

    __table_args__ = (
        Index("ix_data_tenant_type", "tenant_id", "type"),
        Index("ix_data_tenant_sync", "tenant_id", "sync_status"),
    )
```

### Audit Log Model

```python
# app/models/audit.py
from sqlalchemy import Column, String, JSON, DateTime, ForeignKey
from sqlalchemy.sql import func
from app.models.base import BaseModel

class AuditLog(BaseModel):
    __tablename__ = "audit_logs"

    user_id = Column(String(36), ForeignKey("users.id"), nullable=False)
    action = Column(String(50), nullable=False)  # create, update, delete
    entity = Column(String(100), nullable=False)
    entity_id = Column(String(36), nullable=False)
    changes = Column(JSON, nullable=False, default={})
    ip_address = Column(String(45), nullable=True)
    user_agent = Column(String(500), nullable=True)

    __table_args__ = (
        Index("ix_audit_tenant_time", "tenant_id", "created_at"),
        Index("ix_audit_entity", "tenant_id", "entity", "entity_id"),
    )
```

## Row-Level Security (PostgreSQL)

### Enable RLS

```sql
-- Enable RLS on tables
ALTER TABLE data_records ENABLE ROW LEVEL SECURITY;
ALTER TABLE audit_logs ENABLE ROW LEVEL SECURITY;

-- Create policies
CREATE POLICY tenant_isolation_data ON data_records
    USING (tenant_id = current_setting('app.tenant_id', true));

CREATE POLICY tenant_isolation_audit ON audit_logs
    USING (tenant_id = current_setting('app.tenant_id', true));

-- Force RLS even for table owners
ALTER TABLE data_records FORCE ROW LEVEL SECURITY;
ALTER TABLE audit_logs FORCE ROW LEVEL SECURITY;
```

### Set Tenant Context in SQLAlchemy

```python
# app/database.py - Enhanced with RLS
from sqlalchemy import event
from sqlalchemy.orm import Session

@event.listens_for(Session, "after_begin")
def set_tenant_context(session, transaction, connection):
    tenant_id = TenantContext.get()
    if tenant_id:
        connection.execute(
            text(f"SET LOCAL app.tenant_id = '{tenant_id}'")
        )
```

## Sync API Endpoints

```python
# app/api/sync.py
from fastapi import APIRouter, Depends, HTTPException
from sqlalchemy.ext.asyncio import AsyncSession
from sqlalchemy import select, and_
from typing import List

from app.database import get_db
from app.middleware.tenant import TenantContext
from app.models.data import DataRecord
from app.schemas.sync import (
    SyncBatchRequest,
    SyncBatchResponse,
    SyncItemResult,
    ChangesResponse
)
from app.services.sync import SyncService

router = APIRouter()

@router.post("/batch", response_model=SyncBatchResponse)
async def sync_batch(
    request: SyncBatchRequest,
    db: AsyncSession = Depends(get_db)
):
    """Process a batch of sync operations from client"""
    tenant_id = TenantContext.get()
    sync_service = SyncService(db, tenant_id)

    results = []
    for item in request.items:
        try:
            result = await sync_service.process_item(item)
            results.append(result)
        except Exception as e:
            results.append(SyncItemResult(
                client_id=item.id,
                status="error",
                error=str(e)
            ))

    await db.commit()
    return SyncBatchResponse(results=results)

@router.get("/changes", response_model=ChangesResponse)
async def get_changes(
    since: int = 0,
    limit: int = 100,
    db: AsyncSession = Depends(get_db)
):
    """Get changes since timestamp for delta sync"""
    tenant_id = TenantContext.get()

    query = select(DataRecord).where(
        and_(
            DataRecord.tenant_id == tenant_id,
            DataRecord.updated_at > datetime.fromtimestamp(since / 1000)
        )
    ).order_by(DataRecord.updated_at).limit(limit)

    result = await db.execute(query)
    records = result.scalars().all()

    return ChangesResponse(
        changes=[record.to_dict() for record in records],
        has_more=len(records) == limit,
        sync_timestamp=int(datetime.utcnow().timestamp() * 1000)
    )

@router.post("/resolve")
async def resolve_conflict(
    entity_id: str,
    resolution: str,  # "keep_local", "keep_server", "merge"
    merged_data: dict = None,
    db: AsyncSession = Depends(get_db)
):
    """Resolve a sync conflict"""
    tenant_id = TenantContext.get()

    record = await db.get(DataRecord, entity_id)
    if not record or record.tenant_id != tenant_id:
        raise HTTPException(status_code=404, detail="Record not found")

    if resolution == "keep_server":
        # No changes needed, server version is already current
        pass
    elif resolution == "keep_local":
        # Client will re-push their version
        pass
    elif resolution == "merge" and merged_data:
        record.data = merged_data
        record.version += 1

    record.sync_status = "synced"
    await db.commit()

    return {"status": "resolved", "version": record.version}
```

## Sync Service

```python
# app/services/sync.py
from sqlalchemy.ext.asyncio import AsyncSession
from sqlalchemy import select
from app.models.data import DataRecord
from app.models.audit import AuditLog
from app.schemas.sync import SyncItem, SyncItemResult

class SyncService:
    def __init__(self, db: AsyncSession, tenant_id: str):
        self.db = db
        self.tenant_id = tenant_id

    async def process_item(self, item: SyncItem) -> SyncItemResult:
        if item.operation == "create":
            return await self._handle_create(item)
        elif item.operation == "update":
            return await self._handle_update(item)
        elif item.operation == "delete":
            return await self._handle_delete(item)
        else:
            return SyncItemResult(
                client_id=item.id,
                status="error",
                error=f"Unknown operation: {item.operation}"
            )

    async def _handle_create(self, item: SyncItem) -> SyncItemResult:
        # Check if record already exists (idempotency)
        existing = await self.db.get(DataRecord, item.entity_id)
        if existing:
            if existing.tenant_id != self.tenant_id:
                return SyncItemResult(
                    client_id=item.id,
                    status="error",
                    error="Tenant mismatch"
                )
            # Already created, return success
            return SyncItemResult(
                client_id=item.id,
                status="success",
                version=existing.version
            )

        # Create new record
        record = DataRecord(
            id=item.entity_id,
            tenant_id=self.tenant_id,
            type=item.entity,
            data=item.data.get("data", {}),
            version=1,
            sync_status="synced"
        )
        self.db.add(record)

        # Audit log
        await self._log_audit(item, "create")

        return SyncItemResult(
            client_id=item.id,
            status="success",
            version=1
        )

    async def _handle_update(self, item: SyncItem) -> SyncItemResult:
        record = await self.db.get(DataRecord, item.entity_id)

        if not record:
            return SyncItemResult(
                client_id=item.id,
                status="error",
                error="Record not found"
            )

        if record.tenant_id != self.tenant_id:
            return SyncItemResult(
                client_id=item.id,
                status="error",
                error="Tenant mismatch"
            )

        client_version = item.data.get("version", 0)

        # Conflict detection
        if client_version < record.version:
            return SyncItemResult(
                client_id=item.id,
                status="conflict",
                version=record.version,
                server_data=record.data,
                server_timestamp=int(record.updated_at.timestamp() * 1000)
            )

        # Apply update
        old_data = dict(record.data)
        record.data = {**record.data, **item.data.get("updates", {})}
        record.version += 1
        record.sync_status = "synced"

        # Audit log
        await self._log_audit(item, "update", old_data)

        return SyncItemResult(
            client_id=item.id,
            status="success",
            version=record.version
        )

    async def _handle_delete(self, item: SyncItem) -> SyncItemResult:
        record = await self.db.get(DataRecord, item.entity_id)

        if not record or record.tenant_id != self.tenant_id:
            return SyncItemResult(
                client_id=item.id,
                status="success",  # Idempotent
                version=0
            )

        # Soft delete
        record.is_deleted = True
        record.deleted_at = datetime.utcnow()
        record.sync_status = "synced"

        # Audit log
        await self._log_audit(item, "delete")

        return SyncItemResult(
            client_id=item.id,
            status="success",
            version=record.version
        )

    async def _log_audit(self, item: SyncItem, action: str, old_data: dict = None):
        audit = AuditLog(
            tenant_id=self.tenant_id,
            user_id=item.user_id,
            action=action,
            entity=item.entity,
            entity_id=item.entity_id,
            changes={
                "old": old_data,
                "new": item.data
            }
        )
        self.db.add(audit)
```

## Docker Configuration

```dockerfile
# Dockerfile
FROM python:3.11-slim

WORKDIR /app

# Install dependencies
COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt

# Copy application
COPY app/ app/
COPY alembic/ alembic/
COPY alembic.ini .

# Run with uvicorn
CMD ["uvicorn", "app.main:app", "--host", "0.0.0.0", "--port", "8000"]
```

```yaml
# docker-compose.yml
version: "3.8"
services:
  api:
    build: .
    ports:
      - "8000:8000"
    environment:
      - DATABASE_URL=postgresql+asyncpg://user:pass@db:5432/app
      - JWT_SECRET=your-secret-key
    depends_on:
      - db

  db:
    image: postgres:15
    environment:
      - POSTGRES_USER=user
      - POSTGRES_PASSWORD=pass
      - POSTGRES_DB=app
    volumes:
      - pgdata:/var/lib/postgresql/data

volumes:
  pgdata:
```

## Best Practices

1. **Always filter by tenant_id** - Never trust client-provided data alone
2. **Use RLS as a safety net** - Even if app logic fails, RLS prevents leakage
3. **Audit everything** - Critical for compliance and debugging
4. **Implement soft deletes** - Required for sync and data recovery
5. **Version all records** - Essential for conflict detection
6. **Use async everywhere** - FastAPI + asyncpg for best performance
7. **Batch sync operations** - Reduce round trips
8. **Implement idempotency** - Clients may retry failed requests
