[⬅️ Back to Main Guide](../README.md)

# Module 3: Inventory Management Engine

## 1. Module Overview & Objectives
The Inventory Management Engine keeps track of the physical and virtual stock across multiple locations and warehouses. It handles stock adjustments, reservation pools during the checkout lifecycle, inventory movements (transfers), low-stock warnings, and integration hooks for external ERP/accounting databases, maintaining full data isolation via `tenant_id`.

---

## 2. Functional Requirements

### Multi-Warehouse Support
- **Warehouse Profiles**: Define physical warehouses or fulfillment centers per tenant.
- **Stock Division**: Track stock quantities independently per warehouse.
- **Virtual Inventory**: Define virtual inventory pools mapping to drop-shippers or expected supply chain deliveries.
- **Stock Transfers**: Document and track movements of stock from one warehouse to another (Status: Pending, Shipped, Received).

### Stock Management & Reservations
- **Stock Levels**:
  - `physical_quantity`: The actual items present in the warehouse.
  - `reserved_quantity`: Locked items (e.g., in unpaid orders, ongoing checkouts).
  - `available_quantity`: Calculated field: `physical_quantity - reserved_quantity`.
- **Cart Reservation**: Lock stock temporarily (e.g., for 15 minutes) when a customer begins checkout. Release automatically if checkout expires.
- **Alert System**: Fire notifications when available stock falls below a custom per-item threshold.
- **Backorders & Pre-orders**: Allow sales of items with zero physical stock by tagging them as backorder-enabled or pre-order with an expected release date.

### Inventory Integration
- **Transaction Logs**: Immutable logs for every single stock change (Stock In, Stock Out, Returns, Adjustments, Transfers).
- **ERP Integration Hooks**: Webhook events or API poll endpoints specifically designed to synchronize inventory with ERP systems (like SAP, Microsoft Dynamics, or local systems).

---

## 3. Database Schema (PostgreSQL)

```sql
-- Warehouses Table
CREATE TABLE warehouses (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id UUID NOT NULL,
    code VARCHAR(50) NOT NULL, -- e.g., 'WH-NORTH'
    name VARCHAR(255) NOT NULL,
    address TEXT,
    contact_phone VARCHAR(50),
    is_active BOOLEAN DEFAULT TRUE NOT NULL,
    created_at TIMESTAMP WITH TIME ZONE DEFAULT CURRENT_TIMESTAMP NOT NULL,
    updated_at TIMESTAMP WITH TIME ZONE DEFAULT CURRENT_TIMESTAMP NOT NULL,
    CONSTRAINT uq_warehouses_code_tenant UNIQUE (code, tenant_id)
);
CREATE INDEX idx_warehouses_tenant ON warehouses(tenant_id);

-- Inventory Items Table (Current stock levels per variant per warehouse)
CREATE TABLE inventory_items (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id UUID NOT NULL,
    warehouse_id UUID NOT NULL REFERENCES warehouses(id) ON DELETE RESTRICT,
    variant_id UUID NOT NULL, -- References product_variants(id) (cross-module reference)
    physical_qty INT DEFAULT 0 NOT NULL,
    reserved_qty INT DEFAULT 0 NOT NULL,
    low_stock_threshold INT DEFAULT 5 NOT NULL,
    is_backorder_allowed BOOLEAN DEFAULT FALSE NOT NULL,
    created_at TIMESTAMP WITH TIME ZONE DEFAULT CURRENT_TIMESTAMP NOT NULL,
    updated_at TIMESTAMP WITH TIME ZONE DEFAULT CURRENT_TIMESTAMP NOT NULL,
    CONSTRAINT uq_inventory_variant_warehouse UNIQUE (variant_id, warehouse_id),
    CONSTRAINT chk_physical_qty CHECK (physical_qty >= 0),
    CONSTRAINT chk_reserved_qty CHECK (reserved_qty >= 0)
);
CREATE INDEX idx_inventory_items_variant ON inventory_items(variant_id);
CREATE INDEX idx_inventory_items_warehouse ON inventory_items(warehouse_id);

-- Inventory Transaction Logs (Immutable Audit Log)
CREATE TABLE inventory_transactions (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id UUID NOT NULL,
    warehouse_id UUID NOT NULL REFERENCES warehouses(id) ON DELETE RESTRICT,
    variant_id UUID NOT NULL,
    type VARCHAR(50) NOT NULL, -- 'stock_in', 'stock_out', 'transfer_out', 'transfer_in', 'adjustment', 'reservation_release'
    quantity INT NOT NULL, -- Positive for increments, negative for decrements
    reference_type VARCHAR(100), -- 'order', 'purchase_order', 'transfer', 'manual'
    reference_id UUID, -- UUID of reference document
    notes TEXT,
    performed_by UUID, -- References users(id)
    created_at TIMESTAMP WITH TIME ZONE DEFAULT CURRENT_TIMESTAMP NOT NULL
);
CREATE INDEX idx_inventory_tx_tenant_variant ON inventory_transactions(tenant_id, variant_id);

-- Stock Transfers Table
CREATE TABLE stock_transfers (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id UUID NOT NULL,
    from_warehouse_id UUID NOT NULL REFERENCES warehouses(id) ON DELETE RESTRICT,
    to_warehouse_id UUID NOT NULL REFERENCES warehouses(id) ON DELETE RESTRICT,
    status VARCHAR(50) DEFAULT 'pending' NOT NULL, -- pending, in_transit, completed, cancelled
    tracking_number VARCHAR(100),
    carrier_details TEXT,
    created_at TIMESTAMP WITH TIME ZONE DEFAULT CURRENT_TIMESTAMP NOT NULL,
    updated_at TIMESTAMP WITH TIME ZONE DEFAULT CURRENT_TIMESTAMP NOT NULL
);

-- Stock Transfer Items Table
CREATE TABLE stock_transfer_items (
    transfer_id UUID NOT NULL REFERENCES stock_transfers(id) ON DELETE CASCADE,
    variant_id UUID NOT NULL,
    quantity INT NOT NULL,
    PRIMARY KEY (transfer_id, variant_id),
    CONSTRAINT chk_transfer_qty CHECK (quantity > 0)
);
```

---

## 4. API Specifications (REST)

| Method | Endpoint | Description | Auth Required |
|--------|----------|-------------|---------------|
| `GET`  | `/api/v1/inventory/items/:variant_id` | View stock details of a variant across warehouses | Yes |
| `POST` | `/api/v1/admin/inventory/adjust` | Manual stock adjustment (stock in / stock out) | Yes |
| `POST` | `/api/v1/admin/inventory/transfers` | Initiate stock transfer between warehouses | Yes |
| `PUT`  | `/api/v1/admin/inventory/transfers/:id/status` | Update transfer status (e.g. mark complete) | Yes |
| `GET`  | `/api/v1/admin/inventory/transactions` | View inventory transaction audit trails | Yes |

---

## 5. Technical Pre-requisites & Checklist

- [ ] Choose inventory locking database transaction isolation level (PostgreSQL `SELECT ... FOR UPDATE` or optimistic concurrency checks with versions) to prevent double-reservation / overselling under high concurrency.
- [ ] Determine automated scheduler cron settings (e.g., Celery / bullmq) to release expired reservation locks.
- [ ] Formulate JSON format for integration sync payloads with ERP (SAP / Odoo / dynamic APIs).
