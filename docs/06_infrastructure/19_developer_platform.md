[⬅️ Back to Main Guide](../README.md)

# Module 19: Developer Platform

## 1. Module Overview & Objectives
The Developer Platform exposes the Commerce Core engine features to external software clients. It provides API keys generation, scope validation (e.g. `read:products`, `write:orders`), API gateway rate limiting, and an Event system broadcasting changes, fully isolated by `tenant_id`.

---

## 2. Functional Requirements

### API-First Access
- **Multi-API Protocols**:
  - REST: High performance, resource-based HTTP endpoints.
  - GraphQL: Flexible client query endpoint for frontend optimization.
- **Developer API Keys**: Let merchant developers generate client keys (public keys for browsers, secret keys for backend servers).
- **Scope Restriction**: Attach granular permissions (e.g. `orders:read`, `inventory:write`) to generated credentials.
- **Key Rotation**: Allow developers to revoke, regenerate, or set expiration limits on active secrets.

### Developer Event Broadcasting
- **Real-Time Integration Event Streams**: Broadcast state updates into system event brokers:
  - `user.created`: When user registers.
  - `product.updated`: When catalog attributes or values change.
  - `order.created`: When orders checkout.
  - `payment.completed`: When gateway verifies payment callback.
  - `inventory.changed`: When stock moves.

---

## 3. Database Schema (PostgreSQL)

```sql
-- Developer API Keys Table
CREATE TABLE api_keys (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id UUID NOT NULL,
    user_id UUID NOT NULL, -- Admin developer who created the key
    name VARCHAR(255) NOT NULL, -- e.g., 'ERP Sync Key'
    key_prefix VARCHAR(16) NOT NULL, -- Publicly visible part, e.g. 'cc_live_abcd1234'
    key_hash VARCHAR(255) NOT NULL UNIQUE, -- SHA-256 hash of secret key
    scopes JSONB DEFAULT '[]'::jsonb NOT NULL, -- array of scopes, e.g. ["products:read", "orders:write"]
    is_active BOOLEAN DEFAULT TRUE NOT NULL,
    expires_at TIMESTAMP WITH TIME ZONE NULL,
    created_at TIMESTAMP WITH TIME ZONE DEFAULT CURRENT_TIMESTAMP NOT NULL,
    updated_at TIMESTAMP WITH TIME ZONE DEFAULT CURRENT_TIMESTAMP NOT NULL
);
CREATE INDEX idx_api_keys_lookup ON api_keys(key_hash);
CREATE INDEX idx_api_keys_tenant ON api_keys(tenant_id);
```

---

## 4. API Specifications (REST)

| Method | Endpoint | Description | Auth Required |
|--------|----------|-------------|---------------|
| `POST` | `/api/v1/admin/developer/keys` | Create an API credential | Yes |
| `GET`  | `/api/v1/admin/developer/keys` | List active developer credentials | Yes |
| `DELETE`| `/api/v1/admin/developer/keys/:id` | Revoke a credentials key | Yes |
| `POST` | `/api/v1/graphql` | Core GraphQL entry point for custom queries | Special `X-API-Key` |

---

## 5. Technical Pre-requisites & Checklist

- [ ] Write key authentication middleware to extract and verify `X-API-Key` from headers using SHA-256 comparison against `api_keys.key_hash`.
- [ ] Determine GraphQL engine stack (e.g. Apollo Server or Mercurius) with authorization resolvers validating API Key scopes.
- [ ] Construct custom documentation portal layouts using OpenAPI/Swagger specs to expose REST endpoint interfaces to developers.
