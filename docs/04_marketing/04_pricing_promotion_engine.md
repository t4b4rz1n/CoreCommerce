[⬅️ Back to Main Guide](../README.md)

# Module 4: Pricing & Promotion Engine

## 1. Module Overview & Objectives
The Pricing & Promotion Engine dynamically computes final selling prices based on customer profiles, pricing books, discount rules, active loyalty tiers, and coupons. It operates as a high-performance calculation engine triggered during catalog rendering and cart evaluations, ensuring accurate B2C/B2B price calculation with full multi-tenant isolation.

---

## 2. Functional Requirements

### Price Management & Price Lists
- **Multiple Price Lists**: Support separate price lists (e.g., Retail (B2C), Wholesale (B2B), Regional, Corporate, or Special Campaigns).
- **Tiered Pricing (Volume Discount)**: Set price breaks based on quantity ordered (e.g., 1-9 items = $10, 10+ items = $8).
- **Accounting Sync**: The database tables of local price list items serve as a high-speed read cache. The system of record for all variant prices is the accounting database.

### Dynamic Pricing Rules
- **Rule Engine**: Apply automatic pricing overrides based on conditions:
  - Customer Group: Custom pricing per customer segment.
  - Time-based: Automatic price changes for scheduled events (night-time sales, weekend deals).
  - Location-based: Varying price lists per region or shipping destination.

### Promotion Engine
- **Percentage Discounts**: Slash X% off products or cart total.
- **Fixed Amount Discounts**: Deduct fixed sum (e.g., $15 off cart).
- **Buy X Get Y (BXGY) - Product & Brand Level**: Buy X items, get Y items free/discounted. Supports restricting rules to individual products, categories, or entire brands (e.g., "Buy 3 items of White Rose brand, get 1 free").
- **Free Cart Gift Product**: Award a free product/variant as a gift (at $0 price) when the cart reaches or exceeds a specific financial amount.
- **Free Shipping**: Waive delivery costs based on cart value.
- **Bundle Discounts**: Apply discounts when specified combinations are added to cart.
- **Flash Sales**: High-priority, short-lived price drops.

### Coupon Management
- **Coupon Codes**: Codes matching specific formats (e.g., `SUMMER20`).
- **Usage Restrictions**:
  - Global usage limits (e.g., first 500 users).
  - User-specific limits (e.g., 1 per customer).
  - Cart conditions: Minimum order amount, exclusion of certain categories.
  - Maximum discount limits for percentage-based coupons (e.g., 10% off up to $50 max).

### Loyalty & Reward System
- **Reward Points**: Earn points based on purchase amounts (e.g., 1 point per $1 spent).
- **Cashback / Wallet Credit**: Exchange loyalty points directly for virtual currency (wallet credit).
- **Loyalty Tiers**: Customer progression (Bronze, Silver, Gold, Platinum) granting base multipliers or automated discounts.
- **Rose Card B2C Credit**: Integration of a digital/physical pre-paid credit card (Rose Card) allowing B2C shoppers to store credits, check balance, pay for orders, and top up via online payments.

---

## 3. Database Schema (PostgreSQL)

```sql
-- Price Lists Table
CREATE TABLE price_lists (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id UUID NOT NULL,
    name VARCHAR(255) NOT NULL,
    code VARCHAR(100) NOT NULL, -- e.g., 'WHOLESALE_USD'
    currency VARCHAR(10) DEFAULT 'USD' NOT NULL,
    status VARCHAR(50) DEFAULT 'active' NOT NULL,
    created_at TIMESTAMP WITH TIME ZONE DEFAULT CURRENT_TIMESTAMP NOT NULL,
    updated_at TIMESTAMP WITH TIME ZONE DEFAULT CURRENT_TIMESTAMP NOT NULL,
    CONSTRAINT uq_price_lists_code UNIQUE (tenant_id, code)
);
CREATE INDEX idx_price_lists_tenant ON price_lists(tenant_id);

-- Price List Items Table (Pricing overrides per variant)
CREATE TABLE price_list_items (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    price_list_id UUID NOT NULL REFERENCES price_lists(id) ON DELETE CASCADE,
    variant_id UUID NOT NULL, -- References product_variants(id)
    price DECIMAL(15, 4) NOT NULL,
    compare_at_price DECIMAL(15, 4) NULL,
    min_quantity INT DEFAULT 1 NOT NULL, -- Volume tiered pricing support
    created_at TIMESTAMP WITH TIME ZONE DEFAULT CURRENT_TIMESTAMP NOT NULL,
    updated_at TIMESTAMP WITH TIME ZONE DEFAULT CURRENT_TIMESTAMP NOT NULL,
    CONSTRAINT uq_price_list_item UNIQUE (price_list_id, variant_id, min_quantity)
);

-- Promotions Table
CREATE TABLE promotions (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id UUID NOT NULL,
    name VARCHAR(255) NOT NULL,
    description TEXT,
    type VARCHAR(50) NOT NULL, -- 'percentage', 'fixed_amount', 'buy_x_get_y', 'free_shipping', 'bundle'
    value DECIMAL(15, 4) NOT NULL, -- percentage value (e.g., 15.00) or fixed amount (e.g., 100.00)
    priority INT DEFAULT 0 NOT NULL, -- Evaluation priority order
    is_active BOOLEAN DEFAULT TRUE NOT NULL,
    start_at TIMESTAMP WITH TIME ZONE NULL,
    end_at TIMESTAMP WITH TIME ZONE NULL,
    conditions_schema JSONB DEFAULT '{}'::jsonb NOT NULL, -- Criteria (e.g. category_ids, user_segments)
    rules_schema JSONB DEFAULT '{}'::jsonb NOT NULL, -- Action behavior (e.g. buy 3 get 1 free config)
    created_at TIMESTAMP WITH TIME ZONE DEFAULT CURRENT_TIMESTAMP NOT NULL,
    updated_at TIMESTAMP WITH TIME ZONE DEFAULT CURRENT_TIMESTAMP NOT NULL
);
CREATE INDEX idx_promotions_tenant_active ON promotions(tenant_id, is_active);
CREATE INDEX idx_promotions_conditions ON promotions USING gin (conditions_schema);

-- Coupons Table
CREATE TABLE coupons (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id UUID NOT NULL,
    promotion_id UUID NOT NULL REFERENCES promotions(id) ON DELETE CASCADE,
    code VARCHAR(100) NOT NULL,
    usage_limit INT NULL, -- Max global redemptions
    usage_count INT DEFAULT 0 NOT NULL,
    user_limit INT DEFAULT 1 NOT NULL, -- Max redemptions per user
    min_cart_value DECIMAL(15, 4) DEFAULT 0.0000 NOT NULL,
    max_discount_amount DECIMAL(15, 4) NULL, -- Caps percentage discounts
    expires_at TIMESTAMP WITH TIME ZONE NULL,
    created_at TIMESTAMP WITH TIME ZONE DEFAULT CURRENT_TIMESTAMP NOT NULL,
    CONSTRAINT uq_coupons_code_tenant UNIQUE (code, tenant_id)
);
CREATE INDEX idx_coupons_tenant ON coupons(tenant_id);

-- Coupon Usage tracking
CREATE TABLE coupon_usages (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    coupon_id UUID NOT NULL REFERENCES coupons(id) ON DELETE CASCADE,
    user_id UUID NOT NULL, -- References users(id)
    order_id UUID NOT NULL, -- References orders(id)
    discount_applied DECIMAL(15, 4) NOT NULL,
    created_at TIMESTAMP WITH TIME ZONE DEFAULT CURRENT_TIMESTAMP NOT NULL
);
CREATE INDEX idx_coupon_usages_user ON coupon_usages(user_id);

-- Loyalty Tiers Table
CREATE TABLE loyalty_tiers (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id UUID NOT NULL,
    name VARCHAR(100) NOT NULL,
    points_required INT NOT NULL, -- threshold to join tier
    point_multiplier DECIMAL(5, 2) DEFAULT 1.00 NOT NULL, -- e.g. 1.2x points earned
    base_discount_percent DECIMAL(5, 2) DEFAULT 0.00 NOT NULL,
    created_at TIMESTAMP WITH TIME ZONE DEFAULT CURRENT_TIMESTAMP NOT NULL
);

-- Loyalty Accounts Table
CREATE TABLE loyalty_accounts (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id UUID NOT NULL,
    user_id UUID NOT NULL UNIQUE,
    current_points INT DEFAULT 0 NOT NULL,
    total_earned_points INT DEFAULT 0 NOT NULL,
    tier_id UUID NULL REFERENCES loyalty_tiers(id) ON DELETE SET NULL,
    updated_at TIMESTAMP WITH TIME ZONE DEFAULT CURRENT_TIMESTAMP NOT NULL
);

-- Loyalty Transaction Logs
CREATE TABLE loyalty_transactions (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    loyalty_account_id UUID NOT NULL REFERENCES loyalty_accounts(id) ON DELETE CASCADE,
    points_changed INT NOT NULL, -- positive for earn, negative for burn/expiry
    type VARCHAR(50) NOT NULL, -- 'earn', 'burn', 'expiry', 'adjustment'
    reference_type VARCHAR(100), -- 'order', 'manual'
    reference_id UUID,
    description TEXT,
    created_at TIMESTAMP WITH TIME ZONE DEFAULT CURRENT_TIMESTAMP NOT NULL
);
```

---

## 4. API Specifications (REST)

| Method | Endpoint | Description | Auth Required |
|--------|----------|-------------|---------------|
| `POST` | `/api/v1/promotions/apply-coupon` | Validate coupon and attach to cart | Yes |
| `POST` | `/api/v1/admin/price-lists` | Create a pricing sheet | Yes |
| `POST` | `/api/v1/admin/price-lists/items` | Define pricing points for products in lists | Yes |
| `POST` | `/api/v1/admin/promotions` | Define dynamic catalog rules or checkout cart rules | Yes |
| `GET`  | `/api/v1/loyalty/profile` | Retrieve customer point balances and tier status | Yes |

---

## 5. Technical Pre-requisites & Checklist

- [ ] Create a specialized utility calculator class that takes a product catalog item and applies cascading adjustments (Base price -> Price lists overrides -> Promotion discounts -> Tier discounts -> Final price).
- [ ] Determine criteria language or rule-parsing library for evaluations (e.g. json-rules-engine or customized SQL builder).
- [ ] Define Redis caching schemas for fast evaluation of active rules to avoid heavy SQL reads on product views.
