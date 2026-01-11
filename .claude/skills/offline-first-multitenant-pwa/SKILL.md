---
name: offline-first-multitenant-pwa
description: |
  Build offline-first, multi-tenant Progressive Web Apps with Next.js 14+ (frontend) and Python FastAPI/Django (backend). This skill provides architectural patterns, implementation guidance, and best practices for PWAs that work seamlessly online and offline with data synchronization, RBAC, hardware integration, and enterprise-grade security.
  This skill should be used when users want to build PWAs with offline capability, multi-tenancy, data sync, Bluetooth printing, or local-first architecture.
---

# Offline-First Multi-Tenant PWA Builder

Build professional-grade Progressive Web Apps that work seamlessly offline and online.

## Before Implementation

| Source | Gather |
|--------|--------|
| **Codebase** | Existing Next.js/Python structure, auth patterns, database schema |
| **Conversation** | User's specific tenancy model, sync requirements, hardware needs |
| **Skill References** | Domain patterns from `references/` (indexed by topic below) |
| **User Guidelines** | Project conventions, deployment targets, compliance requirements |

## Required Clarifications

Gather these from the user before implementation. Avoid asking all at once—prioritize based on context.

### Required (Must Know)

**1. Multi-Tenancy Model**
> "Which multi-tenancy approach fits your scale and isolation needs?"

| Option | Isolation | Cost | Best For |
|--------|-----------|------|----------|
| **Shared DB + tenant_id** | Low | Lowest | Startups, <100 tenants |
| **Schema-per-tenant** | Medium | Medium | Compliance needs, 100-1000 tenants |
| **Database-per-tenant** | High | Highest | Enterprise, strict data isolation |
| **Row-Level Security (RLS)** | Medium | Low | PostgreSQL users, balanced approach |

**2. Sync Strategy & Conflict Resolution**
> "How should the app handle conflicts when the same data is edited offline by multiple users?"

| Option | Data Safety | Complexity | Best For |
|--------|-------------|------------|----------|
| **Last-Write-Wins (LWW)** | May lose edits | Low | Single-user data, non-critical fields |
| **Field-Level Merge** | Preserves most | Medium | Forms, profiles, settings |
| **CRDT (Yjs/Automerge)** | Full preservation | High | Collaborative editing, shared docs |
| **Operation-Based** | Intent preserved | Medium | Inventory, counters, queues |

**3. Hardware Integration Requirements**
> "Do you need to connect to hardware devices like printers or scanners?"

| Option | Browser Support | Use Case |
|--------|-----------------|----------|
| **None needed** | N/A | Pure software PWA |
| **Bluetooth thermal printers** | Chrome, Edge | Receipts, labels, tickets |
| **Barcode/QR scanners** | All modern | Inventory, POS systems |
| **Other Bluetooth devices** | Chrome, Edge | Custom hardware |

**4. Expected Offline Duration & Data Volume**
> "How long might users be offline, and how much data needs local storage?"

| Duration | Data Volume | Strategy |
|----------|-------------|----------|
| Minutes | <10MB | Standard IndexedDB, full sync |
| Hours | 10-100MB | Selective sync, data pruning |
| Days | 100MB-1GB | Delta sync, compression, quotas |
| Weeks | >1GB | Requires careful architecture review |

### Optional (Ask If Relevant)

**5. Compliance Requirements**
> "Any specific compliance needs?" (GDPR, HIPAA, SOC2, PCI-DSS)

**6. User Scale & Growth**
> "Expected number of users per tenant and total tenants?"

**7. Existing System Integrations**
> "Any existing systems to integrate with?" (ERP, CRM, payment gateways)

**8. Notification Preferences**
> "Need push notifications or real-time updates when back online?"

**9. Reporting & Analytics Needs**
> "What dashboards or export formats are required?" (PDF, Excel, charts)

## Default Behavior & Graceful Degradation

When users skip clarifications, use these sensible defaults:

| Question | Default | Why |
|----------|---------|-----|
| Multi-Tenancy Model | Shared DB + tenant_id | Simplest to start, can migrate later |
| Sync Strategy | Last-Write-Wins | Low complexity, works for most cases |
| Hardware Integration | None | Pure software PWA unless specified |
| Offline Duration | Hours (10-100MB) | Covers typical use cases |
| Compliance | None specific | Avoid over-engineering |

### Fallback Behavior

| Scenario | Graceful Degradation |
|----------|---------------------|
| Web Bluetooth unavailable | Show "Use Chrome/Edge for printer support" message |
| IndexedDB blocked (private mode) | Fall back to in-memory storage with warning |
| Background Sync unsupported | Use visible sync with spinner on reconnect |
| Service Worker fails | App works online-only, log error for debugging |
| Storage quota exceeded | Prune oldest synced data, notify user |

### Migration Paths

All defaults are designed for easy upgrade:
- Shared DB → Schema-per-tenant: Add tenant column to schema names
- LWW → Field-Level Merge: Add field timestamps without data loss
- None → Hardware: Add feature detection, graceful enable

## Common Pattern Examples

### 1. Tenant-Scoped Queries

```typescript
// ✅ Good: Always filter by tenant
const products = await db.data
  .where({ tenantId: currentTenantId, type: 'product' })
  .toArray();

// ❌ Bad: Missing tenant filter (data leakage risk)
const products = await db.data
  .where({ type: 'product' })
  .toArray();
```
**Why**: Tenant isolation is the foundation of multi-tenancy security.

### 2. Optimistic Updates with Rollback

```typescript
// ✅ Good: Optimistic update with error handling
async function updateProduct(id: string, data: Partial<Product>) {
  const previous = await db.data.get(id);
  try {
    await db.data.update(id, { ...data, syncStatus: 'pending' });
    await addToSyncQueue('update', 'product', id, data);
  } catch (error) {
    if (previous) await db.data.put(previous); // Rollback
    throw error;
  }
}

// ❌ Bad: No rollback on failure
async function updateProduct(id: string, data: Partial<Product>) {
  await db.data.update(id, data);
  await syncToServer(data); // If this fails, local state is corrupted
}
```
**Why**: Users expect consistent state even when sync fails.

### 3. Sync Queue with Retry Logic

```typescript
// ✅ Good: Exponential backoff with max retries
async function processQueueItem(item: SyncQueueItem) {
  if (item.retryCount >= 5) {
    await db.syncQueue.update(item.id, { status: 'failed' });
    return;
  }
  const delay = Math.min(1000 * Math.pow(2, item.retryCount), 30000);
  await sleep(delay);
  // ... attempt sync
}

// ❌ Bad: Infinite retry without backoff
async function processQueueItem(item: SyncQueueItem) {
  while (true) {
    try { await syncItem(item); break; }
    catch { continue; } // Hammers server, drains battery
  }
}
```
**Why**: Prevents server overload and battery drain during outages.

### 4. Permission Checks

```typescript
// ✅ Good: Check permissions before action AND in UI
function DeleteButton({ productId }: { productId: string }) {
  const canDelete = useAuthStore(s => s.hasPermission('products:delete'));
  if (!canDelete) return null;
  return <button onClick={() => deleteProduct(productId)}>Delete</button>;
}

// ❌ Bad: Only hide button, no backend check
// Server must ALSO verify permissions - UI is not a security boundary
```
**Why**: Defense in depth; UI hiding is convenience, not security.

### 5. IndexedDB Transactions

```typescript
// ✅ Good: Use transactions for related operations
await db.transaction('rw', [db.data, db.syncQueue], async () => {
  await db.data.put(newRecord);
  await db.syncQueue.add(syncItem);
});

// ❌ Bad: Separate operations (can leave inconsistent state)
await db.data.put(newRecord);
await db.syncQueue.add(syncItem); // If this fails, orphaned record
```
**Why**: Transactions ensure atomic operations - all succeed or all fail.

## Scope & Boundaries

### This Skill Covers

| Area | Details |
|------|---------|
| **Offline-First Architecture** | Service workers, IndexedDB, caching strategies, background sync |
| **Multi-Tenant Systems** | Tenant isolation, RBAC, schema design, RLS patterns |
| **Data Synchronization** | Conflict resolution, sync queues, delta/full sync, CRDT basics |
| **Next.js Frontend** | App Router, RSC/Client components, PWA manifest, Zustand state |
| **Python Backend** | FastAPI/Django REST, async patterns, JWT auth, Alembic migrations |
| **Hardware Integration** | Web Bluetooth API, thermal printers, ESC/POS commands |
| **Security** | Web Crypto API encryption, CSRF/XSS protection, audit logging |
| **Testing** | Offline simulation, E2E with Playwright, multi-tenant isolation tests |

### This Skill Does NOT Cover

| Area | Alternative |
|------|-------------|
| **Native Mobile Apps** | Use React Native, Flutter, or Capacitor |
| **Real-Time Collaborative Editing** | Use dedicated CRDT libs (Yjs, Automerge) with their own backends |
| **Payment Processing** | Use Stripe, PayPal SDKs with their documentation |
| **Push Notification Server** | Use Firebase FCM, OneSignal, or AWS SNS |
| **Video/Audio Streaming** | Use WebRTC, HLS.js, or dedicated media services |
| **AI/ML Model Integration** | Use TensorFlow.js, ONNX, or cloud AI APIs |
| **Blockchain/Web3** | Use ethers.js, web3.js with their ecosystems |

### Partial Coverage (Requires Clarification)

| Area | What's Included | What Needs Discussion |
|------|-----------------|----------------------|
| **Third-Party Integrations** | Queue patterns, retry logic | Specific API credentials, webhooks |
| **Compliance** | GDPR basics, audit logs | Specific certification requirements |
| **Deployment** | Docker, basic CI/CD | Cloud provider specifics, scaling |

## Version & Technology Notes

### Target Versions

| Technology | Version | Notes |
|------------|---------|-------|
| **Next.js** | 14+ | App Router only (Pages Router not covered) |
| **React** | 18+ | Required for RSC, Suspense, transitions |
| **Node.js** | 18+ LTS | Required for Next.js 14 |
| **Serwist** | Latest | Successor to next-pwa, actively maintained |
| **Dexie.js** | 4.x | IndexedDB wrapper with live queries |
| **FastAPI** | 0.100+ | Async Python, Pydantic v2 |
| **Django** | 5.0+ | If using Django REST Framework |
| **Python** | 3.11+ | Required for modern async features |
| **PostgreSQL** | 14+ | Required for RLS, JSON operations |

### Browser Compatibility Warnings

| API | Chrome | Firefox | Safari | Edge | Notes |
|-----|--------|---------|--------|------|-------|
| **Service Workers** | Full | Full | Full | Full | HTTPS required |
| **IndexedDB** | Full | Full | Full | Full | May fail in private mode |
| **Web Bluetooth** | Full | No | No | Full | Chrome/Edge only |
| **Background Sync** | Full | No | No | Full | Limited support |
| **Web Crypto** | Full | Full | Full | Full | Secure context required |

### iOS/Safari Limitations

- **No Web Bluetooth** - Use native app or alternative for hardware
- **7-day IDB eviction** - Data may be cleared if app unused for 7 days
- **No Background Sync** - Must sync when app is active
- **PWA restrictions** - No push notifications in iOS PWA mode (improving in iOS 16.4+)

### Important Warnings

- Always verify latest API patterns before implementation
- Test offline scenarios on real devices, not just DevTools
- Service Worker updates require careful cache invalidation strategy
- IndexedDB has ~50% of available disk space quota (varies by browser)

## Quick Reference Index

| Topic | Reference File | Key Patterns |
|-------|----------------|--------------|
| Service Workers & PWA | `references/01-offline-architecture.md` | Serwist, caching strategies, manifest |
| IndexedDB & Local Storage | `references/02-local-storage.md` | Dexie.js, encryption, schema design |
| Data Synchronization | `references/03-sync-strategies.md` | Conflict resolution, CRDT, queues |
| Multi-Tenancy Backend | `references/04-multi-tenancy.md` | Schema isolation, RLS, FastAPI patterns |
| RBAC & Authentication | `references/05-auth-rbac.md` | JWT offline, permissions, audit logs |
| Bluetooth & Hardware | `references/06-hardware-integration.md` | Web Bluetooth, thermal printers |
| Security & Encryption | `references/07-security.md` | Web Crypto API, GDPR, XSS protection |
| Dashboard & Reporting | `references/08-dashboard.md` | Charts, exports, real-time updates |
| Testing & QA | `references/09-testing.md` | Offline simulation, E2E, load testing |
| Project Structure | `references/10-project-structure.md` | Folder organization, CI/CD |
| Migration Guide | `references/11-migration-guide.md` | Upgrade paths, localStorage→IDB, tenant migration |

## Official Documentation & Resources

### Core Technologies

| Resource | URL | Use For |
|----------|-----|---------|
| Next.js PWA Guide | https://nextjs.org/docs/app/building-your-application/configuring/progressive-web-apps | Official PWA setup |
| Serwist Docs | https://serwist.pages.dev/ | Service worker configuration |
| next-pwa (alternative) | https://github.com/shadowwalker/next-pwa | Legacy PWA plugin |
| Dexie.js API | https://dexie.org/docs/API-Reference | IndexedDB operations |
| idb Library | https://github.com/jakearchibald/idb | Lightweight IndexedDB wrapper |
| FastAPI Docs | https://fastapi.tiangolo.com/ | Python async API |
| Django REST Framework | https://www.django-rest-framework.org/ | Django API alternative |

### Web APIs

| Resource | URL | Use For |
|----------|-----|---------|
| Web Crypto API | https://developer.mozilla.org/en-US/docs/Web/API/Web_Crypto_API | Client-side encryption |
| Web Bluetooth API | https://developer.chrome.com/docs/capabilities/bluetooth | Hardware connections |
| Background Sync API | https://developer.chrome.com/docs/capabilities/periodic-background-sync | Offline sync |
| Service Worker API | https://developer.mozilla.org/en-US/docs/Web/API/Service_Worker_API | Offline caching |

### Supporting Libraries

| Resource | URL | Use For |
|----------|-----|---------|
| Zustand | https://zustand-demo.pmnd.rs/ | State management |
| TanStack Query | https://tanstack.com/query/latest | Server state & caching |
| React Hook Form | https://react-hook-form.com/ | Form handling |
| Recharts | https://recharts.org/ | Data visualization |
| JWT Best Practices | https://auth0.com/docs/secure/tokens/json-web-tokens | Token security |
| PostgreSQL Schemas | https://www.postgresql.org/docs/current/ddl-schemas.html | Multi-tenancy patterns |

### Testing & Quality

| Resource | URL | Use For |
|----------|-----|---------|
| Playwright | https://playwright.dev/ | E2E testing |
| Vitest | https://vitest.dev/ | Unit testing |
| pytest | https://docs.pytest.org/ | Python testing |
| Lighthouse | https://developer.chrome.com/docs/lighthouse/ | PWA auditing |

## Architecture Overview

```
┌─────────────────────────────────────────────────────────────────┐
│                        FRONTEND (Next.js 14+)                   │
├─────────────────────────────────────────────────────────────────┤
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────────────┐  │
│  │ React Server │  │    Client    │  │   Service Worker     │  │
│  │ Components   │  │  Components  │  │   (Serwist/Workbox)  │  │
│  └──────────────┘  └──────────────┘  └──────────────────────┘  │
│                           │                                     │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │    State (Zustand)  +  IndexedDB (Dexie.js)  +  Queue   │   │
│  └─────────────────────────────────────────────────────────┘   │
└─────────────────────────────────────────────────────────────────┘
                              │ HTTPS
                              ▼
┌─────────────────────────────────────────────────────────────────┐
│                     BACKEND (Python FastAPI)                    │
├─────────────────────────────────────────────────────────────────┤
│  API Routes  │  Auth/JWT Middleware  │  Sync Endpoints (batch)  │
│                           │                                     │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │  Multi-Tenant Layer: Schema/RLS + PostgreSQL + Audit    │   │
│  └─────────────────────────────────────────────────────────┘   │
└─────────────────────────────────────────────────────────────────┘
```

## Implementation Workflow

### Phase 1: Project Setup
1. Initialize Next.js with PWA → `references/01-offline-architecture.md`
2. Set up Python backend → `references/04-multi-tenancy.md`
3. Configure IndexedDB schema → `references/02-local-storage.md`

### Phase 2: Core Features
| Step | Reference |
|------|-----------|
| Sync queue & conflict resolution | `03-sync-strategies.md` |
| RBAC and offline JWT auth | `05-auth-rbac.md` |
| Encryption for local data | `07-security.md` |

### Phase 3: Advanced Features
| Step | Reference |
|------|-----------|
| Bluetooth printer integration | `06-hardware-integration.md` |
| Dashboard and reporting | `08-dashboard.md` |
| Comprehensive testing | `09-testing.md` |

## Critical Patterns

### Sync Queue (Frontend)
```typescript
interface SyncQueueItem {
  id: string;
  operation: 'create' | 'update' | 'delete';
  entity: string;
  data: Record<string, unknown>;
  timestamp: number;
  retryCount: number;
  tenantId: string;
}
```

### Tenant Middleware (Backend)
```python
async def get_tenant_from_request(request: Request) -> str:
    tenant_id = request.headers.get("X-Tenant-ID")
    if not tenant_id:
        raise HTTPException(status_code=400, detail="Tenant ID required")
    return tenant_id
```

## Checklists

### Security
- [ ] Data encrypted in IndexedDB (Web Crypto API)
- [ ] JWT in httpOnly cookie OR encrypted storage
- [ ] Tenant isolation at API and DB layers
- [ ] CSRF tokens for mutations
- [ ] CSP headers configured
- [ ] Audit logs enabled

### Performance
- [ ] Service worker precaches critical assets
- [ ] IndexedDB uses proper indexes
- [ ] Sync batches 50-100 operations
- [ ] Delta sync for large datasets
- [ ] Code splitting by route

## Common Pitfalls

| Pitfall | Solution |
|---------|----------|
| SW caching auth endpoints | Use `NetworkOnly` for `/api/auth/*` |
| IndexedDB quota exceeded | Implement pruning, check `navigator.storage.estimate()` |
| Sync conflicts lose data | Use operation-based or field-level merge |
| Tenant data leakage | Always filter by tenant_id at DB level |

## Output Artifacts

| File | Purpose |
|------|---------|
| `next.config.ts` | PWA + Serwist configuration |
| `src/lib/db.ts` | Dexie.js schema |
| `src/lib/sync/` | Sync queue, conflict resolution |
| `src/stores/` | Zustand stores |
| `backend/app/` | FastAPI structure |

## Troubleshooting

| Issue | Solution |
|-------|----------|
| SW not updating | Check `skipWaiting`, force update in DevTools |
| Data not syncing | Inspect sync queue in IndexedDB |
| Offline broken | Verify HTTPS, check SW registration |
| Bluetooth failing | Confirm Chrome/Edge, check `navigator.bluetooth` |

→ See `references/09-testing.md` for debugging strategies
