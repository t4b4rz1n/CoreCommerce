[⬅️ Back to Main Guide](../README.md)

# Module 6: Order Management System (OMS)

## 1. Module Overview & Objectives
The Order Management System (OMS) acts as the heart of order fulfillment, payment matching, and status orchestration. It maintains a state machine governing the complete order lifecycle, executes physical stock reservations to prevent overselling, and facilitates complex manual, split, or automated operational adjustments, with full multi-tenant isolation.

---

## 2. Functional Requirements

### Order Lifecycle State Machine
Orders must transition through a strict state machine:
```
[Pending Payment] --> [Paid] --> [Processing] --> [Packing] --> [Shipped] --> [Delivered]
       |              |                |
       v              v                v
  [Cancelled]    [Refunded]       [Returned]
```
- Validate state transitions (e.g., an order cannot transition from `Shipped` directly to `Pending Payment`).

### Order Operations
- **Order Generation**: Create orders from cart checkout.
- **Manual Order Entry**: Empower Customer Service Representatives (CSR) to create orders manually on behalf of customers.
- **Modifications**: Support order changes (changing address, modifying items) prior to the `Packing` state. Customers can perform self-service edits on their own orders (altering product quantities, adding/removing items, changing shipping addresses) as long as order status is prior to `Packing`. Changes trigger automated stock lock adjustments and financial delta computations.
- **Duplication**: Re-create past orders for B2B or B2C repeat flows.

### Advanced Order Operations
- **Split Orders**: Divide a single order into multiple packages/shipments if items are housed in different warehouses or have varying release schedules.
- **Merge Orders**: Combine multiple orders destined for the same address to consolidate shipping costs.
- **Partial Fulfillment**: Ship a subset of order items while waiting for backordered stock.
- **Partial Refunds**: Reimburse specific items rather than the entire order.
- **Timeline & Notes**: Append internal audit timelines documenting status updates and manual admin notes.

### Inventory Locking
- Reserve stock immediately upon moving order to `Pending Payment` (lock for e.g. 30 minutes).
- Commit reservation to complete stock reduction on `Paid`.
- Automatically release stock back to available pool if order is cancelled or times out.

---

## 3. Database Schema (PostgreSQL)

```sql
-- Orders Table
CREATE TABLE orders (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id UUID NOT NULL,
    order_number VARCHAR(100) NOT NULL, -- Format: e.g. T1-2026-00001
    user_id UUID NOT NULL, -- References users(id)
    status VARCHAR(50) DEFAULT 'pending_payment' NOT NULL, -- pending_payment, paid, processing, packing, shipped, delivered, cancelled, returned, refunded
    currency VARCHAR(10) NOT NULL,
    total_items_price DECIMAL(15, 4) NOT NULL,
    shipping_fee DECIMAL(15, 4) NOT NULL,
    tax_fee DECIMAL(15, 4) NOT NULL,
    discount_amount DECIMAL(15, 4) DEFAULT 0.0000 NOT NULL,
    total_amount DECIMAL(15, 4) NOT NULL, -- (items + shipping + tax) - discount
    payment_status VARCHAR(50) DEFAULT 'unpaid' NOT NULL, -- unpaid, paid, partially_refunded, refunded
    fulfillment_status VARCHAR(50) DEFAULT 'unfulfilled' NOT NULL, -- unfulfilled, packing, partially_shipped, shipped, delivered
    created_at TIMESTAMP WITH TIME ZONE DEFAULT CURRENT_TIMESTAMP NOT NULL,
    updated_at TIMESTAMP WITH TIME ZONE DEFAULT CURRENT_TIMESTAMP NOT NULL,
    CONSTRAINT uq_order_number_tenant UNIQUE (order_number, tenant_id)
);
CREATE INDEX idx_orders_tenant ON orders(tenant_id);
CREATE INDEX idx_orders_user ON orders(user_id);
CREATE INDEX idx_orders_status ON orders(status);

-- Order Items Table
CREATE TABLE order_items (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    order_id UUID NOT NULL REFERENCES orders(id) ON DELETE CASCADE,
    variant_id UUID NOT NULL, -- References product_variants(id)
    name VARCHAR(255) NOT NULL,
    sku VARCHAR(100) NOT NULL,
    unit_price DECIMAL(15, 4) NOT NULL,
    quantity INT NOT NULL,
    discount_amount DECIMAL(15, 4) DEFAULT 0.0000 NOT NULL,
    total_amount DECIMAL(15, 4) NOT NULL,
    status VARCHAR(50) DEFAULT 'active' NOT NULL, -- active, cancelled, returned, refunded
    CONSTRAINT chk_order_qty CHECK (quantity > 0)
);
CREATE INDEX idx_order_items_order ON order_items(order_id);

-- Order Addresses Table (Snapshot of address details to prevent changes to customer directory from affecting past orders)
CREATE TABLE order_addresses (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    order_id UUID NOT NULL REFERENCES orders(id) ON DELETE CASCADE,
    address_type VARCHAR(50) NOT NULL, -- 'shipping', 'billing'
    recipient_name VARCHAR(255) NOT NULL,
    phone VARCHAR(50) NOT NULL,
    email VARCHAR(255),
    country VARCHAR(100) NOT NULL,
    state VARCHAR(100) NOT NULL,
    city VARCHAR(100) NOT NULL,
    address_line_1 TEXT NOT NULL,
    address_line_2 TEXT,
    postal_code VARCHAR(20) NOT NULL
);

-- Order Timeline (Log audit trail)
CREATE TABLE order_timeline (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    order_id UUID NOT NULL REFERENCES orders(id) ON DELETE CASCADE,
    status_changed_to VARCHAR(50) NOT NULL,
    description TEXT,
    metadata JSONB DEFAULT '{}'::jsonb NOT NULL, -- extra info like user agent, admin ID, payment ref
    created_at TIMESTAMP WITH TIME ZONE DEFAULT CURRENT_TIMESTAMP NOT NULL
);

-- Order Notes (Internal/External annotations)
CREATE TABLE order_notes (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    order_id UUID NOT NULL REFERENCES orders(id) ON DELETE CASCADE,
    author_id UUID NOT NULL, -- References users(id)
    is_internal BOOLEAN DEFAULT TRUE NOT NULL,
    note TEXT NOT NULL,
    created_at TIMESTAMP WITH TIME ZONE DEFAULT CURRENT_TIMESTAMP NOT NULL
);
```

---

## 4. API Specifications (REST)

| Method | Endpoint | Description | Auth Required |
|--------|----------|-------------|---------------|
| `POST` | `/api/v1/orders` | Checkout current cart and create pending order | Yes |
| `GET`  | `/api/v1/orders` | List logged-in user's historical orders | Yes |
| `GET`  | `/api/v1/orders/:id` | View specific order details & status timeline | Yes |
| `PUT`  | `/api/v1/orders/:id` | Self-service edit of order quantities or address before packing | Yes |
| `POST` | `/api/v1/admin/orders` | Manual order creation by CSR | Yes |
| `PUT`  | `/api/v1/admin/orders/:id/status` | Advance order state machine status | Yes |
| `PUT`  | `/api/v1/admin/orders/bulk-status` | Bulk update order statuses | Yes |
| `POST` | `/api/v1/admin/orders/:id/split` | Split items into separate child orders | Yes |
| `POST` | `/api/v1/admin/orders/:id/cancel` | Cancel order and release reserved inventory | Yes |

---

## 5. Technical Pre-requisites & Checklist

- [ ] Program state machine rules inside the codebase using a pattern (like the State Pattern) or library (e.g. `javascript-state-machine` or equivalent backend logic) to ensure strict, un-skippable status validation.
- [ ] Implement a distributed transaction pattern (like Saga or 2-Phase Commit) if Order and Inventory are split into microservices later; keep them wrapped in a single DB transaction for monolith.
- [ ] Determine custom logic for sequential generation of `order_number` per tenant (e.g., custom PostgreSQL sequences or lock-free generator).
