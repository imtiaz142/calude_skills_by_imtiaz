# Offline-First Architecture (Next.js)

## Service Worker Setup with Serwist

Serwist is the modern successor to next-pwa, providing robust PWA support for Next.js 14+.

### Installation

```bash
npm install @serwist/next serwist
```

### Configuration

**next.config.ts**
```typescript
import withSerwistInit from "@serwist/next";

const withSerwist = withSerwistInit({
  swSrc: "src/sw.ts",
  swDest: "public/sw.js",
  cacheOnFrontEndNav: true,
  reloadOnOnline: true,
});

export default withSerwist({
  // Next.js config
});
```

**src/sw.ts** (Service Worker)
```typescript
import { defaultCache } from "@serwist/next/worker";
import type { PrecacheEntry, SerwistGlobalConfig } from "serwist";
import { Serwist } from "serwist";

declare global {
  interface WorkerGlobalScope extends SerwistGlobalConfig {
    __SW_MANIFEST: (PrecacheEntry | string)[] | undefined;
  }
}

declare const self: ServiceWorkerGlobalScope;

const serwist = new Serwist({
  precacheEntries: self.__SW_MANIFEST,
  skipWaiting: true,
  clientsClaim: true,
  navigationPreload: true,
  runtimeCaching: defaultCache,
  fallbacks: {
    entries: [
      {
        url: "/offline",
        matcher({ request }) {
          return request.destination === "document";
        },
      },
    ],
  },
});

serwist.addEventListeners();
```

### PWA Manifest

**public/manifest.json**
```json
{
  "name": "My Offline-First App",
  "short_name": "MyApp",
  "description": "A multi-tenant PWA with offline support",
  "start_url": "/",
  "display": "standalone",
  "background_color": "#ffffff",
  "theme_color": "#0070f3",
  "icons": [
    {
      "src": "/icons/icon-192x192.png",
      "sizes": "192x192",
      "type": "image/png",
      "purpose": "maskable"
    },
    {
      "src": "/icons/icon-512x512.png",
      "sizes": "512x512",
      "type": "image/png"
    }
  ]
}
```

**src/app/layout.tsx** (Manifest Link)
```tsx
export const metadata = {
  manifest: "/manifest.json",
};
```

## Caching Strategies

### Strategy Overview

| Strategy | Behavior | Use Case |
|----------|----------|----------|
| **CacheFirst** | Check cache, fallback to network | Static assets, fonts |
| **NetworkFirst** | Try network, fallback to cache | API data, dynamic content |
| **StaleWhileRevalidate** | Return cache, update in background | Semi-dynamic content |
| **NetworkOnly** | Always fetch from network | Auth endpoints |
| **CacheOnly** | Only use cache | Offline-specific resources |

### Custom Runtime Caching

```typescript
// src/sw.ts
import {
  CacheFirst,
  NetworkFirst,
  StaleWhileRevalidate,
  NetworkOnly
} from "serwist";

const runtimeCaching = [
  // Static assets - cache first
  {
    matcher: /\.(?:js|css|woff2?)$/i,
    handler: new CacheFirst({
      cacheName: "static-assets",
      plugins: [
        {
          cacheWillUpdate: async ({ response }) => {
            return response?.status === 200 ? response : null;
          },
        },
      ],
    }),
  },

  // API data - network first with cache fallback
  {
    matcher: /\/api\/(?!auth).*/i,
    handler: new NetworkFirst({
      cacheName: "api-cache",
      networkTimeoutSeconds: 10,
      plugins: [
        {
          cacheableResponse: { statuses: [0, 200] },
          expiration: { maxEntries: 100, maxAgeSeconds: 5 * 60 },
        },
      ],
    }),
  },

  // Auth endpoints - never cache
  {
    matcher: /\/api\/auth\/.*/i,
    handler: new NetworkOnly(),
  },

  // Images - stale while revalidate
  {
    matcher: /\.(?:png|jpg|jpeg|svg|gif|webp)$/i,
    handler: new StaleWhileRevalidate({
      cacheName: "image-cache",
      plugins: [
        {
          expiration: { maxEntries: 50, maxAgeSeconds: 7 * 24 * 60 * 60 },
        },
      ],
    }),
  },
];
```

## Background Sync

### Workbox Background Sync Integration

```typescript
// src/lib/sync/background-sync.ts
import { BackgroundSyncPlugin } from "workbox-background-sync";

export const syncPlugin = new BackgroundSyncPlugin("syncQueue", {
  maxRetentionTime: 24 * 60, // 24 hours in minutes
  onSync: async ({ queue }) => {
    let entry;
    while ((entry = await queue.shiftRequest())) {
      try {
        await fetch(entry.request);
        console.log("Sync successful:", entry.request.url);
      } catch (error) {
        console.error("Sync failed:", error);
        await queue.unshiftRequest(entry);
        throw error;
      }
    }
  },
});
```

### Manual Sync Queue (for complex scenarios)

```typescript
// src/lib/sync/manual-queue.ts
import { db } from "../db";

export class ManualSyncQueue {
  async add(operation: SyncOperation) {
    await db.syncQueue.add({
      ...operation,
      id: crypto.randomUUID(),
      timestamp: Date.now(),
      retryCount: 0,
      status: "pending",
    });
  }

  async processQueue() {
    const pendingItems = await db.syncQueue
      .where("status")
      .equals("pending")
      .sortBy("timestamp");

    for (const item of pendingItems) {
      try {
        await this.processItem(item);
        await db.syncQueue.update(item.id, { status: "completed" });
      } catch (error) {
        const newRetryCount = item.retryCount + 1;
        if (newRetryCount >= 3) {
          await db.syncQueue.update(item.id, {
            status: "failed",
            error: String(error)
          });
        } else {
          await db.syncQueue.update(item.id, {
            retryCount: newRetryCount
          });
        }
      }
    }
  }

  private async processItem(item: SyncQueueItem) {
    const response = await fetch("/api/sync", {
      method: "POST",
      headers: { "Content-Type": "application/json" },
      body: JSON.stringify(item),
    });

    if (!response.ok) {
      throw new Error(`Sync failed: ${response.status}`);
    }
  }
}
```

## Offline Detection

### Network Status Hook

```typescript
// src/hooks/useNetworkStatus.ts
import { useState, useEffect } from "react";

export function useNetworkStatus() {
  const [isOnline, setIsOnline] = useState(
    typeof navigator !== "undefined" ? navigator.onLine : true
  );
  const [wasOffline, setWasOffline] = useState(false);

  useEffect(() => {
    const handleOnline = () => {
      setIsOnline(true);
      if (wasOffline) {
        // Trigger sync when coming back online
        window.dispatchEvent(new CustomEvent("app:online"));
      }
    };

    const handleOffline = () => {
      setIsOnline(false);
      setWasOffline(true);
    };

    window.addEventListener("online", handleOnline);
    window.addEventListener("offline", handleOffline);

    return () => {
      window.removeEventListener("online", handleOnline);
      window.removeEventListener("offline", handleOffline);
    };
  }, [wasOffline]);

  return { isOnline, wasOffline };
}
```

### Offline UI Component

```tsx
// src/components/OfflineIndicator.tsx
"use client";

import { useNetworkStatus } from "@/hooks/useNetworkStatus";

export function OfflineIndicator() {
  const { isOnline } = useNetworkStatus();

  if (isOnline) return null;

  return (
    <div className="fixed bottom-4 right-4 bg-yellow-500 text-white px-4 py-2 rounded-lg shadow-lg z-50">
      <span className="flex items-center gap-2">
        <span className="w-2 h-2 bg-white rounded-full animate-pulse" />
        You're offline - changes will sync when connected
      </span>
    </div>
  );
}
```

## Offline Page

```tsx
// src/app/offline/page.tsx
export default function OfflinePage() {
  return (
    <div className="flex flex-col items-center justify-center min-h-screen p-4">
      <h1 className="text-2xl font-bold mb-4">You're Offline</h1>
      <p className="text-gray-600 text-center mb-6">
        Don't worry - you can still use the app. Your changes will be saved
        and synced when you're back online.
      </p>
      <button
        onClick={() => window.location.reload()}
        className="px-4 py-2 bg-blue-500 text-white rounded hover:bg-blue-600"
      >
        Try Again
      </button>
    </div>
  );
}
```

## Service Worker Registration

```typescript
// src/lib/sw-register.ts
export async function registerServiceWorker() {
  if ("serviceWorker" in navigator) {
    try {
      const registration = await navigator.serviceWorker.register("/sw.js", {
        scope: "/",
        updateViaCache: "none",
      });

      // Check for updates periodically
      setInterval(() => {
        registration.update();
      }, 60 * 60 * 1000); // Every hour

      // Handle updates
      registration.addEventListener("updatefound", () => {
        const newWorker = registration.installing;
        newWorker?.addEventListener("statechange", () => {
          if (newWorker.state === "installed" && navigator.serviceWorker.controller) {
            // New version available
            window.dispatchEvent(new CustomEvent("sw:update-available"));
          }
        });
      });

      return registration;
    } catch (error) {
      console.error("SW registration failed:", error);
    }
  }
}
```

## Cache Invalidation

```typescript
// src/lib/cache-utils.ts
export async function clearAppCache() {
  if ("caches" in window) {
    const cacheNames = await caches.keys();
    await Promise.all(
      cacheNames.map((name) => caches.delete(name))
    );
  }
}

export async function clearSpecificCache(cacheName: string) {
  if ("caches" in window) {
    await caches.delete(cacheName);
  }
}

export async function getCacheSize() {
  if ("storage" in navigator && "estimate" in navigator.storage) {
    const estimate = await navigator.storage.estimate();
    return {
      usage: estimate.usage ?? 0,
      quota: estimate.quota ?? 0,
      percentUsed: ((estimate.usage ?? 0) / (estimate.quota ?? 1)) * 100,
    };
  }
  return null;
}
```

## Best Practices

1. **Always test offline scenarios** - Use Chrome DevTools > Network > Offline
2. **Handle quota limits** - Check storage before caching large files
3. **Version your SW** - Increment version on deployments for cache updates
4. **Use meaningful cache names** - Makes debugging easier
5. **Don't cache auth endpoints** - Always use NetworkOnly for sensitive data
6. **Implement graceful degradation** - Show cached data with "last updated" timestamps
7. **Test SW updates** - Ensure smooth transitions between versions
