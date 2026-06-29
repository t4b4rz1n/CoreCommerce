[⬅️ Back to Main Guide](../README.md) | [📋 Developer Index](./19_index.md)

# Architecture Overview

> **Target Audience**: DevOps Team, Architects, and Senior Developers  
> **Objective**: Diagram and explanation of the overall system architecture

---

## 1. Architectural Principles

- **Monorepo**: Backend code resides in a single main repository
- **Modular Monolith** (Phase 1): A single application with distinct modules (not microservices)
- **Internal Event-Driven**: Inter-module communication via an event bus
- **API-First**: All logic is exposed via APIs
- **Multi-Tenant**: Single installation, multiple stores (tenant isolation using `tenant_id`)
- **Cloud-Native**: Deployable on Kubernetes or Docker Compose

---

## 2. High-Level System Overview

```
┌─────────────────────────────────────────────────────────────────────┐
│                          CLIENT LAYER                               │
├────────────────┬────────────────┬───────────────┬───────────────────┤
│  Storefront    │  Admin Panel   │ Vendor Portal │  Mobile App       │
│  (Next.js)     │  (Next.js)     │  (Next.js)    │  (React Native)   │
└───────┬────────┴───────┬────────┴───────┬───────┴─────────┬─────────┘
        │                │                │                 │
        └────────────────┴────────────────┴─────────────────┘
                                  │
                    ┌─────────────▼────────────┐
                    │       CDN / WAF           │
                    │  (Cloudflare / Fastly)    │
                    └─────────────┬────────────┘
                                  │
                    ┌─────────────▼────────────┐
                    │       API Gateway         │
                    │  (Nginx / Caddy)          │
                    │  - Rate Limiting          │
                    │  - SSL Termination        │
                    │  - Tenant Routing         │
                    └─────────────┬────────────┘
                                  │
        ┌─────────────────────────▼─────────────────────────┐
        │                 APPLICATION LAYER                  │
        │              (Node.js / Python / Go)               │
        │                                                    │
        │  ┌──────────┐  ┌──────────┐  ┌──────────────────┐ │
        │  │  REST    │  │ GraphQL  │  │   WebSocket      │ │
        │  │  API     │  │  API     │  │   (Realtime)     │ │
        │  └────┬─────┘  └────┬─────┘  └────────┬─────────┘ │
        │       └──────────────┴─────────────────┘          │
        │                      │                             │
        │          ┌───────────▼───────────┐                 │
        │          │    Module Router       │                 │
        │          │ (Tenant Middleware)    │                 │
        │          └───────────┬───────────┘                 │
        │                      │                             │
        │   ┌──────────────────┼──────────────────────┐     │
        │   │                  │                       │     │
        │  ┌▼──────┐  ┌───────▼──────┐  ┌────────────▼┐    │
        │  │ IAM   │  │   Products   │  │   Orders    │    │
        │  │ Auth  │  │   Catalog    │  │   Billing   │    │
        │  └───────┘  └─────────────┘  └─────────────┘    │
        │  ┌─────────┐  ┌────────────┐  ┌───────────────┐  │
        │  │ CRM     │  │ Inventory  │  │  Shipping     │  │
        │  │ Loyalty │  │            │  │  Fulfillment  │  │
        │  └─────────┘  └────────────┘  └───────────────┘  │
        │  ┌─────────┐  ┌────────────┐  ┌───────────────┐  │
        │  │ Search  │  │   CMS/SEO  │  │  AI / ML      │  │
        │  │ Discovery│  │            │  │  Infra        │  │
        │  └─────────┘  └────────────┘  └───────────────┘  │
        └───────────────────────┬────────────────────────────┘
                                │
        ┌───────────────────────▼────────────────────────────┐
        │                  DATA LAYER                         │
        │                                                     │
        │  ┌──────────────┐  ┌──────────┐  ┌──────────────┐  │
        │  │  PostgreSQL  │  │  Redis   │  │  Object      │  │
        │  │  (Primary DB)│  │  (Cache  │  │  Storage     │  │
        │  │              │  │  +Queue) │  │  (S3/Minio)  │  │
        │  └──────────────┘  └──────────┘  └──────────────┘  │
        │  ┌──────────────┐  ┌────────────────────────────┐   │
        │  │  pgvector    │  │  Elasticsearch / Meilisearch│  │
        │  │  (AI embed)  │  │  (Full-text Search)         │  │
        │  └──────────────┘  └────────────────────────────┘   │
        └─────────────────────────────────────────────────────┘
                                │
        ┌───────────────────────▼────────────────────────────┐
        │               EXTERNAL SERVICES                     │
        │                                                     │
        │  ┌────────────┐  ┌──────────┐  ┌──────────────┐   │
        │  │  Payment   │  │  SMS     │  │  Email       │   │
        │  │  Gateways  │  │  (Twilio/│  │  (SendGrid/  │   │
        │  │  (Stripe...)│  │  Local)  │  │  PostMark)   │   │
        │  └────────────┘  └──────────┘  └──────────────┘   │
        │  ┌────────────┐  ┌──────────┐  ┌──────────────┐   │
        │  │  Shipping  │  │  OpenAI/ │  │  Local ID    │   │
        │  │  Carriers  │  │  Gemini  │  │  Verification│   │
        │  │  (FedEx...)│  │  (AI)    │  │              │   │
        │  └────────────┘  └──────────┘  └──────────────┘   │
        └─────────────────────────────────────────────────────┘
```

---

## 3. Technology Stack

### Backend
| Layer | Technology | Note |
|------|----------|-------|
| Runtime | Node.js (v20 LTS) or Python 3.12 | Node.js preferred for I/O-heavy |
| Framework | Fastify (Node) or FastAPI (Python) | Performance-first |
| ORM | Prisma (Node) or SQLAlchemy (Python) | |
| Task Queue | BullMQ (Node) or Celery (Python) | Background jobs |
| GraphQL | Mercurius (Node) or Strawberry (Python) | |

### Database
| Service | Version | Usage |
|-------|------|---------|
| PostgreSQL | 16+ | Primary data |
| pgvector | 0.7+ | Vector embeddings |
| Redis | 7+ | Cache, Sessions, Queue, Rate limit |
| Elasticsearch | 8+ | Full-text search (or Meilisearch) |

### Infrastructure
| Service | Usage |
|-------|---------|
| Docker + Compose | Local development |
| Kubernetes | Production deployment |
| Nginx / Caddy | Reverse proxy |
| MinIO / AWS S3 | Object storage |
| Cloudflare | CDN + WAF |

---

## 4. Request Lifecycle

```
1. Client Request
   ↓
2. CDN (cache hit → return immediately)
   ↓ (cache miss)
3. WAF (security check, rate limit per IP)
   ↓
4. Nginx (SSL termination, load balance)
   ↓
5. Application: Tenant Middleware
   → Read Host header
   → Lookup tenant in Redis cache (TTL: 5min)
   → If miss: query tenants table, cache result
   ↓
6. Auth Middleware
   → Extract Bearer token
   → Verify JWT signature
   → Load user + permissions (from Redis or DB)
   ↓
7. Route Handler (Module)
   → Business logic
   → DB queries (via ORM)
   ↓
8. Event Emission (async, non-blocking)
   → Push to Redis Streams / Queue
   ↓
9. Response (JSON envelope)
   ↓
10. Background Workers (async)
    → Consume events
    → Send notifications, update analytics, etc.
```

---

## 5. Multi-Tenant Data Isolation

### Strategy: Shared Database, Shared Schema + `tenant_id`

- Every table has a `tenant_id UUID NOT NULL` column
- All queries must include `WHERE tenant_id = $tenant_id`
- Composite Indexes: `(tenant_id, ..other_fields..)` for isolation

### Row-Level Security (Optional for extra security)
```sql
ALTER TABLE orders ENABLE ROW LEVEL SECURITY;
CREATE POLICY tenant_isolation ON orders
  USING (tenant_id = current_setting('app.current_tenant_id')::uuid);
```

### Enterprise Isolation
If `tenants.db_connection_string` has a value, a separate connection pool is used.

---

## 6. Caching Architecture

```
Request → Check Redis Cache
              │
       ┌──────┴──────┐
    Hit │             │ Miss
       ↓             ↓
  Return cached    Query PostgreSQL
  data directly    → Cache result
                   → Return data
```

### Cache Layers

| Layer | Content | TTL |
|------|-------|-----|
| **L1 - In-Memory** | Hot product data per request | Per-request |
| **L2 - Redis** | Tenant config, Auth sessions, Product pages, Exchange rates | 5s - 24h |
| **L3 - CDN** | Static assets, API responses (public endpoints) | 1min - 1year |

---

## 7. Background Job Architecture

```
Application → Redis Queue (BullMQ)
                    │
         ┌──────────┼──────────┐
         ↓          ↓          ↓
    Email Worker  SMS Worker  Analytics Worker
    (Notification) (Notification) (Reporting)
    
         ┌──────────┼──────────┐
         ↓          ↓          ↓
    AI Embedding  Inventory   Subscription
    Worker        Alert Worker Billing Worker
```

---

## 8. File Storage Architecture

```
Upload Flow:
Client → POST /media/upload/presign (App)
       ← Pre-signed URL (S3-compatible)
Client → PUT {presigned_url} (Direct to Storage)
Client → POST /media/upload/confirm (App)
       → Image Processing Job (Queue)
       → Background Worker: resize, convert to webp
       → Store variants in S3
       → Update DB: media_assets + media_asset_variants
       → CDN: auto-served from CDN origin

Serve Flow:
Client → https://cdn.store.com/tenants/{id}/products/{id}/medium.webp
       → CDN (cache hit → immediate)
       → CDN (miss → fetch from S3 origin, cache, return)
```

---

## 9. Search Architecture

```
Indexing (Async):
product.created / product.updated event
  → Search Worker
  → Build search document (name, desc, attrs, price, category)
  → Upsert in Elasticsearch/Meilisearch
  
Query:
GET /api/v1/search?q=laptop&filter[category]=electronics
  → Search Module
  → Query Elasticsearch (full-text + filters + facets)
  → Enrich with real-time price/stock from Redis
  → Return results
```

---

## 10. Database Connection Pooling

```
Application Instances (N pods)
        ↓
  PgBouncer (Connection Pooler)
  - Pool mode: transaction
  - Max connections to PostgreSQL: 100
  - Max client connections: 1000 per app instance
        ↓
  PostgreSQL Primary
        ↓ (replication)
  PostgreSQL Replica(s) → Read-only queries (reports, analytics)
```

---

## 11. Security Layers

```
Layer 1: CDN / WAF
  - DDoS protection
  - Bot detection
  - IP reputation filtering
  - Rate limiting (coarse-grained)

Layer 2: Application Gateway (Nginx)
  - SSL/TLS termination (TLS 1.3)
  - CORS enforcement
  - Security headers (CSP, HSTS, X-Frame-Options)

Layer 3: Application
  - JWT authentication
  - Permission-based authorization (RBAC)
  - Input validation / sanitization
  - Rate limiting (fine-grained, per user)
  - Idempotency enforcement
  - SQL injection prevention (ORM parameterized queries)

Layer 4: Database
  - Connection over SSL
  - Row-Level Security (optional)
  - Encrypted sensitive fields (payment tokens, API keys)
  - Automated backups (daily, 7-day retention)
```

---

## 12. Deployment Environments

| Environment | Description | Database | Infrastructure |
|------|-------|----------|---------------|
| `development` | Local developer environment | PostgreSQL local | Docker Compose |
| `staging` | Pre-release testing environment | PostgreSQL staging | Kubernetes (small) |
| `production` | Live environment | PostgreSQL HA + Replica | Kubernetes (HA) |

### Environment Variables
Each environment must have a `.env.{environment}` file. **NEVER** store secrets in the code repository.

```
DATABASE_URL=postgresql://user:pass@host:5432/dbname
REDIS_URL=redis://host:6379
JWT_SECRET=...
STORAGE_BUCKET=...
STORAGE_ENDPOINT=...
```
