[⬅️ Back to Main Guide](../README.md) | [📋 Developer Index](./19_index.md)

# Deployment Guide & Environment Setup

> **Target Audience**: DevOps and Developers setting up a new environment  
> **Objective**: Comprehensive guide to setting up development, staging, and production environments

---

## 1. Prerequisites

### Required Tools
```bash
# Minimum versions
Node.js >= 20.0.0  (or Python >= 3.12)
npm >= 10.0.0
Docker >= 24.0.0
Docker Compose >= 2.20.0
Git >= 2.40.0
```

---

## 2. Development Environment (Local)

### Project Structure
```
shop/
├── apps/
│   ├── api/              ← Backend application
│   ├── storefront/       ← Customer-facing Next.js
│   ├── admin/            ← Admin panel Next.js
│   └── vendor/           ← Vendor portal Next.js
├── packages/
│   ├── shared/           ← Shared types, utilities
│   ├── ui/               ← Shared UI components
│   └── config/           ← Shared config (ESLint, TS)
├── docs/                 ← This documentation
├── docker-compose.yml
└── .env.example
```

### Setup with Docker Compose

```yaml
# docker-compose.yml
version: '3.9'

services:
  postgres:
    image: pgvector/pgvector:pg16
    environment:
      POSTGRES_DB: commerce_dev
      POSTGRES_USER: dev_user
      POSTGRES_PASSWORD: dev_password
    ports:
      - "5432:5432"
    volumes:
      - postgres_data:/var/lib/postgresql/data

  redis:
    image: redis:7-alpine
    ports:
      - "6379:6379"
    command: redis-server --save 60 1

  minio:
    image: minio/minio
    command: server /data --console-address ":9001"
    environment:
      MINIO_ROOT_USER: minioadmin
      MINIO_ROOT_PASSWORD: minioadmin
    ports:
      - "9000:9000"
      - "9001:9001"
    volumes:
      - minio_data:/data

  mailhog:
    image: mailhog/mailhog
    ports:
      - "1025:1025"   # SMTP
      - "8025:8025"   # Web UI

  meilisearch:
    image: getmeili/meilisearch:latest
    ports:
      - "7700:7700"
    environment:
      MEILI_MASTER_KEY: dev_master_key
    volumes:
      - meilisearch_data:/meili_data

volumes:
  postgres_data:
  minio_data:
  meilisearch_data:
```

```bash
# Start infrastructure services
docker compose up -d postgres redis minio mailhog meilisearch

# Check status
docker compose ps
```

### Environment Variables

```bash
# Copy env example
cp .env.example .env.development

# Fill in the variables
```

```env
# .env.development

# Application
NODE_ENV=development
PORT=3000
API_BASE_URL=http://localhost:3000

# Database
DATABASE_URL=postgresql://dev_user:dev_password@localhost:5432/commerce_dev
DATABASE_MAX_CONNECTIONS=20

# Redis
REDIS_URL=redis://localhost:6379

# Storage (MinIO)
STORAGE_ENDPOINT=http://localhost:9000
STORAGE_BUCKET=commerce-dev
STORAGE_ACCESS_KEY=minioadmin
STORAGE_SECRET_KEY=minioadmin
CDN_BASE_URL=http://localhost:9000/commerce-dev

# JWT
JWT_PRIVATE_KEY_PATH=./keys/private.pem
JWT_PUBLIC_KEY_PATH=./keys/public.pem
JWT_ACCESS_TOKEN_EXPIRY=15m
JWT_REFRESH_TOKEN_EXPIRY=30d

# Search
MEILISEARCH_URL=http://localhost:7700
MEILISEARCH_MASTER_KEY=dev_master_key

# Email (Development: Mailhog)
EMAIL_PROVIDER=smtp
SMTP_HOST=localhost
SMTP_PORT=1025
SMTP_FROM=noreply@dev.store.com

# SMS (Development: Log to console)
SMS_PROVIDER=console

# Payment Gateways (Sandbox)
ZARINPAL_MERCHANT_ID=sandbox_merchant_id
ZARINPAL_SANDBOX=true

# AI
OPENAI_API_KEY=sk-...

# Exchange Rates
EXCHANGE_RATE_API_KEY=...
EXCHANGE_RATE_PROVIDER=openexchangerates

# Tenant (Development default)
DEFAULT_TENANT_SLUG=dev-store
```

### Installation and Execution

```bash
# 1. Install dependencies
npm install

# 2. Generate JWT key pair
mkdir -p keys
openssl genrsa -out keys/private.pem 2048
openssl rsa -in keys/private.pem -pubout -out keys/public.pem

# 3. Database Migration
npm run db:migrate

# 4. Seed initial data
npm run db:seed

# 5. Create MinIO bucket
npm run storage:setup

# 6. Run the application
npm run dev
```

---

## 3. Database Migrations

### Recommended Tools
- Node.js: **Prisma Migrate** or **Knex Migrations**
- Python: **Alembic**

### Key Commands

```bash
# Create a new migration
npm run db:migration:create -- --name add_vendor_rating

# Run pending migrations
npm run db:migrate

# Rollback last migration
npm run db:migrate:rollback

# Migration status
npm run db:migrate:status

# Full database reset (dev only)
npm run db:reset

# Seed
npm run db:seed

# Specific seed
npm run db:seed -- --fixture vendors
```

### Initial Migration Order

```
001_create_tenants
002_create_users_and_roles
003_create_permissions
004_create_sessions_and_otp
005_create_categories
006_create_products_and_variants
007_create_inventory
008_create_carts
009_create_orders
010_create_payments
011_create_shipping
012_create_notifications
013_create_promotions
014_create_b2b
015_create_wallets_and_loyalty
016_create_gift_cards
017_create_returns
018_create_subscriptions
019_create_vendors_marketplace
020_create_media
021_create_translations
022_create_tax_and_invoices
023_create_ai_infra
024_create_analytics
025_add_indexes_and_constraints
026_enable_pgvector_extension
```

---

## 4. Seed Data

```bash
# Initial seed content
npm run db:seed

# Seed data includes:
# - 2 tenants (dev-store, b2b-store)
# - 1 super admin user
# - 1 tenant admin per tenant
# - 5 main categories
# - 20 sample products with variants
# - 3 promotions/coupons
# - 1 active vendor
# - 1 active B2B company
# - List of Iranian provinces and cities
# - Iranian tax rules (VAT 9%)
# - Initial exchange rates
```

---

## 5. Staging Environment

### Differences from Development
- **Real domains**: `api.staging.store.com`, `app.staging.store.com`
- **Real SSL**: Let's Encrypt
- **Production-like database**: PostgreSQL with read replica
- **Real email delivery**: But to a test inbox
- **Payment gateway sandbox**: Real gateway sandboxes

### Deployment to Staging (CI/CD)

```yaml
# .github/workflows/deploy-staging.yml
on:
  push:
    branches: [main]

jobs:
  deploy:
    steps:
      - name: Build Docker image
        run: docker build -t registry.example.com/api:${{ github.sha }} .
      
      - name: Push to registry
        run: docker push registry.example.com/api:${{ github.sha }}
      
      - name: Deploy to staging
        run: |
          kubectl set image deployment/api \
            api=registry.example.com/api:${{ github.sha }} \
            -n staging
      
      - name: Wait for rollout
        run: kubectl rollout status deployment/api -n staging
      
      - name: Run smoke tests
        run: npm run test:smoke -- --env staging
```

---

## 6. Production Environment

### Production Considerations

- [ ] `NODE_ENV=production`
- [ ] Debug logs disabled
- [ ] Real payment gateway credentials (not sandbox)
- [ ] Real SMS gateway
- [ ] Real CDN
- [ ] Database SSL connection
- [ ] Secrets from Vault or Kubernetes Secrets
- [ ] Health check endpoints enabled
- [ ] Graceful shutdown implemented

### Kubernetes Deployment (Example)

```yaml
# k8s/api-deployment.yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: api
  namespace: production
spec:
  replicas: 3
  strategy:
    type: RollingUpdate
    rollingUpdate:
      maxSurge: 1
      maxUnavailable: 0
  template:
    spec:
      containers:
        - name: api
          image: registry.example.com/api:latest
          resources:
            requests:
              cpu: "500m"
              memory: "512Mi"
            limits:
              cpu: "2000m"
              memory: "2Gi"
          readinessProbe:
            httpGet:
              path: /health/ready
              port: 3000
            initialDelaySeconds: 10
            periodSeconds: 5
          livenessProbe:
            httpGet:
              path: /health
              port: 3000
            initialDelaySeconds: 30
            periodSeconds: 10
          envFrom:
            - secretRef:
                name: api-secrets
            - configMapRef:
                name: api-config
```

### Zero-Downtime Deployment
1. Build and push new image
2. Rolling update with `maxUnavailable: 0`
3. Health checks confirm new pod is ready
4. Graceful shutdown: `SIGTERM` → drain connections → exit (timeout: 30s)

---

## 7. Monitoring Stack

```
Application → Prometheus (metrics scrape)
           → Loki (log aggregation)
           → Grafana (dashboards)
           → Alertmanager → PagerDuty/Telegram
```

### Grafana Dashboards (Default)
1. **API Performance**: response times, error rates, RPS
2. **Business KPIs**: orders/hour, revenue, cart abandonment
3. **Infrastructure**: CPU, memory, DB connections, Redis memory
4. **Queue Health**: job queue lengths, processing times

---

## 8. Backup Strategy

| Type | Frequency | Retention | Storage Location |
|-----|---------|-----------|-----------|
| DB Full Backup | Daily | 30 days | S3 Glacier |
| DB Incremental | Hourly | 7 days | S3 Standard |
| Media Assets | Weekly sync | Unlimited | S3 + S3 Cross-Region |
| Config/Secrets | On change | Unlimited | Git (encrypted) |

```bash
# Manual backup
pg_dump -Fc -h $DB_HOST -U $DB_USER $DB_NAME > backup-$(date +%Y%m%d).dump

# Restore
pg_restore -h $DB_HOST -U $DB_USER -d $DB_NAME backup-20260629.dump
```
