[⬅️ Back to Main Guide](../README.md)

# Module 28: Marketplace & Multi-Vendor Platform

## 1. Module Overview & Objectives
The Marketplace & Multi-Vendor Platform transforms the commerce engine into a multi-seller marketplace, allowing independent vendors to list and sell their products on the platform while the platform operator earns a commission. It manages the complete vendor lifecycle: onboarding, product listing approval, vendor-specific inventory, commission calculation, automatic payout splits, and a dedicated vendor dashboard, all isolated by `tenant_id`.

---

## 2. Functional Requirements

### Vendor Onboarding & Verification
- **Self-Registration**: Vendors apply to join the marketplace through a structured registration form:
  - Business name, legal registration number, tax ID.
  - Bank account details (for payouts).
  - Store description, logo, and banner image.
  - Accepting marketplace terms & conditions.
- **Document Verification**: Admins review uploaded legal documents (business license, national ID) before activating a vendor account.
- **Vendor Statuses**: `pending_review` → `approved` → `active` | `suspended` | `rejected`.
- **Vendor Profile (Storefront)**: Each vendor gets a public-facing storefront page:
  - Vendor name, logo, description, rating summary.
  - All active products listed by this vendor.
  - Customer reviews and ratings specific to this vendor.
- **Vendor Rating & Reviews**: Customers rate and review vendors separately from products (e.g., "How was your experience with this seller?").

### Product Listing & Approval
- **Vendor Product Upload**: Vendors create product listings from their dashboard (using the same Product Catalog module fields).
- **Approval Workflow**: New product listings by vendors enter an `under_review` status. Platform admins approve or reject with reasons before products go live.
- **Listing on Shared Catalog**: Approved vendor products are listed alongside platform-owned products in the shared catalog, with a "Sold by [Vendor Name]" badge.
- **Multiple Vendors per SKU**: Support multiple vendors selling the same product (identified by the same barcode/EAN). The platform shows a "Buy from" comparison box with each vendor's price and shipping estimate, similar to Amazon's offer listing.
- **Vendor-Specific Inventory**: Each vendor manages their own stock levels for their listings, separate from platform inventory.

### Commission & Pricing
- **Commission Structure**:
  - Global default commission rate (e.g., 15% of sale price).
  - Per-category commission overrides (e.g., electronics: 10%, fashion: 20%).
  - Per-vendor negotiated rates (override for specific vendors).
  - Flat fee option in addition to percentage commission.
- **Vendor Price Control**: Vendors set their own selling prices. The platform can optionally enforce minimum price floors.
- **Commission Calculation**: At order placement, calculate the commission amount on each line item and store it immutably as a `vendor_earnings_amount` and `platform_commission_amount`.

### Order Routing & Fulfillment
- **Split Orders**: When a customer's cart contains products from multiple vendors, the platform splits the order into per-vendor sub-orders.
- **Order Routing**: Each vendor receives their sub-order in their dashboard for fulfillment.
- **Vendor Fulfillment Actions**: Vendors confirm orders, update tracking numbers, and mark shipments dispatched.
- **Platform-Fulfilled Option**: Optionally, the platform operates a consignment/FBP (Fulfilled by Platform) model where the platform handles warehousing and shipping for enrolled vendors.

### Payout & Financial Settlement
- **Payout Cycle**: Configurable payout frequency: daily, weekly, bi-monthly, monthly.
- **Settlement Calculation**: For each payout cycle, aggregate all completed orders attributed to the vendor, subtract commission, subtract any refund charges (if returns were processed), and calculate `net_payout_amount`.
- **Payout Hold Period**: Optionally hold vendor funds for N days after order delivery (anti-fraud buffer before releasing payout).
- **Payout Methods**:
  - Bank transfer (Shaba/IBAN based in Iran).
  - Wallet credit.
- **Payout Reports**: Vendors receive itemized payout statements listing all included orders, commission amounts, and deductions.
- **Dispute Resolution**: Vendors can raise disputes on commission calculations for admin review.

### Vendor Dashboard
- **Overview Metrics**: Total sales, pending orders, completed orders, unpaid earnings, next payout date.
- **Product Management**: Create, edit, and manage their product listings and inventory.
- **Order Management**: View and process their assigned sub-orders.
- **Financial Reports**: Sales history, commission breakdown, payout history.
- **Review Management**: View and respond to customer reviews received.
- **Settings**: Update bank account, store profile, notification preferences.

---

## 3. Database Schema (PostgreSQL)

```sql
-- Vendors Table
CREATE TABLE vendors (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id UUID NOT NULL,
    user_id UUID NOT NULL,              -- References users(id) - primary owner account
    business_name VARCHAR(255) NOT NULL,
    slug VARCHAR(255) NOT NULL,         -- URL-friendly store slug, e.g., 'best-electronics'
    registration_number VARCHAR(100) NULL,
    tax_id VARCHAR(100) NULL,
    description TEXT NULL,
    logo_asset_id UUID NULL,            -- References media_assets(id)
    banner_asset_id UUID NULL,
    status VARCHAR(50) DEFAULT 'pending_review' NOT NULL,
    -- pending_review, approved, active, suspended, rejected
    rejection_reason TEXT NULL,
    bank_account_iban VARCHAR(50) NULL,
    bank_account_name VARCHAR(255) NULL,
    rating_average DECIMAL(3, 2) DEFAULT 0.00 NOT NULL,
    rating_count INT DEFAULT 0 NOT NULL,
    total_sales_count INT DEFAULT 0 NOT NULL,
    created_at TIMESTAMP WITH TIME ZONE DEFAULT CURRENT_TIMESTAMP NOT NULL,
    updated_at TIMESTAMP WITH TIME ZONE DEFAULT CURRENT_TIMESTAMP NOT NULL,
    CONSTRAINT uq_vendor_slug_tenant UNIQUE (slug, tenant_id),
    CONSTRAINT uq_vendor_user_tenant UNIQUE (user_id, tenant_id)
);
CREATE INDEX idx_vendors_tenant ON vendors(tenant_id);
CREATE INDEX idx_vendors_status ON vendors(status);

-- Vendor Staff (Additional users with access to vendor dashboard)
CREATE TABLE vendor_staff (
    vendor_id UUID NOT NULL REFERENCES vendors(id) ON DELETE CASCADE,
    user_id UUID NOT NULL,  -- References users(id)
    role VARCHAR(50) DEFAULT 'staff' NOT NULL, -- owner, manager, staff
    PRIMARY KEY (vendor_id, user_id)
);

-- Commission Rules
CREATE TABLE commission_rules (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id UUID NOT NULL,
    rule_type VARCHAR(50) NOT NULL, -- global, category, vendor
    vendor_id UUID NULL REFERENCES vendors(id) ON DELETE CASCADE,
    category_id UUID NULL,          -- References categories(id)
    commission_percent DECIMAL(5, 2) NOT NULL,
    flat_fee DECIMAL(15, 4) DEFAULT 0.0000 NOT NULL,
    is_active BOOLEAN DEFAULT TRUE NOT NULL,
    created_at TIMESTAMP WITH TIME ZONE DEFAULT CURRENT_TIMESTAMP NOT NULL
);
CREATE INDEX idx_commission_rules_tenant ON commission_rules(tenant_id);
CREATE INDEX idx_commission_rules_vendor ON commission_rules(vendor_id);

-- Vendor Products (Associates products with vendors, including their price and stock)
CREATE TABLE vendor_product_listings (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id UUID NOT NULL,
    vendor_id UUID NOT NULL REFERENCES vendors(id) ON DELETE CASCADE,
    variant_id UUID NOT NULL,           -- References product_variants(id)
    vendor_price DECIMAL(15, 4) NOT NULL,
    vendor_compare_at_price DECIMAL(15, 4) NULL,
    vendor_sku VARCHAR(255) NULL,       -- Vendor's own internal SKU
    stock_quantity INT DEFAULT 0 NOT NULL,
    status VARCHAR(50) DEFAULT 'under_review' NOT NULL,
    -- under_review, active, rejected, paused
    rejection_reason TEXT NULL,
    is_vendor_fulfilled BOOLEAN DEFAULT TRUE NOT NULL, -- FALSE = fulfilled by platform (FBP)
    created_at TIMESTAMP WITH TIME ZONE DEFAULT CURRENT_TIMESTAMP NOT NULL,
    updated_at TIMESTAMP WITH TIME ZONE DEFAULT CURRENT_TIMESTAMP NOT NULL,
    CONSTRAINT uq_vendor_variant UNIQUE (vendor_id, variant_id)
);
CREATE INDEX idx_vendor_listings_vendor ON vendor_product_listings(vendor_id);
CREATE INDEX idx_vendor_listings_variant ON vendor_product_listings(variant_id);
CREATE INDEX idx_vendor_listings_status ON vendor_product_listings(status);

-- Sub-Orders (Per-vendor partition of a customer order)
CREATE TABLE vendor_sub_orders (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id UUID NOT NULL,
    parent_order_id UUID NOT NULL,  -- References orders(id)
    vendor_id UUID NOT NULL REFERENCES vendors(id) ON DELETE RESTRICT,
    status VARCHAR(50) DEFAULT 'pending' NOT NULL,
    -- pending, confirmed, processing, shipped, delivered, cancelled
    tracking_number VARCHAR(255) NULL,
    carrier_name VARCHAR(100) NULL,
    shipped_at TIMESTAMP WITH TIME ZONE NULL,
    delivered_at TIMESTAMP WITH TIME ZONE NULL,
    created_at TIMESTAMP WITH TIME ZONE DEFAULT CURRENT_TIMESTAMP NOT NULL,
    updated_at TIMESTAMP WITH TIME ZONE DEFAULT CURRENT_TIMESTAMP NOT NULL
);
CREATE INDEX idx_sub_orders_parent ON vendor_sub_orders(parent_order_id);
CREATE INDEX idx_sub_orders_vendor ON vendor_sub_orders(vendor_id);

-- Order Item Financials (Immutable commission snapshot per order item)
CREATE TABLE order_item_financials (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id UUID NOT NULL,
    order_item_id UUID NOT NULL UNIQUE, -- References order_items(id)
    vendor_id UUID NOT NULL REFERENCES vendors(id) ON DELETE RESTRICT,
    sub_order_id UUID NOT NULL REFERENCES vendor_sub_orders(id),
    gross_amount DECIMAL(15, 4) NOT NULL,
    commission_percent DECIMAL(5, 2) NOT NULL,
    commission_flat_fee DECIMAL(15, 4) DEFAULT 0 NOT NULL,
    commission_amount DECIMAL(15, 4) NOT NULL,
    vendor_earnings_amount DECIMAL(15, 4) NOT NULL,
    payout_id UUID NULL, -- References vendor_payouts(id) when settled
    created_at TIMESTAMP WITH TIME ZONE DEFAULT CURRENT_TIMESTAMP NOT NULL
);
CREATE INDEX idx_item_financials_vendor ON order_item_financials(vendor_id);
CREATE INDEX idx_item_financials_payout ON order_item_financials(payout_id);

-- Vendor Payouts
CREATE TABLE vendor_payouts (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id UUID NOT NULL,
    vendor_id UUID NOT NULL REFERENCES vendors(id) ON DELETE RESTRICT,
    payout_reference VARCHAR(100) NOT NULL,  -- e.g., PAYOUT-2026-06-00123
    period_start DATE NOT NULL,
    period_end DATE NOT NULL,
    gross_earnings DECIMAL(15, 4) NOT NULL,
    total_commission DECIMAL(15, 4) NOT NULL,
    total_refund_deductions DECIMAL(15, 4) DEFAULT 0 NOT NULL,
    net_payout_amount DECIMAL(15, 4) NOT NULL,
    status VARCHAR(50) DEFAULT 'pending' NOT NULL, -- pending, processing, paid, failed
    bank_transfer_reference VARCHAR(255) NULL,
    paid_at TIMESTAMP WITH TIME ZONE NULL,
    created_at TIMESTAMP WITH TIME ZONE DEFAULT CURRENT_TIMESTAMP NOT NULL,
    CONSTRAINT uq_payout_reference_tenant UNIQUE (payout_reference, tenant_id)
);
CREATE INDEX idx_vendor_payouts_vendor ON vendor_payouts(vendor_id);
CREATE INDEX idx_vendor_payouts_status ON vendor_payouts(status);

-- Vendor Reviews
CREATE TABLE vendor_reviews (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id UUID NOT NULL,
    vendor_id UUID NOT NULL REFERENCES vendors(id) ON DELETE CASCADE,
    order_id UUID NOT NULL,     -- References orders(id)
    customer_id UUID NOT NULL,  -- References users(id)
    rating SMALLINT NOT NULL,   -- 1 to 5
    comment TEXT NULL,
    vendor_reply TEXT NULL,
    vendor_replied_at TIMESTAMP WITH TIME ZONE NULL,
    is_verified BOOLEAN DEFAULT TRUE NOT NULL, -- True because linked to a real order
    created_at TIMESTAMP WITH TIME ZONE DEFAULT CURRENT_TIMESTAMP NOT NULL,
    CONSTRAINT chk_vendor_rating CHECK (rating BETWEEN 1 AND 5),
    CONSTRAINT uq_vendor_review_order UNIQUE (vendor_id, order_id)
);
CREATE INDEX idx_vendor_reviews_vendor ON vendor_reviews(vendor_id);
```

---

## 4. API Specifications (REST)

| Method | Endpoint | Description | Auth Required |
|--------|----------|-------------|---------------|
| `POST` | `/api/v1/marketplace/vendors/register` | Submit vendor registration application | Yes (User) |
| `GET`  | `/api/v1/marketplace/vendors/:slug` | Get public vendor storefront profile | No |
| `GET`  | `/api/v1/marketplace/vendors/:slug/products` | List all active products from a vendor | No |
| `GET`  | `/api/v1/marketplace/vendors/:slug/reviews` | List reviews for a vendor | No |
| `POST` | `/api/v1/marketplace/vendors/:vendor_id/reviews` | Submit a review for a vendor (linked to order) | Yes (Customer) |
| `GET`  | `/api/v1/vendor/dashboard` | Get vendor overview metrics | Yes (Vendor) |
| `GET`  | `/api/v1/vendor/listings` | List vendor's own product listings | Yes (Vendor) |
| `POST` | `/api/v1/vendor/listings` | Create a new product listing | Yes (Vendor) |
| `PUT`  | `/api/v1/vendor/listings/:id` | Update listing price or inventory | Yes (Vendor) |
| `GET`  | `/api/v1/vendor/orders` | List vendor's sub-orders | Yes (Vendor) |
| `PUT`  | `/api/v1/vendor/orders/:id/ship` | Update sub-order with tracking information | Yes (Vendor) |
| `GET`  | `/api/v1/vendor/payouts` | List payout history | Yes (Vendor) |
| `GET`  | `/api/v1/vendor/payouts/:id` | Get itemized payout statement | Yes (Vendor) |
| `GET`  | `/api/v1/admin/vendors` | List all vendors with filters and status | Yes (Admin) |
| `PUT`  | `/api/v1/admin/vendors/:id/approve` | Approve a vendor registration | Yes (Admin) |
| `PUT`  | `/api/v1/admin/vendors/:id/reject` | Reject vendor registration with reason | Yes (Admin) |
| `PUT`  | `/api/v1/admin/vendors/:id/suspend` | Suspend an active vendor | Yes (Admin) |
| `GET`  | `/api/v1/admin/listings/pending` | List vendor product listings pending review | Yes (Admin) |
| `PUT`  | `/api/v1/admin/listings/:id/approve` | Approve a vendor product listing | Yes (Admin) |
| `PUT`  | `/api/v1/admin/listings/:id/reject` | Reject a vendor listing with reason | Yes (Admin) |
| `GET`  | `/api/v1/admin/commission-rules` | List commission rules | Yes (Admin) |
| `POST` | `/api/v1/admin/commission-rules` | Create or update a commission rule | Yes (Admin) |
| `POST` | `/api/v1/admin/payouts/generate` | Trigger payout generation for a period | Yes (Admin) |
| `PUT`  | `/api/v1/admin/payouts/:id/mark-paid` | Record bank transfer completion | Yes (Admin) |

---

## 5. Technical Pre-requisites & Checklist

- [ ] Design authorization layer so that vendor dashboard endpoints validate that the authenticated user is a `vendor_staff` member of the requesting vendor (check `vendor_staff` table), preventing cross-vendor data access.
- [ ] Implement commission calculation as a pure function: `(order_item, applicable_commission_rule) → { commission_amount, vendor_earnings }`. Commission rules are resolved in priority order: vendor-specific > category-specific > global default.
- [ ] Design cart splitting logic: when checkout is initiated, group cart items by `vendor_id` from their `vendor_product_listings`, create one `vendor_sub_order` per vendor, all linked to the same parent `orders` record.
- [ ] Implement payout generation as an idempotent batch job: for a given vendor + date range, find all `order_item_financials` where `payout_id IS NULL` and status is settled, calculate net payout, create a `vendor_payouts` record, and update `order_item_financials.payout_id`.
- [ ] Define the "payout hold period" logic: an order item is eligible for payout only after `order.delivered_at + hold_days`. Store `hold_release_date` on `order_item_financials` for efficient querying.
- [ ] Plan the vendor storefront routing: either dedicate a subdomain per vendor (e.g., `vendor-slug.marketplace.com`) or use a path-based route (e.g., `marketplace.com/vendors/vendor-slug`). Resolve vendor context via slug lookup from `vendors.slug`.
- [ ] Vendor rating re-calculation: after each new review is submitted, recompute `vendors.rating_average` and `rating_count` using an event-driven job to avoid blocking the review submission response.
- [ ] Define IBAN validation library for Iranian bank accounts (e.g., validate 26-character IR IBAN format using ISO 7064 MOD-97-10 algorithm) before storing vendor payout bank details.
