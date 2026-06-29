[⬅️ Back to Main Guide](../README.md)

# Module 27: Subscription & Recurring Commerce

## 1. Module Overview & Objectives
The Subscription & Recurring Commerce module enables merchants to sell products and services on a recurring billing schedule. It handles the complete subscription lifecycle: plan creation, customer enrollment, automated billing cycles, payment retries on failure, subscription modifications (pause, upgrade, downgrade, cancel), and prorated billing adjustments, all isolated by `tenant_id`.

---

## 2. Functional Requirements

### Subscription Plans
- **Plan Definition**: Merchants create subscription plans with configurable attributes:
  - Billing interval: `daily`, `weekly`, `monthly`, `quarterly`, `semi_annual`, `annual`.
  - Billing amount: Fixed price per cycle.
  - Trial period: Optionally offer a free trial period (e.g., 14 days free).
  - Setup fee: One-time charge upon subscription creation.
  - Max billing cycles: Optionally auto-cancel after N cycles (e.g., 12-month subscription auto-expires).
- **Plan Linking to Products**: Link a subscription plan to one or more product variants. When a customer adds a subscription-linked product to the cart and checks out, a subscription is created automatically.
- **Multiple Plans per Product**: Allow offering the same product with different billing frequencies (e.g., monthly at 150,000 IRR/month vs. annual at 1,500,000 IRR/year).

### Customer Subscriptions
- **Subscription Creation**: Upon checkout of a subscription product, create a subscription record and schedule the first renewal cycle.
- **Subscription Statuses**:
  - `trialing`: Free trial period in progress.
  - `active`: Billing is current and successful.
  - `past_due`: Last billing attempt failed; in payment retry window.
  - `paused`: Customer-requested pause; billing suspended temporarily.
  - `cancelled`: Subscription has been terminated; no further billing.
  - `expired`: Max billing cycles reached; subscription ended naturally.
- **Billing Cycle Anchoring**: The billing date is anchored to the subscription start date (e.g., if started on the 15th, every renewal bills on the 15th of each subsequent month).
- **Prorated Billing**: When a customer upgrades/downgrades mid-cycle, calculate and charge/credit the prorated difference for the remaining days of the current cycle.

### Automated Billing
- **Recurring Charge Job**: A scheduled job runs daily to find subscriptions with `next_billing_date <= TODAY` and initiates a payment charge using the customer's saved payment method.
- **Payment Method Storage**: Subscriptions require a saved payment token (card token from payment gateway or wallet balance) to enable automatic recurring charges.
- **Failed Payment Handling (Dunning)**:
  - Immediately retry after 24 hours.
  - Retry again after 72 hours.
  - Send `past_due` notification to customer requesting payment update.
  - If unpaid after a configurable dunning period (e.g., 7 days), automatically cancel the subscription.
- **Dunning Notifications**: Send email/SMS reminders at each retry stage: `payment_failed`, `subscription_past_due`, `subscription_cancellation_warning`, `subscription_cancelled`.

### Customer Self-Service Portal
- **View Active Subscriptions**: Customers see a dashboard of all their subscriptions with status, next billing date, and billing amount.
- **Pause Subscription**: Allow customers to pause billing for a configurable number of cycles (e.g., 1–3 months). Billing resumes automatically after the pause period.
- **Cancel Subscription**: Customers can cancel, with an optional cancellation flow collecting feedback. Cancellation takes effect at end of current billing cycle (no immediate refund by default).
- **Update Payment Method**: Customer can update the saved payment token used for a subscription.
- **Change Plan (Upgrade/Downgrade)**: Customer can switch to a different billing frequency with proration applied.
- **Billing History**: View all past subscription invoices and download them as PDFs.

### Subscription Analytics
- **MRR (Monthly Recurring Revenue)**: Calculate total active subscription revenue normalized to monthly value.
- **ARR (Annual Recurring Revenue)**: MRR × 12.
- **Churn Rate**: Percentage of subscriptions cancelled in a given month.
- **New Subscriptions vs. Cancellations**: Track growth and attrition over time.
- **Average Subscription Lifetime Value**: Average total revenue generated per subscription before cancellation.

---

## 3. Database Schema (PostgreSQL)

```sql
-- Subscription Plans
CREATE TABLE subscription_plans (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id UUID NOT NULL,
    name VARCHAR(255) NOT NULL,
    description TEXT NULL,
    interval VARCHAR(20) NOT NULL, -- daily, weekly, monthly, quarterly, semi_annual, annual
    interval_count INT DEFAULT 1 NOT NULL, -- e.g., 2 = every 2 months
    price DECIMAL(15, 4) NOT NULL,
    currency VARCHAR(10) DEFAULT 'IRR' NOT NULL,
    trial_period_days INT DEFAULT 0 NOT NULL,
    setup_fee DECIMAL(15, 4) DEFAULT 0.0000 NOT NULL,
    max_billing_cycles INT NULL,       -- NULL = indefinite
    is_active BOOLEAN DEFAULT TRUE NOT NULL,
    created_at TIMESTAMP WITH TIME ZONE DEFAULT CURRENT_TIMESTAMP NOT NULL,
    updated_at TIMESTAMP WITH TIME ZONE DEFAULT CURRENT_TIMESTAMP NOT NULL
);
CREATE INDEX idx_subscription_plans_tenant ON subscription_plans(tenant_id);

-- Plan-Product Variant Linking
CREATE TABLE subscription_plan_variants (
    plan_id UUID NOT NULL REFERENCES subscription_plans(id) ON DELETE CASCADE,
    variant_id UUID NOT NULL, -- References product_variants(id)
    PRIMARY KEY (plan_id, variant_id)
);

-- Customer Subscriptions
CREATE TABLE subscriptions (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id UUID NOT NULL,
    plan_id UUID NOT NULL REFERENCES subscription_plans(id) ON DELETE RESTRICT,
    customer_id UUID NOT NULL,  -- References users(id)
    order_id UUID NULL,         -- References originating order(id)
    status VARCHAR(50) DEFAULT 'trialing' NOT NULL,
    -- trialing, active, past_due, paused, cancelled, expired
    current_cycle INT DEFAULT 1 NOT NULL,
    billing_anchor_day INT NOT NULL, -- Day of month/week billing occurs (1-31)
    trial_ends_at TIMESTAMP WITH TIME ZONE NULL,
    next_billing_date DATE NOT NULL,
    paused_until DATE NULL,
    cancelled_at TIMESTAMP WITH TIME ZONE NULL,
    cancellation_reason TEXT NULL,
    payment_method_token TEXT NULL, -- Encrypted gateway token for stored card
    payment_method_type VARCHAR(50) NULL, -- card, wallet
    dunning_retry_count INT DEFAULT 0 NOT NULL,
    dunning_next_retry_at TIMESTAMP WITH TIME ZONE NULL,
    created_at TIMESTAMP WITH TIME ZONE DEFAULT CURRENT_TIMESTAMP NOT NULL,
    updated_at TIMESTAMP WITH TIME ZONE DEFAULT CURRENT_TIMESTAMP NOT NULL
);
CREATE INDEX idx_subscriptions_tenant ON subscriptions(tenant_id);
CREATE INDEX idx_subscriptions_customer ON subscriptions(customer_id);
CREATE INDEX idx_subscriptions_status ON subscriptions(status);
CREATE INDEX idx_subscriptions_next_billing ON subscriptions(next_billing_date) WHERE status IN ('active', 'trialing');

-- Subscription Billing Cycles (History of each billing event)
CREATE TABLE subscription_billing_cycles (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id UUID NOT NULL,
    subscription_id UUID NOT NULL REFERENCES subscriptions(id) ON DELETE CASCADE,
    cycle_number INT NOT NULL,
    billing_date DATE NOT NULL,
    amount DECIMAL(15, 4) NOT NULL,
    currency VARCHAR(10) NOT NULL,
    status VARCHAR(50) DEFAULT 'pending' NOT NULL, -- pending, succeeded, failed, refunded
    order_id UUID NULL,           -- References the generated order(id) for this cycle
    payment_transaction_id VARCHAR(255) NULL,
    failure_reason TEXT NULL,
    attempts INT DEFAULT 0 NOT NULL,
    created_at TIMESTAMP WITH TIME ZONE DEFAULT CURRENT_TIMESTAMP NOT NULL,
    updated_at TIMESTAMP WITH TIME ZONE DEFAULT CURRENT_TIMESTAMP NOT NULL,
    CONSTRAINT uq_subscription_cycle UNIQUE (subscription_id, cycle_number)
);
CREATE INDEX idx_billing_cycles_subscription ON subscription_billing_cycles(subscription_id);
CREATE INDEX idx_billing_cycles_billing_date ON subscription_billing_cycles(billing_date);

-- Subscription Change Log (Track upgrades, downgrades, pauses, cancellations)
CREATE TABLE subscription_change_log (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    subscription_id UUID NOT NULL REFERENCES subscriptions(id) ON DELETE CASCADE,
    change_type VARCHAR(50) NOT NULL,
    -- plan_upgrade, plan_downgrade, pause, resume, cancel, payment_method_updated
    from_value JSONB NULL,   -- Snapshot of relevant previous state
    to_value JSONB NULL,     -- Snapshot of new state
    proration_amount DECIMAL(15, 4) NULL, -- Credit or charge due to mid-cycle change
    performed_by UUID NULL,              -- User ID (customer or admin)
    created_at TIMESTAMP WITH TIME ZONE DEFAULT CURRENT_TIMESTAMP NOT NULL
);
CREATE INDEX idx_sub_change_log_subscription ON subscription_change_log(subscription_id);

-- Subscription Analytics Snapshots (Pre-computed daily)
CREATE TABLE subscription_analytics_snapshots (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id UUID NOT NULL,
    snapshot_date DATE NOT NULL,
    mrr DECIMAL(15, 4) DEFAULT 0 NOT NULL,
    arr DECIMAL(15, 4) DEFAULT 0 NOT NULL,
    active_subscriptions INT DEFAULT 0 NOT NULL,
    new_subscriptions INT DEFAULT 0 NOT NULL,
    cancelled_subscriptions INT DEFAULT 0 NOT NULL,
    churn_rate DECIMAL(6, 4) DEFAULT 0 NOT NULL,
    created_at TIMESTAMP WITH TIME ZONE DEFAULT CURRENT_TIMESTAMP NOT NULL,
    CONSTRAINT uq_sub_snapshot_tenant_date UNIQUE (tenant_id, snapshot_date)
);
```

---

## 4. API Specifications (REST)

| Method | Endpoint | Description | Auth Required |
|--------|----------|-------------|---------------|
| `GET`  | `/api/v1/subscriptions` | List all active subscriptions for current customer | Yes (Customer) |
| `GET`  | `/api/v1/subscriptions/:id` | Get detailed status of a subscription | Yes (Customer) |
| `POST` | `/api/v1/subscriptions/:id/pause` | Pause subscription for N billing cycles | Yes (Customer) |
| `POST` | `/api/v1/subscriptions/:id/cancel` | Cancel subscription (effective end of current cycle) | Yes (Customer) |
| `PUT`  | `/api/v1/subscriptions/:id/payment-method` | Update stored payment method for a subscription | Yes (Customer) |
| `POST` | `/api/v1/subscriptions/:id/change-plan` | Upgrade or downgrade to a different plan | Yes (Customer) |
| `GET`  | `/api/v1/subscriptions/:id/invoices` | List billing cycle invoices for a subscription | Yes (Customer) |
| `GET`  | `/api/v1/admin/subscriptions` | List all subscriptions with filters | Yes (Admin) |
| `GET`  | `/api/v1/admin/subscriptions/:id` | View subscription details | Yes (Admin) |
| `POST` | `/api/v1/admin/subscriptions/:id/cancel` | Force cancel a subscription (admin action) | Yes (Admin) |
| `POST` | `/api/v1/admin/subscriptions/:id/retry-billing` | Manually trigger billing retry for past_due subscription | Yes (Admin) |
| `GET`  | `/api/v1/admin/subscription-plans` | List subscription plans | Yes (Admin) |
| `POST` | `/api/v1/admin/subscription-plans` | Create a new subscription plan | Yes (Admin) |
| `PUT`  | `/api/v1/admin/subscription-plans/:id` | Update a subscription plan (affects new subscriptions only) | Yes (Admin) |
| `GET`  | `/api/v1/admin/reports/subscriptions/mrr` | Get MRR, ARR, and churn metrics | Yes (Admin) |

---

## 5. Technical Pre-requisites & Checklist

- [ ] Design the recurring billing cron job: runs daily at 02:00 AM server time, queries `subscriptions WHERE next_billing_date <= CURRENT_DATE AND status IN ('active', 'trialing')`, and processes each subscription serially with proper error handling and retry locking (use a `processing_lock` flag or Postgres advisory lock to prevent concurrent job execution on the same subscription).
- [ ] Define the dunning (failed payment retry) schedule as a configurable tenant setting. Default: attempt at `T+0h`, `T+24h`, `T+72h`, cancel at `T+7d`.
- [ ] Integrate with the payment gateway for tokenized card storage (payment gateway tokenization, never store raw card numbers). Store the gateway-provided `customer_token` and `payment_method_id` per subscription.
- [ ] Implement proration calculation: `proration_amount = (days_remaining_in_cycle / days_in_cycle) * (new_plan_price - old_plan_price)`. Apply as a credit or charge on the next billing cycle.
- [ ] When billing succeeds, automatically create an Order record (re-using Order Management module) for the subscription cycle to generate a proper tax invoice.
- [ ] Build MRR calculation logic: for monthly plans, use `price`; for annual, divide by 12; for weekly, multiply by (52/12). Sum all active subscriptions. Run daily snapshot at end of day.
- [ ] Design subscription status state machine with explicit allowed transitions to prevent invalid status changes (e.g., cannot go from `cancelled` back to `active` without creating a new subscription).
