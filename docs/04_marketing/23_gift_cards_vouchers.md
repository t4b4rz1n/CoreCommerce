[⬅️ Back to Main Guide](../README.md)

# Module 23: Gift Cards & Vouchers

## 1. Module Overview & Objectives
The Gift Cards & Vouchers module manages the issuance, distribution, and redemption of digital gift cards. Unlike discount codes (which are percentage or flat reductions), gift cards carry a real monetary balance that is drawn down upon each use. They can be sold as products, issued as compensation, or distributed in bulk for marketing campaigns, all isolated by `tenant_id`.

---

## 2. Functional Requirements

### Gift Card Issuance
- **Sold as Products**: Gift cards can be listed in the product catalog with fixed denominations (e.g., 100,000 IRR, 500,000 IRR) or custom amounts entered by the buyer.
- **Admin-Issued**: Admins can manually generate gift cards for specific customers (e.g., as compensation or marketing giveaways).
- **Bulk Generation**: Generate batches of gift cards for corporate gifting or promotional campaigns (CSV export of codes).
- **Unique Code Generation**: Each gift card has a cryptographically random, human-readable code (e.g., `GIFT-XXXX-XXXX-XXXX`).
- **Physical Printable Format**: Generate a printable PDF/card design with QR code and the gift card code for physical distribution.
- **Expiration Policy**: Optionally set an expiry date on individual gift cards.
- **Recipient Delivery**:
  - **Email Delivery**: Send gift card code to recipient's email with a personalized message.
  - **SMS Delivery**: Send code via SMS.
  - **Self-Printing**: Customer downloads a printable voucher after purchase.

### Gift Card Redemption
- **Checkout Integration**: Apply gift card code at checkout; deduct balance from order total.
- **Partial Redemption**: If gift card balance exceeds order total, remaining balance stays on the card for future use. If order exceeds card balance, the remainder is covered by another payment method.
- **Multiple Cards per Order**: Allow applying multiple gift cards to a single order.
- **Balance Inquiry**: Customers can check their gift card balance without logging in (via public endpoint).
- **Redemption History**: Full audit trail of all redemption transactions per card.

### Gift Card Management (Admin)
- **Status Lifecycle**: `active` → `partially_used` → `exhausted` → `expired` → `cancelled`.
- **Cancel/Void**: Admins can cancel a gift card (e.g., fraud prevention).
- **Recharge**: Admins can top up a gift card balance (e.g., customer service recovery).
- **Reporting**: Track total outstanding liability (sum of all active gift card balances), total issued value, and total redeemed value.

### Corporate Gift Card Campaigns
- **Campaign Grouping**: Group multiple gift cards under a named campaign for tracking.
- **Usage Restrictions**: Optionally restrict gift cards to specific product categories, brands, or minimum order values.
- **Single-Use vs. Reusable**: Configure whether a card can be used once or across multiple orders until balance is exhausted.

---

## 3. Database Schema (PostgreSQL)

```sql
-- Gift Card Campaigns (Grouping for bulk issuance)
CREATE TABLE gift_card_campaigns (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id UUID NOT NULL,
    name VARCHAR(255) NOT NULL,
    description TEXT NULL,
    restrictions JSONB DEFAULT '{}'::jsonb NOT NULL,
    -- e.g., {min_order_value: 50000, allowed_categories: ["uuid1", "uuid2"]}
    created_at TIMESTAMP WITH TIME ZONE DEFAULT CURRENT_TIMESTAMP NOT NULL,
    updated_at TIMESTAMP WITH TIME ZONE DEFAULT CURRENT_TIMESTAMP NOT NULL
);
CREATE INDEX idx_gift_campaigns_tenant ON gift_card_campaigns(tenant_id);

-- Gift Cards Table
CREATE TABLE gift_cards (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id UUID NOT NULL,
    campaign_id UUID NULL REFERENCES gift_card_campaigns(id) ON DELETE SET NULL,
    code VARCHAR(50) NOT NULL,                   -- e.g., GIFT-A3BX-9Q2K-7ZLM
    initial_balance DECIMAL(15, 4) NOT NULL,
    current_balance DECIMAL(15, 4) NOT NULL,
    currency VARCHAR(10) DEFAULT 'IRR' NOT NULL,
    status VARCHAR(50) DEFAULT 'active' NOT NULL,
    -- active, partially_used, exhausted, expired, cancelled
    issued_to_user_id UUID NULL,                 -- References users(id), NULL = unassigned
    issued_to_email VARCHAR(255) NULL,
    purchased_via_order_id UUID NULL,            -- References orders(id) if sold as product
    expires_at TIMESTAMP WITH TIME ZONE NULL,
    created_by UUID NULL,                        -- Admin user ID if manually issued
    created_at TIMESTAMP WITH TIME ZONE DEFAULT CURRENT_TIMESTAMP NOT NULL,
    updated_at TIMESTAMP WITH TIME ZONE DEFAULT CURRENT_TIMESTAMP NOT NULL,
    CONSTRAINT uq_gift_card_code_tenant UNIQUE (code, tenant_id),
    CONSTRAINT chk_gift_card_balance CHECK (current_balance >= 0),
    CONSTRAINT chk_initial_balance CHECK (initial_balance > 0)
);
CREATE INDEX idx_gift_cards_tenant ON gift_cards(tenant_id);
CREATE INDEX idx_gift_cards_code ON gift_cards(code);
CREATE INDEX idx_gift_cards_user ON gift_cards(issued_to_user_id) WHERE issued_to_user_id IS NOT NULL;
CREATE INDEX idx_gift_cards_campaign ON gift_cards(campaign_id) WHERE campaign_id IS NOT NULL;
CREATE INDEX idx_gift_cards_expires ON gift_cards(expires_at) WHERE expires_at IS NOT NULL;

-- Gift Card Redemption Transactions (Immutable ledger)
CREATE TABLE gift_card_transactions (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id UUID NOT NULL,
    gift_card_id UUID NOT NULL REFERENCES gift_cards(id) ON DELETE RESTRICT,
    order_id UUID NULL,        -- References orders(id)
    type VARCHAR(50) NOT NULL, -- redemption, recharge, admin_adjustment, refund_return
    amount DECIMAL(15, 4) NOT NULL,
    balance_after DECIMAL(15, 4) NOT NULL,
    performed_by UUID NULL,    -- Admin user ID for manual adjustments
    created_at TIMESTAMP WITH TIME ZONE DEFAULT CURRENT_TIMESTAMP NOT NULL,
    CONSTRAINT chk_gift_tx_amount CHECK (amount > 0)
);
CREATE INDEX idx_gift_card_tx_card ON gift_card_transactions(gift_card_id);
CREATE INDEX idx_gift_card_tx_order ON gift_card_transactions(order_id) WHERE order_id IS NOT NULL;

-- Order Gift Card Payments (Many-to-many: order can use multiple cards)
CREATE TABLE order_gift_card_payments (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    order_id UUID NOT NULL,         -- References orders(id)
    gift_card_id UUID NOT NULL REFERENCES gift_cards(id) ON DELETE RESTRICT,
    amount_used DECIMAL(15, 4) NOT NULL,
    PRIMARY KEY (order_id, gift_card_id)
);
```

---

## 4. API Specifications (REST)

| Method | Endpoint | Description | Auth Required |
|--------|----------|-------------|---------------|
| `GET`  | `/api/v1/gift-cards/balance` | Check gift card balance by code (public) | No |
| `POST` | `/api/v1/gift-cards/apply` | Validate and apply gift card code to active cart | Yes (Customer) |
| `GET`  | `/api/v1/gift-cards/mine` | List gift cards associated with my account | Yes (Customer) |
| `GET`  | `/api/v1/admin/gift-cards` | List all gift cards with filters | Yes (Admin) |
| `POST` | `/api/v1/admin/gift-cards` | Manually issue a single gift card | Yes (Admin) |
| `POST` | `/api/v1/admin/gift-cards/bulk` | Generate a batch of gift cards under a campaign | Yes (Admin) |
| `GET`  | `/api/v1/admin/gift-cards/:id` | Get details of a specific gift card | Yes (Admin) |
| `PUT`  | `/api/v1/admin/gift-cards/:id/recharge` | Top up a gift card balance | Yes (Admin) |
| `PUT`  | `/api/v1/admin/gift-cards/:id/cancel` | Cancel/void a gift card | Yes (Admin) |
| `POST` | `/api/v1/admin/gift-cards/:id/send` | Re-send gift card code via email or SMS | Yes (Admin) |
| `GET`  | `/api/v1/admin/gift-cards/campaigns` | List gift card campaigns | Yes (Admin) |
| `POST` | `/api/v1/admin/gift-cards/campaigns` | Create a new campaign | Yes (Admin) |
| `GET`  | `/api/v1/admin/gift-cards/reports/liability` | Report total outstanding gift card balance liability | Yes (Admin) |

---

## 5. Technical Pre-requisites & Checklist

- [ ] Design a code generation algorithm that produces unique, non-guessable codes (e.g., CSPRNG-based base32 codes formatted as `GIFT-XXXX-XXXX-XXXX`) and validate uniqueness before persistence.
- [ ] Implement atomic balance deduction: use `SELECT ... FOR UPDATE` on the `gift_cards` row before deducting balance to prevent concurrent over-redemption.
- [ ] Auto-update `gift_cards.status` via a database trigger or application logic: set to `partially_used` when `current_balance < initial_balance`, `exhausted` when `current_balance = 0`.
- [ ] Build a cron job to sweep `gift_cards` where `expires_at <= NOW()` and `status = 'active'` or `'partially_used'`, transitioning them to `expired`.
- [ ] Integrate with Notification module to send gift card delivery emails/SMS with code, balance, expiry, and a styled HTML template.
- [ ] Design a PDF/printable gift card template (using a library like Puppeteer or WeasyPrint) for physical card generation.
- [ ] Expose gift card as a purchasable product variant in the Product Catalog (Module 02) using a dedicated product type `gift_card`, triggering gift card generation on order fulfillment.
