[⬅️ Back to Main Guide](../README.md)

# Module 11: Notification & Event System

## 1. Module Overview & Objectives
The Notification & Event System acts as the main communications hub. It registers templates, translates formats (SMS, Email, Push, WhatsApp), dynamically substitutes placeholders, and logs deliveries. Furthermore, it operates as an event bus dispatching webhooks to external business partners (CRMs, Marketing, ERPs) on key platform events, isolated by `tenant_id`.

---

## 2. Functional Requirements

### Multi-Channel Notifications
- **Channels**:
  - Email: Rich HTML layouts.
  - SMS: Text messages for fast mobile delivery.
  - Push Notifications: In-app or web notifications.
  - WhatsApp: Template-based integrations.
- **Failover / Preferences**: Support user preference tables indicating active blockages or favorite channels (e.g. "Send SMS, ignore Email").

### Dynamic Template Engine
- **Variables**: Support placeholders like `{{customer_name}}`, `{{order_number}}`, `{{payment_amount}}`.
- **Localization**: Store template variations per language code (e.g. English, Persian).

### Event-Driven Orchestration
- **Core Platform Events**: Emit system-wide events to async workers:
  - `customer_registered`
  - `order_created`
  - `payment_success`
  - `payment_failed`
  - `cart_abandoned`
  - `product_back_in_stock`
- **Automated SMS Marketing Campaigns**: Schedule event workers to send automated SMS marketing follow-ups to customers after a specified duration following a purchase in a specific product category (e.g., cosmetic replenishment prompts 45 days after category purchase).

### Webhook Delivery
- **External Notifications**: Enable developers to configure target HTTP URLs to receive real-time JSON event payloads.
- **Retry Mechanism**: If target webhook responds with error (>400) or timeouts, execute linear retry schedules (e.g., 3 retries at 5-minute intervals).

---

## 3. Database Schema (PostgreSQL)

```sql
-- Notification Templates Table
CREATE TABLE notification_templates (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id UUID NOT NULL,
    code VARCHAR(100) NOT NULL, -- e.g., 'order_placed', 'otp_code'
    channel VARCHAR(50) NOT NULL, -- 'email', 'sms', 'push', 'whatsapp'
    language VARCHAR(10) DEFAULT 'en' NOT NULL, -- 'en', 'fa'
    subject VARCHAR(255) NULL, -- mainly for email
    body TEXT NOT NULL, -- content with placeholders like {{customer_name}}
    is_active BOOLEAN DEFAULT TRUE NOT NULL,
    created_at TIMESTAMP WITH TIME ZONE DEFAULT CURRENT_TIMESTAMP NOT NULL,
    updated_at TIMESTAMP WITH TIME ZONE DEFAULT CURRENT_TIMESTAMP NOT NULL,
    CONSTRAINT uq_notification_template UNIQUE (tenant_id, code, channel, language)
);
CREATE INDEX idx_notif_templates_lookup ON notification_templates(tenant_id, code);

-- Notification Delivery Logs Table
CREATE TABLE notification_logs (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id UUID NOT NULL,
    user_id UUID NULL REFERENCES users(id) ON DELETE SET NULL,
    channel VARCHAR(50) NOT NULL, -- 'email', 'sms', 'push', 'whatsapp'
    recipient VARCHAR(255) NOT NULL, -- Phone number or email address
    status VARCHAR(50) DEFAULT 'pending' NOT NULL, -- pending, sent, failed
    error_message TEXT NULL,
    sent_at TIMESTAMP WITH TIME ZONE NULL,
    created_at TIMESTAMP WITH TIME ZONE DEFAULT CURRENT_TIMESTAMP NOT NULL
);
CREATE INDEX idx_notification_logs_tenant ON notification_logs(tenant_id);

-- Webhooks Configurations Table
CREATE TABLE webhooks (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id UUID NOT NULL,
    name VARCHAR(255) NOT NULL,
    target_url TEXT NOT NULL,
    secret_token VARCHAR(255) NOT NULL, -- used to generate SHA-256 signatures for security
    events JSONB DEFAULT '[]'::jsonb NOT NULL, -- array of events subscribed, e.g. ["order.created", "payment.success"]
    is_active BOOLEAN DEFAULT TRUE NOT NULL,
    created_at TIMESTAMP WITH TIME ZONE DEFAULT CURRENT_TIMESTAMP NOT NULL,
    updated_at TIMESTAMP WITH TIME ZONE DEFAULT CURRENT_TIMESTAMP NOT NULL
);
CREATE INDEX idx_webhooks_tenant ON webhooks(tenant_id);

-- Webhook Delivery Logs (Webhook delivery audits)
CREATE TABLE webhook_delivery_logs (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    webhook_id UUID NOT NULL REFERENCES webhooks(id) ON DELETE CASCADE,
    event VARCHAR(100) NOT NULL,
    request_payload JSONB NOT NULL,
    response_status INT NULL,
    response_body TEXT NULL,
    duration_ms INT NULL,
    status VARCHAR(50) DEFAULT 'pending' NOT NULL, -- pending, success, failed
    created_at TIMESTAMP WITH TIME ZONE DEFAULT CURRENT_TIMESTAMP NOT NULL
);
```

---

## 4. API Specifications (REST)

| Method | Endpoint | Description | Auth Required |
|--------|----------|-------------|---------------|
| `POST` | `/api/v1/admin/webhooks` | Create a webhook subscription for external APIs | Yes |
| `GET`  | `/api/v1/admin/webhooks` | List active webhook subscriptions | Yes |
| `GET`  | `/api/v1/admin/webhooks/:id/logs` | View delivery history of a webhook | Yes |
| `POST` | `/api/v1/admin/notifications/template` | Define or update a notification template | Yes |

---

## 5. Technical Pre-requisites & Checklist

- [ ] Choose notification gateways (e.g. Mailgun/Sendgrid for Email, Twilio/Kavenegar for SMS, Firebase for Push).
- [ ] Configure message queue broker (e.g. Redis with BullMQ, RabbitMQ, or Kafka) to prevent synchronous HTTP delays during checkouts.
- [ ] Implement signature validation header builder (e.g. `X-Hub-Signature` containing HMAC-SHA256 of payload) to let webhook consumers verify payloads safely.
