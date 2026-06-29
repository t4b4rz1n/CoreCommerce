[⬅️ Back to Main Guide](../README.md)

# Module 21: Returns & Refund Management (RMA)

## 1. Module Overview & Objectives
The Returns & Refund Management module handles the complete lifecycle of a product return from the moment a customer initiates a return request to the final resolution (restocking, disposal, or exchange). It implements a structured RMA (Return Merchandise Authorization) workflow with configurable approval policies, automatic inventory restoration, and flexible refund methods, fully isolated by `tenant_id`.

---

## 2. Functional Requirements

### Return Request Initiation
- **Customer-Facing Portal**: Customers can initiate a return request from their order history, selecting specific line items and quantities to return.
- **Return Reasons**: Configurable list of return reasons per tenant (e.g., `Defective Product`, `Wrong Item Sent`, `Changed Mind`, `Size/Fit Issue`, `Not as Described`).
- **Evidence Submission**: Allow customers to upload photo or video evidence supporting their return claim.
- **Return Window Policy**: Enforce configurable return windows per product category (e.g., electronics: 7 days, apparel: 30 days). Automatically reject requests outside the window.
- **Non-Returnable Items**: Flag specific SKUs or categories as non-returnable (e.g., perishables, digital downloads, intimate apparel).

### RMA Workflow & Approval
- **RMA Number Generation**: Auto-generate a unique RMA number (e.g., `RMA-2026-00142`) upon request submission.
- **Multi-Stage Statuses**:
  - `pending_review`: Request submitted, awaiting admin action.
  - `approved`: Admin approved; customer authorized to ship back.
  - `rejected`: Admin rejected the request with a reason.
  - `in_transit`: Customer shipped; tracking number logged.
  - `received`: Warehouse confirmed item receipt.
  - `inspecting`: QA is evaluating returned item condition.
  - `resolved`: Final action taken (refund issued, exchange sent, or store credit applied).
  - `closed`: Case fully closed.
- **Admin Review Interface**: Admins view customer evidence, order history, and item condition upon receipt to approve/reject.
- **Rejection Reasons**: Admin must select a reason when rejecting (e.g., `Outside Return Window`, `Item Damaged by Customer`, `Non-Returnable SKU`).

### Item Condition Assessment
- **Condition Grading**: Warehouse staff log item condition upon receipt: `unopened`, `like_new`, `good`, `damaged`, `unsellable`.
- **Restocking Logic**:
  - `unopened` / `like_new` → Automatically restore to sellable inventory.
  - `good` → Restore with a reduced price flag (refurbished).
  - `damaged` / `unsellable` → Mark as write-off; do not restock.

### Refund Resolution
- **Refund Methods**:
  - `original_payment`: Reverse charge to original payment gateway.
  - `store_credit`: Add funds to customer's internal digital wallet.
  - `exchange`: Trigger a replacement shipment for a different variant.
  - `partial_refund`: Refund only a portion of the item value (e.g., restocking fee applied).
- **Restocking Fee**: Configure a percentage-based restocking fee deducted from refund amounts.
- **Automatic Refund Trigger**: Upon `resolved` status, automatically issue the refund via the billing module or wallet credit.

### Return Shipping
- **Prepaid Labels**: Optionally generate a prepaid return shipping label (via integrated carriers) and email it to the customer.
- **Customer-Arranged Shipping**: Customer ships at their own expense; RMA tracks submitted tracking number.
- **Return Shipment Tracking**: Log carrier name, tracking number, and expected arrival date.

---

## 3. Database Schema (PostgreSQL)

```sql
-- Return Policies Table (Configurable per tenant/category)
CREATE TABLE return_policies (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id UUID NOT NULL,
    category_id UUID NULL, -- NULL = applies globally for tenant
    return_window_days INT DEFAULT 30 NOT NULL,
    restocking_fee_percent DECIMAL(5, 2) DEFAULT 0.00 NOT NULL,
    is_returnable BOOLEAN DEFAULT TRUE NOT NULL,
    allowed_reasons JSONB DEFAULT '[]'::jsonb NOT NULL,
    created_at TIMESTAMP WITH TIME ZONE DEFAULT CURRENT_TIMESTAMP NOT NULL,
    updated_at TIMESTAMP WITH TIME ZONE DEFAULT CURRENT_TIMESTAMP NOT NULL
);
CREATE INDEX idx_return_policies_tenant ON return_policies(tenant_id);

-- Return Requests (RMA Header)
CREATE TABLE return_requests (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id UUID NOT NULL,
    rma_number VARCHAR(50) NOT NULL,
    order_id UUID NOT NULL, -- References orders(id)
    customer_id UUID NOT NULL, -- References users(id)
    status VARCHAR(50) DEFAULT 'pending_review' NOT NULL,
    -- pending_review, approved, rejected, in_transit, received, inspecting, resolved, closed
    refund_method VARCHAR(50) NULL, -- original_payment, store_credit, exchange, partial_refund
    refund_amount DECIMAL(15, 4) NULL,
    rejection_reason TEXT NULL,
    admin_notes TEXT NULL,
    carrier_name VARCHAR(100) NULL,
    tracking_number VARCHAR(255) NULL,
    resolved_at TIMESTAMP WITH TIME ZONE NULL,
    created_at TIMESTAMP WITH TIME ZONE DEFAULT CURRENT_TIMESTAMP NOT NULL,
    updated_at TIMESTAMP WITH TIME ZONE DEFAULT CURRENT_TIMESTAMP NOT NULL,
    CONSTRAINT uq_rma_number_tenant UNIQUE (rma_number, tenant_id)
);
CREATE INDEX idx_return_requests_tenant ON return_requests(tenant_id);
CREATE INDEX idx_return_requests_order ON return_requests(order_id);
CREATE INDEX idx_return_requests_customer ON return_requests(customer_id);
CREATE INDEX idx_return_requests_status ON return_requests(status);

-- Return Request Line Items
CREATE TABLE return_request_items (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    return_request_id UUID NOT NULL REFERENCES return_requests(id) ON DELETE CASCADE,
    order_item_id UUID NOT NULL, -- References order_items(id)
    variant_id UUID NOT NULL,   -- References product_variants(id)
    quantity INT NOT NULL,
    reason VARCHAR(100) NOT NULL,
    customer_notes TEXT NULL,
    condition_on_receipt VARCHAR(50) NULL, -- unopened, like_new, good, damaged, unsellable
    restock_action VARCHAR(50) NULL,       -- restock, refurbish, write_off
    CONSTRAINT chk_return_qty CHECK (quantity > 0)
);
CREATE INDEX idx_return_items_request ON return_request_items(return_request_id);

-- Return Evidence (Photos/Videos uploaded by customer)
CREATE TABLE return_evidences (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    return_request_id UUID NOT NULL REFERENCES return_requests(id) ON DELETE CASCADE,
    file_url VARCHAR(512) NOT NULL,
    file_type VARCHAR(50) NOT NULL, -- image, video
    uploaded_at TIMESTAMP WITH TIME ZONE DEFAULT CURRENT_TIMESTAMP NOT NULL
);

-- Return Refund Transactions (Links back to billing module)
CREATE TABLE return_refund_transactions (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id UUID NOT NULL,
    return_request_id UUID NOT NULL REFERENCES return_requests(id) ON DELETE RESTRICT,
    transaction_id VARCHAR(255) NULL, -- Gateway-level refund transaction reference
    method VARCHAR(50) NOT NULL,      -- original_payment, store_credit, exchange
    amount DECIMAL(15, 4) NOT NULL,
    currency VARCHAR(10) NOT NULL,
    status VARCHAR(50) DEFAULT 'pending' NOT NULL, -- pending, completed, failed
    processed_at TIMESTAMP WITH TIME ZONE NULL,
    created_at TIMESTAMP WITH TIME ZONE DEFAULT CURRENT_TIMESTAMP NOT NULL
);
CREATE INDEX idx_refund_transactions_return ON return_refund_transactions(return_request_id);
```

---

## 4. API Specifications (REST)

| Method | Endpoint | Description | Auth Required |
|--------|----------|-------------|---------------|
| `POST` | `/api/v1/returns` | Submit a new return request for an order | Yes (Customer) |
| `GET`  | `/api/v1/returns` | List all return requests for the current customer | Yes (Customer) |
| `GET`  | `/api/v1/returns/:rma_number` | Get details of a specific RMA | Yes |
| `POST` | `/api/v1/returns/:id/evidence` | Upload supporting photo/video evidence | Yes (Customer) |
| `PUT`  | `/api/v1/returns/:id/tracking` | Submit return shipment tracking number | Yes (Customer) |
| `GET`  | `/api/v1/admin/returns` | List all return requests with filters (status, date, tenant) | Yes (Admin) |
| `PUT`  | `/api/v1/admin/returns/:id/approve` | Approve RMA and optionally generate return label | Yes (Admin) |
| `PUT`  | `/api/v1/admin/returns/:id/reject` | Reject RMA with a reason | Yes (Admin) |
| `PUT`  | `/api/v1/admin/returns/:id/received` | Mark returned item as received by warehouse | Yes (Admin) |
| `PUT`  | `/api/v1/admin/returns/:id/inspect` | Log item condition and restock action | Yes (Admin) |
| `POST` | `/api/v1/admin/returns/:id/resolve` | Issue refund/exchange and close the RMA | Yes (Admin) |
| `GET`  | `/api/v1/admin/return-policies` | List configured return policies | Yes (Admin) |
| `POST` | `/api/v1/admin/return-policies` | Create or update a return policy | Yes (Admin) |

---

## 5. Technical Pre-requisites & Checklist

- [ ] Define RMA number generation format and sequence strategy (e.g., `RMA-{YEAR}-{SEQ:05d}` using a dedicated DB sequence per tenant).
- [ ] Integrate with Inventory module: on `resolved` with `restock` action, emit an inventory adjustment event to restore `available_quantity`.
- [ ] Integrate with Billing module: on `resolved` with `original_payment` refund, call gateway refund API using the original transaction reference stored in `orders.payment_transaction_id`.
- [ ] Integrate with Wallet module (Module 22): on `resolved` with `store_credit` refund, credit customer wallet balance.
- [ ] Configure file upload service for return evidence (max file size, allowed MIME types: `image/jpeg`, `image/png`, `video/mp4`).
- [ ] Implement return window validation middleware that checks `order.created_at + policy.return_window_days >= NOW()` before allowing request submission.
- [ ] Set up automated status transition: cron job to flag `approved` returns as `overdue_return` if no tracking is submitted within a configurable number of days.
- [ ] Consider carrier label generation integration (e.g., Shiprocket, DHL API) for prepaid return label support.
