[⬅️ Back to Main Guide](../README.md)

# Module 17: Admin Dashboard

## 1. Module Overview & Objectives
The Admin Dashboard serves as the central control panel for store administrators, operational staff, and customer service teams. It provides dynamic management panels for daily store maintenance and a Business Intelligence (BI) view aggregating core revenue, fulfillment, customer retention, and product performance statistics, isolated by `tenant_id`.

---

## 2. Functional Requirements

### Management Panels
Admins must have access to dedicated management interfaces:
- **Products Panel**: CRUD interface for categories, brands, variants, dynamic attributes, digital download uploads, and inventory bindings.
- **Orders Panel**: Search and process orders, view tracking histories, record manual check payments, trigger split orders, or execute refunds.
- **Customers Panel**: Directory listing CLV, RFM, demographic data, purchase histories, and segment groups. Supports **Unified Customer Views** matching customer email/phone across B2C (Rose White) and B2B (Toctam) tenants to show unified multi-site timelines and aggregations.
- **Inventory Panel**: Warehouse directories, transfer manifests, and bulk stock adjustment sheets.
- **Promotions Panel**: Coupon code builders, dynamic pricing catalogs, and customer group discount assignments.
- **Payments & Reports**: Ledger lists auditing gateways, and PDF/CSV sales reports export.
- **Settings**: System configurations (gateways keys, shipping parameters, SMS/Email api credentials, branding).

### Business Intelligence (BI) Metrics
Provide real-time cards and visual charts displaying:
- **Revenue**: Total earnings over selected time-frames (Today, Last 7 Days, Month to Date, Custom).
- **Order Count**: Dynamic graphs indicating purchase frequencies.
- **Conversion Rate**: Percentage of visits that culminate in successful checkout orders.
- **AOV (Average Order Value)**: Formula: `Total Revenue / Total Orders` for the period.
- **Retention Rate**: Proportion of buyers who return for secondary purchases.
- **Product Performance**: Top 10 items sorted by gross profit margins or units sold.

---

## 3. Database Schema (PostgreSQL)

```sql
-- Admin User Custom Dashboard Widget Configurations (Allows custom layouts per administrator)
CREATE TABLE admin_dashboard_widgets (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id UUID NOT NULL,
    user_id UUID NOT NULL, -- References users(id)
    widget_type VARCHAR(100) NOT NULL, -- 'metric_card', 'line_chart', 'bar_chart', 'table'
    metric_code VARCHAR(100) NOT NULL, -- 'revenue', 'orders_count', 'conversion_rate', 'popular_products'
    title VARCHAR(255) NOT NULL,
    configuration JSONB DEFAULT '{}'::jsonb NOT NULL, -- e.g. { "color": "blue", "span": 6 }
    sort_order INT DEFAULT 0 NOT NULL,
    created_at TIMESTAMP WITH TIME ZONE DEFAULT CURRENT_TIMESTAMP NOT NULL,
    updated_at TIMESTAMP WITH TIME ZONE DEFAULT CURRENT_TIMESTAMP NOT NULL,
    CONSTRAINT uq_admin_widget_user UNIQUE (user_id, metric_code)
);
CREATE INDEX idx_admin_widgets_tenant ON admin_dashboard_widgets(tenant_id);
```

---

## 4. API Specifications (REST)

| Method | Endpoint | Description | Auth Required |
|--------|----------|-------------|---------------|
| `GET`  | `/api/v1/admin/dashboard/metrics` | Retrieve aggregated dashboard counts (sales, orders, conversion) | Yes |
| `GET`  | `/api/v1/admin/dashboard/widgets` | Retrieve dynamic layout for current admin's dashboard | Yes |
| `PUT`  | `/api/v1/admin/dashboard/widgets` | Save reordered widget layout configurations | Yes |
| `GET`  | `/api/v1/admin/dashboard/sales-chart` | Retrieve sales timeseries for charts | Yes |
| `GET`  | `/api/v1/admin/customers/unified/:identity` | Retrieve unified customer timeline showing B2B and B2C orders | Yes |

---

## 5. Technical Pre-requisites & Checklist

- [ ] Select administration frontend template skeleton (e.g. TailwindCSS based admin boards, Ant Design, or React-Admin).
- [ ] Implement query caching middleware for dashboard stats to prevent database load when multiple admins refresh their homepages simultaneously (recommended cache TTL: 5 minutes in Redis).
- [ ] Determine export format parameters (e.g., compile CSV formats, or configure pdf generation libraries like `pdfkit` / `puppeteer` on backend).
