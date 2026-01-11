# Data Synchronization Strategies

## Sync Architecture Overview

```
┌─────────────────────────────────────────────────────────────┐
│                    CLIENT (IndexedDB)                       │
│  ┌─────────────┐  ┌─────────────┐  ┌─────────────────────┐ │
│  │ Local Data  │←→│ Sync Queue  │→→│ Conflict Resolver   │ │
│  └─────────────┘  └─────────────┘  └─────────────────────┘ │
└─────────────────────────────────────────────────────────────┘
                            ↓↑
┌─────────────────────────────────────────────────────────────┐
│                     SYNC ENDPOINTS                          │
│  ┌─────────────┐  ┌─────────────┐  ┌─────────────────────┐ │
│  │ POST /sync  │  │ GET /changes│  │ POST /resolve       │ │
│  │   (push)    │  │   (pull)    │  │   (conflicts)       │ │
│  └─────────────┘  └─────────────┘  └─────────────────────┘ │
└─────────────────────────────────────────────────────────────┘
                            ↓↑
┌─────────────────────────────────────────────────────────────┐
│                    SERVER DATABASE                          │
│         (Source of truth with version tracking)             │
└─────────────────────────────────────────────────────────────┘
```

## Conflict Resolution Strategies

### 1. Last-Write-Wins (LWW)

Simple but may lose data. Best for non-critical fields.

```typescript
// src/lib/sync/lww-resolver.ts
interface VersionedRecord {
  id: string;
  data: Record<string, unknown>;
  updatedAt: number;  // Server timestamp
  version: number;
}

export function resolveLWW(
  local: VersionedRecord,
  server: VersionedRecord
): VersionedRecord {
  // Server timestamp wins (more reliable than client clocks)
  return server.updatedAt >= local.updatedAt ? server : local;
}
```

### 2. Field-Level Merge

Preserves non-conflicting field changes from both sides.

```typescript
// src/lib/sync/field-merge-resolver.ts
interface FieldChange {
  field: string;
  oldValue: unknown;
  newValue: unknown;
  timestamp: number;
}

export function resolveFieldLevel(
  base: Record<string, unknown>,
  local: Record<string, unknown>,
  server: Record<string, unknown>,
  localTimestamp: number,
  serverTimestamp: number
): { merged: Record<string, unknown>; conflicts: FieldChange[] } {
  const merged = { ...base };
  const conflicts: FieldChange[] = [];

  const allFields = new Set([
    ...Object.keys(local),
    ...Object.keys(server),
  ]);

  for (const field of allFields) {
    const baseValue = base[field];
    const localValue = local[field];
    const serverValue = server[field];

    const localChanged = !deepEqual(baseValue, localValue);
    const serverChanged = !deepEqual(baseValue, serverValue);

    if (localChanged && serverChanged) {
      // Both changed - conflict
      if (!deepEqual(localValue, serverValue)) {
        // Different values - use server (LWW) but record conflict
        merged[field] = serverTimestamp >= localTimestamp ? serverValue : localValue;
        conflicts.push({
          field,
          oldValue: localValue,
          newValue: serverValue,
          timestamp: serverTimestamp,
        });
      } else {
        // Same value - no conflict
        merged[field] = localValue;
      }
    } else if (localChanged) {
      merged[field] = localValue;
    } else if (serverChanged) {
      merged[field] = serverValue;
    } else {
      merged[field] = baseValue;
    }
  }

  return { merged, conflicts };
}

function deepEqual(a: unknown, b: unknown): boolean {
  return JSON.stringify(a) === JSON.stringify(b);
}
```

### 3. Operation-Based (Intent-Based)

Best for counters, lists, and inventory. Preserves intent rather than state.

```typescript
// src/lib/sync/operation-resolver.ts
type Operation =
  | { type: "set"; field: string; value: unknown }
  | { type: "increment"; field: string; amount: number }
  | { type: "append"; field: string; item: unknown }
  | { type: "remove"; field: string; item: unknown };

interface OperationRecord {
  id: string;
  entityId: string;
  operation: Operation;
  timestamp: number;
  clientId: string;
}

export function applyOperations(
  base: Record<string, unknown>,
  operations: OperationRecord[]
): Record<string, unknown> {
  // Sort by timestamp, then by clientId for determinism
  const sorted = [...operations].sort((a, b) => {
    if (a.timestamp !== b.timestamp) return a.timestamp - b.timestamp;
    return a.clientId.localeCompare(b.clientId);
  });

  let result = { ...base };

  for (const op of sorted) {
    result = applyOperation(result, op.operation);
  }

  return result;
}

function applyOperation(
  state: Record<string, unknown>,
  op: Operation
): Record<string, unknown> {
  const result = { ...state };

  switch (op.type) {
    case "set":
      result[op.field] = op.value;
      break;
    case "increment":
      result[op.field] = (Number(result[op.field]) || 0) + op.amount;
      break;
    case "append":
      const arr = Array.isArray(result[op.field]) ? [...result[op.field]] : [];
      arr.push(op.item);
      result[op.field] = arr;
      break;
    case "remove":
      if (Array.isArray(result[op.field])) {
        result[op.field] = result[op.field].filter(
          (item: unknown) => !deepEqual(item, op.item)
        );
      }
      break;
  }

  return result;
}
```

### 4. CRDT-Based (for Collaborative Editing)

Use Yjs or Automerge for complex collaborative scenarios.

```typescript
// src/lib/sync/crdt-sync.ts
import * as Y from "yjs";
import { IndexeddbPersistence } from "y-indexeddb";

export class CRDTSync {
  private doc: Y.Doc;
  private persistence: IndexeddbPersistence;

  constructor(docId: string) {
    this.doc = new Y.Doc();
    this.persistence = new IndexeddbPersistence(docId, this.doc);
  }

  async waitForSync(): Promise<void> {
    return new Promise((resolve) => {
      this.persistence.on("synced", resolve);
    });
  }

  getMap(name: string): Y.Map<unknown> {
    return this.doc.getMap(name);
  }

  getText(name: string): Y.Text {
    return this.doc.getText(name);
  }

  getArray(name: string): Y.Array<unknown> {
    return this.doc.getArray(name);
  }

  // Encode state for server sync
  encodeState(): Uint8Array {
    return Y.encodeStateAsUpdate(this.doc);
  }

  // Apply update from server
  applyUpdate(update: Uint8Array): void {
    Y.applyUpdate(this.doc, update);
  }

  // Get state vector for delta sync
  getStateVector(): Uint8Array {
    return Y.encodeStateVector(this.doc);
  }

  // Get diff since state vector
  getDiff(stateVector: Uint8Array): Uint8Array {
    return Y.encodeStateAsUpdate(this.doc, stateVector);
  }
}
```

## Sync Queue Implementation

### Queue Manager

```typescript
// src/lib/sync/queue-manager.ts
import { db } from "../db";

export class SyncQueueManager {
  private isProcessing = false;
  private tenantId: string;

  constructor(tenantId: string) {
    this.tenantId = tenantId;
  }

  async processQueue(): Promise<SyncResult> {
    if (this.isProcessing) {
      return { success: false, reason: "already_processing" };
    }

    this.isProcessing = true;
    const results: SyncItemResult[] = [];

    try {
      const pendingItems = await db.syncQueue
        .where("[tenantId+status]")
        .equals([this.tenantId, "pending"])
        .sortBy("timestamp");

      if (pendingItems.length === 0) {
        return { success: true, synced: 0, results: [] };
      }

      // Batch items for efficiency (max 50 per request)
      const batches = this.batchItems(pendingItems, 50);

      for (const batch of batches) {
        const batchResults = await this.processBatch(batch);
        results.push(...batchResults);
      }

      return {
        success: true,
        synced: results.filter((r) => r.success).length,
        failed: results.filter((r) => !r.success).length,
        results,
      };
    } finally {
      this.isProcessing = false;
    }
  }

  private batchItems<T>(items: T[], size: number): T[][] {
    const batches: T[][] = [];
    for (let i = 0; i < items.length; i += size) {
      batches.push(items.slice(i, i + size));
    }
    return batches;
  }

  private async processBatch(
    items: SyncQueueItem[]
  ): Promise<SyncItemResult[]> {
    // Mark as processing
    await db.syncQueue.bulkUpdate(
      items.map((item) => ({
        key: item.id,
        changes: { status: "processing" },
      }))
    );

    try {
      const response = await fetch("/api/sync/batch", {
        method: "POST",
        headers: {
          "Content-Type": "application/json",
          "X-Tenant-ID": this.tenantId,
        },
        body: JSON.stringify({ items }),
      });

      if (!response.ok) {
        throw new Error(`Sync failed: ${response.status}`);
      }

      const serverResults = await response.json();
      return await this.handleBatchResults(items, serverResults);
    } catch (error) {
      // Mark as pending for retry
      await db.syncQueue.bulkUpdate(
        items.map((item) => ({
          key: item.id,
          changes: {
            status: "pending",
            retryCount: item.retryCount + 1,
            error: String(error),
          },
        }))
      );

      return items.map((item) => ({
        id: item.id,
        success: false,
        error: String(error),
      }));
    }
  }

  private async handleBatchResults(
    items: SyncQueueItem[],
    serverResults: ServerSyncResult[]
  ): Promise<SyncItemResult[]> {
    const results: SyncItemResult[] = [];

    for (const item of items) {
      const serverResult = serverResults.find((r) => r.clientId === item.id);

      if (!serverResult) {
        results.push({ id: item.id, success: false, error: "No server response" });
        continue;
      }

      if (serverResult.status === "success") {
        // Update local record with server data
        await db.transaction("rw", [db.data, db.syncQueue], async () => {
          await db.data.update(item.entityId, {
            syncStatus: "synced",
            version: serverResult.version,
          });
          await db.syncQueue.update(item.id, { status: "completed" });
        });
        results.push({ id: item.id, success: true });
      } else if (serverResult.status === "conflict") {
        // Handle conflict
        await this.handleConflict(item, serverResult);
        results.push({
          id: item.id,
          success: false,
          conflict: true,
          serverData: serverResult.serverData,
        });
      } else {
        // Mark as failed
        await db.syncQueue.update(item.id, {
          status: "failed",
          error: serverResult.error,
        });
        results.push({ id: item.id, success: false, error: serverResult.error });
      }
    }

    return results;
  }

  private async handleConflict(
    item: SyncQueueItem,
    serverResult: ServerSyncResult
  ): Promise<void> {
    const localRecord = await db.data.get(item.entityId);
    if (!localRecord) return;

    // Use field-level merge by default
    const { merged, conflicts } = resolveFieldLevel(
      serverResult.baseData,
      localRecord.data,
      serverResult.serverData,
      item.timestamp,
      serverResult.serverTimestamp
    );

    await db.transaction("rw", [db.data, db.syncQueue], async () => {
      await db.data.update(item.entityId, {
        data: merged,
        syncStatus: conflicts.length > 0 ? "conflict" : "pending",
        version: serverResult.version,
      });

      if (conflicts.length > 0) {
        // Store conflicts for user resolution
        await db.syncQueue.update(item.id, {
          status: "conflict",
          data: { ...item.data, conflicts },
        });
      } else {
        // Re-queue for sync with merged data
        await db.syncQueue.update(item.id, {
          status: "pending",
          data: { ...item.data, data: merged },
          retryCount: 0,
        });
      }
    });
  }
}

interface SyncResult {
  success: boolean;
  synced?: number;
  failed?: number;
  reason?: string;
  results?: SyncItemResult[];
}

interface SyncItemResult {
  id: string;
  success: boolean;
  error?: string;
  conflict?: boolean;
  serverData?: Record<string, unknown>;
}

interface ServerSyncResult {
  clientId: string;
  status: "success" | "conflict" | "error";
  version?: number;
  error?: string;
  serverData?: Record<string, unknown>;
  baseData?: Record<string, unknown>;
  serverTimestamp?: number;
}
```

## Delta Sync (Pull Changes)

```typescript
// src/lib/sync/delta-sync.ts
export class DeltaSync {
  private tenantId: string;

  constructor(tenantId: string) {
    this.tenantId = tenantId;
  }

  async pullChanges(): Promise<PullResult> {
    // Get last sync timestamp
    const lastSync = await this.getLastSyncTimestamp();

    const response = await fetch(
      `/api/sync/changes?since=${lastSync}&tenantId=${this.tenantId}`,
      {
        headers: { "X-Tenant-ID": this.tenantId },
      }
    );

    if (!response.ok) {
      throw new Error(`Pull failed: ${response.status}`);
    }

    const changes = await response.json();
    return await this.applyChanges(changes);
  }

  private async getLastSyncTimestamp(): Promise<number> {
    const user = await db.users.get({ tenantId: this.tenantId });
    return user?.lastSyncAt ?? 0;
  }

  private async applyChanges(changes: ServerChange[]): Promise<PullResult> {
    const applied: string[] = [];
    const conflicts: string[] = [];

    await db.transaction("rw", [db.data, db.users], async () => {
      for (const change of changes) {
        const local = await db.data.get(change.id);

        if (!local) {
          // New record from server
          await db.data.add({
            id: change.id,
            tenantId: this.tenantId,
            type: change.type,
            data: change.data,
            createdAt: change.createdAt,
            updatedAt: change.updatedAt,
            deletedAt: change.deletedAt,
            version: change.version,
            syncStatus: "synced",
          });
          applied.push(change.id);
        } else if (local.syncStatus === "synced") {
          // No local changes, safe to update
          await db.data.update(change.id, {
            data: change.data,
            updatedAt: change.updatedAt,
            deletedAt: change.deletedAt,
            version: change.version,
          });
          applied.push(change.id);
        } else if (local.version < change.version) {
          // Server has newer version - potential conflict
          conflicts.push(change.id);
        }
      }

      // Update last sync timestamp
      await db.users.update(
        { tenantId: this.tenantId },
        { lastSyncAt: Date.now() }
      );
    });

    return { applied, conflicts, total: changes.length };
  }
}

interface ServerChange {
  id: string;
  type: string;
  data: Record<string, unknown>;
  createdAt: number;
  updatedAt: number;
  deletedAt?: number;
  version: number;
}

interface PullResult {
  applied: string[];
  conflicts: string[];
  total: number;
}
```

## Automatic Sync Triggers

```typescript
// src/lib/sync/auto-sync.ts
export class AutoSync {
  private queueManager: SyncQueueManager;
  private deltaSync: DeltaSync;
  private intervalId?: NodeJS.Timeout;

  constructor(tenantId: string) {
    this.queueManager = new SyncQueueManager(tenantId);
    this.deltaSync = new DeltaSync(tenantId);
  }

  start(intervalMs = 30000) {
    // Initial sync
    this.sync();

    // Periodic sync
    this.intervalId = setInterval(() => {
      if (navigator.onLine) {
        this.sync();
      }
    }, intervalMs);

    // Sync when coming online
    window.addEventListener("online", this.handleOnline);

    // Sync before page unload (best effort)
    window.addEventListener("beforeunload", this.handleBeforeUnload);
  }

  stop() {
    if (this.intervalId) {
      clearInterval(this.intervalId);
    }
    window.removeEventListener("online", this.handleOnline);
    window.removeEventListener("beforeunload", this.handleBeforeUnload);
  }

  private handleOnline = () => {
    this.sync();
  };

  private handleBeforeUnload = () => {
    // Use sendBeacon for reliable delivery
    const pendingCount = 0; // Get from queue
    if (pendingCount > 0) {
      navigator.sendBeacon("/api/sync/beacon", JSON.stringify({
        message: "User leaving with pending changes",
      }));
    }
  };

  async sync(): Promise<void> {
    try {
      // Push local changes first
      await this.queueManager.processQueue();
      // Then pull server changes
      await this.deltaSync.pullChanges();
    } catch (error) {
      console.error("Auto sync failed:", error);
    }
  }
}
```

## Best Practices

1. **Push before pull** - Send local changes before pulling to reduce conflicts
2. **Use server timestamps** - Client clocks are unreliable
3. **Batch operations** - 50-100 items per request for efficiency
4. **Implement retry with backoff** - Exponential backoff for failed syncs
5. **Version all records** - Essential for conflict detection
6. **Store base state** - Needed for three-way merge
7. **Queue operations atomically** - Use transactions
8. **Handle offline gracefully** - Queue everything, sync when online
