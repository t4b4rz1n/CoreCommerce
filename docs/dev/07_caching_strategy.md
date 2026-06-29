[⬅️ Back to Main Guide](../README.md) | [📋 Developer Index](./19_index.md)

# Caching Strategy

> **Target Audience**: Backend and DevOps Developers  
> **Objective**: Exactly define what is cached, for how long, and with what strategy

---

## 1. General Principles

- **Cache-Aside Pattern**: Application checks cache; on miss, fetches from DB and caches it.
- **Write-Through**: When writing to the DB, the cache is updated simultaneously (not just invalidated).
- **Event-Driven Invalidation**: When data changes, associated cache entries are deleted.
- **Multi-Level Cache**: CDN → Redis → DB

---

## 2. Redis Key Naming Convention

```
{prefix}:{tenant_id}:{entity}:{id}[:{qualifier}]
```

**Examples:**
```
tenant:config:uuid-tenant-id                    → tenant config
product:detail:tenant-id:product-uuid           → product details
product:list:tenant-id:category-uuid:page-1     → product list
session:user:user-uuid                          → user session
rate-limit:login:ip:1.2.3.4                    → login rate limit
exchange-rate:IRR:USD                           → exchange rate
```

---

## 3. Complete Cache Items Table

### 🏢 Tenant & Configuration

| Key | TTL | Content | Invalidation |
|------|-----|-------|-------------|
| `tenant:config:{tenant_id}` | 5 min | Full tenant config (settings JSONB) | On `tenant.updated` event |
| `tenant:domain:{domain}` | 5 min | Domain to tenant_id mapping | On domain change |
| `tenant:locales:{tenant_id}` | 1 hour | List of active locales | On locale change |
| `tenant:currencies:{tenant_id}` | 1 hour | List of active currencies | On currency change |

---

### 🔐 Auth & Sessions

| Key | TTL | Content | Invalidation |
|------|-----|-------|-------------|
| `session:refresh:{token_hash}` | 30 days | user_id + tenant_id | On logout |
| `session:blacklist:{access_token_jti}` | 15 min | Identifies a revoked token | After token expires |
| `user:permissions:{user_id}:{tenant_id}` | 15 min | User permissions array | On role change |
| `rate:login:ip:{ip}` | 15 min | Failed attempt count | Reset after timeout |
| `rate:otp:{recipient}` | 2 min | Last OTP timestamp | Auto-expire |
| `otp:daily-count:{phone}` | 24 hours | Number of OTPs sent today | Auto-expire |

---

### 📦 Product Catalog

| Key | TTL | Content | Invalidation |
|------|-----|-------|-------------|
| `product:detail:{tenant_id}:{product_id}` | 10 min | Full product details | On `product.updated` |
| `product:list:{tenant_id}:{category_id}:{filters_hash}:{page}` | 5 min | Filtered product list | On category/product change |
| `product:featured:{tenant_id}` | 30 min | Homepage featured products | On product pin/unpin |
| `product:price:{tenant_id}:{variant_id}` | 2 min | Final price + active discounts | On promotion change |
| `product:stock:{tenant_id}:{variant_id}` | 30 sec | `available_quantity` | On every inventory change |
| `category:tree:{tenant_id}` | 30 min | Hierarchical category tree | On category change |
| `category:detail:{tenant_id}:{category_id}` | 15 min | Category details | On category update |
| `brand:list:{tenant_id}` | 1 hour | List of brands | On brand change |

---

### 💰 Pricing & Promotions

| Key | TTL | Content | Invalidation |
|------|-----|-------|-------------|
| `promotion:active:{tenant_id}` | 2 min | Active promotions list | On promotion create/update/expire |
| `coupon:validate:{tenant_id}:{code}` | 1 min | Coupon information | On coupon change |
| `exchange-rate:{from}:{to}` | 6 hours | Currency exchange rate | On `sync_exchange_rates` job |

---

### 📊 Reporting & Analytics

| Key | TTL | Content | Invalidation |
|------|-----|-------|-------------|
| `report:sales:summary:{tenant_id}:{date}` | 1 hour | Daily sales summary | On `daily_sales_aggregation` |
| `report:top-products:{tenant_id}:{period}` | 1 hour | Best-selling products | On aggregation run |

---

### 🔍 Search

| Key | TTL | Content | Invalidation |
|------|-----|-------|-------------|
| `search:autocomplete:{tenant_id}:{query}` | 5 min | Autocomplete results | On product change |
| `search:results:{tenant_id}:{query_hash}` | 2 min | Search results | On product index change |
| `search:facets:{tenant_id}:{category_id}` | 10 min | Available facets | On product change |

---

### 🤖 AI & Recommendations

| Key | TTL | Content | Invalidation |
|------|-----|-------|-------------|
| `ai:recommendations:{tenant_id}:{user_id}` | 1 hour | Recommended products list | On new purchase or explicit refresh |
| `ai:similar:{tenant_id}:{product_id}` | 2 hours | Similar products | On embedding update |

---

### 👤 Customer & CRM

| Key | TTL | Content | Invalidation |
|------|-----|-------|-------------|
| `loyalty:summary:{tenant_id}:{user_id}` | 5 min | Points + tier | On points change |
| `wallet:balance:{tenant_id}:{user_id}` | 30 sec | Wallet balance | On every transaction |

---

### 🌍 Localization

| Key | TTL | Content | Invalidation |
|------|-----|-------|-------------|
| `translation:{entity_type}:{entity_id}:{locale}` | 30 min | Entity field translations | On translation save |
| `locale:config:{locale}` | 1 hour | Locale settings (calendar, number format) | Manual |

---

## 4. Cache Invalidation Strategies

### Strategy 1: Event-Driven Invalidation (Recommended)

```
Event: product.updated (product_id: "abc")
  → Cache invalidation worker
  → DEL product:detail:{tenant_id}:abc
  → DEL product:list:{tenant_id}:* (pattern delete)
  → DEL category:tree:{tenant_id} (if category changed)
```

**Note**: Pattern deletes (SCAN + DEL) must be used with caution. It is often better to expire keys with short TTLs.

### Strategy 2: TTL-Based Expiration
For data where 100% real-time consistency is not critical (e.g., product lists), a short TTL is sufficient.

### Strategy 3: Tag-Based Invalidation
```javascript
// When caching
await redis.set(key, value, 'EX', 600);
await redis.sadd(`tag:product:{product_id}`, key); // Register under a tag

// When invalidating
const keys = await redis.smembers(`tag:product:{product_id}`);
await redis.del(...keys, `tag:product:{product_id}`);
```

---

## 5. CDN Caching

### Cache-Control Headers

| Content Type | Cache-Control | Stale-While-Revalidate |
|-----------|--------------|----------------------|
| Static assets (JS/CSS) | `public, max-age=31536000, immutable` | - |
| Product images | `public, max-age=86400` | `stale-while-revalidate=3600` |
| Public API (product list) | `public, max-age=60, s-maxage=300` | `stale-while-revalidate=60` |
| Private API (orders) | `private, no-store` | - |
| HTML pages | `public, max-age=0, s-maxage=3600` | `stale-while-revalidate=300` |

### CDN Cache Invalidation
```bash
# Cloudflare API - purge specific files
curl -X POST "https://api.cloudflare.com/client/v4/zones/{zone_id}/purge_cache" \
  -H "Authorization: Bearer {token}" \
  -d '{"files": ["https://cdn.store.com/products/uuid/medium.webp"]}'
```

---

## 6. Redis Memory Management

### maxmemory-policy
```
maxmemory 2gb
maxmemory-policy allkeys-lru
```

### Memory Estimation

| Key Type | Estimated Count | Size | Total |
|------|-------------|------|-----|
| Product details | 10,000 | ~5KB | ~50MB |
| Sessions | 50,000 | ~200B | ~10MB |
| Stock levels | 50,000 | ~50B | ~2.5MB |
| Rate limits | 10,000 | ~20B | ~200KB |
| Translations | 100,000 | ~500B | ~50MB |
| **Estimated Total** | | | **~115MB** |

---

## 7. Important Notes for Developers

### ❌ Common Mistakes

1. **Cache Stampede**: When a popular cache entry expires, thousands of concurrent requests hit the DB.
   - Solution: **Probabilistic early expiration** or **mutex lock** during cache rebuild.

2. **Cache Poisoning**: Caching error responses.
   - Never cache error responses.

3. **Stale Data for Critical Entities**: Inventory and wallet balances must not be stale.
   - `product:stock` → TTL: 30 seconds
   - `wallet:balance` → TTL: 30 seconds
   - At checkout: **Always read directly from the DB** (bypass cache).

4. **Over-caching**: Caching everything leads to inconsistency.
   - Financial and security data (session blacklist) must be fresh.

### ✅ Correct Pattern (Cache-Aside)

```javascript
async function getProduct(tenantId, productId) {
  const cacheKey = `product:detail:${tenantId}:${productId}`;
  
  // 1. Check cache
  const cached = await redis.get(cacheKey);
  if (cached) return JSON.parse(cached);
  
  // 2. Cache miss → query DB
  const product = await db.products.findOne({
    where: { id: productId, tenant_id: tenantId }
  });
  
  if (!product) return null;
  
  // 3. Store in cache
  await redis.setex(cacheKey, 600, JSON.stringify(product)); // 10 min TTL
  
  return product;
}
```

```javascript
async function updateProduct(tenantId, productId, data) {
  // 1. Update DB
  await db.products.update(data, { where: { id: productId } });
  
  // 2. Invalidate cache immediately
  await redis.del(`product:detail:${tenantId}:${productId}`);
  
  // 3. Emit event (async workers handle further invalidation)
  await eventBus.emit('product.updated', { product_id: productId, tenant_id: tenantId });
}
```
