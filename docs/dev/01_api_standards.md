[⬅️ Back to Main Guide](../README.md) | [📋 Developer Index](./19_index.md)

# API Standards & Conventions

> **Target Audience**: All Backend and Frontend Developers  
> **Objective**: Define unified conventions for all REST API endpoints

---

## 1. General Principles

- All endpoints use the **HTTPS** protocol.
- API versioning is done via the URL prefix: `/api/v1/...`
- Data format: **JSON** (Content-Type: `application/json`)
- Encoding: **UTF-8**
- All dates are sent in **ISO 8601** format and **UTC** timezone:  
  `"2026-06-29T09:00:00Z"`
- All identifiers (IDs) are of type **UUID v4**.
- Decimal numbers (financial amounts) are sent as **strings** to prevent floating-point precision errors.

---

## 2. Response Structure (Envelope Pattern)

All API responses follow a unified template:

### ✅ Success - Single Item
```json
{
  "success": true,
  "data": {
    "id": "uuid",
    "name": "Product Name"
  },
  "meta": null
}
```

### ✅ Success - List (Paginated)
```json
{
  "success": true,
  "data": [
    { "id": "uuid-1", "name": "Item 1" },
    { "id": "uuid-2", "name": "Item 2" }
  ],
  "meta": {
    "pagination": {
      "current_page": 1,
      "per_page": 20,
      "total_pages": 5,
      "total_count": 98,
      "has_next_page": true,
      "has_prev_page": false
    }
  }
}
```

### ❌ Error
```json
{
  "success": false,
  "error": {
    "code": "PRODUCT_NOT_FOUND",
    "message": "The requested product does not exist.",
    "details": null
  }
}
```

### ❌ Validation Error
```json
{
  "success": false,
  "error": {
    "code": "VALIDATION_ERROR",
    "message": "Input validation failed.",
    "details": {
      "fields": [
        {
          "field": "email",
          "message": "Must be a valid email address."
        },
        {
          "field": "phone",
          "message": "Phone number must be 11 digits starting with 09."
        }
      ]
    }
  }
}
```

### ✅ Success - No Content (Delete)
```json
{
  "success": true,
  "data": null,
  "meta": null
}
```
HTTP Status: `204 No Content` (Empty body)

---

## 3. HTTP Status Codes

| Code | Meaning | Use Case |
|----|------|---------|
| `200 OK` | Success | GET, PUT, PATCH |
| `201 Created` | Created | POST that creates a new resource |
| `204 No Content` | No Content | Successful DELETE |
| `400 Bad Request` | Invalid Request | Validation error, invalid parameter |
| `401 Unauthorized` | Not Authenticated | Missing or expired token |
| `403 Forbidden` | Access Denied | Valid token but lacks permission |
| `404 Not Found` | Not Found | Resource does not exist |
| `409 Conflict` | Conflict | Duplicate entry (e.g., duplicate email) |
| `422 Unprocessable Entity` | Logic Error | Valid input but cannot be processed |
| `429 Too Many Requests` | Rate limit | Excessive requests |
| `500 Internal Server Error` | Server Error | Unexpected error |
| `503 Service Unavailable` | Service Unavailable | Maintenance mode |

---

## 4. Pagination

### Query Parameters

| Parameter | Default | Description |
|---------|---------|-------|
| `page` | `1` | Page number (starts from 1) |
| `per_page` | `20` | Number of items per page (max `100`) |
| `sort` | `created_at` | Sort field |
| `order` | `desc` | Sort direction: `asc` or `desc` |

### Request Example
```
GET /api/v1/products?page=2&per_page=20&sort=price&order=asc
```

### Cursor-Based Pagination (For large lists and real-time data)
```json
{
  "meta": {
    "pagination": {
      "cursor": "eyJpZCI6InV1aWQifQ==",
      "has_next": true,
      "limit": 20
    }
  }
}
```
```
GET /api/v1/notifications?cursor=eyJpZCI6InV1aWQifQ==&limit=20
```

---

## 5. Filtering

Filtering is done via query parameters with the `filter[field]` prefix:

```
GET /api/v1/orders?filter[status]=pending&filter[created_at_from]=2026-01-01&filter[created_at_to]=2026-06-30
```

### Common Filter Operators

| Operator | Example | Meaning |
|--------|------|------|
| Equal | `filter[status]=active` | status = 'active' |
| Date From | `filter[created_at_from]=2026-01-01` | created_at >= date |
| Date To | `filter[created_at_to]=2026-06-30` | created_at <= date |
| List (IN) | `filter[status][]=active&filter[status][]=pending` | status IN (...) |
| Text Search | `filter[q]=laptop` | full-text search |

---

## 6. Authentication

### JWT Bearer Token
All protected endpoints require the following header:
```
Authorization: Bearer <access_token>
```

### API Key (For Developer Platform)
```
X-API-Key: cc_live_xxxxxxxxxxxx
```

### Tenant Identification
The Tenant is identified via the **HTTP Host header**:
```
Host: store-a.commercecore.com
```
Or via:
```
X-Tenant-ID: uuid (For development environments)
```

### Tokens
| Type | Expiration | Storage Location |
|-----|-----------|-----------|
| `access_token` | 15 minutes | Memory (JS variable) |
| `refresh_token` | 30 days | httpOnly Cookie |

---

## 7. Locale and Currency

```
Accept-Language: fa-IR
X-Currency: USD
```

When these headers are sent:
- Translatable text fields are returned in the requested locale
- Prices in `display_price` are converted to the requested currency
- The `base_price` field is always in the base currency

---

## 8. API Versioning

### Convention
- Current version: **v1**
- Breaking changes: A new version is created (`/api/v2/...`)
- The old version is supported for at least **6 months** after the new version is released
- Deprecation is announced via response headers:
  ```
  Deprecation: true
  Sunset: Sat, 31 Dec 2026 00:00:00 GMT
  ```

---

## 9. Rate Limiting

| Level | Limit | Scope |
|-----|---------|-------|
| Public endpoint | 60 req/min | per IP |
| Authenticated endpoint | 300 req/min | per user |
| Admin endpoint | 600 req/min | per user |
| API Key endpoint | 1000 req/min | per key |
| Auth endpoint (OTP/Login) | 10 req/min | per IP |

### Response Headers on Rate Limit
```
X-RateLimit-Limit: 300
X-RateLimit-Remaining: 45
X-RateLimit-Reset: 1719651600
```

When the limit is reached:
- HTTP `429 Too Many Requests`
- Body: `{"success": false, "error": {"code": "RATE_LIMIT_EXCEEDED", ...}}`
- Header: `Retry-After: 47` (seconds)

---

## 10. Idempotency

For financial operations (payment, deducting balance), the Frontend must send an `Idempotency-Key`:

```
Idempotency-Key: uuid-v4-generated-by-client
```

- If the same key is sent again, the previous response is returned (without re-executing the operation)
- Idempotency key storage TTL: 24 hours

---

## 11. File Upload

For file uploads, a **Pre-signed URL** is used:

```
Step 1: POST /api/v1/media/upload/presign
Body: { "filename": "product.jpg", "content_type": "image/jpeg", "file_size": 204800 }

Response:
{
  "upload_url": "https://storage.example.com/presigned-url...",
  "asset_id": "uuid",
  "expires_at": "2026-06-29T09:15:00Z"
}

Step 2: PUT {upload_url} (Direct upload to storage)

Step 3: POST /api/v1/media/upload/confirm
Body: { "asset_id": "uuid" }
```

---

## 12. WebSocket / Real-time

For real-time information (order status, notifications):

```
WSS: wss://api.store.com/ws?token=<access_token>
```

### Message Protocol
```json
{
  "type": "notification",
  "event": "order.status_changed",
  "payload": {
    "order_id": "uuid",
    "new_status": "shipped"
  },
  "timestamp": "2026-06-29T09:00:00Z"
}
```

### Real-time Event Types
| Event | Description |
|-------|-------|
| `notification.new` | New notification |
| `order.status_changed` | Order status changed |
| `inventory.low_stock` | Low stock alert (Admin) |
| `payment.confirmed` | Payment confirmed |

---

## 13. CORS Policy

| Origin | Allowed |
|--------|------|
| `https://*.commercecore.com` | ✅ |
| `https://localhost:3000` | ✅ (Development only) |
| Others | ❌ |

```
Access-Control-Allow-Origin: https://store.commercecore.com
Access-Control-Allow-Methods: GET, POST, PUT, PATCH, DELETE, OPTIONS
Access-Control-Allow-Headers: Authorization, Content-Type, X-API-Key, X-Tenant-ID, Idempotency-Key
Access-Control-Allow-Credentials: true
Access-Control-Max-Age: 86400
```

---

## 14. Compression

- The server supports **gzip** and **br (Brotli)**
- The client should send the following header:
  ```
  Accept-Encoding: gzip, br
  ```

---

## 15. Health Check

```
GET /health
Response: { "status": "ok", "version": "1.0.0", "timestamp": "2026-06-29T09:00:00Z" }

GET /health/ready
Response: { "status": "ready", "database": "ok", "redis": "ok", "storage": "ok" }
```
