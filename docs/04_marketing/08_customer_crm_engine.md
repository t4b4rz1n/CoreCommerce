[⬅️ Back to Main Guide](../README.md)

# Module 8: Customer & CRM Engine

## 1. Module Overview & Objectives
The Customer & CRM Engine maps buyer behavior, logs product interactions, manages demographic data, and tracks customer financials like Customer Lifetime Value (CLV). It uses this intelligence to run dynamic user segmentation and compute RFM metrics (Recency, Frequency, Monetary) for marketing campaigns and custom experiences, isolated by `tenant_id`.

---

## 2. Functional Requirements

### Customer Management
- **Demographics Profile**: Manage birthdays, genders, contact preferences, and referral mappings.
- **Financial Profiling**: Rollup and track user-level metrics:
  - Total Orders Count.
  - Customer Lifetime Value (CLV - cumulative successful order totals).
  - Average Order Value (AOV).
  - Recency (days since last purchase).
- **Activity Tracking**: Log critical actions (views, searches, cart actions, logins) to record a user activity timeline.

### Customer Segmentation
- **Segment Types**:
  - Static: Manually assigned lists of users.
  - Dynamic: Query-based segments that auto-update (e.g., "VIP" defined as CLV > $1000, "Inactive" defined as no logins for 60 days).
- **Segment Filtering**: Build filter rules on demographics (location, age) and behavioral logs.

### CRM Analytics
- **RFM Analysis**: Calculate scores (scale of 1-5) for:
  - Recency: How recently did they buy?
  - Frequency: How often do they buy?
  - Monetary Value: How much do they spend?
- **Retention Analytics**: Dashboard stats monitoring churn indicators (e.g. drop in frequency score).

---

## 3. Database Schema (PostgreSQL)

```sql
-- Customer Profiles Table (Extends basic user login data)
CREATE TABLE customer_profiles (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id UUID NOT NULL,
    user_id UUID NOT NULL UNIQUE REFERENCES users(id) ON DELETE CASCADE,
    gender VARCHAR(20) NULL,
    birthdate DATE NULL,
    referral_code VARCHAR(50) NULL,
    referred_by_user_id UUID NULL REFERENCES users(id) ON DELETE SET NULL,
    lifetime_value DECIMAL(15, 4) DEFAULT 0.0000 NOT NULL,
    orders_count INT DEFAULT 0 NOT NULL,
    average_order_value DECIMAL(15, 4) DEFAULT 0.0000 NOT NULL,
    last_purchase_at TIMESTAMP WITH TIME ZONE NULL,
    created_at TIMESTAMP WITH TIME ZONE DEFAULT CURRENT_TIMESTAMP NOT NULL,
    updated_at TIMESTAMP WITH TIME ZONE DEFAULT CURRENT_TIMESTAMP NOT NULL
);
CREATE INDEX idx_customer_profiles_tenant ON customer_profiles(tenant_id);

-- Customer Segments Table
CREATE TABLE customer_segments (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id UUID NOT NULL,
    name VARCHAR(255) NOT NULL,
    description TEXT,
    type VARCHAR(50) DEFAULT 'dynamic' NOT NULL, -- 'dynamic', 'static'
    criteria JSONB DEFAULT '{}'::jsonb NOT NULL, -- e.g. {"min_clv": 1000, "days_inactive": 30}
    created_at TIMESTAMP WITH TIME ZONE DEFAULT CURRENT_TIMESTAMP NOT NULL,
    updated_at TIMESTAMP WITH TIME ZONE DEFAULT CURRENT_TIMESTAMP NOT NULL,
    CONSTRAINT uq_segments_name_tenant UNIQUE (name, tenant_id)
);

-- Segment Membership Table (Mainly for static or cached dynamic segments)
CREATE TABLE customer_segment_members (
    segment_id UUID NOT NULL REFERENCES customer_segments(id) ON DELETE CASCADE,
    user_id UUID NOT NULL REFERENCES users(id) ON DELETE CASCADE,
    PRIMARY KEY (segment_id, user_id)
);

-- Customer Activity Tracking Logs
CREATE TABLE customer_activities (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id UUID NOT NULL,
    user_id UUID NOT NULL REFERENCES users(id) ON DELETE CASCADE,
    activity_type VARCHAR(100) NOT NULL, -- 'product_view', 'cart_add', 'search_query', 'checkout_start', 'purchase'
    description TEXT,
    metadata JSONB DEFAULT '{}'::jsonb NOT NULL, -- e.g. product_id, search_term, ip_address
    created_at TIMESTAMP WITH TIME ZONE DEFAULT CURRENT_TIMESTAMP NOT NULL
);
CREATE INDEX idx_customer_activities_user ON customer_activities(user_id);
CREATE INDEX idx_customer_activities_type ON customer_activities(tenant_id, activity_type);

-- RFM Scores Table
CREATE TABLE customer_rfm_scores (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id UUID NOT NULL,
    user_id UUID NOT NULL UNIQUE REFERENCES users(id) ON DELETE CASCADE,
    recency_score INT NOT NULL,  -- Scale 1-5
    frequency_score INT NOT NULL, -- Scale 1-5
    monetary_score INT NOT NULL,  -- Scale 1-5
    overall_score INT NOT NULL, -- Weighted combination or string format e.g. 555, 125
    updated_at TIMESTAMP WITH TIME ZONE DEFAULT CURRENT_TIMESTAMP NOT NULL
);
```

---

## 4. API Specifications (REST)

| Method | Endpoint | Description | Auth Required |
|--------|----------|-------------|---------------|
| `GET`  | `/api/v1/admin/crm/customers` | Search and filter customer directory (CLV, RFM, city) | Yes |
| `GET`  | `/api/v1/admin/crm/customers/:id` | View detailed customer timeline and segments | Yes |
| `POST` | `/api/v1/admin/crm/segments` | Create a customer segment rule | Yes |
| `GET`  | `/api/v1/admin/crm/analytics/rfm` | Retrieve summary distribution of RFM segments | Yes |

---

## 5. Technical Pre-requisites & Checklist

- [ ] Choose background runner strategy (e.g. daily cron jobs) to recalculate CLV, AOV, and RFM scores to avoid loading production database indexes with real-time analytics.
- [ ] Install a GeoIP database library (e.g., MaxMind Reader) to geolocate customer activity logs.
- [ ] Define dynamic SQL query builder rules to safely resolve dynamic JSON segments without vulnerability to SQL injection.
