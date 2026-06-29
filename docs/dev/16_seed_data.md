[⬅️ Back to Main Guide](../README.md) | [📋 Developer Index](./19_index.md)

# Seed Data & Initial Setup

> **Target Audience**: Backend and QA Developers  
> **Objective**: Define initial data required to setup development or testing environments

---

## 1. Seed Data Logic

The system requires three types of data for setup:
1. **System Data**: Critical data for system operation (Roles, Permissions).
2. **Configuration Data**: Base settings (Taxes, Currencies).
3. **Mock/Dummy Data**: Sample data for development and testing (Products, Orders).

---

## 2. System Data (Required for all environments including Prod)

### Roles & Permissions (IAM)
| Role | Permissions |
|------|-------------|
| `super_admin` | `*` (All permissions) |
| `tenant_admin` | `tenant:*` |
| `product_manager` | `product:read`, `product:write`, `category:*` |
| `order_manager` | `order:read`, `order:write`, `return:*` |
| `customer_support` | `user:read`, `order:read`, `ticket:*` |

### Base Tenant
At least one default Tenant must exist:
- **Tenant ID**: `uuid-default-tenant`
- **Domain**: `localhost` (for dev)
- **Status**: `active`

### Initial Admin User
- **Email**: `admin@commercecore.local`
- **Password**: `Admin@12345` (Must be changed upon first login)
- **Role**: `super_admin`

---

## 3. Configuration Data (Base)

### Currencies
- **IRR**: Iranian Rial (Base currency)
- **USD**: US Dollar
- **EUR**: Euro

### Locales
- **fa-IR**: Persian (Default)
- **en-US**: English

### Tax Rules
- **VAT_IR**: 9% Value Added Tax (Iran)
- **EXEMPT**: 0% (Tax Exempt)

### Shipping Methods
- `standard`: Express Post (Fixed cost)
- `express`: Motorcycle Courier (Tehran only)
- `pickup`: In-person Pickup (Free)

---

## 4. Mock Data (Only for Dev / Staging)

### Categories
```json
[
  { "slug": "electronics", "name": "Electronics" },
  { "slug": "laptops", "name": "Laptops", "parent": "electronics" },
  { "slug": "smartphones", "name": "Smartphones", "parent": "electronics" },
  { "slug": "accessories", "name": "Accessories" }
]
```

### Products (Sample Products)
1. **Product 1 (Simple)**: "Smartphone Model X" - Stock 50
2. **Product 2 (Variable)**: "Cotton T-Shirt" - 3 colors and 3 sizes (9 Variants)
3. **Product 3 (Digital)**: "Web Design E-book"
4. **Product 4 (B2B)**: "Enterprise Laptop" (with MOQ = 5)
5. **Product 5 (Out of Stock)**: "Wireless Headphones" - Stock 0

### Users (Sample Users)
| Type | Email | Password | Role |
|------|-------|----------|------|
| B2C Customer | `customer@example.com` | `Test@123` | `customer` |
| B2B Company Admin | `b2b@example.com` | `Test@123` | `customer` (business) |
| Vendor Admin | `vendor@example.com` | `Test@123` | `vendor_admin` |

### Orders (Sample Orders)
- 1 order in `pending_payment` status
- 2 orders in `confirmed` status
- 1 order in `shipped` status
- 1 order in `delivered` status

---

## 5. Execution Commands

```bash
# Clear database and re-run migrations
npm run db:reset

# Apply System Data and Configuration Data (for prod)
npm run db:seed:core

# Apply Mock Data (dev/staging only)
npm run db:seed:mock

# Apply a specific fixture
npm run db:seed -- --fixture=products
```

## 6. Seed Files Location
- `prisma/seeds/core/*.ts`
- `prisma/seeds/mock/*.ts`
- `prisma/fixtures/*.json` (for raw data)
