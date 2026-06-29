[⬅️ Back to Main Guide](../README.md) | [📋 Developer Index](./19_index.md)

# Performance Benchmarks & SLA

> **Target Audience**: Backend, Frontend, DevOps  
> **Objective**: Define expected performance metrics and key benchmarks

---

## 1. SLA (Service Level Agreements)

| Metric | Target | Critical |
|-------|------|--------|
| **Uptime** | ≥ 99.9% (8.7h downtime/year) | < 99.5% |
| **API Response Time P50** | < 100ms | > 500ms |
| **API Response Time P95** | < 500ms | > 2000ms |
| **API Response Time P99** | < 2000ms | > 5000ms |
| **Checkout Success Rate** | ≥ 99% | < 95% |
| **Payment Callback Processing** | < 2 seconds | > 10 seconds |
| **Search Response** | < 300ms | > 1000ms |
| **Image Load (CDN)** | < 200ms | > 1000ms |
| **Job Queue Latency** | < 30 seconds | > 5 minutes |
| **Error Rate** | < 0.1% | > 1% |

---

## 2. Performance Targets per Endpoint

### Storefront Endpoints (Public)

| Endpoint | P50 | P95 | Max RPS |
|----------|-----|-----|---------|
| `GET /api/v1/products` | 50ms | 200ms | 1000 |
| `GET /api/v1/products/{id}` | 30ms | 100ms | 2000 |
| `GET /api/v1/search` | 100ms | 400ms | 500 |
| `GET /api/v1/categories` | 20ms | 80ms | 1000 |
| `GET /api/v1/search/autocomplete` | 50ms | 150ms | 500 |

### Cart & Checkout

| Endpoint | P50 | P95 | Max RPS |
|----------|-----|-----|---------|
| `POST /api/v1/cart/items` | 50ms | 200ms | 500 |
| `GET /api/v1/cart` | 30ms | 100ms | 1000 |
| `POST /api/v1/cart/coupons` | 80ms | 300ms | 200 |
| `POST /api/v1/checkout/initiate` | 200ms | 800ms | 100 |
| `POST /api/v1/checkout/payment/callback` | 100ms | 500ms | 200 |

### Auth

| Endpoint | P50 | P95 | Max RPS |
|----------|-----|-----|---------|
| `POST /api/v1/auth/login` | 100ms | 300ms | 200 |
| `POST /api/v1/auth/otp/send` | 500ms | 2000ms | 50 |
| `POST /api/v1/auth/otp/verify` | 50ms | 200ms | 200 |
| `POST /api/v1/auth/refresh` | 20ms | 50ms | 1000 |

### Admin Panel

| Endpoint | P50 | P95 |
|----------|-----|-----|
| `GET /api/v1/admin/orders` | 100ms | 500ms |
| `GET /api/v1/admin/reports/sales` | 200ms | 1000ms |
| `GET /api/v1/admin/reports/inventory` | 200ms | 800ms |
| `POST /api/v1/admin/reports/rebuild` | Async | - |

---

## 3. Database Query Performance

| Query | Target | Max Acceptable |
|-------|--------|---------------|
| Product by ID (PK lookup) | < 5ms | 20ms |
| Product list with filters | < 50ms | 200ms |
| Order list for customer | < 20ms | 100ms |
| Daily aggregation query | < 500ms | 2000ms |
| Search in translations | < 30ms | 150ms |
| Inventory check (single variant) | < 5ms | 20ms |

### Query Optimization Checklist
- [ ] All `WHERE tenant_id = $1 AND ...` conditions have a composite index
- [ ] `EXPLAIN ANALYZE` run for every frequently used query
- [ ] No `N+1 query` issues in lists (use JOINs or DataLoader)
- [ ] Pagination is always `LIMIT + OFFSET` or cursor-based
- [ ] Long-running queries (> 5s) are cancelled with a timeout

---

## 4. Concurrent Load Scenarios

### Scenario 1: Flash Sale
**Description**: 1000 concurrent users trying to buy a limited-stock product
**Goal**:
- Zero oversells (inventory must not drop below zero)
- P95 checkout response < 2000ms
- Error rate < 5%
**Mechanism**: Optimistic lock on inventory + database transaction

### Scenario 2: End of Month (Peak Traffic)
**Description**: 500 concurrent users browsing and 50 checking out
**Goal**:
- P95 browse < 300ms
- P95 checkout < 1500ms

### Scenario 3: Bulk Notification Dispatch
**Description**: Sending 100,000 emails/SMS for a campaign
**Goal**:
- Queue processing < 30 minutes
- Zero messages lost

---

## 5. Frontend Performance Targets

| Metric | Target | Measurement Tool |
|-------|------|----------------|
| **LCP** (Largest Contentful Paint) | < 2.5s | Lighthouse, Core Web Vitals |
| **FID** (First Input Delay) | < 100ms | Core Web Vitals |
| **CLS** (Cumulative Layout Shift) | < 0.1 | Core Web Vitals |
| **TTFB** (Time to First Byte) | < 800ms | WebPageTest |
| **Bundle Size (JS)** | < 200KB gzipped (initial) | Webpack Bundle Analyzer |
| **Image Load** | WebP, srcset, lazy loading | Lighthouse |
| **Lighthouse Score** | ≥ 90 (Performance) | Lighthouse CI |

### Frontend Optimization Checklist
- [ ] SSG for public pages (Home, Product, Category)
- [ ] SSR for dynamic pages with SEO requirements
- [ ] ISR (Incremental Static Regeneration) with appropriate revalidate times
- [ ] Image optimization using Next.js `<Image>` component
- [ ] Lazy loading for components below the fold
- [ ] Code splitting per route
- [ ] Critical CSS inlined
- [ ] Font preloading
- [ ] Preconnect to CDN and API domains

---

## 6. Monitoring & Alerting

### Metrics to Collect

**Application Metrics** (Prometheus):
```
http_requests_total{method, path, status, tenant}
http_request_duration_seconds{method, path, quantile}
db_query_duration_seconds{query_name}
cache_hit_ratio{cache_name}
queue_job_duration_seconds{queue, job_type}
queue_jobs_waiting{queue}
payment_attempts_total{gateway, status}
```

**Business Metrics**:
```
orders_created_total{tenant}
orders_revenue_total{tenant, currency}
cart_abandonment_rate{tenant}
search_queries_total{tenant}
active_subscriptions_gauge{tenant}
```

### Alerting Rules (Prometheus/Grafana)

```yaml
groups:
  - name: critical
    rules:
      - alert: HighErrorRate
        expr: rate(http_requests_total{status=~"5.."}[5m]) > 0.01
        for: 2m
        labels:
          severity: critical

      - alert: SlowAPIResponse
        expr: histogram_quantile(0.95, rate(http_request_duration_seconds_bucket[5m])) > 2
        for: 3m
        labels:
          severity: warning

      - alert: QueueBacklog
        expr: queue_jobs_waiting > 1000
        for: 5m
        labels:
          severity: warning

      - alert: DatabaseConnectionHigh
        expr: pg_pool_active_connections / pg_pool_max_connections > 0.9
        for: 5m
        labels:
          severity: critical
```

---

## 7. Capacity Planning

| Traffic Level | Orders/day | Concurrent Users | Infrastructure |
|-----------|------------|--------------|----------------|
| Small | < 100 | < 50 | 2 vCPU, 4GB RAM, Single DB |
| Medium | 100-1000 | 50-500 | 4 vCPU, 8GB RAM, DB + Read Replica |
| Large | 1000-10000 | 500-2000 | 8+ vCPU, 16GB RAM, PgBouncer, Redis Cluster |
| Enterprise | > 10000 | > 2000 | Kubernetes, Multiple pods, Dedicated DB |

### Database Size Estimation (per 1000 orders/month)

| Table | Monthly Growth |
|------|-----------|
| orders | ~500KB |
| order_items | ~2MB |
| inventory_movements | ~1MB |
| notifications | ~5MB |
| ai_behavior_logs | ~10MB |
| wallet_transactions | ~200KB |
| **Estimated Total** | **~20MB/month** |
