[⬅️ Back to Main Guide](../README.md) | [📋 Developer Index](./19_index.md)

# Application Error Codes

> **Target Audience**: Backend and Frontend Developers  
> **Objective**: Complete table of application-specific error codes for debugging and displaying appropriate messages to users

---

## Response Error Structure

```json
{
  "success": false,
  "error": {
    "code": "ORDER_NOT_FOUND",
    "message": "The requested order does not exist.",
    "details": null
  }
}
```

---

## 1. General Errors

| Error Code | HTTP Status | Description |
|--------|------------|-------|
| `VALIDATION_ERROR` | 400 | Input validation failed (includes `details.fields`) |
| `NOT_FOUND` | 404 | Resource not found (general) |
| `UNAUTHORIZED` | 401 | Unauthenticated request |
| `FORBIDDEN` | 403 | Access denied |
| `CONFLICT` | 409 | Data conflict (general) |
| `RATE_LIMIT_EXCEEDED` | 429 | Too many requests |
| `INTERNAL_ERROR` | 500 | Internal server error |
| `SERVICE_UNAVAILABLE` | 503 | Service temporarily unavailable |
| `TENANT_NOT_FOUND` | 404 | Tenant not recognized (Invalid Host header) |
| `TENANT_SUSPENDED` | 403 | Store is suspended |
| `IDEMPOTENCY_CONFLICT` | 409 | Idempotency-Key previously used with different data |

---

## 2. Authentication Errors (IAM)

| Error Code | HTTP Status | Description |
|--------|------------|-------|
| `AUTH_INVALID_CREDENTIALS` | 401 | Incorrect email/password |
| `AUTH_ACCOUNT_NOT_FOUND` | 404 | No account matches these details |
| `AUTH_ACCOUNT_INACTIVE` | 403 | Account is inactive or blocked |
| `AUTH_TOKEN_EXPIRED` | 401 | Access Token has expired |
| `AUTH_TOKEN_INVALID` | 401 | Forged or tampered Token |
| `AUTH_TOKEN_REVOKED` | 401 | Token revoked (e.g., logged out on another device) |
| `AUTH_REFRESH_TOKEN_EXPIRED` | 401 | Refresh Token expired — user must login again |
| `AUTH_OTP_INVALID` | 400 | OTP code is incorrect |
| `AUTH_OTP_EXPIRED` | 400 | OTP code has expired |
| `AUTH_OTP_ALREADY_USED` | 400 | OTP code has already been used |
| `AUTH_OTP_RATE_LIMITED` | 429 | Too many OTP requests — please wait |
| `AUTH_BRUTE_FORCE_LOCKED` | 429 | Account temporarily locked (5 failed attempts) |
| `AUTH_EMAIL_ALREADY_EXISTS` | 409 | This email is already registered |
| `AUTH_PHONE_ALREADY_EXISTS` | 409 | This phone number is already registered |
| `AUTH_OAUTH_FAILED` | 400 | OAuth authentication failed (Google/Apple) |
| `AUTH_PERMISSION_DENIED` | 403 | User lacks required permissions (`resource:action`) |

---

## 3. Product Catalog Errors

| Error Code | HTTP Status | Description |
|--------|------------|-------|
| `PRODUCT_NOT_FOUND` | 404 | Product not found |
| `PRODUCT_NOT_PUBLISHED` | 404 | Product is not published |
| `VARIANT_NOT_FOUND` | 404 | Product variant not found |
| `SKU_ALREADY_EXISTS` | 409 | This SKU is already registered |
| `CATEGORY_NOT_FOUND` | 404 | Category not found |
| `CATEGORY_HAS_CHILDREN` | 422 | Category has children and cannot be deleted |

---

## 4. Inventory Errors

| Error Code | HTTP Status | Description |
|--------|------------|-------|
| `INVENTORY_INSUFFICIENT` | 422 | Insufficient stock |
| `INVENTORY_VARIANT_NOT_TRACKED` | 422 | This variant does not track inventory |
| `INVENTORY_LOCATION_NOT_FOUND` | 404 | Location/Warehouse not found |

---

## 5. Cart Errors

| Error Code | HTTP Status | Description |
|--------|------------|-------|
| `CART_NOT_FOUND` | 404 | Cart not found |
| `CART_EMPTY` | 422 | Cart is empty |
| `CART_ITEM_NOT_FOUND` | 404 | Item not found in cart |
| `CART_MAX_ITEMS_EXCEEDED` | 422 | Cart is full (Max 100 items) |
| `CART_PRODUCT_UNAVAILABLE` | 422 | Product is no longer available |
| `CART_INSUFFICIENT_STOCK` | 422 | Insufficient stock for requested quantity |
| `CART_MOQ_NOT_MET` | 422 | Minimum Order Quantity (MOQ) not met |

---

## 6. Order Errors

| Error Code | HTTP Status | Description |
|--------|------------|-------|
| `ORDER_NOT_FOUND` | 404 | Order not found |
| `ORDER_NOT_CANCELLABLE` | 422 | Order is not in a cancellable state |
| `ORDER_ALREADY_PAID` | 409 | Order has already been paid |
| `ORDER_PAYMENT_TIMEOUT` | 422 | Order payment timeout expired |
| `ORDER_ACCESS_DENIED` | 403 | This order does not belong to you |

---

## 7. Billing Errors

| Error Code | HTTP Status | Description |
|--------|------------|-------|
| `PAYMENT_GATEWAY_ERROR` | 502 | Error communicating with payment gateway |
| `PAYMENT_GATEWAY_TIMEOUT` | 504 | Gateway connection timeout |
| `PAYMENT_VERIFICATION_FAILED` | 422 | Payment verification failed |
| `PAYMENT_AMOUNT_MISMATCH` | 422 | Callback amount does not match order amount |
| `PAYMENT_DUPLICATE` | 409 | This payment has already been processed |
| `PAYMENT_REFUND_EXCEEDS_AMOUNT` | 422 | Refund amount exceeds paid amount |
| `PAYMENT_REFUND_NOT_ALLOWED` | 422 | Refund is not allowed for this payment |

---

## 8. Wallet Errors

| Error Code | HTTP Status | Description |
|--------|------------|-------|
| `WALLET_INSUFFICIENT_BALANCE` | 422 | Insufficient wallet balance |
| `WALLET_NOT_FOUND` | 404 | Wallet not found |
| `WALLET_INACTIVE` | 422 | Wallet is inactive |

---

## 9. Loyalty Errors

| Error Code | HTTP Status | Description |
|--------|------------|-------|
| `LOYALTY_INSUFFICIENT_POINTS` | 422 | Insufficient points for redemption |
| `LOYALTY_BELOW_MINIMUM_THRESHOLD` | 422 | Minimum threshold for redemption not met |
| `LOYALTY_POINTS_EXPIRED` | 422 | Points have expired |
| `LOYALTY_PROGRAM_INACTIVE` | 422 | Loyalty program is not active in this store |

---

## 10. Gift Card Errors

| Error Code | HTTP Status | Description |
|--------|------------|-------|
| `GIFT_CARD_NOT_FOUND` | 404 | Invalid gift card code |
| `GIFT_CARD_EXPIRED` | 422 | Gift card has expired |
| `GIFT_CARD_CANCELLED` | 422 | Gift card is cancelled |
| `GIFT_CARD_EXHAUSTED` | 422 | Gift card balance is zero |
| `GIFT_CARD_ALREADY_APPLIED` | 409 | Gift card already applied to the cart |
| `GIFT_CARD_MAX_PER_ORDER` | 422 | Maximum 5 gift cards allowed per order |
| `GIFT_CARD_RESTRICTION_FAILED` | 422 | Gift card not applicable to this cart (category/amount limits) |

---

## 11. Promotion Errors

| Error Code | HTTP Status | Description |
|--------|------------|-------|
| `COUPON_NOT_FOUND` | 404 | Invalid discount code |
| `COUPON_EXPIRED` | 422 | Discount code has expired |
| `COUPON_NOT_YET_ACTIVE` | 422 | Discount code is not yet active |
| `COUPON_USAGE_LIMIT_REACHED` | 422 | Discount code has reached its usage limit |
| `COUPON_ALREADY_USED` | 422 | Discount code already used by you |
| `COUPON_MIN_ORDER_NOT_MET` | 422 | Minimum order amount for this code not met |
| `COUPON_NOT_APPLICABLE` | 422 | Discount code not applicable to cart products |

---

## 12. Shipping Errors

| Error Code | HTTP Status | Description |
|--------|------------|-------|
| `SHIPPING_METHOD_NOT_FOUND` | 404 | Shipping method not found |
| `SHIPPING_METHOD_UNAVAILABLE` | 422 | Shipping method unavailable for this region |
| `SHIPPING_ADDRESS_REQUIRED` | 422 | Shipping address is required |
| `SHIPPING_ADDRESS_NOT_FOUND` | 404 | Address not found |

---

## 13. Returns Errors

| Error Code | HTTP Status | Description |
|--------|------------|-------|
| `RETURN_WINDOW_EXPIRED` | 422 | Return window for this product has expired |
| `RETURN_ITEM_NOT_RETURNABLE` | 422 | This product cannot be returned |
| `RETURN_ORDER_NOT_DELIVERED` | 422 | Order has not been delivered yet |
| `RETURN_ALREADY_REQUESTED` | 409 | Return request already submitted for this item |
| `RETURN_QUANTITY_EXCEEDS_PURCHASED` | 422 | Return quantity exceeds purchased quantity |
| `RETURN_NOT_FOUND` | 404 | Return request not found |
| `RETURN_NOT_APPROVABLE` | 422 | Request is not in an approvable state |

---

## 14. B2B Errors

| Error Code | HTTP Status | Description |
|--------|------------|-------|
| `B2B_COMPANY_NOT_APPROVED` | 403 | Corporate account not yet approved |
| `B2B_COMPANY_SUSPENDED` | 403 | Corporate account is suspended |
| `B2B_CREDIT_LIMIT_EXCEEDED` | 422 | Order exceeds trade credit limit |
| `B2B_MOQ_NOT_MET` | 422 | Minimum order quantity not met |
| `B2B_CSV_INVALID_FORMAT` | 400 | Invalid CSV file format |
| `B2B_CSV_SKU_NOT_FOUND` | 422 | Unknown SKUs present in CSV |

---

## 15. Marketplace / Vendor Errors

| Error Code | HTTP Status | Description |
|--------|------------|-------|
| `VENDOR_NOT_FOUND` | 404 | Vendor not found |
| `VENDOR_NOT_ACTIVE` | 403 | Vendor not yet approved or active |
| `VENDOR_LISTING_NOT_FOUND` | 404 | Vendor product listing not found |
| `VENDOR_LISTING_UNDER_REVIEW` | 422 | Product is still awaiting approval |
| `VENDOR_INSUFFICIENT_STOCK` | 422 | Insufficient vendor stock |
| `VENDOR_PAYOUT_NOT_FOUND` | 404 | Payout not found |
| `VENDOR_IBAN_INVALID` | 400 | Invalid IBAN number |

---

## 16. Subscription Errors

| Error Code | HTTP Status | Description |
|--------|------------|-------|
| `SUBSCRIPTION_NOT_FOUND` | 404 | Subscription not found |
| `SUBSCRIPTION_NOT_CANCELLABLE` | 422 | Subscription is not in a cancellable state |
| `SUBSCRIPTION_ALREADY_PAUSED` | 409 | Subscription is already paused |
| `SUBSCRIPTION_PLAN_NOT_FOUND` | 404 | Subscription plan not found |
| `SUBSCRIPTION_PAYMENT_METHOD_REQUIRED` | 422 | Payment method is required for subscription |

---

## 17. Media Errors

| Error Code | HTTP Status | Description |
|--------|------------|-------|
| `MEDIA_FILE_TOO_LARGE` | 413 | File size exceeds limit |
| `MEDIA_INVALID_FILE_TYPE` | 415 | File type not allowed |
| `MEDIA_ASSET_NOT_FOUND` | 404 | Media asset not found |
| `MEDIA_ASSET_IN_USE` | 422 | File is in use and cannot be deleted |
| `MEDIA_UPLOAD_EXPIRED` | 422 | Upload link expired, request again |
| `MEDIA_DUPLICATE_DETECTED` | 200 | Duplicate file — existing file returned |
| `MEDIA_SCAN_FAILED` | 422 | File rejected by security scanner |

---

## 18. Tax and Accounting Errors

| Error Code | HTTP Status | Description |
|--------|------------|-------|
| `TAX_JURISDICTION_NOT_FOUND` | 404 | Tax jurisdiction not found |
| `INVOICE_NOT_FOUND` | 404 | Invoice not found |
| `INVOICE_ALREADY_ISSUED` | 409 | Invoice already issued |
| `TAX_CALCULATION_FAILED` | 422 | Tax calculation failed |

---

## Frontend Guide for Error Display

### Display Messages (Sample)

| Error Code | Display Message |
|--------|-------------|
| `AUTH_INVALID_CREDENTIALS` | Incorrect email or password. |
| `AUTH_OTP_INVALID` | The entered code is incorrect. |
| `AUTH_OTP_EXPIRED` | The code has expired. Request a new one. |
| `AUTH_BRUTE_FORCE_LOCKED` | Your account is temporarily locked. Try again in 15 minutes. |
| `CART_INSUFFICIENT_STOCK` | Requested quantity exceeds available stock. |
| `COUPON_EXPIRED` | The discount code has expired. |
| `WALLET_INSUFFICIENT_BALANCE` | Insufficient wallet balance. |
| `GIFT_CARD_EXHAUSTED` | This gift card has a zero balance. |
| `RETURN_WINDOW_EXPIRED` | The return window for this product has closed. |
| `B2B_CREDIT_LIMIT_EXCEEDED` | This order exceeds your company's trade credit limit. |
| `RATE_LIMIT_EXCEEDED` | Too many requests. Please wait a moment. |
| `INTERNAL_ERROR` | Temporary error. Please try again or contact support. |
