# Local Storage with IndexedDB (Dexie.js)

## Why Dexie.js

Dexie.js is the most popular IndexedDB wrapper, used by 100,000+ applications. It provides:
- Promise-based API
- Live queries with `liveQuery()`
- Excellent TypeScript support
- Built-in sync capabilities (Dexie Cloud)

## Installation

```bash
npm install dexie dexie-react-hooks
```

## Database Schema Design

### Multi-Tenant Schema

```typescript
// src/lib/db.ts
import Dexie, { type EntityTable } from "dexie";

// Entity interfaces
interface Tenant {
  id: string;
  name: string;
  settings: Record<string, unknown>;
  createdAt: number;
  updatedAt: number;
}

interface User {
  id: string;
  tenantId: string;
  email: string;
  name: string;
  role: string;
  permissions: string[];
  lastSyncAt: number;
}

interface SyncQueueItem {
  id: string;
  tenantId: string;
  userId: string;
  operation: "create" | "update" | "delete";
  entity: string;
  entityId: string;
  data: Record<string, unknown>;
  timestamp: number;
  retryCount: number;
  status: "pending" | "processing" | "completed" | "failed";
  error?: string;
  serverTimestamp?: number;
}

interface AuditLog {
  id: string;
  tenantId: string;
  userId: string;
  action: string;
  entity: string;
  entityId: string;
  changes: Record<string, unknown>;
  timestamp: number;
  synced: boolean;
}

// Generic data table for tenant-specific data
interface DataRecord {
  id: string;
  tenantId: string;
  type: string;
  data: Record<string, unknown>;
  createdAt: number;
  updatedAt: number;
  deletedAt?: number;
  version: number;
  syncStatus: "synced" | "pending" | "conflict";
}

// Database class
class AppDatabase extends Dexie {
  tenants!: EntityTable<Tenant, "id">;
  users!: EntityTable<User, "id">;
  syncQueue!: EntityTable<SyncQueueItem, "id">;
  auditLogs!: EntityTable<AuditLog, "id">;
  data!: EntityTable<DataRecord, "id">;

  constructor() {
    super("OfflineFirstApp");

    this.version(1).stores({
      tenants: "id, name, updatedAt",
      users: "id, tenantId, email, role, lastSyncAt",
      syncQueue: "id, tenantId, status, timestamp, [tenantId+status]",
      auditLogs: "id, tenantId, userId, timestamp, synced, [tenantId+synced]",
      data: "id, tenantId, type, updatedAt, syncStatus, [tenantId+type], [tenantId+syncStatus]",
    });
  }
}

export const db = new AppDatabase();
```

## React Integration with Live Queries

### useLiveQuery Hook

```typescript
// src/hooks/useData.ts
import { useLiveQuery } from "dexie-react-hooks";
import { db } from "@/lib/db";

export function useDataByType(tenantId: string, type: string) {
  return useLiveQuery(
    () => db.data
      .where("[tenantId+type]")
      .equals([tenantId, type])
      .and((record) => !record.deletedAt)
      .sortBy("updatedAt"),
    [tenantId, type],
    [] // Default value while loading
  );
}

export function usePendingSyncCount(tenantId: string) {
  return useLiveQuery(
    () => db.syncQueue
      .where("[tenantId+status]")
      .equals([tenantId, "pending"])
      .count(),
    [tenantId],
    0
  );
}

export function useRecentAuditLogs(tenantId: string, limit = 50) {
  return useLiveQuery(
    () => db.auditLogs
      .where("tenantId")
      .equals(tenantId)
      .reverse()
      .limit(limit)
      .toArray(),
    [tenantId, limit],
    []
  );
}
```

## CRUD Operations with Sync Queue

### Data Service

```typescript
// src/lib/data-service.ts
import { db } from "./db";
import { getCurrentUser } from "./auth";

export class DataService {
  private tenantId: string;
  private userId: string;

  constructor(tenantId: string, userId: string) {
    this.tenantId = tenantId;
    this.userId = userId;
  }

  async create<T extends Record<string, unknown>>(
    type: string,
    data: T
  ): Promise<string> {
    const id = crypto.randomUUID();
    const now = Date.now();

    const record = {
      id,
      tenantId: this.tenantId,
      type,
      data,
      createdAt: now,
      updatedAt: now,
      version: 1,
      syncStatus: "pending" as const,
    };

    await db.transaction("rw", [db.data, db.syncQueue, db.auditLogs], async () => {
      await db.data.add(record);

      await db.syncQueue.add({
        id: crypto.randomUUID(),
        tenantId: this.tenantId,
        userId: this.userId,
        operation: "create",
        entity: type,
        entityId: id,
        data: record,
        timestamp: now,
        retryCount: 0,
        status: "pending",
      });

      await db.auditLogs.add({
        id: crypto.randomUUID(),
        tenantId: this.tenantId,
        userId: this.userId,
        action: "create",
        entity: type,
        entityId: id,
        changes: { new: data },
        timestamp: now,
        synced: false,
      });
    });

    return id;
  }

  async update<T extends Record<string, unknown>>(
    type: string,
    id: string,
    updates: Partial<T>
  ): Promise<void> {
    const now = Date.now();
    const existing = await db.data.get(id);

    if (!existing || existing.tenantId !== this.tenantId) {
      throw new Error("Record not found");
    }

    const oldData = { ...existing.data };
    const newData = { ...existing.data, ...updates };

    await db.transaction("rw", [db.data, db.syncQueue, db.auditLogs], async () => {
      await db.data.update(id, {
        data: newData,
        updatedAt: now,
        version: existing.version + 1,
        syncStatus: "pending",
      });

      await db.syncQueue.add({
        id: crypto.randomUUID(),
        tenantId: this.tenantId,
        userId: this.userId,
        operation: "update",
        entity: type,
        entityId: id,
        data: { updates, version: existing.version + 1 },
        timestamp: now,
        retryCount: 0,
        status: "pending",
      });

      await db.auditLogs.add({
        id: crypto.randomUUID(),
        tenantId: this.tenantId,
        userId: this.userId,
        action: "update",
        entity: type,
        entityId: id,
        changes: { old: oldData, new: newData },
        timestamp: now,
        synced: false,
      });
    });
  }

  async delete(type: string, id: string): Promise<void> {
    const now = Date.now();
    const existing = await db.data.get(id);

    if (!existing || existing.tenantId !== this.tenantId) {
      throw new Error("Record not found");
    }

    // Soft delete
    await db.transaction("rw", [db.data, db.syncQueue, db.auditLogs], async () => {
      await db.data.update(id, {
        deletedAt: now,
        updatedAt: now,
        syncStatus: "pending",
      });

      await db.syncQueue.add({
        id: crypto.randomUUID(),
        tenantId: this.tenantId,
        userId: this.userId,
        operation: "delete",
        entity: type,
        entityId: id,
        data: { deletedAt: now },
        timestamp: now,
        retryCount: 0,
        status: "pending",
      });

      await db.auditLogs.add({
        id: crypto.randomUUID(),
        tenantId: this.tenantId,
        userId: this.userId,
        action: "delete",
        entity: type,
        entityId: id,
        changes: { deleted: existing.data },
        timestamp: now,
        synced: false,
      });
    });
  }

  async getById(id: string): Promise<DataRecord | undefined> {
    const record = await db.data.get(id);
    if (record?.tenantId !== this.tenantId || record.deletedAt) {
      return undefined;
    }
    return record;
  }

  async query(
    type: string,
    options: {
      filter?: (record: DataRecord) => boolean;
      sortBy?: keyof DataRecord;
      limit?: number;
      offset?: number;
    } = {}
  ): Promise<DataRecord[]> {
    let collection = db.data
      .where("[tenantId+type]")
      .equals([this.tenantId, type])
      .and((record) => !record.deletedAt);

    if (options.filter) {
      collection = collection.and(options.filter);
    }

    let results = await collection.toArray();

    if (options.sortBy) {
      results.sort((a, b) => {
        const aVal = a[options.sortBy!];
        const bVal = b[options.sortBy!];
        return aVal < bVal ? -1 : aVal > bVal ? 1 : 0;
      });
    }

    if (options.offset) {
      results = results.slice(options.offset);
    }

    if (options.limit) {
      results = results.slice(0, options.limit);
    }

    return results;
  }
}
```

## Storage Management

### Quota Monitoring

```typescript
// src/lib/storage-manager.ts
export class StorageManager {
  async getStorageInfo() {
    if (!navigator.storage?.estimate) {
      return null;
    }

    const estimate = await navigator.storage.estimate();
    return {
      usage: estimate.usage ?? 0,
      quota: estimate.quota ?? 0,
      usageInMB: ((estimate.usage ?? 0) / 1024 / 1024).toFixed(2),
      quotaInMB: ((estimate.quota ?? 0) / 1024 / 1024).toFixed(2),
      percentUsed: (((estimate.usage ?? 0) / (estimate.quota ?? 1)) * 100).toFixed(1),
    };
  }

  async requestPersistentStorage() {
    if (navigator.storage?.persist) {
      const granted = await navigator.storage.persist();
      return granted;
    }
    return false;
  }

  async isPersisted() {
    if (navigator.storage?.persisted) {
      return await navigator.storage.persisted();
    }
    return false;
  }

  async pruneOldData(tenantId: string, daysToKeep = 30) {
    const cutoffDate = Date.now() - (daysToKeep * 24 * 60 * 60 * 1000);

    // Delete old synced audit logs
    await db.auditLogs
      .where("tenantId")
      .equals(tenantId)
      .and((log) => log.synced && log.timestamp < cutoffDate)
      .delete();

    // Delete old completed sync queue items
    await db.syncQueue
      .where("[tenantId+status]")
      .equals([tenantId, "completed"])
      .and((item) => item.timestamp < cutoffDate)
      .delete();

    // Delete soft-deleted records older than cutoff
    await db.data
      .where("tenantId")
      .equals(tenantId)
      .and((record) => record.deletedAt && record.deletedAt < cutoffDate)
      .delete();
  }
}
```

## Database Migrations

```typescript
// src/lib/db.ts - Extended version handling
class AppDatabase extends Dexie {
  // ... properties

  constructor() {
    super("OfflineFirstApp");

    // Version 1: Initial schema
    this.version(1).stores({
      tenants: "id, name, updatedAt",
      users: "id, tenantId, email, role",
      syncQueue: "id, tenantId, status, timestamp",
      auditLogs: "id, tenantId, userId, timestamp, synced",
      data: "id, tenantId, type, updatedAt, syncStatus",
    });

    // Version 2: Add compound indexes for performance
    this.version(2).stores({
      tenants: "id, name, updatedAt",
      users: "id, tenantId, email, role, lastSyncAt",
      syncQueue: "id, tenantId, status, timestamp, [tenantId+status]",
      auditLogs: "id, tenantId, userId, timestamp, synced, [tenantId+synced]",
      data: "id, tenantId, type, updatedAt, syncStatus, [tenantId+type], [tenantId+syncStatus]",
    });

    // Version 3: Add new fields with migration
    this.version(3)
      .stores({
        // Same indexes
      })
      .upgrade(async (tx) => {
        // Migrate existing data
        await tx.table("data").toCollection().modify((record) => {
          if (!record.version) {
            record.version = 1;
          }
        });
      });
  }
}
```

## Best Practices

1. **Use compound indexes** for multi-field queries (`[tenantId+type]`)
2. **Always include tenantId** in queries for isolation
3. **Use transactions** for multi-table operations
4. **Implement soft deletes** for sync compatibility
5. **Version your records** for conflict detection
6. **Prune old data** to manage storage quota
7. **Use liveQuery** for reactive UI updates
8. **Handle errors gracefully** - IndexedDB can fail (private browsing, quota)

## Common Issues

| Issue | Solution |
|-------|----------|
| Private browsing fails | Catch errors, show "offline features unavailable" |
| Quota exceeded | Implement pruning, request persistent storage |
| Slow queries | Add appropriate indexes, use compound keys |
| Data not reactive | Use `useLiveQuery` instead of manual queries |
| Tenant data leakage | Always filter by tenantId in queries |
