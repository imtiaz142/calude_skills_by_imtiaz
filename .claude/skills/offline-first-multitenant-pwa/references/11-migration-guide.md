# Migration Guide

Patterns for upgrading existing applications to offline-first multi-tenant PWAs.

## Adding Offline to Existing Next.js App

### Step 1: Install Dependencies

```bash
npm install serwist @serwist/next dexie
```

### Step 2: Configure Next.js for PWA

```typescript
// next.config.ts
import withSerwistInit from "@serwist/next";

const withSerwist = withSerwistInit({
  swSrc: "src/sw.ts",
  swDest: "public/sw.js",
});

export default withSerwist({
  // existing config
});
```

### Step 3: Create Service Worker

```typescript
// src/sw.ts
import { defaultCache } from "@serwist/next/worker";
import { Serwist } from "serwist";

const serwist = new Serwist({
  precacheEntries: self.__SW_MANIFEST,
  skipWaiting: true,
  clientsClaim: true,
  runtimeCaching: defaultCache,
});

serwist.addEventListeners();
```

### Step 4: Add PWA Manifest

```json
// public/manifest.json
{
  "name": "Your App Name",
  "short_name": "App",
  "start_url": "/",
  "display": "standalone",
  "background_color": "#ffffff",
  "theme_color": "#000000",
  "icons": [
    { "src": "/icon-192.png", "sizes": "192x192", "type": "image/png" },
    { "src": "/icon-512.png", "sizes": "512x512", "type": "image/png" }
  ]
}
```

### Step 5: Register Service Worker

```typescript
// src/app/layout.tsx
"use client";
import { useEffect } from "react";

export default function RootLayout({ children }) {
  useEffect(() => {
    if ("serviceWorker" in navigator) {
      navigator.serviceWorker.register("/sw.js");
    }
  }, []);

  return (
    <html>
      <head>
        <link rel="manifest" href="/manifest.json" />
      </head>
      <body>{children}</body>
    </html>
  );
}
```

---

## Pages Router to App Router Migration

### Key Differences

| Pages Router | App Router |
|--------------|------------|
| `_app.tsx` | `layout.tsx` |
| `getServerSideProps` | Server Components (default) |
| `getStaticProps` | Server Components + `fetch` cache |
| `useRouter` (pages) | `useRouter` (navigation) or `usePathname` |
| API routes in `/api` | Route handlers in `/app/api` |

### Migration Steps

#### 1. Move Layout

```typescript
// Before: pages/_app.tsx
export default function App({ Component, pageProps }) {
  return <Provider><Component {...pageProps} /></Provider>;
}

// After: src/app/layout.tsx
export default function RootLayout({ children }) {
  return (
    <html>
      <body>
        <Providers>{children}</Providers>
      </body>
    </html>
  );
}
```

#### 2. Convert Data Fetching

```typescript
// Before: pages/products.tsx
export async function getServerSideProps() {
  const products = await fetchProducts();
  return { props: { products } };
}

// After: src/app/products/page.tsx
export default async function ProductsPage() {
  const products = await fetchProducts(); // Server Component
  return <ProductList products={products} />;
}
```

#### 3. Convert API Routes

```typescript
// Before: pages/api/products.ts
export default function handler(req, res) {
  res.json({ products: [] });
}

// After: src/app/api/products/route.ts
export async function GET() {
  return Response.json({ products: [] });
}
```

#### 4. Update Client Components

```typescript
// Add "use client" directive to interactive components
"use client";

import { useState } from "react";

export function Counter() {
  const [count, setCount] = useState(0);
  return <button onClick={() => setCount(c => c + 1)}>{count}</button>;
}
```

---

## Single-Tenant to Multi-Tenant Migration

### Database Changes

#### Option A: Add tenant_id Column

```sql
-- Add tenant column to existing tables
ALTER TABLE products ADD COLUMN tenant_id VARCHAR(36) NOT NULL;
ALTER TABLE orders ADD COLUMN tenant_id VARCHAR(36) NOT NULL;

-- Create indexes
CREATE INDEX idx_products_tenant ON products(tenant_id);
CREATE INDEX idx_orders_tenant ON orders(tenant_id);

-- Enable RLS (PostgreSQL)
ALTER TABLE products ENABLE ROW LEVEL SECURITY;

CREATE POLICY tenant_isolation ON products
  USING (tenant_id = current_setting('app.current_tenant'));
```

#### Option B: Schema-per-Tenant

```python
# Create schema for new tenant
async def create_tenant_schema(tenant_id: str):
    async with engine.begin() as conn:
        await conn.execute(text(f"CREATE SCHEMA IF NOT EXISTS tenant_{tenant_id}"))
        # Run migrations in tenant schema
        await run_migrations(f"tenant_{tenant_id}")
```

### Backend Middleware

```python
# Add tenant middleware to existing FastAPI app
from fastapi import Request, HTTPException
from starlette.middleware.base import BaseHTTPMiddleware

class TenantMiddleware(BaseHTTPMiddleware):
    async def dispatch(self, request: Request, call_next):
        tenant_id = request.headers.get("X-Tenant-ID")
        if not tenant_id and request.url.path.startswith("/api"):
            raise HTTPException(400, "X-Tenant-ID header required")
        request.state.tenant_id = tenant_id
        return await call_next(request)

app.add_middleware(TenantMiddleware)
```

### Frontend Changes

```typescript
// Add tenant to all API calls
const api = {
  async fetch(endpoint: string, options: RequestInit = {}) {
    const tenantId = useAuthStore.getState().tenantId;
    return fetch(endpoint, {
      ...options,
      headers: {
        ...options.headers,
        "X-Tenant-ID": tenantId,
      },
    });
  },
};
```

---

## Sync Strategy Upgrades

### LWW to Field-Level Merge

```typescript
// Before: Last-Write-Wins
interface Record {
  id: string;
  data: any;
  updatedAt: number; // Single timestamp
}

// After: Field-Level Merge
interface Record {
  id: string;
  data: any;
  fieldTimestamps: Record<string, number>; // Per-field timestamps
}

// Migration: Add field timestamps to existing records
async function migrateToFieldLevel() {
  const records = await db.data.toArray();
  await db.transaction('rw', db.data, async () => {
    for (const record of records) {
      const fieldTimestamps: Record<string, number> = {};
      for (const key of Object.keys(record.data)) {
        fieldTimestamps[key] = record.updatedAt;
      }
      await db.data.update(record.id, { fieldTimestamps });
    }
  });
}
```

### Field-Level to CRDT

For complex collaborative editing, migrate to Yjs:

```typescript
import * as Y from "yjs";
import { IndexeddbPersistence } from "y-indexeddb";

// Create Yjs document per entity
const ydoc = new Y.Doc();
const persistence = new IndexeddbPersistence(`entity-${entityId}`, ydoc);

// Migrate existing data to Yjs
async function migrateEntityToCRDT(entityId: string) {
  const existing = await db.data.get(entityId);
  if (existing) {
    const ymap = ydoc.getMap("data");
    for (const [key, value] of Object.entries(existing.data)) {
      ymap.set(key, value);
    }
  }
}
```

---

## localStorage to IndexedDB Migration

### Identify localStorage Usage

```typescript
// Common patterns to find and replace
localStorage.setItem("key", JSON.stringify(data));
const data = JSON.parse(localStorage.getItem("key"));
```

### Create IndexedDB Schema

```typescript
// src/lib/db.ts
import Dexie from "dexie";

class AppDatabase extends Dexie {
  settings!: Dexie.Table<{ key: string; value: unknown }, string>;

  constructor() {
    super("AppDB");
    this.version(1).stores({
      settings: "key",
    });
  }
}

export const db = new AppDatabase();
```

### Migration Script

```typescript
// Run once on app start
async function migrateFromLocalStorage() {
  const migrated = await db.settings.get("_migrated");
  if (migrated) return;

  // Move all localStorage data
  const keysToMigrate = ["user", "preferences", "cache"];

  await db.transaction("rw", db.settings, async () => {
    for (const key of keysToMigrate) {
      const value = localStorage.getItem(key);
      if (value) {
        await db.settings.put({ key, value: JSON.parse(value) });
        localStorage.removeItem(key);
      }
    }
    await db.settings.put({ key: "_migrated", value: true });
  });
}
```

### Update Access Patterns

```typescript
// Before: localStorage
function getUserPreference(key: string) {
  const prefs = JSON.parse(localStorage.getItem("preferences") || "{}");
  return prefs[key];
}

// After: IndexedDB with Dexie
async function getUserPreference(key: string) {
  const prefs = await db.settings.get("preferences");
  return prefs?.value?.[key];
}

// With live queries (reactive)
function useUserPreference(key: string) {
  const prefs = useLiveQuery(() => db.settings.get("preferences"));
  return prefs?.value?.[key];
}
```

---

## API to Offline-First Migration

### Step 1: Create Local Database Schema

Match your API entities to IndexedDB tables:

```typescript
// Map API entities to local schema
class AppDatabase extends Dexie {
  products!: Dexie.Table<Product, string>;
  orders!: Dexie.Table<Order, string>;
  syncQueue!: Dexie.Table<SyncQueueItem, string>;

  constructor() {
    super("AppDB");
    this.version(1).stores({
      products: "id, tenantId, updatedAt, syncStatus",
      orders: "id, tenantId, createdAt, syncStatus",
      syncQueue: "id, tenantId, status, timestamp",
    });
  }
}
```

### Step 2: Create Offline-Aware Hooks

```typescript
// Before: Direct API call
function useProducts() {
  return useQuery({
    queryKey: ["products"],
    queryFn: () => api.get("/products"),
  });
}

// After: Local-first with sync
function useProducts() {
  // Primary: Local data
  const localProducts = useLiveQuery(
    () => db.products.where({ tenantId: currentTenantId }).toArray()
  );

  // Secondary: Background sync when online
  useEffect(() => {
    if (navigator.onLine) {
      syncProducts();
    }
  }, []);

  return localProducts;
}
```

### Step 3: Implement Sync Queue

```typescript
// Intercept mutations for offline support
async function createProduct(data: CreateProductInput) {
  const id = crypto.randomUUID();
  const product = {
    id,
    ...data,
    tenantId: currentTenantId,
    syncStatus: "pending",
    createdAt: Date.now(),
  };

  // Save locally first
  await db.products.add(product);

  // Queue for sync
  await db.syncQueue.add({
    id: crypto.randomUUID(),
    tenantId: currentTenantId,
    operation: "create",
    entity: "products",
    entityId: id,
    data,
    timestamp: Date.now(),
    status: "pending",
    retryCount: 0,
  });

  // Try immediate sync if online
  if (navigator.onLine) {
    processSyncQueue();
  }

  return product;
}
```

---

## Testing Migration Checklist

### Before Migration
- [ ] Backup production database
- [ ] Document current API endpoints
- [ ] List all localStorage keys in use
- [ ] Identify stateful components

### After Migration
- [ ] Verify offline functionality (airplane mode test)
- [ ] Test sync after coming back online
- [ ] Verify tenant isolation (multi-tenant)
- [ ] Test conflict resolution scenarios
- [ ] Verify Service Worker caching
- [ ] Test on iOS Safari (7-day IDB limit)
- [ ] Lighthouse PWA audit score

### Rollback Plan
- Keep old API endpoints active during transition
- Feature flag for offline mode
- Fallback to online-only if IndexedDB fails
