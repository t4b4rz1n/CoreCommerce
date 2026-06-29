[⬅️ Back to Main Guide](../README.md)

# Module 9: B2B Commerce Module

## 1. Module Overview & Objectives
The B2B Commerce Module provides advanced wholesale business functionality, allowing companies to register multi-user business accounts, access corporate contract pricing (price catalogs locked to specific clients), place large bulk orders, manage trade credit limits with invoice terms (e.g. NET 30), and track offline check payments, fully isolated by `tenant_id`.

---

## 2. Functional Requirements

### Corporate Accounts & Company Profiles
- **Multi-User Companies**: Support a `company` entity that groups several B2B users.
- **Hierarchy Roles**:
  - `company_admin`: Manages company profile, invites buyers, views all purchase history.
  - `company_purchaser`: Places orders, creates purchase lists.
  - `company_viewer`: Views items and invoices but cannot checkout.
- **Verification**: B2B profiles require administrative approval (reviewing registration documents and Tax IDs) before activation.

### B2B Pricing & Catalog
- **Contract Pricing**: Override catalog prices with company-specific contract prices.
- **MOQ (Minimum Order Quantity)**: Enforce bulk quantity limits at the product/variant level (e.g., minimum 50 units per SKU).

### B2B Ordering Interfaces
- **Bulk Order Forms**: Quick table view where buyers enter SKUs and quantities to add dozens of variants to the cart at once.
- **Quick Order API**: Upload CSV spreadsheets of SKUs and quantities to auto-build carts.
- **Purchase Lists**: Reusable shopping lists for recurring restocking cycles.
- **Carton Sizing Suggestions**: Compute cumulative order item physical volumes and dimensions to automatically suggest the quantity and dimensions of standard postal cartons needed for shipping package optimization.

### Trade Credit & Invoices
- **Credit Limit Allocation**: Provide trade credit limits per company (allow orders without immediate gateway checkouts).
- **Outstanding Balance Calculation**: Track usage (`outstanding_balance`) and block checkouts if the new order exceeds the credit threshold.
- **Payment Terms (NET X)**: Configure net payment limits (e.g. NET 15, NET 30, NET 60 days) on invoices.
- **Check Tracker & Sayad Upload**: Log check numbers, bank data, 16-digit Sayad tracking IDs, and check scan uploads. Connects to Sayad integration nodes to verify validity before approval.

---

## 3. Database Schema (PostgreSQL)

```sql
-- Companies Table
CREATE TABLE companies (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id UUID NOT NULL,
    name VARCHAR(255) NOT NULL,
    registration_number VARCHAR(100) NULL,
    tax_id VARCHAR(100) NULL,
    status VARCHAR(50) DEFAULT 'pending_approval' NOT NULL, -- pending_approval, active, suspended
    credit_limit DECIMAL(15, 4) DEFAULT 0.0000 NOT NULL,
    outstanding_balance DECIMAL(15, 4) DEFAULT 0.0000 NOT NULL,
    payment_terms VARCHAR(50) DEFAULT 'cod' NOT NULL, -- cod (Cash on Delivery), net15, net30, net60
    created_at TIMESTAMP WITH TIME ZONE DEFAULT CURRENT_TIMESTAMP NOT NULL,
    updated_at TIMESTAMP WITH TIME ZONE DEFAULT CURRENT_TIMESTAMP NOT NULL,
    CONSTRAINT uq_company_registration_tenant UNIQUE (registration_number, tenant_id),
    CONSTRAINT chk_outstanding_balance CHECK (outstanding_balance <= credit_limit)
);
CREATE INDEX idx_companies_tenant ON companies(tenant_id);

-- Company Users Mapping Table
CREATE TABLE company_users (
    company_id UUID NOT NULL REFERENCES companies(id) ON DELETE CASCADE,
    user_id UUID NOT NULL REFERENCES users(id) ON DELETE CASCADE,
    role VARCHAR(50) DEFAULT 'purchaser' NOT NULL, -- admin, purchaser, viewer
    created_at TIMESTAMP WITH TIME ZONE DEFAULT CURRENT_TIMESTAMP NOT NULL,
    PRIMARY KEY (company_id, user_id)
);
CREATE INDEX idx_company_users_user ON company_users(user_id);

-- Contract Prices (Special company-specific prices)
CREATE TABLE contract_prices (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id UUID NOT NULL,
    company_id UUID NOT NULL REFERENCES companies(id) ON DELETE CASCADE,
    variant_id UUID NOT NULL, -- References product_variants(id)
    contract_price DECIMAL(15, 4) NOT NULL,
    start_at TIMESTAMP WITH TIME ZONE NULL,
    end_at TIMESTAMP WITH TIME ZONE NULL,
    created_at TIMESTAMP WITH TIME ZONE DEFAULT CURRENT_TIMESTAMP NOT NULL,
    updated_at TIMESTAMP WITH TIME ZONE DEFAULT CURRENT_TIMESTAMP NOT NULL,
    CONSTRAINT uq_contract_price UNIQUE (company_id, variant_id)
);

-- Invoices Table
CREATE TABLE invoices (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id UUID NOT NULL,
    company_id UUID NOT NULL REFERENCES companies(id) ON DELETE RESTRICT,
    order_id UUID NOT NULL UNIQUE, -- References orders(id)
    invoice_number VARCHAR(100) NOT NULL, -- Format: e.g. INV-2026-00001
    status VARCHAR(50) DEFAULT 'draft' NOT NULL, -- draft, sent, paid, overdue, cancelled
    amount_due DECIMAL(15, 4) NOT NULL,
    due_date TIMESTAMP WITH TIME ZONE NOT NULL,
    created_at TIMESTAMP WITH TIME ZONE DEFAULT CURRENT_TIMESTAMP NOT NULL,
    updated_at TIMESTAMP WITH TIME ZONE DEFAULT CURRENT_TIMESTAMP NOT NULL,
    CONSTRAINT uq_invoice_number_tenant UNIQUE (invoice_number, tenant_id)
);

-- Check Payments Tracking (B2B checks with Sayad and Image attachment)
CREATE TABLE check_payments (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id UUID NOT NULL,
    company_id UUID NOT NULL REFERENCES companies(id) ON DELETE RESTRICT,
    invoice_id UUID NOT NULL REFERENCES invoices(id) ON DELETE RESTRICT,
    sayad_id VARCHAR(16) NOT NULL, -- 16-digit Sayad tracking number
    check_number VARCHAR(100) NOT NULL,
    bank_name VARCHAR(150) NOT NULL,
    amount DECIMAL(15, 4) NOT NULL,
    check_image_url VARCHAR(512) NOT NULL,
    status VARCHAR(50) DEFAULT 'pending' NOT NULL, -- pending, verified_sayad, cleared, bounced, rejected
    received_at TIMESTAMP WITH TIME ZONE NOT NULL,
    cleared_at TIMESTAMP WITH TIME ZONE NULL,
    created_at TIMESTAMP WITH TIME ZONE DEFAULT CURRENT_TIMESTAMP NOT NULL
);
CREATE INDEX idx_check_payments_sayad ON check_payments(sayad_id);

-- B2B Purchase Lists (Pre-made lists for easy reordering)
CREATE TABLE purchase_lists (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id UUID NOT NULL,
    company_id UUID NOT NULL REFERENCES companies(id) ON DELETE CASCADE,
    user_id UUID NOT NULL, -- References users(id) who created it
    name VARCHAR(255) NOT NULL,
    created_at TIMESTAMP WITH TIME ZONE DEFAULT CURRENT_TIMESTAMP NOT NULL
);

-- Purchase List Items
CREATE TABLE purchase_list_items (
    purchase_list_id UUID NOT NULL REFERENCES purchase_lists(id) ON DELETE CASCADE,
    variant_id UUID NOT NULL, -- References product_variants(id)
    quantity INT DEFAULT 1 NOT NULL,
    PRIMARY KEY (purchase_list_id, variant_id),
    CONSTRAINT chk_purchase_qty CHECK (quantity > 0)
);
```

---

## 4. API Specifications (REST)

| Method | Endpoint | Description | Auth Required |
|--------|----------|-------------|---------------|
| `POST` | `/api/v1/b2b/companies/register` | Initial registration application for B2B | No |
| `GET`  | `/api/v1/b2b/invoices` | List invoices associated with company account | Yes |
| `POST` | `/api/v1/b2b/quick-order` | Bulk add products to cart using SKU list | Yes |
| `POST` | `/api/v1/b2b/purchase-lists` | Save current cart items as reusable purchase list | Yes |
| `POST` | `/api/v1/admin/companies/:id/credit` | Adjust company credit limit and payment terms | Yes |
| `POST` | `/api/v1/admin/payments/check` | Record check payment received for invoice | Yes |

---

## 5. Technical Pre-requisites & Checklist

- [ ] Define CSV file formatting schema and validation rules for CSV import logic.
- [ ] Configure database constraint validation handlers to guarantee that B2B checkouts immediately lock `outstanding_balance` inside isolation transactions.
- [ ] Plan cron job frequency to review invoices daily and automatically update statuses from `sent` to `overdue` when `due_date < NOW()`.
