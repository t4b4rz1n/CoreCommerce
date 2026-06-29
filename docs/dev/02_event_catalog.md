[⬅️ Back to Main Guide](../README.md) | [📋 Developer Index](./19_index.md)

# Event Catalog

> **Target Audience**: Backend, Frontend, and DevOps Developers  
> **Objective**: Comprehensive list of all system events with payload schemas

---

## Introduction

The system utilizes an **Event-Driven Architecture**. Every significant operation publishes an event that is consumed by:
- Other modules (internal consumers)
- The Notification module
- Developer Platform (outbound webhooks)
- AI Infrastructure (behavior tracking)

### Message Broker
- **Recommended**: Redis Streams or RabbitMQ  
- **Alternative for Simplification**: PostgreSQL LISTEN/NOTIFY  
- **Payload format**: JSON

### Standard Message Structure
```json
{
  "event_id": "uuid-v4",
  "event_type": "order.created",
  "version": "1.0",
  "tenant_id": "uuid",
  "occurred_at": "2026-06-29T09:00:00Z",
  "actor": {
    "type": "user",
    "id": "uuid"
  },
  "payload": { ... }
}
```

---

## 1. IAM Events

### `user.registered`
Publisher: IAM Module  
Consumers: Notification, Loyalty (birthday bonus setup), CRM

```json
{
  "event_type": "user.registered",
  "payload": {
    "user_id": "uuid",
    "email": "user@example.com",
    "phone": "09121234567",
    "profile_type": "individual",
    "referral_code_used": "REF-ABCD"
  }
}
```

### `user.verified`
Publisher: IAM  
Consumers: Notification, B2B (unlock checkout)

```json
{
  "payload": {
    "user_id": "uuid",
    "channel": "phone",
    "verified_at": "2026-06-29T09:00:00Z"
  }
}
```

### `user.login_success`
```json
{
  "payload": {
    "user_id": "uuid",
    "ip_address": "1.2.3.4",
    "device_type": "mobile",
    "location": "Tehran, Iran"
  }
}
```

### `user.login_failed`
Consumers: Security & Audit, IAM (brute force counter)

```json
{
  "payload": {
    "attempted_identity": "user@example.com",
    "ip_address": "1.2.3.4",
    "failure_reason": "invalid_password",
    "attempt_count": 3
  }
}
```

### `user.password_changed`
Consumers: Notification (security alert), Security & Audit

```json
{
  "payload": {
    "user_id": "uuid",
    "changed_from_ip": "1.2.3.4",
    "is_suspicious_location": true
  }
}
```

---

## 2. Product Catalog Events

### `product.created`
Publisher: Product Catalog  
Consumers: Search (index), AI (embed), Notification (admin alert)

```json
{
  "payload": {
    "product_id": "uuid",
    "name": "Laptop XYZ",
    "category_id": "uuid",
    "variant_ids": ["uuid1", "uuid2"]
  }
}
```

### `product.updated`
Consumers: Search (re-index), AI (re-embed), CDN (cache invalidate)

```json
{
  "payload": {
    "product_id": "uuid",
    "changed_fields": ["name", "description", "price"],
    "variant_id": null
  }
}
```

### `product.deleted`
Consumers: Search (remove from index), AI (delete embedding), Cart (invalidate)

```json
{
  "payload": {
    "product_id": "uuid",
    "reason": "admin_deletion"
  }
}
```

### `product.published` / `product.unpublished`
```json
{
  "payload": {
    "product_id": "uuid",
    "new_status": "active"
  }
}
```

---

## 3. Inventory Events

### `inventory.stock_adjusted`
Publisher: Inventory Module  
Consumers: AI (demand data), Notification (low-stock alert)

```json
{
  "payload": {
    "variant_id": "uuid",
    "location_id": "uuid",
    "adjustment_type": "restock",
    "quantity_change": 100,
    "new_available_quantity": 150,
    "new_reserved_quantity": 5
  }
}
```

### `inventory.low_stock_alert`
Consumers: Notification (email to admin), Reporting

```json
{
  "payload": {
    "variant_id": "uuid",
    "product_name": "Laptop XYZ",
    "sku": "LAP-001-BLK",
    "current_quantity": 3,
    "threshold": 5,
    "location_id": "uuid"
  }
}
```

### `inventory.out_of_stock`
```json
{
  "payload": {
    "variant_id": "uuid",
    "sku": "LAP-001-BLK",
    "location_id": "uuid"
  }
}
```

### `inventory.back_in_stock`
Consumers: Notification (alert customers on wishlist)

```json
{
  "payload": {
    "variant_id": "uuid",
    "new_quantity": 25
  }
}
```

---

## 4. Cart Events

### `cart.item_added`
Consumers: AI (behavior tracking), Inventory (reserve stock)

```json
{
  "payload": {
    "cart_id": "uuid",
    "user_id": "uuid",
    "variant_id": "uuid",
    "quantity": 2,
    "unit_price": "1250000.0000"
  }
}
```

### `cart.abandoned`
Consumers: Notification (abandoned cart email), AI (churn signal)

```json
{
  "payload": {
    "cart_id": "uuid",
    "user_id": "uuid",
    "item_count": 3,
    "total_value": "3750000.0000",
    "abandoned_at": "2026-06-29T10:00:00Z"
  }
}
```

---

## 5. Order Events

### `order.created`
Publisher: Order Management  
Consumers: Inventory (confirm reserve→commit), Notification, Reporting, AI

```json
{
  "payload": {
    "order_id": "uuid",
    "order_number": "ORD-2026-00142",
    "user_id": "uuid",
    "total_amount": "3750000.0000",
    "currency": "IRR",
    "item_count": 3,
    "payment_method": "gateway",
    "shipping_method_id": "uuid"
  }
}
```

### `order.payment_pending`
Consumers: Billing (create payment intent)

```json
{
  "payload": {
    "order_id": "uuid",
    "amount": "3750000.0000",
    "gateway": "zarinpal"
  }
}
```

### `order.confirmed`
Consumers: Notification (confirmation email/SMS), Fulfillment, Loyalty (points accrual), Tax (generate invoice), Reporting

```json
{
  "payload": {
    "order_id": "uuid",
    "order_number": "ORD-2026-00142",
    "confirmed_at": "2026-06-29T09:05:00Z"
  }
}
```

### `order.shipped`
Consumers: Notification (shipping notification with tracking), CRM (delivery timer)

```json
{
  "payload": {
    "order_id": "uuid",
    "tracking_number": "1234567890",
    "carrier": "Post",
    "estimated_delivery": "2026-07-02"
  }
}
```

### `order.delivered`
Consumers: Notification (review request), CRM (last_order_at update), Subscription (unlock payout hold)

```json
{
  "payload": {
    "order_id": "uuid",
    "delivered_at": "2026-07-02T14:30:00Z"
  }
}
```

### `order.cancelled`
Consumers: Inventory (release reserved stock), Billing (trigger refund if paid), Notification

```json
{
  "payload": {
    "order_id": "uuid",
    "cancelled_by": "customer",
    "reason": "changed_mind",
    "was_paid": true,
    "refund_required": true
  }
}
```

---

## 6. Payment Events

### `payment.initiated`
```json
{
  "payload": {
    "payment_id": "uuid",
    "order_id": "uuid",
    "amount": "3750000.0000",
    "gateway": "zarinpal",
    "gateway_ref": "A0000012345"
  }
}
```

### `payment.completed`
Publisher: Billing  
Consumers: Order (confirm), Notification, Reporting, Tax (invoice trigger)

```json
{
  "payload": {
    "payment_id": "uuid",
    "order_id": "uuid",
    "amount": "3750000.0000",
    "gateway": "zarinpal",
    "transaction_id": "TX-12345",
    "paid_at": "2026-06-29T09:05:30Z"
  }
}
```

### `payment.failed`
Consumers: Order (keep pending), Notification (payment failed alert), Subscription (dunning)

```json
{
  "payload": {
    "payment_id": "uuid",
    "order_id": "uuid",
    "failure_reason": "insufficient_funds",
    "gateway_error_code": "GW_402"
  }
}
```

### `payment.refunded`
Consumers: Notification, Reporting, Tax (credit note)

```json
{
  "payload": {
    "payment_id": "uuid",
    "order_id": "uuid",
    "refund_amount": "1250000.0000",
    "refund_method": "original_payment",
    "refund_transaction_id": "REF-TX-001",
    "refunded_at": "2026-06-29T11:00:00Z"
  }
}
```

---

## 7. Return Events

### `return.requested`
Consumers: Notification (admin alert + customer confirmation)

```json
{
  "payload": {
    "return_id": "uuid",
    "rma_number": "RMA-2026-00042",
    "order_id": "uuid",
    "item_count": 1,
    "reason": "defective_product"
  }
}
```

### `return.approved`
Consumers: Notification (email label to customer)

### `return.rejected`
Consumers: Notification

### `return.resolved`
Consumers: Billing (trigger refund), Inventory (restock if applicable), Wallet (store credit), Notification

```json
{
  "payload": {
    "return_id": "uuid",
    "refund_method": "store_credit",
    "refund_amount": "1250000.0000",
    "restock_action": "restock"
  }
}
```

---

## 8. Wallet Events

### `wallet.credited`
```json
{
  "payload": {
    "wallet_id": "uuid",
    "user_id": "uuid",
    "amount": "50000.0000",
    "source": "refund",
    "reference_id": "uuid",
    "new_balance": "150000.0000"
  }
}
```

### `wallet.debited`
```json
{
  "payload": {
    "wallet_id": "uuid",
    "user_id": "uuid",
    "amount": "50000.0000",
    "source": "order_payment",
    "reference_id": "uuid",
    "new_balance": "100000.0000"
  }
}
```

---

## 9. Loyalty Events

### `loyalty.points_earned`
Consumers: Notification, CRM (tier recalculation)

```json
{
  "payload": {
    "user_id": "uuid",
    "points_earned": 375,
    "source": "earned_purchase",
    "reference_id": "uuid",
    "new_balance": 1200
  }
}
```

### `loyalty.points_redeemed`
```json
{
  "payload": {
    "user_id": "uuid",
    "points_redeemed": 500,
    "wallet_credit_added": "25000.0000",
    "new_points_balance": 700
  }
}
```

### `loyalty.tier_upgraded`
Consumers: Notification (congratulations), CRM

```json
{
  "payload": {
    "user_id": "uuid",
    "previous_tier": "Silver",
    "new_tier": "Gold",
    "lifetime_points": 5000
  }
}
```

---

## 10. Subscription Events

### `subscription.created`
### `subscription.renewed`
### `subscription.payment_failed`
Consumers: Notification (dunning email/SMS)

### `subscription.paused`
### `subscription.cancelled`
### `subscription.expired`

```json
{
  "payload": {
    "subscription_id": "uuid",
    "customer_id": "uuid",
    "plan_id": "uuid",
    "status": "cancelled",
    "effective_date": "2026-07-31"
  }
}
```

---

## 11. Vendor / Marketplace Events

### `vendor.registered`
Consumers: Notification (admin review alert)

### `vendor.approved`
Consumers: Notification (welcome email to vendor)

### `vendor.listing_submitted`
Consumers: Notification (admin review alert)

### `vendor.listing_approved`
Consumers: Search (index), Notification (vendor alert)

### `vendor.payout_processed`
Consumers: Notification (payout statement to vendor)

```json
{
  "payload": {
    "payout_id": "uuid",
    "vendor_id": "uuid",
    "net_amount": "4500000.0000",
    "bank_transfer_reference": "TRF-001"
  }
}
```

---

## 12. AI Events

### `ai.embedding_requested`
Consumers: AI worker (async embedding generation)

```json
{
  "payload": {
    "product_id": "uuid",
    "variant_id": "uuid",
    "trigger": "product_updated"
  }
}
```

### `ai.behavior_tracked`
```json
{
  "payload": {
    "user_id": "uuid",
    "session_id": "uuid",
    "action": "product_viewed",
    "product_id": "uuid",
    "timestamp": "2026-06-29T09:00:00Z"
  }
}
```

---

## Consumer Matrix Summary

| Event | Notification | Inventory | Loyalty | Tax | AI | Reporting |
|-------|-------------|-----------|---------|-----|-----|-----------|
| `order.confirmed` | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `payment.completed` | ✅ | - | - | ✅ | - | ✅ |
| `inventory.low_stock` | ✅ | - | - | - | ✅ | ✅ |
| `return.resolved` | ✅ | ✅ | - | ✅ | - | ✅ |
| `user.registered` | ✅ | - | ✅ | - | ✅ | ✅ |
| `loyalty.tier_upgraded` | ✅ | - | - | - | - | ✅ |
| `order.delivered` | ✅ | - | - | - | ✅ | ✅ |
