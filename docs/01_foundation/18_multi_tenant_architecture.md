[⬅️ Back to Main Guide](../README.md)

# Module 18: Multi-Tenant Architecture

## 1. Module Overview & Objectives
The Multi-Tenant Architecture provides isolation of data, configurations, users, and transactions for different e-commerce stores running on the same codebase. It supports two scaling modes: SaaS Multi-Tenancy (shared database, isolated by `tenant_id` columns) and Dedicated Deployment (dedicated isolated databases/infrastructure for Enterprise clients).

---

## 2. Functional Requirements

### Tenant Management & Isolation
- **Domain Mapping**: Associate unique custom domains (e.g. `store-a.com`) or subdomains (e.g. `store-a.commercecore.com`) with specific tenants.
- **Tenant-Level Configurations**: Store independent currency settings, default timezones, active payment options, logo assets, and support contacts per tenant.
- **User Segregation**: Users registering on Store A are isolated from Store B. Admins must login only to the panel of the tenant they belong to.
- **Catalog Separation**: Each store maintains its own hierarchy of categories, custom attributes, and pricing books.

### Operational Modes
- **Stateless Services**: Ensure all backend application processes are stateless, extracting configuration dynamic settings from database tenant profiles on each API call.
- **Enterprise Isolation**: Support routing requests to completely isolated database connections if a tenant is flagged as an Enterprise user.

---

## 3. Database Schema (PostgreSQL)

```sql
-- Tenants Table (Root of multi-tenant hierarchy)
CREATE TABLE tenants (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    slug VARCHAR(100) NOT NULL, -- e.g., 'store-a'
    name VARCHAR(255) NOT NULL,
    status VARCHAR(50) DEFAULT 'active' NOT NULL, -- active, suspended, maintenance
    plan_code VARCHAR(50) DEFAULT 'free' NOT NULL, -- free, startup, enterprise
    settings JSONB DEFAULT '{}'::jsonb NOT NULL, --timezone, primary_currency, branding, localization
    db_connection_string TEXT NULL, -- NULL for shared database SaaS model. String value for Enterprise isolation database
    created_at TIMESTAMP WITH TIME ZONE DEFAULT CURRENT_TIMESTAMP NOT NULL,
    updated_at TIMESTAMP WITH TIME ZONE DEFAULT CURRENT_TIMESTAMP NOT NULL,
    CONSTRAINT uq_tenants_slug UNIQUE (slug)
);
CREATE INDEX idx_tenants_status ON tenants(status);

-- Tenant Custom Domains mapping
CREATE TABLE tenant_domains (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id UUID NOT NULL REFERENCES tenants(id) ON DELETE CASCADE,
    domain_name VARCHAR(255) NOT NULL, -- e.g., 'www.store-a.com'
    is_primary BOOLEAN DEFAULT FALSE NOT NULL,
    is_ssl_active BOOLEAN DEFAULT FALSE NOT NULL,
    created_at TIMESTAMP WITH TIME ZONE DEFAULT CURRENT_TIMESTAMP NOT NULL,
    updated_at TIMESTAMP WITH TIME ZONE DEFAULT CURRENT_TIMESTAMP NOT NULL,
    CONSTRAINT uq_domain_name UNIQUE (domain_name)
);
CREATE INDEX idx_tenant_domains_lookup ON tenant_domains(domain_name);

-- Tenant Admin Users Mapping (Administrators with multi-tenant access rights)
CREATE TABLE tenant_users (
    tenant_id UUID NOT NULL REFERENCES tenants(id) ON DELETE CASCADE,
    user_id UUID NOT NULL, -- References users(id)
    role VARCHAR(50) DEFAULT 'member' NOT NULL, -- owner, administrator, member
    created_at TIMESTAMP WITH TIME ZONE DEFAULT CURRENT_TIMESTAMP NOT NULL,
    PRIMARY KEY (tenant_id, user_id)
);
```

---

## 4. API Specifications (REST)

Since tenant routing is resolved implicitly via request headers or hostname, these endpoints are administrative.

| Method | Endpoint | Description | Auth Required |
|--------|----------|-------------|---------------|
| `POST` | `/api/v1/system/tenants` | Create a new tenant store (Super Admin Only) | Yes (Super Admin) |
| `GET`  | `/api/v1/system/tenants` | List all active tenants | Yes (Super Admin) |
| `PUT`  | `/api/v1/system/tenants/:id/domain` | Assign custom domain to tenant | Yes (Super Admin) |
| `PUT`  | `/api/v1/admin/settings` | Save tenant-specific settings (Admin of tenant) | Yes |

---

## 5. Technical Pre-requisites & Checklist

- [ ] Write dynamic routing middleware to read `Host` request header (e.g. `shop1.com`), query mapping table in cache, and resolve `tenant_id` before handling API requests.
- [ ] Configure database pooling client (e.g. Prisma multi-tenant client or Knex/TypeORM connection factory) to switch connection pools if request tenant has custom database connection properties.
- [ ] Configure file storage directories to prepend tenant prefixes (e.g. `/uploads/tenant_uuid/products/...`) to prevent cross-tenant media visibility.
