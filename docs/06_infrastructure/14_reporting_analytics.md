[⬅️ Back to Main Guide](../README.md)

# Module 14: Reporting & Analytics

## 1. Module Overview & Objectives
The Reporting & Analytics module aggregates transactional data to construct dashboard reports, tracking revenue trends, operational metrics, and client activity logs. To avoid overloading live tables during checkout flows, the architecture uses pre-computed aggregation tables populated via async jobs, isolated by `tenant_id`.

---

## 2. Functional Requirements

### Sales Reporting
- **Revenue Reports**: Monitor Gross Sales, Net Sales (sales minus discounts/refunds), Shipping revenues, and Tax collections.
- **Product Sales Charts**: Track sales metrics per SKU and Category (quantity sold and values).
- **Customer Sales Metrics**: Identify top-spending buyers and trace average order value (AOV) shifts.
- **Conversion Metrics**: Analyze ratios between carts generated, checkouts initiated, and orders completed.

### Operational Reporting
- **Inventory Metrics**: Highlight low-stock SKUs, calculate stock turnover ratios, and estimate current inventory asset valuation.
- **Billing & Refund Metrics**: Audit success vs failure rates of gateway payments and monitor cumulative refund values.
- **Activity Logs Summary**: Check user login patterns and site usage indicators.

---

## 3. Database Schema (PostgreSQL Aggregation Tables)

```sql
-- Daily Sales Aggregations (Pre-computed summary)
CREATE TABLE daily_sales_aggregations (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id UUID NOT NULL,
    date DATE NOT NULL,
    total_orders INT DEFAULT 0 NOT NULL,
    successful_orders INT DEFAULT 0 NOT NULL,
    gross_revenue DECIMAL(15, 4) DEFAULT 0.0000 NOT NULL,
    net_revenue DECIMAL(15, 4) DEFAULT 0.0000 NOT NULL,
    tax_collected DECIMAL(15, 4) DEFAULT 0.0000 NOT NULL,
    shipping_collected DECIMAL(15, 4) DEFAULT 0.0000 NOT NULL,
    discounts_applied DECIMAL(15, 4) DEFAULT 0.0000 NOT NULL,
    refunds_processed DECIMAL(15, 4) DEFAULT 0.0000 NOT NULL,
    created_at TIMESTAMP WITH TIME ZONE DEFAULT CURRENT_TIMESTAMP NOT NULL,
    updated_at TIMESTAMP WITH TIME ZONE DEFAULT CURRENT_TIMESTAMP NOT NULL,
    CONSTRAINT uq_daily_sales_tenant UNIQUE (date, tenant_id)
);
CREATE INDEX idx_daily_sales_tenant ON daily_sales_aggregations(tenant_id, date);

-- Product Daily Sales Aggregations
CREATE TABLE product_daily_sales_aggregations (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id UUID NOT NULL,
    date DATE NOT NULL,
    variant_id UUID NOT NULL, -- References product_variants(id)
    units_sold INT DEFAULT 0 NOT NULL,
    gross_revenue DECIMAL(15, 4) DEFAULT 0.0000 NOT NULL,
    discounts_applied DECIMAL(15, 4) DEFAULT 0.0000 NOT NULL,
    created_at TIMESTAMP WITH TIME ZONE DEFAULT CURRENT_TIMESTAMP NOT NULL,
    CONSTRAINT uq_product_sales_date_tenant UNIQUE (date, variant_id, tenant_id)
);
CREATE INDEX idx_product_sales_date ON product_daily_sales_aggregations(tenant_id, date);

-- Category Daily Sales Aggregations
CREATE TABLE category_daily_sales_aggregations (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id UUID NOT NULL,
    date DATE NOT NULL,
    category_id UUID NOT NULL, -- References categories(id)
    units_sold INT DEFAULT 0 NOT NULL,
    gross_revenue DECIMAL(15, 4) DEFAULT 0.0000 NOT NULL,
    created_at TIMESTAMP WITH TIME ZONE DEFAULT CURRENT_TIMESTAMP NOT NULL,
    CONSTRAINT uq_category_sales_date_tenant UNIQUE (date, category_id, tenant_id)
);
```

---

## 4. API Specifications (REST)

| Method | Endpoint | Description | Auth Required |
|--------|----------|-------------|---------------|
| `GET`  | `/api/v1/admin/reports/sales/summary` | Get high-level billing summaries (revenue, AOV, tax) | Yes |
| `GET`  | `/api/v1/admin/reports/sales/products` | Retrieve list of products sorted by revenue | Yes |
| `GET`  | `/api/v1/admin/reports/inventory` | Retrieve stock health dashboard summary | Yes |
| `POST` | `/api/v1/admin/reports/rebuild` | Force recalculation of aggregations for specific dates | Yes |

---

## 5. Technical Pre-requisites & Checklist

- [ ] Select charts visual framework (e.g. Chart.js, Recharts, or Apache ECharts) for admin panel displays.
- [ ] Determine scheduled aggregation triggers (e.g., PostgreSQL stored procedures or scheduled application tasks running daily at 00:05 AM to aggregate the previous day's metrics).
- [ ] Establish fallback logic for custom date range queries (e.g. use real-time SQL queries for current day, and use aggregation tables for completed historical days).
