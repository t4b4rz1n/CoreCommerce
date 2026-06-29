[⬅️ Back to Main Guide](../README.md) | [📋 Developer Index](./19_index.md)

# Form Validation Rules

> **Target Audience**: Frontend and Backend Developers  
> **Objective**: Validation rules for all system forms

---

## 1. Authentication

### Registration Form
| Field | Required | Rule | Error Message |
|------|--------|-------|---------|
| `phone` | ✅ (or email) | `^09[0-9]{9}$` | Mobile number must be 11 digits and start with 09 |
| `email` | ✅ (or phone) | RFC 5321, max 255 | Invalid email address |
| `password` | If logging in with password | min 8 chars, at least 1 number + 1 uppercase + 1 lowercase | Password must be at least 8 characters and include numbers and letters |
| `password_confirm` | If logging in with password | === password | Passwords do not match |
| `first_name` | ❌ | max 100 chars | |
| `last_name` | ❌ | max 100 chars | |

### OTP Login Form
| Field | Required | Rule |
|------|--------|-------|
| `phone` or `email` | ✅ | Same as above |

### Verify OTP Form
| Field | Required | Rule | Error Message |
|------|--------|-------|---------|
| `code` | ✅ | `^[0-9]{6}$` (Exactly 6 digits) | Code must be 6 numeric digits |

---

## 2. Profile and Address

### User Profile
| Field | Required | Rule | Error Message |
|------|--------|-------|---------|
| `first_name` | ✅ | 2-100 chars | |
| `last_name` | ✅ | 2-100 chars | |
| `national_id` | ❌ | `^[0-9]{10}$` + check digit | Invalid National ID |
| `birth_date` | ❌ | Valid date, not in future, age > 12 years | |
| `gender` | ❌ | `male` / `female` / `prefer_not_to_say` | |

### Address
| Field | Required | Rule | Error Message |
|------|--------|-------|---------|
| `recipient_name` | ✅ | 2-200 chars | |
| `recipient_phone` | ✅ | `^09[0-9]{9}$` | |
| `province` | ✅ | From province list | |
| `city` | ✅ | From city list | |
| `street_address` | ✅ | 5-500 chars | |
| `postal_code` | ✅ | `^[0-9]{10}$` | Postal code must be 10 digits |
| `unit` | ❌ | max 20 chars | |
| `floor` | ❌ | max 10 chars | |
| `building_name` | ❌ | max 100 chars | |
| `additional_info` | ❌ | max 500 chars | |

---

## 3. Product (Admin)

### Product Form
| Field | Required | Rule | Error Message |
|------|--------|-------|---------|
| `name` | ✅ | 2-500 chars | |
| `slug` | ✅ | `^[a-z0-9-]+$`, 3-200 chars, unique | Only lowercase English letters, numbers, and dashes |
| `short_description` | ❌ | max 500 chars | |
| `description` | ❌ | max 10,000 chars | |
| `category_id` | ✅ | valid UUID | |
| `brand_id` | ❌ | valid UUID or null | |
| `product_type` | ✅ | `simple` / `variable` / `digital` / `gift_card` | |
| `status` | ✅ | `draft` / `active` / `archived` | |

### Variant
| Field | Required | Rule | Error Message |
|------|--------|-------|---------|
| `sku` | ✅ | 1-100 chars, unique per tenant | |
| `price` | ✅ | > 0, max 15 digits, 4 decimals | Price must be greater than zero |
| `compare_at_price` | ❌ | > price (if entered) | Original price must be greater than current price |
| `cost_price` | ❌ | >= 0 | |
| `weight_grams` | ❌ | integer, >= 0 | |
| `barcode` | ❌ | max 50 chars | |
| `stock_quantity` | ❌ | integer, >= 0 | |

---

## 4. Cart and Checkout

### Apply Coupon
| Field | Required | Rule | Error Message |
|------|--------|-------|---------|
| `coupon_code` | ✅ | 3-50 chars, alphanumeric + dash | |

### Apply Gift Card
| Field | Required | Rule |
|------|--------|-------|
| `gift_card_code` | ✅ | Pattern: `^GIFT-[A-Z0-9]{4}-[A-Z0-9]{4}-[A-Z0-9]{4}$` |

### Checkout
| Field | Required | Rule | Error Message |
|------|--------|-------|---------|
| `address_id` | ✅ (or new address) | valid UUID | Select an address |
| `shipping_method_id` | ✅ | valid UUID | Select a shipping method |
| `payment_method` | ✅ | `gateway` / `wallet` / `mixed` / `credit` (B2B) | |
| `wallet_amount` | if mixed | > 0 and <= wallet.balance | |
| `notes` | ❌ | max 500 chars | |

---

## 5. Returns

| Field | Required | Rule | Error Message |
|------|--------|-------|---------|
| `items[].order_item_id` | ✅ | valid UUID | |
| `items[].quantity` | ✅ | integer, 1 to purchased quantity | |
| `items[].reason` | ✅ | From list of allowed reasons | |
| `items[].customer_notes` | ❌ | max 500 chars | |
| `evidence_files` | ❌ | Max 5 files, jpg/png/mp4, max 10MB each | |

---

## 6. B2B

### Corporate Registration
| Field | Required | Rule | Error Message |
|------|--------|-------|---------|
| `business_name` | ✅ | 2-255 chars | |
| `registration_number` | ✅ | `^[0-9]{10}$` | Registration ID must be 10 digits |
| `tax_id` | ✅ | `^[0-9]{11}$` | Economic Code must be 11 digits |
| `contact_phone` | ✅ | `^09[0-9]{9}$` | |
| `contact_email` | ✅ | RFC email | |
| `address` | ✅ | Same as address rules above | |

### Quick Order Form
| Field | Required | Rule | Error Message |
|------|--------|-------|---------|
| `items[].sku` | ✅ | 1-100 chars | |
| `items[].quantity` | ✅ | integer > 0 | |

### CSV Upload
- Format: UTF-8 CSV
- Required columns: `sku`, `quantity`
- Optional column: `notes`
- Max rows: 500
- Max size: 1 MB

---

## 7. Check Submission (B2B)

| Field | Required | Rule | Error Message |
|------|--------|-------|---------|
| `sayad_id` | ✅ | `^[0-9]{16}$` | Sayad ID must be 16 digits |
| `check_number` | ✅ | 1-100 chars | |
| `bank_name` | ✅ | From allowed banks list | |
| `amount` | ✅ | > 0 | |
| `received_at` | ✅ | Valid date, not in the future | |
| `check_image` | ✅ | jpg/png, max 10MB | |

---

## 8. Vendor

### Vendor Registration
| Field | Required | Rule | Error Message |
|------|--------|-------|---------|
| `business_name` | ✅ | 2-255 chars | |
| `slug` | ✅ | `^[a-z0-9-]+$`, 3-100 chars | Only lowercase English letters and dashes |
| `registration_number` | ✅ | `^[0-9]{10}$` | |
| `tax_id` | ✅ | `^[0-9]{11}$` | |
| `description` | ❌ | max 2000 chars | |
| `bank_account_iban` | ✅ | `^IR[0-9]{24}$` | Invalid IBAN (must start with IR and be 26 chars) |
| `bank_account_name` | ✅ | 2-255 chars | |
| `logo` | ❌ | jpg/png/svg, max 5MB, min 200x200px | |
| `banner` | ❌ | jpg/png, max 10MB, min 1200x300px | |

### Product Listing
| Field | Required | Rule | Error Message |
|------|--------|-------|---------|
| `variant_id` | ✅ | valid UUID from catalog | |
| `vendor_price` | ✅ | > 0 | |
| `vendor_compare_at_price` | ❌ | > vendor_price | |
| `vendor_sku` | ❌ | max 100 chars | |
| `stock_quantity` | ✅ | integer >= 0 | |

---

## 9. Admin - Product Management

### Promotion / Coupon
| Field | Required | Rule | Error Message |
|------|--------|-------|---------|
| `code` | ✅ | `^[A-Z0-9-]{3,50}$` | Only uppercase English letters, numbers, and dashes |
| `discount_type` | ✅ | `percentage` / `fixed_amount` / `free_shipping` | |
| `discount_value` | ✅ | > 0; if percentage: <= 100 | |
| `min_order_value` | ❌ | >= 0 | |
| `max_uses` | ❌ | integer > 0 | |
| `max_uses_per_user` | ❌ | integer > 0 | |
| `valid_from` | ❌ | valid date | |
| `valid_to` | ❌ | > valid_from | End date must be after start date |

---

## 10. Gift Cards

| Field | Required | Rule | Error Message |
|------|--------|-------|---------|
| `initial_balance` | ✅ | > 0 | Gift card amount must be greater than zero |
| `issued_to_email` | ❌ | RFC email | |
| `expires_at` | ❌ | > now() + 1 day | |
| `quantity` (bulk) | ✅ | integer 1-1000 | |

---

## 11. Subscriptions

### Subscription Plan (Admin)
| Field | Required | Rule | Error Message |
|------|--------|-------|---------|
| `name` | ✅ | 2-255 chars | |
| `interval` | ✅ | daily/weekly/monthly/quarterly/semi_annual/annual | |
| `interval_count` | ✅ | integer 1-12 | |
| `price` | ✅ | > 0 | |
| `trial_period_days` | ❌ | integer 0-365 | |
| `max_billing_cycles` | ❌ | integer > 0 or null | |

---

## 12. Product Reviews

| Field | Required | Rule | Error Message |
|------|--------|-------|---------|
| `rating` | ✅ | integer 1-5 | Rating must be between 1 and 5 |
| `title` | ❌ | max 200 chars | |
| `body` | ✅ | min 20 chars, max 2000 chars | Review text must be at least 20 characters |

---

## 13. Iran-Specific Validations

### National ID Validation Algorithm
```javascript
function isValidNationalId(code) {
  if (!/^[0-9]{10}$/.test(code)) return false;
  if (/^(\d)\1{9}$/.test(code)) return false; // Same digit repeat
  
  const digits = code.split('').map(Number);
  const checkDigit = digits[9];
  let sum = 0;
  for (let i = 0; i < 9; i++) sum += digits[i] * (10 - i);
  const remainder = sum % 11;
  return remainder < 2 ? checkDigit === remainder : checkDigit === 11 - remainder;
}
```

### Iran IBAN Validation Algorithm
```javascript
function isValidIBAN(iban) {
  if (!/^IR[0-9]{24}$/.test(iban)) return false;
  // Rearrange: move first 4 chars to end
  const rearranged = iban.slice(4) + iban.slice(0, 4);
  // Replace letters with numbers (I=18, R=27)
  const numeric = rearranged.replace(/[A-Z]/g, c => c.charCodeAt(0) - 55);
  // MOD 97
  let remainder = 0;
  for (const char of numeric) {
    remainder = (remainder * 10 + parseInt(char)) % 97;
  }
  return remainder === 1;
}
```

### Luhn algorithm for Bank Card Numbers
```javascript
function isValidCardNumber(number) {
  const digits = number.replace(/\s/g, '').split('').map(Number);
  let sum = 0;
  let alternate = false;
  for (let i = digits.length - 1; i >= 0; i--) {
    let n = digits[i];
    if (alternate) {
      n *= 2;
      if (n > 9) n -= 9;
    }
    sum += n;
    alternate = !alternate;
  }
  return sum % 10 === 0;
}
```

---

## 14. General Frontend Notes

### Error Messages
- **Inline**: Validation errors should be displayed below the field.
- **Global (Toast)**: Server errors should be displayed via a Toast notification.
- **Block**: Blocking errors (like access denied) should have their own dedicated page.

### Debounce for Search Fields
- Live search inputs: debounce 300ms
- Unique slug/SKU checks: debounce 500ms + backend check

### Server-Side Validation
- Never rely solely on client-side validation.
- The Backend must independently validate all rules.
- Display backend errors using the `VALIDATION_ERROR` code and `details.fields`.
