[⬅️ Back to Main Guide](../README.md) | [📋 Developer Index](./19_index.md)

# Background Jobs & Scheduled Tasks

> **Target Audience**: Backend and DevOps Developers  
> **Objective**: Comprehensive list of all background jobs, cron tasks, and workers with their priorities and configurations

---

## Introduction

The system utilizes two types of background jobs:

1. **Event-Driven Jobs**: Triggered by system events (e.g., sending an email when an order is placed).
2. **Scheduled Jobs (Cron)**: Executed at pre-determined times (e.g., every night at 2:00 AM).

**Recommended Software**: BullMQ (Node.js) or Celery (Python)  
**Message Broker**: Redis Streams  
**Monitoring**: Bull-Board dashboard for monitoring job statuses

---

## 1. Event-Driven Workers

### 📧 Notification Worker
**Queue**: `notifications`  
**Trigger**: Any event requiring a notification  
**Action**: Send Email, SMS, Push Notification, In-App Notification

| Job Name | Trigger Event | Channel | Priority |
|----------|-------------|-------|--------|
| `send_order_confirmation` | `order.confirmed` | Email + SMS | High |
| `send_payment_receipt` | `payment.completed` | Email | High |
| `send_payment_failed` | `payment.failed` | Email + SMS | High |
| `send_shipping_notification` | `order.shipped` | Email + SMS | High |
| `send_delivery_confirmation` | `order.delivered` | Email + SMS | Normal |
| `send_review_request` | `order.delivered` (+ 2 days delay) | Email | Low |
| `send_order_cancelled` | `order.cancelled` | Email + SMS | High |
| `send_return_confirmation` | `return.requested` | Email | Normal |
| `send_return_approved` | `return.approved` | Email + SMS | Normal |
| `send_return_rejected` | `return.rejected` | Email + SMS | Normal |
| `send_refund_processed` | `payment.refunded` | Email | High |
| `send_otp` | `auth.otp_requested` | SMS or Email | Critical |
| `send_password_changed_alert` | `user.password_changed` | Email | High |
| `send_low_stock_alert` | `inventory.low_stock_alert` | Email | Normal |
| `send_back_in_stock` | `inventory.back_in_stock` | Email (to wishlist users) | Normal |
| `send_loyalty_tier_upgrade` | `loyalty.tier_upgraded` | Email | Normal |
| `send_subscription_renewal` | (Cron: 3 days before) | Email | Normal |
| `send_subscription_payment_failed` | `subscription.payment_failed` | Email + SMS | High |
| `send_subscription_cancelled` | `subscription.cancelled` | Email | Normal |
| `send_gift_card_delivery` | `gift_card.issued` | Email or SMS | High |
| `send_vendor_approved` | `vendor.approved` | Email | High |
| `send_vendor_listing_status` | `vendor.listing_approved` / rejected | Email | Normal |
| `send_vendor_payout_processed` | `vendor.payout_processed` | Email | Normal |
| `send_cart_abandoned` | (Cron: after 2 hours) | Email | Low |
| `send_b2b_company_approved` | `company.approved` | Email | High |
| `send_b2b_invoice_overdue` | (Cron: daily) | Email | Normal |

---

### 🔍 Search Indexing Worker
**Queue**: `search_index`  
**Trigger**: Changes in product/category  
**Action**: Sync Elasticsearch/Meilisearch

| Job Name | Trigger | Action |
|----------|-------|---------|
| `index_product` | `product.created` / `product.updated` | Build + upsert search document |
| `remove_product` | `product.deleted` / `product.unpublished` | Remove from search index |
| `index_category` | `category.updated` | Update category facet data |
| `reindex_all_products` | Manual / admin trigger | Full rebuild of search index |

---

### 🤖 AI Embedding Worker
**Queue**: `ai_embeddings`  
**Trigger**: Changes in products  
**Action**: Generate and store vector embeddings

| Job Name | Trigger | Action |
|----------|-------|---------|
| `generate_product_embedding` | `product.created` / `product.updated` | Call OpenAI/Gemini API, store in pgvector |
| `regenerate_all_embeddings` | Manual / admin trigger | Full re-embed all products |

**Note**: Every embedding request is an API call to OpenAI/Gemini. Rate limits must be respected (batching + delays).

---

### 📦 Inventory Worker
**Queue**: `inventory`  
**Trigger**: Inventory changes  
**Action**: Alerts and updates

| Job Name | Trigger | Action |
|----------|-------|---------|
| `check_low_stock_after_sale` | `order.confirmed` | Check if each ordered variant hits low-stock threshold |
| `release_reserved_stock` | `order.cancelled` / payment timeout | Release reserved inventory back to available |
| `commit_reserved_stock` | `payment.completed` | Convert reserved → sold |
| `process_return_restock` | `return.resolved` (with restock action) | Add stock back to inventory |

---

### 💳 Billing & Financial Worker
**Queue**: `billing`  
**Trigger**: Financial events  
**Action**: Process financial transactions

| Job Name | Trigger | Action |
|----------|-------|---------|
| `process_wallet_credit_from_refund` | `return.resolved` (store_credit method) | Credit wallet from refund |
| `process_loyalty_points_accrual` | `order.delivered` | Calculate and add points |
| `generate_tax_invoice` | `order.confirmed` | Render PDF and store |
| `generate_credit_note` | `return.resolved` (with refund) | Render credit note PDF |
| `record_accounting_entries` | `order.confirmed`, `payment.refunded` | Write to accounting ledger |

---

### 🏪 Marketplace Worker
**Queue**: `marketplace`  
**Trigger**: Vendor events  
**Action**: Manage vendor financials

| Job Name | Trigger | Action |
|----------|-------|---------|
| `calculate_vendor_commission` | `order.confirmed` | Calculate and save `order_item_financials` |
| `update_vendor_rating` | `vendor_review.created` | Recalculate `vendors.rating_average` |
| `release_vendor_payout_hold` | `order.delivered` (+ hold days) | Mark `order_item_financials` as payout-eligible |

---

### 🔔 WebSocket Notification Worker
**Queue**: `realtime`  
**Trigger**: Important events  
**Action**: Send real-time updates to WebSocket clients

| Job Name | Trigger | Action |
|----------|-------|---------|
| `push_order_status_update` | `order.*` | Send to customer's WS connection |
| `push_payment_confirmed` | `payment.completed` | Send to checkout WS connection |
| `push_admin_inventory_alert` | `inventory.low_stock_alert` | Send to admin dashboard WS |

---

## 2. Scheduled Jobs (Cron)

### ⏰ Full Cron Jobs Schedule

| Job Name | Schedule (Cron) | Execution Time | Action | Module |
|---------|-----------------|-----------|---------|-------|
| `expire_carts` | `*/15 * * * *` | Every 15 mins | Remove expired guest carts (> 30 days) | Cart |
| `release_payment_timeout_stock` | `*/5 * * * *` | Every 5 mins | Release reserved stock for unpaid orders | Inventory |
| `sync_exchange_rates` | `0 */6 * * *` | Every 6 hours | Fetch exchange rates from external API | Localization |
| `daily_sales_aggregation` | `5 0 * * *` | 00:05 Daily | Calculate `daily_sales_aggregations` for yesterday | Reporting |
| `product_sales_aggregation` | `10 0 * * *` | 00:10 Daily | Calculate `product_daily_sales_aggregations` | Reporting |
| `subscription_billing` | `0 2 * * *` | 02:00 Daily | Issue invoices and charge due subscriptions | Subscription |
| `subscription_dunning_retry` | `0 3 * * *` | 03:00 Daily | Retry payments for `past_due` subscriptions | Subscription |
| `subscription_expiry_check` | `30 2 * * *` | 02:30 Daily | Convert completed subscriptions (max cycles) to `expired` | Subscription |
| `subscription_renewal_reminders` | `0 9 * * *` | 09:00 Daily | Send renewal reminders 3 days prior | Subscription |
| `mark_b2b_invoices_overdue` | `0 1 * * *` | 01:00 Daily | Change due B2B invoices status to `overdue` | B2B |
| `expire_loyalty_points` | `0 4 * * *` | 04:00 Daily | Expire points where `expires_at <= NOW()` | Loyalty |
| `recalculate_loyalty_tiers` | `0 5 1 * *` | 1st of month 05:00 | Update loyalty tiers based on cumulative points | Loyalty |
| `expire_gift_cards` | `0 1 * * *` | 01:00 Daily | Change expired gift cards status to `expired` | Gift Cards |
| `send_abandoned_cart_emails` | `0 */2 * * *` | Every 2 hours | Send emails for carts abandoned > 2 hours | Cart / Notification |
| `ai_demand_forecasting` | `0 6 * * 1` | Mondays 06:00 | Run demand forecasting model for all active SKUs | AI |
| `subscription_analytics_snapshot` | `55 23 * * *` | 23:55 Daily | Save daily snapshot of MRR/ARR/Churn | Subscription |
| `generate_vendor_payouts` | `0 10 1,15 * *` | 1st & 15th 10:00 | Calculate and issue vendor payouts | Marketplace |
| `otp_cleanup` | `0 */1 * * *` | Every hour | Delete used or expired OTPs from DB | IAM |
| `session_cleanup` | `0 3 * * *` | 03:00 Daily | Delete expired sessions from DB | IAM |
| `media_processing_stuck` | `*/10 * * * *` | Every 10 mins | Check stuck assets in `processing` > 30 min and retry | Media |
| `expire_wallet_credits` | `0 2 * * *` | 02:00 Daily | Deduct expired wallet credits | Wallet |

---

## 3. Worker Implementation Guide

### Standard Job Pattern

```javascript
// BullMQ Example
import { Worker } from 'bullmq';

const notificationWorker = new Worker('notifications', async (job) => {
  const { type, payload } = job.data;
  
  switch (type) {
    case 'send_order_confirmation':
      await sendOrderConfirmationEmail(payload);
      break;
    // ...
  }
}, {
  connection: redisConnection,
  concurrency: 10,       // Number of concurrent jobs
  limiter: {
    max: 100,            // Max jobs per window
    duration: 1000,      // Window in milliseconds
  }
});

// Error handling
notificationWorker.on('failed', (job, err) => {
  logger.error({ jobId: job.id, error: err.message });
});
```

### Retry Strategy

| Priority | Max Retries | Backoff |
|----------|-------------|---------|
| Critical (OTP, Payment) | 5 | Exponential: 1s, 2s, 4s, 8s, 16s |
| High (Order notifications) | 3 | Fixed: 30s |
| Normal | 3 | Fixed: 60s |
| Low | 1 | Fixed: 300s |

### Dead Letter Queue
Jobs that fail after maximum retries are moved to a `failed-jobs` queue. They must:
- Be logged in Sentry or an alerting system
- Be visible in the Bull-Board dashboard for manual review

---

## 4. Cron Job Locking

To prevent a cron job from running simultaneously on multiple pods:

```javascript
// Using Redis SET NX EX for a distributed lock
const lockKey = `cron:lock:subscription_billing`;
const lockAcquired = await redis.set(lockKey, '1', 'NX', 'EX', 300); // 5 min TTL

if (!lockAcquired) {
  logger.info('Cron already running on another instance, skipping');
  return;
}

try {
  await runSubscriptionBilling();
} finally {
  await redis.del(lockKey);
}
```

---

## 5. Monitoring & Alerting

| Metric | Warning Threshold | Action |
|-------|-------------|-------|
| Queue length > 1000 | Warning | Check worker health |
| Queue length > 5000 | Critical | Scale up worker pods |
| Job failure rate > 5% | Warning | Check error logs |
| Cron job not executed in 2x interval | Critical | PagerDuty alert |
| Redis memory > 80% | Warning | Check TTLs and trigger cleanup |
