[⬅️ Back to Main Guide](../README.md)

# Module 7: Billing & Payment Infrastructure

## 1. Module Overview & Objectives
The Billing & Payment Infrastructure module manages financial operations, transaction logging, gateway abstraction (plugin pattern), and cash-equivalent wallets. It registers payment logs, verifies callbacks securely to prevent fraud, and tracks virtual funds (credits and refunds) on a per-tenant, per-user basis.

---

## 2. Functional Requirements

### Plugin-Based Payment Gateways
- **Unified Gateway Interface**: Define a standard code adapter interface (e.g. `PaymentGatewayInterface`) that all payment plugins must implement.
- **Gateway Support**:
  - Bank Gateways: Direct bank portal redirects.
  - Payment Aggregators: Stripe, PayPal, Torob Pay.
  - Installment & BNPL (Buy Now Pay Later): Snapp Pay, DigiPay.

### Payment Management & Verification
- **Transaction Logs**: Log transactions with details: amount, currency, gateway name, and unique reference codes.
- **Callback Verification**: Validate callback tokens/webhooks using gateway-specific cryptography to prevent payment forgery.
- **Failed Payment Handling**: Provide automated retry endpoints and log gateway-specific error responses for debugging.
- **Refund Orchestration**: Trigger refunds via payment API integrations and capture success/failure states.

### Wallet System
- **Prepaid Wallets**: Create a wallet per user. Users can recharge wallets using standard gateways.
- **Payment Method**: Enable using wallet balances during checkout.
- **Refund to Wallet**: Instantly return refund amounts to user wallets instead of waiting for banking network delays.
- **Wallet Audit Trail**: Every point of balance changes must create an immutable wallet transaction log.
- **Rose Card**: Integrate B2C "Rose Card" prepaid card systems as a native payment method mapping directly to user wallet balances, supporting quick barcode scanning and balance checkouts.

---

## 3. Database Schema (PostgreSQL)

```sql
-- Wallets Table
CREATE TABLE wallets (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id UUID NOT NULL,
    user_id UUID NOT NULL UNIQUE, -- References users(id)
    balance DECIMAL(15, 4) DEFAULT 0.0000 NOT NULL,
    currency VARCHAR(10) DEFAULT 'USD' NOT NULL,
    updated_at TIMESTAMP WITH TIME ZONE DEFAULT CURRENT_TIMESTAMP NOT NULL,
    CONSTRAINT chk_wallet_balance CHECK (balance >= 0)
);
CREATE INDEX idx_wallets_tenant ON wallets(tenant_id);

-- Wallet Transaction Logs (Immutable Audit Log)
CREATE TABLE wallet_transactions (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    wallet_id UUID NOT NULL REFERENCES wallets(id) ON DELETE CASCADE,
    amount DECIMAL(15, 4) NOT NULL, -- Positive for deposits, negative for withdrawals
    type VARCHAR(50) NOT NULL, -- 'deposit', 'withdrawal', 'refund', 'transfer', 'adjustment'
    reference_type VARCHAR(100) NOT NULL, -- 'order', 'gateway_transaction', 'admin_adjustment'
    reference_id UUID NULL,
    description TEXT,
    created_at TIMESTAMP WITH TIME ZONE DEFAULT CURRENT_TIMESTAMP NOT NULL
);
CREATE INDEX idx_wallet_tx_wallet ON wallet_transactions(wallet_id);

-- Payment Methods Table (Gateway configurations per tenant)
CREATE TABLE payment_methods (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id UUID NOT NULL,
    code VARCHAR(100) NOT NULL, -- e.g., 'stripe', 'zarinpal', 'paypal'
    name VARCHAR(255) NOT NULL,
    configuration JSONB DEFAULT '{}'::jsonb NOT NULL, -- Encryption-ready API keys, secrets, webhooks
    is_active BOOLEAN DEFAULT TRUE NOT NULL,
    created_at TIMESTAMP WITH TIME ZONE DEFAULT CURRENT_TIMESTAMP NOT NULL,
    updated_at TIMESTAMP WITH TIME ZONE DEFAULT CURRENT_TIMESTAMP NOT NULL,
    CONSTRAINT uq_payment_methods UNIQUE (tenant_id, code)
);
CREATE INDEX idx_payment_methods_tenant ON payment_methods(tenant_id);

-- Payment Transactions Table
CREATE TABLE payment_transactions (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id UUID NOT NULL,
    order_id UUID NOT NULL, -- References orders(id)
    payment_method_id UUID NOT NULL REFERENCES payment_methods(id) ON DELETE RESTRICT,
    amount DECIMAL(15, 4) NOT NULL,
    currency VARCHAR(10) NOT NULL,
    status VARCHAR(50) DEFAULT 'pending' NOT NULL, -- pending, success, failed, refunded
    gateway_reference VARCHAR(255) NULL, -- Unique ID returned by payment gateway
    error_code VARCHAR(100) NULL,
    error_message TEXT NULL,
    callback_payload JSONB DEFAULT '{}'::jsonb NOT NULL,
    created_at TIMESTAMP WITH TIME ZONE DEFAULT CURRENT_TIMESTAMP NOT NULL,
    updated_at TIMESTAMP WITH TIME ZONE DEFAULT CURRENT_TIMESTAMP NOT NULL
);
CREATE INDEX idx_payment_tx_order ON payment_transactions(order_id);
CREATE INDEX idx_payment_tx_gateway_ref ON payment_transactions(gateway_reference);

-- Refund Transactions Table
CREATE TABLE refund_transactions (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id UUID NOT NULL,
    payment_transaction_id UUID NOT NULL REFERENCES payment_transactions(id) ON DELETE RESTRICT,
    amount DECIMAL(15, 4) NOT NULL,
    status VARCHAR(50) DEFAULT 'pending' NOT NULL, -- pending, success, failed
    gateway_refund_reference VARCHAR(255) NULL,
    reason TEXT,
    created_at TIMESTAMP WITH TIME ZONE DEFAULT CURRENT_TIMESTAMP NOT NULL
);

-- Check Payments Tracking (B2B payment uploads & Sayad verification)
CREATE TABLE check_payments (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id UUID NOT NULL,
    company_id UUID NOT NULL, -- References B2B companies(id)
    order_id UUID NOT NULL REFERENCES orders(id) ON DELETE RESTRICT,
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
```

---

## 4. API Specifications (REST)

| Method | Endpoint | Description | Auth Required |
|--------|----------|-------------|---------------|
| `POST` | `/api/v1/payment/checkout/:order_id` | Initiate checkout -> returns gateway link | Yes |
| `POST` | `/api/v1/payment/callback/:gateway_code` | Gateway callback webhook receiver | No |
| `GET`  | `/api/v1/payment/gateways/health` | Check gateways availability and response times | Yes (Admin) |
| `POST` | `/api/v1/payment/check/upload` | Upload B2B payment check images and details | Yes |
| `GET`  | `/api/v1/wallet` | Check current wallet balance and history | Yes |
| `POST` | `/api/v1/wallet/charge` | Create order to deposit money into wallet | Yes |
| `POST` | `/api/v1/admin/refunds` | Process full/partial refund for payment transaction | Yes |

---

## 5. Technical Pre-requisites & Checklist

- [ ] Select encryption standard (e.g. AES-256-GCM) to encrypt payment credentials (keys/secrets) stored in `payment_methods.configuration`.
- [ ] Construct unified classes/types representing billing events (e.g., `PaymentSuccessEvent`, `PaymentFailedEvent`) to broadcast inside the application.
- [ ] Plan gateway testing strategies using sandbox accounts (e.g., Stripe CLI local port-forwarding).
