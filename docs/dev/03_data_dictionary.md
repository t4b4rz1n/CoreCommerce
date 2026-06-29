[⬅️ Back to Main Guide](../README.md) | [📋 Developer Index](./19_index.md)

# Data Dictionary & Shared Field Definitions

> **Target Audience**: All Backend and Frontend Developers  
> **Objective**: Define exact and unified definitions for all enum values, data formats, and shared fields across modules

---

## 1. Identifiers

| Field | Type | Format | Example |
|------|-----|------|------|
| `id` | UUID v4 | `xxxxxxxx-xxxx-4xxx-yxxx-xxxxxxxxxxxx` | `a3bb189e-8bf9-3888-9912-ace4e6543002` |
| `tenant_id` | UUID v4 | Same as above | - |
| `order_number` | String | `ORD-{YEAR}-{SEQ:05d}` | `ORD-2026-00142` |
| `rma_number` | String | `RMA-{YEAR}-{SEQ:05d}` | `RMA-2026-00042` |
| `invoice_number` | String | `INV-{YEAR}-{SEQ:05d}` | `INV-2026-00891` |
| `payout_reference` | String | `PAYOUT-{YEAR}-{MM}-{SEQ:05d}` | `PAYOUT-2026-06-00023` |
| `gift_card_code` | String | `GIFT-XXXX-XXXX-XXXX` | `GIFT-A3BX-9Q2K-7ZLM` |

---

## 2. Monetary Values

- **Storage Format**: `DECIMAL(15, 4)` in PostgreSQL
- **JSON Format**: `string` (not `number`) to prevent floating-point errors
  ```json
  { "price": "1250000.0000" }
  ```
- **Base Currency**: Always store in Iranian Rial (`IRR`)
- **Toman Display**: Divide by 10 (presentation layer only)
- **Math Operations**: Always operate on `string` → `decimal` (not float)

### Supported Currencies
| Code | Name | Decimal Precision | rounding_unit |
|----|-----|-----------|---------------|
| `IRR` | Iranian Rial | 0 | 1000 |
| `IRT` | Iranian Toman | 0 | 100 |
| `USD` | US Dollar | 2 | 0.01 |
| `EUR` | Euro | 2 | 0.01 |
| `AED` | UAE Dirham | 2 | 0.01 |

---

## 3. Date and Time

- **Storage Format**: `TIMESTAMP WITH TIME ZONE` in PostgreSQL
- **JSON Format**: ISO 8601 with UTC timezone
  ```
  "2026-06-29T09:00:00Z"
  ```
- **Jalali Display Format (fa-IR)**:
  - Date: `1405/04/08`
  - Date+Time: `1405/04/08 12:30`
- **Jalali Conversion**: Use the `jalaali-js` (Node) or `jdatetime` (Python) library

---

## 4. System Status Enums

### User Status (`users.is_active`)
| Value | Meaning |
|-------|------|
| `true` | Account active |
| `false` | Account inactive / blocked |

### User Profile Type
| Value | Meaning |
|-------|------|
| `individual` | Standard B2C buyer |
| `business` | Small business (B2B) |
| `wholesale` | Wholesaler |
| `organization` | Multi-user organization |

### Order Status
| Value | Meaning | Phase |
|-------|------|-------|
| `pending_payment` | Awaiting payment | Initial |
| `confirmed` | Paid, confirmed | Active |
| `processing` | Being prepared | Active |
| `shipped` | Shipped | Active |
| `delivered` | Delivered | Final |
| `cancelled` | Cancelled | Final |
| `refunded` | Refunded | Final |
| `partially_refunded` | Partially refunded | Final |

### Payment Status
| Value | Meaning |
|-------|------|
| `pending` | Awaiting payment |
| `processing` | Processing at gateway |
| `completed` | Success |
| `failed` | Failed |
| `refunded` | Refunded |
| `partially_refunded` | Partially refunded |
| `voided` | Voided |

### Return/RMA Status
| Value | Meaning |
|-------|------|
| `pending_review` | Awaiting review |
| `approved` | Approved |
| `rejected` | Rejected |
| `in_transit` | In transit (shipped by customer) |
| `received` | Warehouse received |
| `inspecting` | Quality inspection |
| `resolved` | Resolved |
| `closed` | Closed |

### Inventory Adjustment Type
| Value | Meaning |
|-------|------|
| `restock` | Restocking |
| `sale` | Deduction due to sale |
| `return` | Return from customer |
| `damage_write_off` | Removing defective goods |
| `correction` | Manual correction |
| `transfer` | Transfer between locations |

### Subscription Status
| Value | Meaning |
|-------|------|
| `trialing` | In trial period |
| `active` | Active and paying |
| `past_due` | Payment failed, in retry window |
| `paused` | Paused by customer |
| `cancelled` | Cancelled |
| `expired` | Expired (max cycles reached) |

### Vendor Status
| Value | Meaning |
|-------|------|
| `pending_review` | Awaiting approval |
| `approved` | Approved (not yet active) |
| `active` | Active and can sell |
| `suspended` | Suspended |
| `rejected` | Rejected |

### Gift Card Status
| Value | Meaning |
|-------|------|
| `active` | Active, has balance |
| `partially_used` | Partially used |
| `exhausted` | Zero balance |
| `expired` | Expired |
| `cancelled` | Voided |

---

## 5. Common Fields

Every base table must include these fields:

```sql
id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
tenant_id UUID NOT NULL,
created_at TIMESTAMP WITH TIME ZONE DEFAULT CURRENT_TIMESTAMP NOT NULL,
updated_at TIMESTAMP WITH TIME ZONE DEFAULT CURRENT_TIMESTAMP NOT NULL
```

Soft-delete fields (if needed):
```sql
deleted_at TIMESTAMP WITH TIME ZONE NULL,
deleted_by UUID NULL
```

---

## 6. Validation Formats

### Iranian Mobile Number
- **Pattern**: `^09[0-9]{9}$`
- **Length**: Exactly 11 digits
- **Valid Example**: `09121234567`

### Iranian National ID
- **Pattern**: `^[0-9]{10}$`
- **Validation Algorithm**: check digit validation
- **Length**: Exactly 10 digits

### Iranian Postal Code
- **Pattern**: `^[0-9]{10}$`
- **Length**: Exactly 10 digits

### Iranian IBAN (Sheba)
- **Pattern**: `^IR[0-9]{24}$`
- **Length**: 26 characters (2 letters + 24 digits)
- **Validation**: ISO 7064 MOD-97-10

### Email
- **Pattern**: RFC 5321 standard
- **Max Length**: 255 characters

### Sayad ID (Iranian Check ID)
- **Pattern**: `^[0-9]{16}$`
- **Length**: Exactly 16 digits

---

## 7. Locale Codes

| Code | Language | Direction | Calendar |
|----|------|-----|-------|
| `fa-IR` | Persian (Iran) | RTL | Jalali |
| `en-US` | English (US) | LTR | Gregorian |
| `ar-SA` | Arabic (KSA) | RTL | Hijri |
| `en-GB` | English (UK) | LTR | Gregorian |
| `tr-TR` | Turkish | LTR | Gregorian |

---

## 8. Device Types

| Value | Meaning |
|-------|------|
| `mobile` | Mobile phone |
| `tablet` | Tablet |
| `desktop` | Desktop |
| `unknown` | Unknown |

---

## 9. OTP Channels

| Value | Meaning |
|-------|------|
| `sms` | SMS |
| `email` | Email |

---

## 10. Media Types

| Value | Allowed Extensions | Max Size |
|-------|--------------|------------|
| `image` | jpg, jpeg, png, gif, webp, avif, svg | 20 MB |
| `video` | mp4, webm | 500 MB |
| `document` | pdf | 10 MB |

---

## 11. Payment Terms (B2B)

| Value | Meaning |
|-------|------|
| `cod` | Cash on Delivery |
| `net15` | Net 15 Days |
| `net30` | Net 30 Days |
| `net60` | Net 60 Days |
| `prepaid` | Fully prepaid |

---

## 12. Notification Channels

| Value | Meaning |
|-------|------|
| `email` | Email |
| `sms` | SMS |
| `push` | Mobile Push Notification |
| `in_app` | In-App Notification |
| `webhook` | Outbound Webhook |

---

## 13. System Limits

| Parameter | Value | Description |
|---------|-------|-------|
| Max cart items | 100 | Items in cart |
| Max address per user | 10 | Saved addresses |
| Max wishlist items | 200 | Wishlist products |
| Max compare items | 4 | Compare products |
| Max product images | 20 | Images per product |
| Max product variants | 100 | Variants per product |
| Max SKU length | 100 char | SKU code |
| Max product name | 500 char | Product name |
| Max gift cards per order | 5 | Gift cards per order |
| OTP expiry | 5 min | OTP code expiration |
| OTP retry delay | 2 min | Delay between OTP requests |
| Max OTP daily | 10 | Max OTPs per number per day |
| Session expiry | 30 days | Refresh Token validity |
| Access token expiry | 15 min | Access Token validity |
