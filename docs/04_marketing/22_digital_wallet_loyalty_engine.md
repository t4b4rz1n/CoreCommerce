[⬅️ Back to Main Guide](../README.md)

# Module 22: Digital Wallet & Loyalty Engine

## 1. Module Overview & Objectives
The Digital Wallet & Loyalty Engine provides customers with an internal store credit balance (wallet) and a structured points-based loyalty program. It enables merchants to reward purchasing behavior, reduce churn, and incentivize repeat orders. The wallet acts as a first-class payment method integrated into the checkout flow, and the loyalty engine manages accrual and redemption of points with configurable rules, all isolated by `tenant_id`.

---

## 2. Functional Requirements

### Digital Wallet
- **Wallet Balance**: Every customer account automatically receives a wallet with a zero balance upon registration.
- **Wallet Credit Sources**:
  - Store credit issued by admins manually.
  - Refunds resolved as store credit (from Returns module).
  - Loyalty points redeemed as wallet credit.
  - Referral bonuses.
  - Gift card redemption.
- **Wallet Debit Sources**:
  - Used as a payment method at checkout (partial or full order value).
- **Expiring Credits**: Optionally set an expiry date on individual credit transactions (e.g., promotional credit expires in 30 days).
- **Wallet Transaction Ledger**: Every credit and debit is recorded as an immutable ledger entry with a running balance snapshot.
- **Admin Controls**:
  - Manually add or deduct wallet balance for a customer with an admin note.
  - View full transaction history per customer.
- **Withdrawal** (Optional): If enabled by tenant, customers can request withdrawal of wallet balance to a bank account.

### Loyalty Points Program
- **Points Accrual Rules**:
  - Earn X points per unit of currency spent (e.g., 1 point per 1,000 IRR).
  - Bonus points for specific product categories, brands, or promotional periods.
  - Birthday bonus: Automatic point grant on customer's birthday.
  - Review bonus: Points awarded when customer submits a verified product review.
  - Referral bonus: Points awarded to referrer when referred user completes first purchase.
- **Points Redemption**:
  - Redeem points for wallet credit (e.g., 100 points = 5,000 IRR credit).
  - Redeem points for discount codes.
  - Minimum threshold for redemption (e.g., must have at least 500 points to redeem).
- **Points Expiry**: Configurable expiry (e.g., points expire 12 months after issuance if not used).
- **Points Tiers (VIP Levels)**:
  - Define tier thresholds by cumulative lifetime points: Bronze, Silver, Gold, Platinum.
  - Each tier grants multiplier bonuses on future point accrual (e.g., Gold tier = 2x points).
  - Tier benefits: Free shipping, priority support, exclusive discounts.
  - Tier downgrade: Evaluate tier at end of each period; downgrade if spending thresholds not maintained.
- **Points Ledger**: Immutable record of every points transaction (earned, redeemed, expired, adjusted).

### Referral Program
- **Unique Referral Code**: Each customer has a shareable referral code/link.
- **Referral Tracking**: Track when a new user registers via a referral link.
- **Dual Rewards**: Both the referrer and the new user receive rewards upon the new user's first completed purchase.
- **Fraud Prevention**: Block self-referrals, same-device referrals, and referrals from the same IP address.

---

## 3. Database Schema (PostgreSQL)

```sql
-- Customer Wallets Table (one per user per tenant)
CREATE TABLE customer_wallets (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id UUID NOT NULL,
    user_id UUID NOT NULL, -- References users(id)
    balance DECIMAL(15, 4) DEFAULT 0.0000 NOT NULL,
    currency VARCHAR(10) DEFAULT 'IRR' NOT NULL,
    is_active BOOLEAN DEFAULT TRUE NOT NULL,
    created_at TIMESTAMP WITH TIME ZONE DEFAULT CURRENT_TIMESTAMP NOT NULL,
    updated_at TIMESTAMP WITH TIME ZONE DEFAULT CURRENT_TIMESTAMP NOT NULL,
    CONSTRAINT uq_wallet_user_tenant UNIQUE (user_id, tenant_id),
    CONSTRAINT chk_wallet_balance CHECK (balance >= 0)
);
CREATE INDEX idx_wallets_tenant ON customer_wallets(tenant_id);
CREATE INDEX idx_wallets_user ON customer_wallets(user_id);

-- Wallet Transactions Ledger (Immutable audit trail)
CREATE TABLE wallet_transactions (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id UUID NOT NULL,
    wallet_id UUID NOT NULL REFERENCES customer_wallets(id) ON DELETE RESTRICT,
    type VARCHAR(50) NOT NULL, -- credit, debit
    source VARCHAR(100) NOT NULL,
    -- admin_adjustment, refund, loyalty_redemption, gift_card, referral_bonus, order_payment
    amount DECIMAL(15, 4) NOT NULL,
    balance_after DECIMAL(15, 4) NOT NULL, -- Snapshot of balance after this transaction
    reference_id UUID NULL, -- Order ID, Return ID, or Gift Card ID
    description TEXT NULL,
    expires_at TIMESTAMP WITH TIME ZONE NULL, -- For expiring promotional credits
    created_by UUID NULL,  -- Admin user ID if manually adjusted
    created_at TIMESTAMP WITH TIME ZONE DEFAULT CURRENT_TIMESTAMP NOT NULL,
    CONSTRAINT chk_wallet_tx_amount CHECK (amount > 0)
);
CREATE INDEX idx_wallet_tx_wallet ON wallet_transactions(wallet_id);
CREATE INDEX idx_wallet_tx_tenant ON wallet_transactions(tenant_id);
CREATE INDEX idx_wallet_tx_source ON wallet_transactions(source);

-- Loyalty Points Configuration
CREATE TABLE loyalty_configs (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id UUID NOT NULL UNIQUE,
    points_per_currency_unit DECIMAL(10, 4) DEFAULT 1.0 NOT NULL, -- Points per 1 unit of currency
    currency_per_point_redemption DECIMAL(15, 4) DEFAULT 50.0 NOT NULL, -- Currency value of 1 redeemed point
    min_redemption_points INT DEFAULT 100 NOT NULL,
    points_expiry_months INT NULL, -- NULL = never expire
    is_active BOOLEAN DEFAULT TRUE NOT NULL,
    updated_at TIMESTAMP WITH TIME ZONE DEFAULT CURRENT_TIMESTAMP NOT NULL
);

-- Loyalty Points Tiers
CREATE TABLE loyalty_tiers (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id UUID NOT NULL,
    name VARCHAR(100) NOT NULL,          -- e.g., Bronze, Silver, Gold, Platinum
    min_lifetime_points INT NOT NULL,    -- Cumulative points threshold to reach this tier
    points_multiplier DECIMAL(4, 2) DEFAULT 1.00 NOT NULL, -- e.g., 2.00 = 2x points
    benefits JSONB DEFAULT '{}'::jsonb NOT NULL,            -- e.g., {free_shipping: true, discount_percent: 5}
    created_at TIMESTAMP WITH TIME ZONE DEFAULT CURRENT_TIMESTAMP NOT NULL,
    CONSTRAINT uq_tier_name_tenant UNIQUE (name, tenant_id)
);
CREATE INDEX idx_loyalty_tiers_tenant ON loyalty_tiers(tenant_id);

-- Customer Loyalty Points Ledger
CREATE TABLE loyalty_points_ledger (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id UUID NOT NULL,
    user_id UUID NOT NULL, -- References users(id)
    type VARCHAR(50) NOT NULL,
    -- earned_purchase, earned_review, earned_birthday, earned_referral, redeemed, expired, adjusted
    points INT NOT NULL, -- Positive for earned, negative for redeemed/expired
    balance_after INT NOT NULL,
    reference_id UUID NULL,   -- Order ID, review ID, etc.
    description TEXT NULL,
    expires_at TIMESTAMP WITH TIME ZONE NULL,
    created_at TIMESTAMP WITH TIME ZONE DEFAULT CURRENT_TIMESTAMP NOT NULL
);
CREATE INDEX idx_loyalty_ledger_user ON loyalty_points_ledger(user_id, tenant_id);
CREATE INDEX idx_loyalty_ledger_expires ON loyalty_points_ledger(expires_at) WHERE expires_at IS NOT NULL;

-- Customer Loyalty Summary (Cached totals to avoid full ledger scans)
CREATE TABLE customer_loyalty_summary (
    user_id UUID NOT NULL, -- References users(id)
    tenant_id UUID NOT NULL,
    current_points INT DEFAULT 0 NOT NULL,
    lifetime_points INT DEFAULT 0 NOT NULL,
    tier_id UUID NULL REFERENCES loyalty_tiers(id) ON DELETE SET NULL,
    updated_at TIMESTAMP WITH TIME ZONE DEFAULT CURRENT_TIMESTAMP NOT NULL,
    PRIMARY KEY (user_id, tenant_id),
    CONSTRAINT chk_current_points CHECK (current_points >= 0)
);

-- Referral Tracking
CREATE TABLE referrals (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id UUID NOT NULL,
    referrer_user_id UUID NOT NULL, -- References users(id)
    referred_user_id UUID NOT NULL, -- References users(id)
    referral_code VARCHAR(50) NOT NULL,
    status VARCHAR(50) DEFAULT 'pending' NOT NULL, -- pending, rewarded, fraud_blocked
    rewarded_at TIMESTAMP WITH TIME ZONE NULL,
    created_at TIMESTAMP WITH TIME ZONE DEFAULT CURRENT_TIMESTAMP NOT NULL,
    CONSTRAINT uq_referred_user_tenant UNIQUE (referred_user_id, tenant_id)
);
CREATE INDEX idx_referrals_referrer ON referrals(referrer_user_id);
CREATE INDEX idx_referrals_code ON referrals(referral_code);
```

---

## 4. API Specifications (REST)

| Method | Endpoint | Description | Auth Required |
|--------|----------|-------------|---------------|
| `GET`  | `/api/v1/wallet` | Get current wallet balance and summary | Yes (Customer) |
| `GET`  | `/api/v1/wallet/transactions` | List all wallet transaction history | Yes (Customer) |
| `GET`  | `/api/v1/loyalty` | Get points balance, tier, and next tier progress | Yes (Customer) |
| `GET`  | `/api/v1/loyalty/history` | List full points ledger history | Yes (Customer) |
| `POST` | `/api/v1/loyalty/redeem` | Redeem points for wallet credit | Yes (Customer) |
| `GET`  | `/api/v1/referral` | Get personal referral code and link | Yes (Customer) |
| `GET`  | `/api/v1/referral/stats` | View referral statistics (referred count, rewards earned) | Yes (Customer) |
| `POST` | `/api/v1/admin/wallet/adjust` | Manually credit or debit a customer wallet | Yes (Admin) |
| `GET`  | `/api/v1/admin/wallet/:user_id` | View a customer's wallet and transaction history | Yes (Admin) |
| `GET`  | `/api/v1/admin/loyalty/config` | Get loyalty program configuration | Yes (Admin) |
| `PUT`  | `/api/v1/admin/loyalty/config` | Update loyalty program settings | Yes (Admin) |
| `GET`  | `/api/v1/admin/loyalty/tiers` | List loyalty tiers | Yes (Admin) |
| `POST` | `/api/v1/admin/loyalty/tiers` | Create or update a loyalty tier | Yes (Admin) |

---

## 5. Technical Pre-requisites & Checklist

- [ ] Use PostgreSQL advisory locks or serializable transactions when debiting wallet balance to prevent race conditions during concurrent checkout (ensure `balance >= debit_amount` atomically).
- [ ] Implement an event listener for `order.completed` events to trigger the loyalty points accrual job asynchronously.
- [ ] Build a daily cron job to scan `loyalty_points_ledger` for entries where `expires_at <= NOW()` and `type = 'earned'` with remaining balance, then create matching `expired` entries.
- [ ] Build a monthly cron job to recalculate `customer_loyalty_summary.tier_id` by evaluating `lifetime_points` against `loyalty_tiers.min_lifetime_points` thresholds.
- [ ] Ensure wallet debit at checkout is atomic with order creation inside a single database transaction to prevent order creation without payment.
- [ ] Add referral fraud detection: reject referrals where `created_at` delta between referrer and referred registration is less than 60 seconds (bot prevention).
- [ ] Define referral code generation strategy (e.g., base62 encoding of user ID, 8 characters).
