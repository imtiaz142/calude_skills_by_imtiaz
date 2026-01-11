# Authentication & RBAC for Offline-First Apps

## Offline-Capable Authentication Architecture

```
┌─────────────────────────────────────────────────────────────────┐
│                      AUTHENTICATION FLOW                        │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│  ┌──────────┐     ┌──────────┐     ┌──────────────────────┐    │
│  │  Login   │────→│  Server  │────→│  JWT + Permissions   │    │
│  │  Form    │     │  Auth    │     │  + Tenant Info       │    │
│  └──────────┘     └──────────┘     └──────────────────────┘    │
│                                              │                  │
│                                              ▼                  │
│                         ┌────────────────────────────────────┐ │
│                         │    Store in IndexedDB (encrypted)  │ │
│                         │    - Access Token                  │ │
│                         │    - Refresh Token                 │ │
│                         │    - Permissions (cached)          │ │
│                         │    - User Profile                  │ │
│                         └────────────────────────────────────┘ │
│                                              │                  │
│                    ┌─────────────────────────┼────────┐        │
│                    ▼                         ▼        ▼        │
│             ┌──────────┐           ┌──────────┐  ┌─────────┐  │
│             │  Online  │           │ Offline  │  │ Token   │  │
│             │  Mode    │           │  Mode    │  │ Refresh │  │
│             └──────────┘           └──────────┘  └─────────┘  │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

## JWT Token Structure

```typescript
// Token payload structure
interface JWTPayload {
  sub: string;           // User ID
  tenant_id: string;     // Tenant ID
  email: string;
  role: string;
  permissions: string[]; // Cached for offline use
  exp: number;           // Expiration timestamp
  iat: number;           // Issued at
  jti: string;           // JWT ID for revocation
}
```

## Frontend Auth Store (Zustand)

```typescript
// src/stores/auth-store.ts
import { create } from "zustand";
import { persist } from "zustand/middleware";
import { db } from "@/lib/db";

interface AuthState {
  user: User | null;
  accessToken: string | null;
  refreshToken: string | null;
  permissions: string[];
  tenantId: string | null;
  isAuthenticated: boolean;
  isLoading: boolean;

  // Actions
  login: (credentials: LoginCredentials) => Promise<void>;
  logout: () => Promise<void>;
  refreshTokens: () => Promise<boolean>;
  checkPermission: (permission: string) => boolean;
  hasRole: (role: string) => boolean;
}

export const useAuthStore = create<AuthState>()(
  persist(
    (set, get) => ({
      user: null,
      accessToken: null,
      refreshToken: null,
      permissions: [],
      tenantId: null,
      isAuthenticated: false,
      isLoading: false,

      login: async (credentials) => {
        set({ isLoading: true });
        try {
          const response = await fetch("/api/auth/login", {
            method: "POST",
            headers: { "Content-Type": "application/json" },
            body: JSON.stringify(credentials),
          });

          if (!response.ok) {
            throw new Error("Login failed");
          }

          const data = await response.json();

          // Store auth data
          await db.transaction("rw", [db.users], async () => {
            await db.users.put({
              id: data.user.id,
              tenantId: data.user.tenant_id,
              email: data.user.email,
              name: data.user.name,
              role: data.user.role,
              permissions: data.permissions,
              lastSyncAt: Date.now(),
            });
          });

          set({
            user: data.user,
            accessToken: data.access_token,
            refreshToken: data.refresh_token,
            permissions: data.permissions,
            tenantId: data.user.tenant_id,
            isAuthenticated: true,
            isLoading: false,
          });
        } catch (error) {
          set({ isLoading: false });
          throw error;
        }
      },

      logout: async () => {
        const { accessToken } = get();

        try {
          // Notify server (best effort)
          if (navigator.onLine && accessToken) {
            await fetch("/api/auth/logout", {
              method: "POST",
              headers: { Authorization: `Bearer ${accessToken}` },
            });
          }
        } finally {
          // Clear local state
          set({
            user: null,
            accessToken: null,
            refreshToken: null,
            permissions: [],
            tenantId: null,
            isAuthenticated: false,
          });
        }
      },

      refreshTokens: async () => {
        const { refreshToken, tenantId } = get();

        if (!refreshToken || !navigator.onLine) {
          return false;
        }

        try {
          const response = await fetch("/api/auth/refresh", {
            method: "POST",
            headers: {
              "Content-Type": "application/json",
              "X-Tenant-ID": tenantId || "",
            },
            body: JSON.stringify({ refresh_token: refreshToken }),
          });

          if (!response.ok) {
            // Token invalid, force logout
            await get().logout();
            return false;
          }

          const data = await response.json();

          set({
            accessToken: data.access_token,
            refreshToken: data.refresh_token,
            permissions: data.permissions,
          });

          return true;
        } catch {
          return false;
        }
      },

      checkPermission: (permission) => {
        const { permissions } = get();
        return permissions.includes(permission) || permissions.includes("*");
      },

      hasRole: (role) => {
        const { user } = get();
        return user?.role === role;
      },
    }),
    {
      name: "auth-storage",
      partialize: (state) => ({
        user: state.user,
        permissions: state.permissions,
        tenantId: state.tenantId,
        // Don't persist tokens in localStorage, use encrypted IndexedDB
      }),
    }
  )
);
```

## Secure Token Storage

```typescript
// src/lib/secure-storage.ts
import { db } from "./db";

const ENCRYPTION_KEY = "auth_encryption_key";

export class SecureTokenStorage {
  private key: CryptoKey | null = null;

  async initialize(): Promise<void> {
    // Generate or retrieve encryption key
    let keyData = await db.table("_meta").get(ENCRYPTION_KEY);

    if (!keyData) {
      // Generate new key
      this.key = await crypto.subtle.generateKey(
        { name: "AES-GCM", length: 256 },
        true,
        ["encrypt", "decrypt"]
      );

      // Export and store (in production, use better key derivation)
      const exported = await crypto.subtle.exportKey("raw", this.key);
      await db.table("_meta").put({
        id: ENCRYPTION_KEY,
        value: Array.from(new Uint8Array(exported)),
      });
    } else {
      // Import existing key
      const keyBytes = new Uint8Array(keyData.value);
      this.key = await crypto.subtle.importKey(
        "raw",
        keyBytes,
        { name: "AES-GCM" },
        false,
        ["encrypt", "decrypt"]
      );
    }
  }

  async storeTokens(tokens: {
    accessToken: string;
    refreshToken: string;
  }): Promise<void> {
    if (!this.key) await this.initialize();

    const iv = crypto.getRandomValues(new Uint8Array(12));
    const encoder = new TextEncoder();
    const data = encoder.encode(JSON.stringify(tokens));

    const encrypted = await crypto.subtle.encrypt(
      { name: "AES-GCM", iv },
      this.key!,
      data
    );

    await db.table("_tokens").put({
      id: "auth_tokens",
      iv: Array.from(iv),
      data: Array.from(new Uint8Array(encrypted)),
    });
  }

  async getTokens(): Promise<{
    accessToken: string;
    refreshToken: string;
  } | null> {
    if (!this.key) await this.initialize();

    const stored = await db.table("_tokens").get("auth_tokens");
    if (!stored) return null;

    try {
      const iv = new Uint8Array(stored.iv);
      const data = new Uint8Array(stored.data);

      const decrypted = await crypto.subtle.decrypt(
        { name: "AES-GCM", iv },
        this.key!,
        data
      );

      const decoder = new TextDecoder();
      return JSON.parse(decoder.decode(decrypted));
    } catch {
      // Decryption failed, clear tokens
      await db.table("_tokens").delete("auth_tokens");
      return null;
    }
  }

  async clearTokens(): Promise<void> {
    await db.table("_tokens").delete("auth_tokens");
  }
}

export const secureStorage = new SecureTokenStorage();
```

## RBAC System

### Permission Structure

```typescript
// src/lib/rbac/permissions.ts
export const PERMISSIONS = {
  // Data operations
  DATA_CREATE: "data:create",
  DATA_READ: "data:read",
  DATA_UPDATE: "data:update",
  DATA_DELETE: "data:delete",

  // User management
  USERS_VIEW: "users:view",
  USERS_CREATE: "users:create",
  USERS_UPDATE: "users:update",
  USERS_DELETE: "users:delete",

  // Reports
  REPORTS_VIEW: "reports:view",
  REPORTS_EXPORT: "reports:export",

  // Settings
  SETTINGS_VIEW: "settings:view",
  SETTINGS_UPDATE: "settings:update",

  // Admin
  ADMIN_FULL: "*",
} as const;

export const ROLES = {
  ADMIN: {
    name: "admin",
    permissions: [PERMISSIONS.ADMIN_FULL],
  },
  MANAGER: {
    name: "manager",
    permissions: [
      PERMISSIONS.DATA_CREATE,
      PERMISSIONS.DATA_READ,
      PERMISSIONS.DATA_UPDATE,
      PERMISSIONS.DATA_DELETE,
      PERMISSIONS.USERS_VIEW,
      PERMISSIONS.REPORTS_VIEW,
      PERMISSIONS.REPORTS_EXPORT,
      PERMISSIONS.SETTINGS_VIEW,
    ],
  },
  USER: {
    name: "user",
    permissions: [
      PERMISSIONS.DATA_CREATE,
      PERMISSIONS.DATA_READ,
      PERMISSIONS.DATA_UPDATE,
      PERMISSIONS.REPORTS_VIEW,
    ],
  },
  VIEWER: {
    name: "viewer",
    permissions: [
      PERMISSIONS.DATA_READ,
      PERMISSIONS.REPORTS_VIEW,
    ],
  },
} as const;
```

### Permission Checking Hook

```typescript
// src/hooks/usePermission.ts
import { useAuthStore } from "@/stores/auth-store";
import { useCallback, useMemo } from "react";

export function usePermission() {
  const { permissions, user } = useAuthStore();

  const hasPermission = useCallback(
    (permission: string): boolean => {
      if (!permissions.length) return false;
      if (permissions.includes("*")) return true;
      return permissions.includes(permission);
    },
    [permissions]
  );

  const hasAnyPermission = useCallback(
    (perms: string[]): boolean => {
      return perms.some((p) => hasPermission(p));
    },
    [hasPermission]
  );

  const hasAllPermissions = useCallback(
    (perms: string[]): boolean => {
      return perms.every((p) => hasPermission(p));
    },
    [hasPermission]
  );

  const isRole = useCallback(
    (role: string): boolean => {
      return user?.role === role;
    },
    [user]
  );

  return {
    hasPermission,
    hasAnyPermission,
    hasAllPermissions,
    isRole,
    permissions,
  };
}
```

### Permission Guard Component

```tsx
// src/components/PermissionGuard.tsx
"use client";

import { usePermission } from "@/hooks/usePermission";
import { ReactNode } from "react";

interface PermissionGuardProps {
  permission?: string;
  permissions?: string[];
  requireAll?: boolean;
  fallback?: ReactNode;
  children: ReactNode;
}

export function PermissionGuard({
  permission,
  permissions = [],
  requireAll = false,
  fallback = null,
  children,
}: PermissionGuardProps) {
  const { hasPermission, hasAnyPermission, hasAllPermissions } = usePermission();

  const hasAccess = (() => {
    if (permission) {
      return hasPermission(permission);
    }
    if (permissions.length) {
      return requireAll
        ? hasAllPermissions(permissions)
        : hasAnyPermission(permissions);
    }
    return true;
  })();

  if (!hasAccess) {
    return <>{fallback}</>;
  }

  return <>{children}</>;
}
```

## Backend Auth (FastAPI)

```python
# app/api/auth.py
from fastapi import APIRouter, Depends, HTTPException, status
from fastapi.security import HTTPBearer, HTTPAuthorizationCredentials
from sqlalchemy.ext.asyncio import AsyncSession
from datetime import datetime, timedelta
import jwt

from app.database import get_db
from app.config import settings
from app.models.user import User
from app.schemas.auth import LoginRequest, TokenResponse

router = APIRouter()
security = HTTPBearer()

def create_tokens(user: User) -> dict:
    """Create access and refresh tokens"""
    now = datetime.utcnow()

    access_payload = {
        "sub": user.id,
        "tenant_id": user.tenant_id,
        "email": user.email,
        "role": user.role,
        "permissions": user.permissions,
        "exp": now + timedelta(minutes=settings.ACCESS_TOKEN_EXPIRE_MINUTES),
        "iat": now,
        "jti": str(uuid.uuid4()),
    }

    refresh_payload = {
        "sub": user.id,
        "tenant_id": user.tenant_id,
        "type": "refresh",
        "exp": now + timedelta(days=settings.REFRESH_TOKEN_EXPIRE_DAYS),
        "iat": now,
        "jti": str(uuid.uuid4()),
    }

    return {
        "access_token": jwt.encode(access_payload, settings.JWT_SECRET, algorithm="HS256"),
        "refresh_token": jwt.encode(refresh_payload, settings.JWT_SECRET, algorithm="HS256"),
        "permissions": user.permissions,
    }

@router.post("/login", response_model=TokenResponse)
async def login(request: LoginRequest, db: AsyncSession = Depends(get_db)):
    """Authenticate user and return tokens"""
    user = await db.execute(
        select(User).where(User.email == request.email)
    )
    user = user.scalar_one_or_none()

    if not user or not verify_password(request.password, user.password_hash):
        raise HTTPException(
            status_code=status.HTTP_401_UNAUTHORIZED,
            detail="Invalid credentials"
        )

    tokens = create_tokens(user)

    return TokenResponse(
        **tokens,
        user={
            "id": user.id,
            "tenant_id": user.tenant_id,
            "email": user.email,
            "name": user.name,
            "role": user.role,
        }
    )

@router.post("/refresh")
async def refresh_token(
    refresh_token: str,
    db: AsyncSession = Depends(get_db)
):
    """Refresh access token"""
    try:
        payload = jwt.decode(
            refresh_token,
            settings.JWT_SECRET,
            algorithms=["HS256"]
        )

        if payload.get("type") != "refresh":
            raise HTTPException(status_code=401, detail="Invalid token type")

        user = await db.get(User, payload["sub"])
        if not user:
            raise HTTPException(status_code=401, detail="User not found")

        return create_tokens(user)

    except jwt.ExpiredSignatureError:
        raise HTTPException(status_code=401, detail="Token expired")
    except jwt.InvalidTokenError:
        raise HTTPException(status_code=401, detail="Invalid token")

# Dependency for protected routes
async def get_current_user(
    credentials: HTTPAuthorizationCredentials = Depends(security),
    db: AsyncSession = Depends(get_db)
) -> User:
    """Validate token and return current user"""
    try:
        payload = jwt.decode(
            credentials.credentials,
            settings.JWT_SECRET,
            algorithms=["HS256"]
        )

        user = await db.get(User, payload["sub"])
        if not user:
            raise HTTPException(status_code=401, detail="User not found")

        return user

    except jwt.ExpiredSignatureError:
        raise HTTPException(status_code=401, detail="Token expired")
    except jwt.InvalidTokenError:
        raise HTTPException(status_code=401, detail="Invalid token")

# Permission checking dependency
def require_permission(permission: str):
    async def check_permission(user: User = Depends(get_current_user)):
        if "*" in user.permissions or permission in user.permissions:
            return user
        raise HTTPException(
            status_code=403,
            detail=f"Permission denied: {permission}"
        )
    return check_permission
```

## Offline Auth Handling

```typescript
// src/lib/auth/offline-auth.ts
import { useAuthStore } from "@/stores/auth-store";
import { secureStorage } from "@/lib/secure-storage";

export class OfflineAuthManager {
  private tokenRefreshTimeout?: NodeJS.Timeout;

  async initialize(): Promise<boolean> {
    // Try to restore session from secure storage
    const tokens = await secureStorage.getTokens();

    if (!tokens) {
      return false;
    }

    // Decode token to check expiration
    const payload = this.decodeToken(tokens.accessToken);

    if (!payload) {
      await secureStorage.clearTokens();
      return false;
    }

    const isExpired = payload.exp * 1000 < Date.now();

    if (isExpired) {
      // Token expired - try to refresh if online
      if (navigator.onLine) {
        const refreshed = await useAuthStore.getState().refreshTokens();
        return refreshed;
      }

      // Offline with expired token - allow limited access with cached permissions
      // User can view cached data but can't sync
      console.warn("Offline with expired token - limited access mode");
      return true; // Still authenticated for offline use
    }

    // Valid token - set up refresh timer
    this.scheduleTokenRefresh(payload.exp);
    return true;
  }

  private decodeToken(token: string): JWTPayload | null {
    try {
      const parts = token.split(".");
      const payload = JSON.parse(atob(parts[1]));
      return payload;
    } catch {
      return null;
    }
  }

  private scheduleTokenRefresh(expiration: number): void {
    if (this.tokenRefreshTimeout) {
      clearTimeout(this.tokenRefreshTimeout);
    }

    // Refresh 5 minutes before expiration
    const refreshTime = expiration * 1000 - Date.now() - 5 * 60 * 1000;

    if (refreshTime > 0) {
      this.tokenRefreshTimeout = setTimeout(async () => {
        if (navigator.onLine) {
          await useAuthStore.getState().refreshTokens();
        }
      }, refreshTime);
    }
  }
}

export const offlineAuth = new OfflineAuthManager();
```

## Best Practices

1. **Cache permissions in token** - Enables offline permission checks
2. **Use short-lived access tokens** - 15-30 minutes
3. **Use long-lived refresh tokens** - 7-30 days
4. **Encrypt tokens in IndexedDB** - Use Web Crypto API
5. **Implement token refresh** - Automatic refresh before expiration
6. **Handle offline gracefully** - Allow read access with cached permissions
7. **Validate permissions on both ends** - Frontend for UX, backend for security
8. **Audit permission changes** - Log all role/permission modifications
9. **Use RLS as backup** - Database-level tenant isolation
