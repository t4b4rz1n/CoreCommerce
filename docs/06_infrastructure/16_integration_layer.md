[⬅️ Back to Main Guide](../README.md)

# Module 16: Integration Layer

## 1. Module Overview & Objectives
The Integration Layer translates internal platform data formats to sync with third-party software (ERP, CRMs, Accounting systems, and Marketing Suites). It houses connection profiles, tracks synchronization batches, and maintains external-to-local reference IDs, fully isolated by `tenant_id`.

---

## 2. Functional Requirements

### External Connectors
- **Unified Adapter Interface**: Standard interfaces for third-party operations:
  - ERP & Accounting (Central Source of Truth): Sync pricing sheets (B2C, B2B, dynamic tiers), active inventory numbers, and customer credit limits directly from local ERP/Accounting software.
  - Central Bank Sayad System: Query checks clearing states using 16-digit Sayad tracking IDs.
  - CRM & Marketing: Sync users metadata, email registers, and customer segments (HubSpot, Mailchimp).
- **Credential Storage**: Securely store tokens and keys required to speak to external APIs.

### Integration Architecture
- **Inbound/Outbound Sync Pipelines**: Batch sync processes handling data movement:
  - Daily catalog import from ERP, including color variation SKUs, warranties, and expiration metrics.
  - Real-time pricing sync: Query accounting system to cache latest retail/wholesale product price matrices.
  - Near real-time order export to warehouse ERP.
  - Background checks clearance validation via the Sayad bank API gateway connection.
  - Customer contact pushes to CRMs.
- **Reference Mappings**: Store maps associating local records (e.g. `product_variants.id = 'uuid-123'`) to external records (e.g. `ERP_SKU = 'SAP-987'`).
- **Sync History Auditing**: Track duration, quantity of records modified, and detailed stack trace errors for failures.

---

## 3. Database Schema (PostgreSQL)

```sql
-- Integration Connections configurations
CREATE TABLE integration_connections (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id UUID NOT NULL,
    type VARCHAR(50) NOT NULL, -- 'erp', 'accounting', 'crm', 'marketing'
    provider VARCHAR(100) NOT NULL, -- 'odoo', 'sap', 'quickbooks', 'hubspot', 'mailchimp'
    is_enabled BOOLEAN DEFAULT TRUE NOT NULL,
    credentials JSONB DEFAULT '{}'::jsonb NOT NULL, -- Encrypted keys, secrets, token refresh settings
    settings JSONB DEFAULT '{}'::jsonb NOT NULL, -- sync options like auto-sync orders, default price lists
    last_sync_at TIMESTAMP WITH TIME ZONE NULL,
    created_at TIMESTAMP WITH TIME ZONE DEFAULT CURRENT_TIMESTAMP NOT NULL,
    updated_at TIMESTAMP WITH TIME ZONE DEFAULT CURRENT_TIMESTAMP NOT NULL,
    CONSTRAINT uq_integration_provider UNIQUE (tenant_id, provider)
);
CREATE INDEX idx_integration_connections_tenant ON integration_connections(tenant_id);

-- Reference Mappings Table (Resolves IDs between systems)
CREATE TABLE integration_mappings (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id UUID NOT NULL,
    connection_id UUID NOT NULL REFERENCES integration_connections(id) ON DELETE CASCADE,
    local_entity_type VARCHAR(100) NOT NULL, -- 'product', 'variant', 'order', 'customer'
    local_id UUID NOT NULL, -- Matches target entity UUID
    external_id VARCHAR(255) NOT NULL, -- ID used in Odoo/SAP/Hubspot
    created_at TIMESTAMP WITH TIME ZONE DEFAULT CURRENT_TIMESTAMP NOT NULL,
    updated_at TIMESTAMP WITH TIME ZONE DEFAULT CURRENT_TIMESTAMP NOT NULL,
    CONSTRAINT uq_local_external_map UNIQUE (connection_id, local_entity_type, local_id)
);
CREATE INDEX idx_integration_mappings_lookup ON integration_mappings(connection_id, external_id);

-- Sync History Logs
CREATE TABLE integration_sync_jobs (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id UUID NOT NULL,
    connection_id UUID NOT NULL REFERENCES integration_connections(id) ON DELETE CASCADE,
    entity_type VARCHAR(100) NOT NULL, -- 'products', 'orders', 'customers'
    sync_direction VARCHAR(50) NOT NULL, -- 'inbound' (pull), 'outbound' (push)
    status VARCHAR(50) DEFAULT 'pending' NOT NULL, -- pending, processing, success, failed
    records_processed INT DEFAULT 0 NOT NULL,
    records_failed INT DEFAULT 0 NOT NULL,
    error_summary TEXT NULL,
    started_at TIMESTAMP WITH TIME ZONE NULL,
    completed_at TIMESTAMP WITH TIME ZONE NULL,
    created_at TIMESTAMP WITH TIME ZONE DEFAULT CURRENT_TIMESTAMP NOT NULL
);
CREATE INDEX idx_sync_jobs_tenant ON integration_sync_jobs(tenant_id);
```

---

## 4. API Specifications (REST)

| Method | Endpoint | Description | Auth Required |
|--------|----------|-------------|---------------|
| `POST` | `/api/v1/admin/integrations/connections` | Configure connection settings for external platform | Yes |
| `POST` | `/api/v1/admin/integrations/sync/:connection_id` | Manually trigger sync pipeline for a provider | Yes |
| `GET`  | `/api/v1/admin/integrations/jobs` | Retrieve history logs of integration runs | Yes |

---

## 5. Technical Pre-requisites & Checklist

- [ ] Select library or write middleware to encrypt `credentials` JSON fields (using secure keys managed via server environment variables, not committed in code).
- [ ] Determine rate limiting thresholds for target platforms (e.g. QuickBooks has strict API limit counts) to avoid token suspensions.
- [ ] Schedule cron configurations for recurrent processing tasks (e.g., synchronizing stock updates every 30 minutes).
