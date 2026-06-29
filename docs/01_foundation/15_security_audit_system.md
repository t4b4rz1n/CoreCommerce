[⬅️ Back to Main Guide](../README.md)

# Module 15: Security & Audit System

## 1. Module Overview & Objectives
The Security & Audit System tracks administrative operations, prevents malicious traffic, detects credentials abuses, and acts as the central compliance ledger. It logs details of security-sensitive events (like price updates, inventory overrides, and permission shifts) and monitors access attempts, fully isolated by `tenant_id`.

---

## 2. Functional Requirements

### Audit Trail Compliance
- **Immutable Log**: Register critical mutations:
  - User: Who performed the change.
  - Action: What action occurred (e.g., `price_changed`, `inventory_modified`, `user_banned`).
  - Entity ID & Table: Target database record locator.
  - Value Delta: Store the state change snapshot (`old_value` and `new_value` objects).
  - Metadata: Capture IP, timestamp, and user agent.
- **Read-Only Ledger**: Restrict delete/update capability on audit log tables from the application code.

### Security Defenses
- **API Rate Limiting**: Limit API requests per IP/user token to prevent denial of service (DoS) and scraping.
- **Brute Force Defense**: Automatically block login routes after multiple sequential authentication errors.
- **IP Blocklist**: Maintain list of restricted IP addresses per tenant.
- **Token Management**: Track active API tokens and invalidate keys immediately if credential leaks are suspected.

---

## 3. Database Schema (PostgreSQL)

```sql
-- Audit Logs Table (Strictly INSERT-only)
CREATE TABLE audit_logs (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id UUID NOT NULL,
    user_id UUID NULL REFERENCES users(id) ON DELETE SET NULL, -- Admin or User executing action
    action VARCHAR(100) NOT NULL, -- e.g., 'product.price_updated', 'role.permission_added'
    entity_name VARCHAR(100) NOT NULL, -- Target table name, e.g. 'product_variants'
    entity_id UUID NOT NULL, -- Target row UUID
    old_value JSONB DEFAULT '{}'::jsonb NOT NULL,
    new_value JSONB DEFAULT '{}'::jsonb NOT NULL,
    ip_address VARCHAR(45) NOT NULL,
    user_agent TEXT,
    created_at TIMESTAMP WITH TIME ZONE DEFAULT CURRENT_TIMESTAMP NOT NULL
);
CREATE INDEX idx_audit_logs_tenant_entity ON audit_logs(tenant_id, entity_name, entity_id);
CREATE INDEX idx_audit_logs_user ON audit_logs(user_id);
CREATE INDEX idx_audit_logs_created ON audit_logs(created_at);

-- IP Blocklist Table
CREATE TABLE ip_blocklist (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id UUID NOT NULL,
    ip_address VARCHAR(45) NOT NULL,
    reason TEXT,
    blocked_by UUID NULL REFERENCES users(id) ON DELETE SET NULL,
    expires_at TIMESTAMP WITH TIME ZONE NULL, -- NULL represents permanent blocks
    created_at TIMESTAMP WITH TIME ZONE DEFAULT CURRENT_TIMESTAMP NOT NULL,
    CONSTRAINT uq_ip_blocklist_tenant UNIQUE (ip_address, tenant_id)
);
CREATE INDEX idx_ip_blocklist_lookup ON ip_blocklist(tenant_id, ip_address);
```

---

## 4. API Specifications (REST)

| Method | Endpoint | Description | Auth Required |
|--------|----------|-------------|---------------|
| `GET`  | `/api/v1/admin/audit-logs` | Retrieve search and filter panel for audit entries | Yes |
| `GET`  | `/api/v1/admin/audit-logs/:id` | View detailed value diff (old vs new) | Yes |
| `POST` | `/api/v1/admin/security/block-ip` | Manually restrict an IP address | Yes |
| `DELETE`| `/api/v1/admin/security/block-ip/:id` | Lift restriction from blocked IP address | Yes |

---

## 5. Technical Pre-requisites & Checklist

- [ ] Select audit logger middleware logic (e.g. database hooks or application level logging) to record changes automatically on model saves.
- [ ] Setup Redis for real-time sliding-window rate limiting (e.g. using `redis-rate-limiter` or custom scripts evaluating request frequency).
- [ ] Configure database user roles in production to prevent the application account from executing `UPDATE` or `DELETE` on the `audit_logs` table.
