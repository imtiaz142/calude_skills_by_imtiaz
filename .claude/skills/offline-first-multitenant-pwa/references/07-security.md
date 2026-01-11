# Security & Compliance

## Security Architecture Overview

```
┌─────────────────────────────────────────────────────────────────┐
│                      SECURITY LAYERS                            │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │                    UI LAYER                              │   │
│  │  • Permission guards  • Input validation  • XSS prevention│   │
│  └─────────────────────────────────────────────────────────┘   │
│                            ↓                                    │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │                 LOCAL STORAGE LAYER                      │   │
│  │  • Encrypted IndexedDB  • Secure token storage           │   │
│  └─────────────────────────────────────────────────────────┘   │
│                            ↓                                    │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │                   API LAYER                              │   │
│  │  • JWT validation  • CSRF protection  • Rate limiting    │   │
│  └─────────────────────────────────────────────────────────┘   │
│                            ↓                                    │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │                 DATABASE LAYER                           │   │
│  │  • Row-Level Security  • Tenant isolation  • Audit logs  │   │
│  └─────────────────────────────────────────────────────────┘   │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

## Client-Side Data Encryption

### Web Crypto API Implementation

```typescript
// src/lib/crypto/encryption.ts
export class CryptoService {
  private masterKey: CryptoKey | null = null;

  /**
   * Derive encryption key from user password
   */
  async deriveKey(
    password: string,
    salt: Uint8Array
  ): Promise<CryptoKey> {
    const encoder = new TextEncoder();
    const passwordBuffer = encoder.encode(password);

    // Import password as key material
    const keyMaterial = await crypto.subtle.importKey(
      "raw",
      passwordBuffer,
      "PBKDF2",
      false,
      ["deriveKey"]
    );

    // Derive AES-GCM key using PBKDF2
    return crypto.subtle.deriveKey(
      {
        name: "PBKDF2",
        salt,
        iterations: 100000,
        hash: "SHA-256",
      },
      keyMaterial,
      { name: "AES-GCM", length: 256 },
      false,
      ["encrypt", "decrypt"]
    );
  }

  /**
   * Generate a new random salt
   */
  generateSalt(): Uint8Array {
    return crypto.getRandomValues(new Uint8Array(16));
  }

  /**
   * Encrypt data with AES-GCM
   */
  async encrypt(
    data: string,
    key: CryptoKey
  ): Promise<{ iv: Uint8Array; ciphertext: Uint8Array }> {
    const encoder = new TextEncoder();
    const iv = crypto.getRandomValues(new Uint8Array(12));

    const ciphertext = await crypto.subtle.encrypt(
      { name: "AES-GCM", iv },
      key,
      encoder.encode(data)
    );

    return {
      iv,
      ciphertext: new Uint8Array(ciphertext),
    };
  }

  /**
   * Decrypt data with AES-GCM
   */
  async decrypt(
    ciphertext: Uint8Array,
    iv: Uint8Array,
    key: CryptoKey
  ): Promise<string> {
    const decrypted = await crypto.subtle.decrypt(
      { name: "AES-GCM", iv },
      key,
      ciphertext
    );

    const decoder = new TextDecoder();
    return decoder.decode(decrypted);
  }

  /**
   * Encrypt object for IndexedDB storage
   */
  async encryptForStorage(
    data: Record<string, unknown>,
    key: CryptoKey
  ): Promise<EncryptedData> {
    const json = JSON.stringify(data);
    const { iv, ciphertext } = await this.encrypt(json, key);

    return {
      iv: Array.from(iv),
      data: Array.from(ciphertext),
      algorithm: "AES-GCM",
    };
  }

  /**
   * Decrypt object from IndexedDB storage
   */
  async decryptFromStorage(
    encrypted: EncryptedData,
    key: CryptoKey
  ): Promise<Record<string, unknown>> {
    const iv = new Uint8Array(encrypted.iv);
    const ciphertext = new Uint8Array(encrypted.data);

    const json = await this.decrypt(ciphertext, iv, key);
    return JSON.parse(json);
  }
}

interface EncryptedData {
  iv: number[];
  data: number[];
  algorithm: string;
}

export const cryptoService = new CryptoService();
```

### Encrypted Data Store

```typescript
// src/lib/crypto/encrypted-store.ts
import { db } from "../db";
import { cryptoService } from "./encryption";

export class EncryptedStore {
  private key: CryptoKey | null = null;
  private tenantId: string;

  constructor(tenantId: string) {
    this.tenantId = tenantId;
  }

  /**
   * Initialize with user password
   */
  async initialize(password: string): Promise<void> {
    // Get or create salt for this tenant
    let saltRecord = await db.table("_encryption").get(this.tenantId);

    if (!saltRecord) {
      const salt = cryptoService.generateSalt();
      await db.table("_encryption").put({
        id: this.tenantId,
        salt: Array.from(salt),
      });
      saltRecord = { salt: Array.from(salt) };
    }

    const salt = new Uint8Array(saltRecord.salt);
    this.key = await cryptoService.deriveKey(password, salt);
  }

  /**
   * Store sensitive data encrypted
   */
  async put(key: string, data: Record<string, unknown>): Promise<void> {
    if (!this.key) throw new Error("Store not initialized");

    const encrypted = await cryptoService.encryptForStorage(data, this.key);

    await db.table("_secureData").put({
      id: `${this.tenantId}:${key}`,
      tenantId: this.tenantId,
      ...encrypted,
    });
  }

  /**
   * Retrieve and decrypt sensitive data
   */
  async get(key: string): Promise<Record<string, unknown> | null> {
    if (!this.key) throw new Error("Store not initialized");

    const record = await db.table("_secureData").get(`${this.tenantId}:${key}`);
    if (!record) return null;

    return cryptoService.decryptFromStorage(record, this.key);
  }

  /**
   * Delete sensitive data
   */
  async delete(key: string): Promise<void> {
    await db.table("_secureData").delete(`${this.tenantId}:${key}`);
  }
}
```

## XSS Protection

### Content Security Policy

```typescript
// next.config.ts
const securityHeaders = [
  {
    key: "Content-Security-Policy",
    value: [
      "default-src 'self'",
      "script-src 'self' 'unsafe-inline' 'unsafe-eval'", // Adjust for your needs
      "style-src 'self' 'unsafe-inline'",
      "img-src 'self' data: https:",
      "font-src 'self'",
      "connect-src 'self' https://api.yourdomain.com wss://api.yourdomain.com",
      "frame-ancestors 'none'",
      "base-uri 'self'",
      "form-action 'self'",
    ].join("; "),
  },
  {
    key: "X-Content-Type-Options",
    value: "nosniff",
  },
  {
    key: "X-Frame-Options",
    value: "DENY",
  },
  {
    key: "X-XSS-Protection",
    value: "1; mode=block",
  },
  {
    key: "Referrer-Policy",
    value: "strict-origin-when-cross-origin",
  },
  {
    key: "Permissions-Policy",
    value: "camera=(), microphone=(), geolocation=()",
  },
];

export default {
  async headers() {
    return [
      {
        source: "/:path*",
        headers: securityHeaders,
      },
    ];
  },
};
```

### Input Sanitization

```typescript
// src/lib/security/sanitize.ts
import DOMPurify from "dompurify";

/**
 * Sanitize HTML content to prevent XSS
 */
export function sanitizeHTML(dirty: string): string {
  return DOMPurify.sanitize(dirty, {
    ALLOWED_TAGS: ["b", "i", "em", "strong", "a", "p", "br"],
    ALLOWED_ATTR: ["href", "target"],
  });
}

/**
 * Escape string for safe HTML display
 */
export function escapeHTML(str: string): string {
  const div = document.createElement("div");
  div.textContent = str;
  return div.innerHTML;
}

/**
 * Validate and sanitize user input
 */
export function sanitizeInput(input: string): string {
  return input
    .trim()
    .replace(/[<>]/g, "") // Remove angle brackets
    .slice(0, 10000); // Limit length
}

/**
 * Validate email format
 */
export function isValidEmail(email: string): boolean {
  const re = /^[^\s@]+@[^\s@]+\.[^\s@]+$/;
  return re.test(email);
}

/**
 * Validate phone number
 */
export function isValidPhone(phone: string): boolean {
  const re = /^\+?[\d\s-()]{10,}$/;
  return re.test(phone);
}
```

## CSRF Protection

### Token-Based CSRF Protection

```typescript
// src/lib/security/csrf.ts
const CSRF_TOKEN_KEY = "csrf_token";

/**
 * Generate CSRF token
 */
export function generateCSRFToken(): string {
  const token = crypto.randomUUID();
  sessionStorage.setItem(CSRF_TOKEN_KEY, token);
  return token;
}

/**
 * Get current CSRF token
 */
export function getCSRFToken(): string | null {
  return sessionStorage.getItem(CSRF_TOKEN_KEY);
}

/**
 * Create fetch wrapper with CSRF token
 */
export function secureFetch(
  url: string,
  options: RequestInit = {}
): Promise<Response> {
  const csrfToken = getCSRFToken();

  return fetch(url, {
    ...options,
    headers: {
      ...options.headers,
      "X-CSRF-Token": csrfToken || "",
    },
    credentials: "same-origin",
  });
}
```

### Backend CSRF Validation

```python
# app/middleware/csrf.py
from fastapi import Request, HTTPException
from starlette.middleware.base import BaseHTTPMiddleware
import secrets

class CSRFMiddleware(BaseHTTPMiddleware):
    SAFE_METHODS = {"GET", "HEAD", "OPTIONS"}

    async def dispatch(self, request: Request, call_next):
        if request.method not in self.SAFE_METHODS:
            # Verify CSRF token for state-changing requests
            csrf_token = request.headers.get("X-CSRF-Token")
            session_token = request.session.get("csrf_token")

            if not csrf_token or csrf_token != session_token:
                raise HTTPException(status_code=403, detail="CSRF validation failed")

        return await call_next(request)
```

## Audit Logging

### Comprehensive Audit System

```typescript
// src/lib/audit/logger.ts
import { db } from "../db";

interface AuditEntry {
  id: string;
  tenantId: string;
  userId: string;
  action: string;
  entity: string;
  entityId?: string;
  changes?: Record<string, unknown>;
  metadata: {
    ip?: string;
    userAgent?: string;
    timestamp: number;
    sessionId?: string;
  };
  synced: boolean;
}

export class AuditLogger {
  private tenantId: string;
  private userId: string;

  constructor(tenantId: string, userId: string) {
    this.tenantId = tenantId;
    this.userId = userId;
  }

  async log(
    action: string,
    entity: string,
    options: {
      entityId?: string;
      changes?: { old?: unknown; new?: unknown };
      metadata?: Record<string, unknown>;
    } = {}
  ): Promise<void> {
    const entry: AuditEntry = {
      id: crypto.randomUUID(),
      tenantId: this.tenantId,
      userId: this.userId,
      action,
      entity,
      entityId: options.entityId,
      changes: options.changes,
      metadata: {
        timestamp: Date.now(),
        userAgent: navigator.userAgent,
        ...options.metadata,
      },
      synced: false,
    };

    await db.auditLogs.add(entry);
  }

  // Predefined actions
  async logLogin(): Promise<void> {
    await this.log("LOGIN", "session");
  }

  async logLogout(): Promise<void> {
    await this.log("LOGOUT", "session");
  }

  async logCreate(entity: string, entityId: string, data: unknown): Promise<void> {
    await this.log("CREATE", entity, { entityId, changes: { new: data } });
  }

  async logUpdate(
    entity: string,
    entityId: string,
    oldData: unknown,
    newData: unknown
  ): Promise<void> {
    await this.log("UPDATE", entity, {
      entityId,
      changes: { old: oldData, new: newData },
    });
  }

  async logDelete(entity: string, entityId: string, data: unknown): Promise<void> {
    await this.log("DELETE", entity, { entityId, changes: { old: data } });
  }

  async logPermissionDenied(
    permission: string,
    resource: string
  ): Promise<void> {
    await this.log("PERMISSION_DENIED", "security", {
      metadata: { permission, resource },
    });
  }
}
```

### Backend Audit Model

```python
# app/models/audit.py
from sqlalchemy import Column, String, JSON, DateTime, Index
from sqlalchemy.sql import func
from app.models.base import BaseModel

class AuditLog(BaseModel):
    __tablename__ = "audit_logs"

    user_id = Column(String(36), nullable=False, index=True)
    action = Column(String(50), nullable=False, index=True)
    entity = Column(String(100), nullable=False, index=True)
    entity_id = Column(String(36), nullable=True)
    changes = Column(JSON, nullable=True)
    ip_address = Column(String(45), nullable=True)
    user_agent = Column(String(500), nullable=True)
    session_id = Column(String(36), nullable=True)

    __table_args__ = (
        Index("ix_audit_tenant_time", "tenant_id", "created_at"),
        Index("ix_audit_user_action", "user_id", "action"),
        Index("ix_audit_entity", "entity", "entity_id"),
    )

# Audit service
class AuditService:
    def __init__(self, db: AsyncSession, tenant_id: str, user_id: str):
        self.db = db
        self.tenant_id = tenant_id
        self.user_id = user_id

    async def log(
        self,
        action: str,
        entity: str,
        entity_id: str = None,
        changes: dict = None,
        request: Request = None
    ):
        log = AuditLog(
            tenant_id=self.tenant_id,
            user_id=self.user_id,
            action=action,
            entity=entity,
            entity_id=entity_id,
            changes=changes,
            ip_address=request.client.host if request else None,
            user_agent=request.headers.get("user-agent") if request else None,
        )
        self.db.add(log)
        await self.db.flush()
```

## GDPR Compliance

### Data Export

```typescript
// src/lib/gdpr/data-export.ts
import { db } from "../db";

export async function exportUserData(
  tenantId: string,
  userId: string
): Promise<UserDataExport> {
  const [userData, userRecords, auditLogs] = await Promise.all([
    db.users.get(userId),
    db.data.where("tenantId").equals(tenantId).toArray(),
    db.auditLogs.where({ tenantId, userId }).toArray(),
  ]);

  return {
    exportedAt: new Date().toISOString(),
    user: userData,
    data: userRecords,
    activityLog: auditLogs.map((log) => ({
      action: log.action,
      entity: log.entity,
      timestamp: new Date(log.timestamp).toISOString(),
    })),
  };
}

interface UserDataExport {
  exportedAt: string;
  user: unknown;
  data: unknown[];
  activityLog: {
    action: string;
    entity: string;
    timestamp: string;
  }[];
}
```

### Data Deletion (Right to be Forgotten)

```typescript
// src/lib/gdpr/data-deletion.ts
import { db } from "../db";

export async function deleteUserData(
  tenantId: string,
  userId: string
): Promise<DeletionResult> {
  const deletedCounts = {
    userData: 0,
    auditLogs: 0,
    syncQueue: 0,
  };

  await db.transaction(
    "rw",
    [db.users, db.data, db.auditLogs, db.syncQueue],
    async () => {
      // Delete user
      await db.users.delete(userId);
      deletedCounts.userData++;

      // Delete user's data records
      deletedCounts.userData += await db.data
        .where("tenantId")
        .equals(tenantId)
        .delete();

      // Anonymize audit logs (keep for compliance but remove PII)
      const logs = await db.auditLogs.where({ tenantId, userId }).toArray();
      for (const log of logs) {
        await db.auditLogs.update(log.id, {
          userId: "DELETED_USER",
          changes: null, // Remove potentially identifying changes
        });
        deletedCounts.auditLogs++;
      }

      // Delete sync queue items
      deletedCounts.syncQueue += await db.syncQueue
        .where({ tenantId, userId })
        .delete();
    }
  );

  return {
    success: true,
    deletedAt: new Date().toISOString(),
    counts: deletedCounts,
  };
}

interface DeletionResult {
  success: boolean;
  deletedAt: string;
  counts: {
    userData: number;
    auditLogs: number;
    syncQueue: number;
  };
}
```

## Security Checklist

### Frontend
- [ ] CSP headers configured
- [ ] Input sanitization on all user inputs
- [ ] XSS protection in place
- [ ] CSRF tokens for state-changing requests
- [ ] Sensitive data encrypted in IndexedDB
- [ ] Tokens stored securely (not in localStorage)
- [ ] Permission checks on all protected routes
- [ ] No secrets in client-side code

### Backend
- [ ] JWT validation on all protected endpoints
- [ ] Rate limiting implemented
- [ ] SQL injection prevention (use parameterized queries)
- [ ] Tenant isolation enforced (RLS or application-level)
- [ ] Audit logging for all mutations
- [ ] Input validation on all endpoints
- [ ] HTTPS enforced
- [ ] Secure headers (HSTS, X-Frame-Options, etc.)

### Database
- [ ] Row-Level Security enabled
- [ ] Tenant isolation policies active
- [ ] Encryption at rest enabled
- [ ] Regular backups with encryption
- [ ] Audit trail for schema changes

### Compliance
- [ ] Data export functionality (GDPR Article 20)
- [ ] Data deletion functionality (GDPR Article 17)
- [ ] Consent management
- [ ] Privacy policy accessible
- [ ] Data retention policies implemented
