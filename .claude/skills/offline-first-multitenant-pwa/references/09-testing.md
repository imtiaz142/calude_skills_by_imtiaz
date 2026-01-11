# Testing & Quality Assurance

## Testing Strategy Overview

```
┌─────────────────────────────────────────────────────────────────┐
│                      TESTING PYRAMID                            │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│                         ┌───────┐                               │
│                         │  E2E  │  ← Playwright (offline sim)   │
│                       ┌─┴───────┴─┐                             │
│                       │Integration│  ← API + DB tests           │
│                     ┌─┴───────────┴─┐                           │
│                     │     Unit      │  ← Vitest/Jest            │
│                     └───────────────┘                           │
│                                                                 │
│  Special Focus Areas:                                           │
│  • Sync logic & conflict resolution                             │
│  • Offline scenarios                                            │
│  • Multi-tenant isolation                                       │
│  • Permission enforcement                                       │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

## Unit Testing Setup

### Vitest Configuration

```typescript
// vitest.config.ts
import { defineConfig } from "vitest/config";
import react from "@vitejs/plugin-react";
import path from "path";

export default defineConfig({
  plugins: [react()],
  test: {
    environment: "jsdom",
    globals: true,
    setupFiles: ["./src/test/setup.ts"],
    include: ["src/**/*.{test,spec}.{js,ts,tsx}"],
    coverage: {
      provider: "v8",
      reporter: ["text", "json", "html"],
      exclude: ["node_modules/", "src/test/"],
    },
  },
  resolve: {
    alias: {
      "@": path.resolve(__dirname, "./src"),
    },
  },
});
```

### Test Setup

```typescript
// src/test/setup.ts
import "@testing-library/jest-dom";
import "fake-indexeddb/auto";
import { vi } from "vitest";

// Mock navigator.onLine
Object.defineProperty(navigator, "onLine", {
  writable: true,
  value: true,
});

// Mock crypto.randomUUID
if (!globalThis.crypto?.randomUUID) {
  globalThis.crypto = {
    ...globalThis.crypto,
    randomUUID: () => Math.random().toString(36).substring(2),
  } as Crypto;
}

// Mock IndexedDB for Dexie
import Dexie from "dexie";
Dexie.dependencies.indexedDB = require("fake-indexeddb");
Dexie.dependencies.IDBKeyRange = require("fake-indexeddb/lib/FDBKeyRange");

// Mock service worker
vi.mock("@/lib/sw-register", () => ({
  registerServiceWorker: vi.fn(),
}));

// Reset database before each test
beforeEach(async () => {
  const { db } = await import("@/lib/db");
  await db.delete();
  await db.open();
});
```

## Sync Logic Tests

### Conflict Resolution Tests

```typescript
// src/lib/sync/__tests__/conflict-resolver.test.ts
import { describe, it, expect } from "vitest";
import {
  resolveLWW,
  resolveFieldLevel,
  applyOperations,
} from "../conflict-resolver";

describe("Last-Write-Wins Resolution", () => {
  it("should prefer server when timestamps are equal", () => {
    const local = { id: "1", data: { name: "Local" }, updatedAt: 1000 };
    const server = { id: "1", data: { name: "Server" }, updatedAt: 1000 };

    const result = resolveLWW(local, server);
    expect(result.data.name).toBe("Server");
  });

  it("should prefer newer timestamp", () => {
    const local = { id: "1", data: { name: "Local" }, updatedAt: 2000 };
    const server = { id: "1", data: { name: "Server" }, updatedAt: 1000 };

    const result = resolveLWW(local, server);
    expect(result.data.name).toBe("Local");
  });
});

describe("Field-Level Merge", () => {
  it("should merge non-conflicting changes", () => {
    const base = { name: "Original", email: "old@test.com", age: 25 };
    const local = { name: "Local Name", email: "old@test.com", age: 25 };
    const server = { name: "Original", email: "new@test.com", age: 25 };

    const { merged, conflicts } = resolveFieldLevel(
      base,
      local,
      server,
      1000,
      1000
    );

    expect(merged.name).toBe("Local Name");
    expect(merged.email).toBe("new@test.com");
    expect(conflicts).toHaveLength(0);
  });

  it("should detect conflicts on same field", () => {
    const base = { name: "Original" };
    const local = { name: "Local Name" };
    const server = { name: "Server Name" };

    const { merged, conflicts } = resolveFieldLevel(
      base,
      local,
      server,
      1000,
      2000
    );

    expect(merged.name).toBe("Server Name"); // Server wins (later timestamp)
    expect(conflicts).toHaveLength(1);
    expect(conflicts[0].field).toBe("name");
  });
});

describe("Operation-Based Resolution", () => {
  it("should apply operations in timestamp order", () => {
    const base = { count: 10 };
    const operations = [
      { id: "1", entityId: "e1", operation: { type: "increment", field: "count", amount: 5 }, timestamp: 2000, clientId: "a" },
      { id: "2", entityId: "e1", operation: { type: "increment", field: "count", amount: 3 }, timestamp: 1000, clientId: "b" },
    ];

    const result = applyOperations(base, operations);
    expect(result.count).toBe(18); // 10 + 3 + 5
  });

  it("should handle concurrent operations deterministically", () => {
    const base = { items: [] };
    const operations = [
      { id: "1", entityId: "e1", operation: { type: "append", field: "items", item: "A" }, timestamp: 1000, clientId: "b" },
      { id: "2", entityId: "e1", operation: { type: "append", field: "items", item: "B" }, timestamp: 1000, clientId: "a" },
    ];

    const result = applyOperations(base, operations);
    // Sorted by clientId when timestamps equal
    expect(result.items).toEqual(["B", "A"]);
  });
});
```

### Sync Queue Tests

```typescript
// src/lib/sync/__tests__/queue-manager.test.ts
import { describe, it, expect, beforeEach, vi } from "vitest";
import { db } from "@/lib/db";
import { SyncQueueManager } from "../queue-manager";

describe("SyncQueueManager", () => {
  let manager: SyncQueueManager;

  beforeEach(async () => {
    manager = new SyncQueueManager("tenant-1");
  });

  it("should process pending items in order", async () => {
    // Add items to queue
    await db.syncQueue.bulkAdd([
      {
        id: "1",
        tenantId: "tenant-1",
        operation: "create",
        entity: "product",
        entityId: "p1",
        data: { name: "Product 1" },
        timestamp: 1000,
        status: "pending",
        retryCount: 0,
      },
      {
        id: "2",
        tenantId: "tenant-1",
        operation: "update",
        entity: "product",
        entityId: "p1",
        data: { name: "Product 1 Updated" },
        timestamp: 2000,
        status: "pending",
        retryCount: 0,
      },
    ]);

    // Mock fetch
    global.fetch = vi.fn().mockResolvedValue({
      ok: true,
      json: () =>
        Promise.resolve([
          { clientId: "1", status: "success", version: 1 },
          { clientId: "2", status: "success", version: 2 },
        ]),
    });

    const result = await manager.processQueue();

    expect(result.success).toBe(true);
    expect(result.synced).toBe(2);

    // Verify items marked as completed
    const items = await db.syncQueue.toArray();
    expect(items.every((i) => i.status === "completed")).toBe(true);
  });

  it("should handle network failures with retry", async () => {
    await db.syncQueue.add({
      id: "1",
      tenantId: "tenant-1",
      operation: "create",
      entity: "product",
      entityId: "p1",
      data: { name: "Product 1" },
      timestamp: 1000,
      status: "pending",
      retryCount: 0,
    });

    global.fetch = vi.fn().mockRejectedValue(new Error("Network error"));

    const result = await manager.processQueue();

    expect(result.success).toBe(true);
    expect(result.failed).toBe(1);

    // Verify retry count incremented
    const item = await db.syncQueue.get("1");
    expect(item?.retryCount).toBe(1);
    expect(item?.status).toBe("pending");
  });

  it("should mark as failed after max retries", async () => {
    await db.syncQueue.add({
      id: "1",
      tenantId: "tenant-1",
      operation: "create",
      entity: "product",
      entityId: "p1",
      data: {},
      timestamp: 1000,
      status: "pending",
      retryCount: 2, // Already retried twice
    });

    global.fetch = vi.fn().mockRejectedValue(new Error("Network error"));

    await manager.processQueue();

    const item = await db.syncQueue.get("1");
    expect(item?.status).toBe("failed");
    expect(item?.retryCount).toBe(3);
  });
});
```

## Offline Scenario Tests

### Offline Detection Tests

```typescript
// src/hooks/__tests__/useNetworkStatus.test.ts
import { describe, it, expect, vi } from "vitest";
import { renderHook, act } from "@testing-library/react";
import { useNetworkStatus } from "../useNetworkStatus";

describe("useNetworkStatus", () => {
  it("should detect online status", () => {
    Object.defineProperty(navigator, "onLine", { value: true, writable: true });

    const { result } = renderHook(() => useNetworkStatus());

    expect(result.current.isOnline).toBe(true);
  });

  it("should detect offline status", () => {
    Object.defineProperty(navigator, "onLine", { value: false, writable: true });

    const { result } = renderHook(() => useNetworkStatus());

    expect(result.current.isOnline).toBe(false);
  });

  it("should update on network change", async () => {
    Object.defineProperty(navigator, "onLine", { value: true, writable: true });

    const { result } = renderHook(() => useNetworkStatus());

    act(() => {
      Object.defineProperty(navigator, "onLine", { value: false, writable: true });
      window.dispatchEvent(new Event("offline"));
    });

    expect(result.current.isOnline).toBe(false);
  });
});
```

### Data Service Offline Tests

```typescript
// src/lib/__tests__/data-service-offline.test.ts
import { describe, it, expect, beforeEach, vi } from "vitest";
import { db } from "@/lib/db";
import { DataService } from "../data-service";

describe("DataService Offline Behavior", () => {
  let service: DataService;

  beforeEach(() => {
    service = new DataService("tenant-1", "user-1");
    Object.defineProperty(navigator, "onLine", { value: false });
  });

  it("should queue create operations when offline", async () => {
    const id = await service.create("product", { name: "Test Product" });

    // Data should be in local DB
    const record = await db.data.get(id);
    expect(record).toBeDefined();
    expect(record?.data.name).toBe("Test Product");
    expect(record?.syncStatus).toBe("pending");

    // Should be in sync queue
    const queueItems = await db.syncQueue.where("entityId").equals(id).toArray();
    expect(queueItems).toHaveLength(1);
    expect(queueItems[0].operation).toBe("create");
  });

  it("should allow updates when offline", async () => {
    // Create first
    const id = await service.create("product", { name: "Original" });

    // Update
    await service.update("product", id, { name: "Updated" });

    const record = await db.data.get(id);
    expect(record?.data.name).toBe("Updated");

    // Both operations should be queued
    const queueItems = await db.syncQueue
      .where("entityId")
      .equals(id)
      .toArray();
    expect(queueItems).toHaveLength(2);
  });

  it("should support soft delete when offline", async () => {
    const id = await service.create("product", { name: "To Delete" });
    await service.delete("product", id);

    const record = await db.data.get(id);
    expect(record?.deletedAt).toBeDefined();

    // Get should return undefined for deleted records
    const retrieved = await service.getById(id);
    expect(retrieved).toBeUndefined();
  });
});
```

## Multi-Tenant Isolation Tests

```typescript
// src/lib/__tests__/tenant-isolation.test.ts
import { describe, it, expect, beforeEach } from "vitest";
import { db } from "@/lib/db";
import { DataService } from "../data-service";

describe("Tenant Isolation", () => {
  let tenant1Service: DataService;
  let tenant2Service: DataService;

  beforeEach(() => {
    tenant1Service = new DataService("tenant-1", "user-1");
    tenant2Service = new DataService("tenant-2", "user-2");
  });

  it("should not allow access to other tenant data", async () => {
    // Create data for tenant 1
    const id = await tenant1Service.create("product", { name: "Tenant 1 Product" });

    // Try to read from tenant 2 service
    const result = await tenant2Service.getById(id);

    expect(result).toBeUndefined();
  });

  it("should not include other tenant data in queries", async () => {
    await tenant1Service.create("product", { name: "T1 Product" });
    await tenant2Service.create("product", { name: "T2 Product" });

    const tenant1Products = await tenant1Service.query("product");
    const tenant2Products = await tenant2Service.query("product");

    expect(tenant1Products).toHaveLength(1);
    expect(tenant1Products[0].data.name).toBe("T1 Product");

    expect(tenant2Products).toHaveLength(1);
    expect(tenant2Products[0].data.name).toBe("T2 Product");
  });

  it("should not allow updates to other tenant data", async () => {
    const id = await tenant1Service.create("product", { name: "Original" });

    // This should throw or silently fail
    await expect(
      tenant2Service.update("product", id, { name: "Hacked" })
    ).rejects.toThrow("Record not found");

    // Original data unchanged
    const record = await db.data.get(id);
    expect(record?.data.name).toBe("Original");
  });
});
```

## E2E Testing with Playwright

### Playwright Configuration

```typescript
// playwright.config.ts
import { defineConfig, devices } from "@playwright/test";

export default defineConfig({
  testDir: "./e2e",
  fullyParallel: true,
  forbidOnly: !!process.env.CI,
  retries: process.env.CI ? 2 : 0,
  workers: process.env.CI ? 1 : undefined,
  reporter: "html",
  use: {
    baseURL: "http://localhost:3000",
    trace: "on-first-retry",
    screenshot: "only-on-failure",
  },
  projects: [
    {
      name: "chromium",
      use: { ...devices["Desktop Chrome"] },
    },
    {
      name: "Mobile Chrome",
      use: { ...devices["Pixel 5"] },
    },
  ],
  webServer: {
    command: "npm run dev",
    url: "http://localhost:3000",
    reuseExistingServer: !process.env.CI,
  },
});
```

### Offline E2E Tests

```typescript
// e2e/offline.spec.ts
import { test, expect } from "@playwright/test";

test.describe("Offline Functionality", () => {
  test.beforeEach(async ({ page }) => {
    // Login first
    await page.goto("/login");
    await page.fill('[name="email"]', "test@example.com");
    await page.fill('[name="password"]', "password");
    await page.click('button[type="submit"]');
    await page.waitForURL("/dashboard");
  });

  test("should show offline indicator when network is down", async ({
    page,
    context,
  }) => {
    // Go offline
    await context.setOffline(true);

    // Check for offline indicator
    await expect(page.locator('[data-testid="offline-indicator"]')).toBeVisible();
  });

  test("should allow data creation while offline", async ({ page, context }) => {
    await page.goto("/products");

    // Go offline
    await context.setOffline(true);

    // Create new product
    await page.click('[data-testid="add-product"]');
    await page.fill('[name="name"]', "Offline Product");
    await page.fill('[name="price"]', "99.99");
    await page.click('[data-testid="save-product"]');

    // Product should appear in list
    await expect(page.locator("text=Offline Product")).toBeVisible();

    // Should show pending sync badge
    await expect(page.locator('[data-testid="sync-pending"]')).toBeVisible();
  });

  test("should sync data when coming back online", async ({ page, context }) => {
    await page.goto("/products");

    // Go offline and create data
    await context.setOffline(true);
    await page.click('[data-testid="add-product"]');
    await page.fill('[name="name"]', "Sync Test Product");
    await page.fill('[name="price"]', "49.99");
    await page.click('[data-testid="save-product"]');

    // Come back online
    await context.setOffline(false);

    // Wait for sync to complete
    await expect(page.locator('[data-testid="sync-pending"]')).not.toBeVisible({
      timeout: 10000,
    });

    // Refresh and verify data persisted
    await page.reload();
    await expect(page.locator("text=Sync Test Product")).toBeVisible();
  });

  test("should handle offline navigation gracefully", async ({
    page,
    context,
  }) => {
    // Navigate to a page first to cache it
    await page.goto("/products");
    await page.waitForLoadState("networkidle");

    // Go offline
    await context.setOffline(true);

    // Navigate to another cached page
    await page.click('a[href="/dashboard"]');

    // Should still work
    await expect(page.locator("h1")).toContainText("Dashboard");
  });
});
```

## Backend Integration Tests

```python
# tests/test_sync_api.py
import pytest
from httpx import AsyncClient
from app.main import app
from app.database import get_db

@pytest.fixture
async def client():
    async with AsyncClient(app=app, base_url="http://test") as ac:
        yield ac

@pytest.fixture
def auth_headers():
    return {
        "Authorization": "Bearer test-token",
        "X-Tenant-ID": "test-tenant",
    }

@pytest.mark.asyncio
async def test_sync_batch_create(client, auth_headers):
    payload = {
        "items": [
            {
                "id": "client-1",
                "operation": "create",
                "entity": "product",
                "entityId": "prod-1",
                "userId": "user-1",
                "data": {"name": "Test Product", "price": 99.99},
                "timestamp": 1234567890,
            }
        ]
    }

    response = await client.post(
        "/api/sync/batch",
        json=payload,
        headers=auth_headers
    )

    assert response.status_code == 200
    data = response.json()
    assert len(data["results"]) == 1
    assert data["results"][0]["status"] == "success"

@pytest.mark.asyncio
async def test_sync_conflict_detection(client, auth_headers, db_session):
    # Create record with version 2
    from app.models.data import DataRecord
    record = DataRecord(
        id="prod-1",
        tenant_id="test-tenant",
        type="product",
        data={"name": "Server Version"},
        version=2
    )
    db_session.add(record)
    await db_session.commit()

    # Try to update with old version
    payload = {
        "items": [
            {
                "id": "client-1",
                "operation": "update",
                "entity": "product",
                "entityId": "prod-1",
                "userId": "user-1",
                "data": {"version": 1, "updates": {"name": "Client Version"}},
                "timestamp": 1234567890,
            }
        ]
    }

    response = await client.post(
        "/api/sync/batch",
        json=payload,
        headers=auth_headers
    )

    assert response.status_code == 200
    data = response.json()
    assert data["results"][0]["status"] == "conflict"
    assert data["results"][0]["serverData"]["name"] == "Server Version"

@pytest.mark.asyncio
async def test_tenant_isolation(client):
    # Create data for tenant 1
    headers1 = {"Authorization": "Bearer token1", "X-Tenant-ID": "tenant-1"}
    await client.post(
        "/api/sync/batch",
        json={
            "items": [{
                "id": "c1",
                "operation": "create",
                "entity": "product",
                "entityId": "p1",
                "userId": "u1",
                "data": {"name": "Tenant 1 Product"},
                "timestamp": 1000,
            }]
        },
        headers=headers1
    )

    # Try to access from tenant 2
    headers2 = {"Authorization": "Bearer token2", "X-Tenant-ID": "tenant-2"}
    response = await client.get(
        "/api/sync/changes?since=0",
        headers=headers2
    )

    assert response.status_code == 200
    data = response.json()
    # Should not see tenant 1's data
    assert len(data["changes"]) == 0
```

## Performance Testing

```typescript
// src/lib/sync/__tests__/performance.test.ts
import { describe, it, expect } from "vitest";
import { db } from "@/lib/db";
import { SyncQueueManager } from "../queue-manager";

describe("Sync Performance", () => {
  it("should handle 1000 records in queue efficiently", async () => {
    const items = Array.from({ length: 1000 }, (_, i) => ({
      id: `item-${i}`,
      tenantId: "tenant-1",
      operation: "create" as const,
      entity: "product",
      entityId: `p-${i}`,
      data: { name: `Product ${i}`, price: i * 10 },
      timestamp: Date.now() + i,
      status: "pending" as const,
      retryCount: 0,
    }));

    const startAdd = performance.now();
    await db.syncQueue.bulkAdd(items);
    const addTime = performance.now() - startAdd;

    console.log(`Bulk add 1000 items: ${addTime.toFixed(2)}ms`);
    expect(addTime).toBeLessThan(1000); // Should complete in under 1 second

    const startQuery = performance.now();
    const pending = await db.syncQueue
      .where("[tenantId+status]")
      .equals(["tenant-1", "pending"])
      .toArray();
    const queryTime = performance.now() - startQuery;

    console.log(`Query 1000 items: ${queryTime.toFixed(2)}ms`);
    expect(queryTime).toBeLessThan(100); // Should query in under 100ms
    expect(pending).toHaveLength(1000);
  });
});
```

## CI/CD Integration

```yaml
# .github/workflows/test.yml
name: Test

on: [push, pull_request]

jobs:
  unit-tests:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with:
          node-version: "20"
          cache: "npm"
      - run: npm ci
      - run: npm run test:unit
      - uses: codecov/codecov-action@v3

  e2e-tests:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with:
          node-version: "20"
          cache: "npm"
      - run: npm ci
      - run: npx playwright install --with-deps
      - run: npm run test:e2e
      - uses: actions/upload-artifact@v4
        if: failure()
        with:
          name: playwright-report
          path: playwright-report/

  backend-tests:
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
      - run: pip install -r requirements.txt
      - run: pytest tests/ -v --cov
```
