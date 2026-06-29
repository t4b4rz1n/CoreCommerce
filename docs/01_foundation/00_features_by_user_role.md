[⬅️ Back to Main Guide](../README.md)

# Feature Map by User Role
> **Target Audience**: Frontend Developers  
> **Objective**: Accurately specify the pages, components, and features that each type of user should see or interact with.

---

## System User Roles

| Role | Description | Authentication |
|-----|-------|------------|
| **Guest** | Anonymous visitor | No login required |
| **Customer (B2C)** | Regular retail buyer | Login via OTP / Password / OAuth |
| **Customer (B2B)** | Wholesale / Corporate buyer | Login + Company Verification |
| **Company Admin** | B2B Company Account Manager | Sub-role of B2B |
| **Vendor** | Marketplace Seller | Login + Vendor Verification |
| **Vendor Manager** | Vendor Dashboard Staff | Sub-role of Vendor |
| **Tenant Admin** | Store Manager | Admin Panel Login |
| **Super Admin** | Platform Owner | System Panel Login |

---

## 1. Guest (Anonymous Visitor)

> No login required. Anonymous IP and Session tracking applied.

### 🖥️ Accessible Pages

| Page | Description | Related Module |
|------|-------|-------------|
| **Home Page** | Banners, featured products, categories | CMS, Product Catalog |
| **Category Page** | Product lists with filters and sorting | Product Catalog, Search |
| **Search Page** | Text search + filters | Search & Discovery |
| **Product Page** | Details, gallery, price, stock, reviews | Product Catalog, Pricing |
| **Vendor Profile** | Public vendor profile + their products | Marketplace |
| **CMS Pages** | Static pages (About Us, Contact) | Content & SEO |
| **Blog Page** | Articles and posts | Content & SEO |
| **Login / Register** | Authentication forms | IAM |
| **Gift Card Balance** | Enter code to check balance | Gift Cards |
| **Error 404 / 500** | Error pages | - |

### ⚡ Functional Features

- View product prices (including active discounts)
- Add to cart without logging in (session-based guest cart)
- Compare products (max 4 products)
- Read customer reviews
- Use autocomplete search suggestions
- Change display language and currency

### 🚫 Limitations

- Cannot finalize purchase (login required)
- Cannot submit reviews
- Cart is temporary (session-based)

---

## 2. Customer – B2C (Retail Buyer)

> Standard registered user. Accesses these features upon login.

### 🖥️ Dedicated Pages

| Page | Suggested Route | Related Module |
|------|---------------|-------------|
| **Cart** | `/cart` | Cart Engine |
| **Checkout** | `/checkout` | Cart, Billing, Shipping |
| **Order Success** | `/orders/success/:id` | Order Management |
| **My Profile** | `/profile` | IAM |
| **My Addresses** | `/profile/addresses` | Customer CRM |
| **My Orders** | `/orders` | Order Management |
| **Order Details** | `/orders/:id` | Order Management |
| **Return Order** | `/orders/:id/return` | Returns & Refund |
| **My Wallet** | `/wallet` | Digital Wallet |
| **Loyalty Points** | `/loyalty` | Loyalty Engine |
| **Gift Cards** | `/gift-cards` | Gift Cards |
| **Wishlist** | `/wishlist` | Customer CRM |
| **Compare List** | `/compare` | Product Catalog |
| **My Subscriptions** | `/subscriptions` | Subscription Commerce |
| **Active Sessions** | `/profile/security` | IAM |
| **Review History** | `/profile/reviews` | Customer CRM |
| **Referral Code** | `/profile/referral` | Loyalty Engine |
| **Download Invoice** | `/orders/:id/invoice` | Tax & Accounting |

### ⚡ Functional Features

**Authentication:**
- Login via OTP (SMS / Email)
- Login via Password
- Login via Google / Apple
- Forgot Password
- Logout from all devices

**Shopping:**
- Merge guest cart with authenticated cart
- Apply discount codes / gift cards to the cart
- Select delivery address or add a new one
- Select shipping method
- Pay via: Payment Gateway, Wallet, or combination of both
- View cost breakdown (Price + Tax + Shipping - Discount)

**Orders:**
- Track order status with tracking number
- Request order cancellation (if applicable)
- Request return with photo upload
- Download official PDF invoice
- Submit a review for purchased products

**Wallet & Points:**
- View balance and transaction history
- Convert points to wallet credit
- View loyalty tier (e.g., Bronze, Silver) and progress to the next tier

**Subscriptions:**
- View active subscriptions and next renewal date
- Pause subscription
- Cancel subscription
- Change payment method for subscriptions

---

## 3. Customer – B2B (Wholesale / Corporate Buyer)

> In addition to B2C features, B2B users have access to the following:

### 🖥️ Dedicated B2B Pages

| Page | Suggested Route | Related Module |
|------|---------------|-------------|
| **Corporate Registration**| `/b2b/register` | B2B Commerce |
| **Company Profile** | `/b2b/company` | B2B Commerce |
| **Quick Order** | `/b2b/quick-order` | B2B Commerce |
| **CSV Upload** | `/b2b/quick-order/csv` | B2B Commerce |
| **Purchase Lists** | `/b2b/purchase-lists` | B2B Commerce |
| **Corporate Invoices** | `/b2b/invoices` | B2B Commerce |
| **Trade Credit** | `/b2b/credit` | B2B Commerce |
| **Submitted Checks** | `/b2b/checks` | B2B Commerce |

### ⚡ Additional B2B Features

- View specific contract pricing for the company
- Place orders via a quick table form (SKU + Quantity)
- Upload CSV file to populate the cart
- Save purchase lists for recurring orders
- Pay via trade credit (NET 30/60 terms)
- Upload check details (Check number, ID, image)
- View credit limit and utilized balance
- View official corporate invoices and payment statuses

---

## 4. Company Admin (B2B Account Manager)

> A sub-role within B2B. Manages internal company users.

### ⚡ Additional Features

- Invite new users to the company account (Roles: Admin / Purchaser / Viewer)
- Remove or modify existing user roles
- View all orders placed by all users within the company
- View trade credit status of the company

---

## 5. Vendor (Marketplace Seller)

> A seller who, upon verification, lists products on the marketplace.

### 🖥️ Vendor Dashboard Pages

| Page | Suggested Route | Related Module |
|------|---------------|-------------|
| **Main Dashboard** | `/vendor/dashboard` | Marketplace |
| **My Listings** | `/vendor/listings` | Marketplace |
| **Add Product** | `/vendor/listings/new` | Marketplace |
| **Edit Product** | `/vendor/listings/:id/edit` | Marketplace |
| **Received Orders** | `/vendor/orders` | Marketplace |
| **Order Details** | `/vendor/orders/:id` | Marketplace |
| **Payouts** | `/vendor/payouts` | Marketplace |
| **Payout Details** | `/vendor/payouts/:id` | Marketplace |
| **Customer Reviews** | `/vendor/reviews` | Marketplace |
| **Store Settings** | `/vendor/settings` | Marketplace |
| **Sales Reports** | `/vendor/reports` | Marketplace |

### ⚡ Functional Features

**Products:**
- Create new product listings or map to existing SKUs in the catalog
- Set dedicated selling prices
- Manage own inventory stock
- View approval status (under_review / approved / rejected)

**Orders:**
- Receive assigned orders
- Confirm orders and submit shipping info (Carrier, Tracking Number)
- Mark as shipped

**Financials:**
- View net revenue (after commission deductions)
- View details of each payout (Order list, Commission, Deductions)
- Track date and status of bank transfers

**Reviews:**
- View customer reviews regarding the vendor's store
- Reply to reviews

---

## 6. Tenant Admin (Store Manager)

> Dedicated administration panel. Full access to their store's resources.

### 🖥️ Admin Panel Sections

#### 📦 Product Management
| Page | Action | Module |
|------|---------|-------|
| Product List | Search, filter, quick edit | Product Catalog |
| Add / Edit Product | Full form with specs, images, tags, SEO | Product Catalog |
| Category Management | Hierarchical category tree | Product Catalog |
| Attributes & Values | Define Attributes and Values | Product Catalog |
| Brand Management | Manage Brands | Product Catalog |
| Inventory | View and adjust stock levels | Inventory |
| Alert Thresholds | Low-stock alerts | Inventory |
| Stock Movements | Log of inventory in/out | Inventory |

#### 💰 Pricing Management
| Page | Action | Module |
|------|---------|-------|
| Discounts & Coupons | Create and manage promotions | Pricing & Promotion |
| Discount Rules | Condition-based discounts | Pricing & Promotion |
| Special Prices | Flash sales, timed pricing | Pricing & Promotion |
| Gift Cards | Issue, cancel, reload | Gift Cards |
| Gift Card Campaigns| Bulk issuance | Gift Cards |

#### 🛒 Order Management
| Page | Action | Module |
|------|---------|-------|
| Order List | Filter by status, date, customer | Order Management |
| Order Details | Change status, ship, cancel | Order Management |
| Return Management | Review, approve, reject, view logs | Returns & Refund |
| Refund Processing | Select refund method | Returns & Refund |

#### 👥 Customer Management
| Page | Action | Module |
|------|---------|-------|
| Customer List | Search, filter, view profile | Customer CRM |
| Customer Profile | Purchases, points, wallet | Customer CRM |
| Wallet Management | Manual charge / deduction | Digital Wallet |
| Customer Segments | Segment management | Customer CRM |
| B2B Customers | Company list, verification, credit | B2B Commerce |
| Company Verification| Review docs and activate | B2B Commerce |
| Trade Credit | Set limits and NET terms | B2B Commerce |
| Received Checks | Verify and track B2B checks | B2B Commerce |

#### 💳 Finance & Payments
| Page | Action | Module |
|------|---------|-------|
| Transactions | List of payments and statuses | Billing & Payment |
| Payment Gateways | Configure and enable/disable | Billing & Payment |
| Tax Invoices | View and download PDF | Tax & Accounting |
| Tax Report (VAT) | Periodic summary for tax returns | Tax & Accounting |
| Accounting Export | CSV/JSON export for software | Tax & Accounting |
| Tax Rules | Define rates and zones | Tax & Accounting |

#### 🚚 Shipping & Fulfillment
| Page | Action | Module |
|------|---------|-------|
| Shipping Methods | Define and set pricing | Shipping & Fulfillment |
| Shipping Zones | Zone and rate mapping | Shipping & Fulfillment |
| Carrier Integration | Connect to local carriers | Shipping & Fulfillment |

#### 📢 Marketing & Content
| Page | Action | Module |
|------|---------|-------|
| CMS Management | Pages, blogs, banners | Content & SEO |
| SEO Settings | Meta tags, sitemap | Content & SEO |
| Notifications | Email / SMS templates | Notification |
| Subscription Settings| Subscription plans | Subscription |
| Loyalty Program | Configure points and tiers | Loyalty Engine |
| Vendor Listings | Approve / Reject vendor listings| Marketplace |

#### 📊 Reports & Analytics
| Page | Action | Module |
|------|---------|-------|
| Sales Reports | Revenue, AOV, charts | Reporting & Analytics |
| Product Reports | Best-sellers, worst-sellers | Reporting & Analytics |
| Inventory Reports | Warehouse health, stock value | Reporting & Analytics |
| Customer Reports | LTV, CLV, churn | Reporting & Analytics |
| Subscription Reports| MRR, ARR | Subscription |

#### ⚙️ Store Settings
| Page | Action | Module |
|------|---------|-------|
| General Info | Name, logo, contact info | Multi-Tenant |
| Currency & Language | Activate locale and currency | Localization |
| Exchange Rates | Manual or automatic sync | Localization |
| Content Translation | Input product/category translations| Localization |
| Roles & Permissions | Define roles and permissions | IAM |
| Admin Users | Manage staff | IAM |
| API Keys | Create and manage API Keys | Developer Platform |
| Security Logs | Login history, activity audits | Security & Audit |
| Media Library | Upload and manage images | Media & Asset |

#### 🤖 Artificial Intelligence
| Page | Action | Module |
|------|---------|-------|
| Demand Forecasting | Prediction charts for SKUs | AI Infrastructure |
| Embedding Sync | Force sync vector embeddings | AI Infrastructure |

#### 🏪 Marketplace (If Enabled)
| Page | Action | Module |
|------|---------|-------|
| Vendors | List, approve, suspend | Marketplace |
| Commission Management| Global, category, vendor rates | Marketplace |
| Vendor Payouts | Calculate and process payments | Marketplace |
| Marketplace Reports | Total commission, top vendors | Marketplace |

---

## 7. Super Admin (Platform Owner)

> Highest level of access. Manages the entire SaaS platform.

### 🖥️ Dedicated Pages (Beyond Tenant Admin)

| Page | Action | Module |
|------|---------|-------|
| **Tenant List** | View and manage all stores | Multi-Tenant |
| **Create Tenant** | Provision a new store | Multi-Tenant |
| **Domain Config** | Bind custom domains to Tenants | Multi-Tenant |
| **Plan Changes** | Upgrade or downgrade Tenant plans| Multi-Tenant |
| **Suspend Tenant** | Deactivate an entire store | Multi-Tenant |
| **Platform Reports** | GMV, total tenants, total orders | Reporting |
| **System Logs** | Platform-level security events | Security & Audit |
| **Embedding Management**| System-level vector syncing | AI Infrastructure |

---

## 8. Access Summary Matrix

| Feature | Guest | B2C | B2B | Company Admin | Vendor | Tenant Admin | Super Admin |
|-------|-------|-----|-----|--------------|--------|-------------|-------------|
| View Products | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| Shopping Cart | ✅* | ✅ | ✅ | ✅ | - | - | - |
| Finalize Purchase | ❌ | ✅ | ✅ | ✅ | - | - | - |
| B2B Quick Order | ❌ | ❌ | ✅ | ✅ | - | - | - |
| Wallet | ❌ | ✅ | ✅ | ✅ | - | - | - |
| Loyalty Points | ❌ | ✅ | ✅ | ✅ | - | - | - |
| Returns | ❌ | ✅ | ✅ | ✅ | - | - | - |
| Subscriptions | ❌ | ✅ | ✅ | ✅ | - | - | - |
| Vendor Dashboard | ❌ | ❌ | ❌ | ❌ | ✅ | - | - |
| Admin Panel | ❌ | ❌ | ❌ | ❌ | ❌ | ✅ | ✅ |
| Tenant Management | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ | ✅ |

> *Guest Cart: session-based, temporary, merges upon login.

---

## 9. Important Frontend Implementation Notes

### Routing and Route Protection
```
/                          → Public (Guest + Logged in)
/profile/**                → Protected: any logged-in user
/b2b/**                    → Protected: profile_type = business | wholesale
/vendor/**                 → Protected: vendor role + active status
/admin/**                  → Protected: tenant admin role
/system/**                 → Protected: super admin role
```

### UI Indicators Based on User State
- **B2B Pricing**: If the user is B2B and has contract pricing, display the alternative price.
- **Stock Status**: Display "Out of Stock" / "Low Stock" / "In Stock" based on `available_quantity`.
- **Discounts**: Display the original price and the discounted price with the percentage off.
- **Loyalty Tier**: Display user tier badge (Bronze/Silver/Gold/Platinum) in the header.
- **Wallet Balance**: Show in the checkout page as a payment option.
- **B2B Credit**: Display credit limit and utilized balance.

### User Header (Dynamic Components)
| State | Header Components |
|--------|-------------|
| Guest | Login / Register buttons |
| B2C | Avatar, Notifications, Wallet, Cart |
| B2B | + Company Badge and Trade Credit |
| Vendor | Link to Vendor Dashboard |
| Admin | Link to Admin Panel |

### Authentication State Management
- Store JWT in `httpOnly cookie` (not localStorage)
- Short-lived `access_token` (15 mins) + Long-lived `refresh_token` (30 days)
- Every protected route must perform a silent token refresh if expired
- Global Logout: Call `DELETE /api/v1/auth/sessions` and clear cookies

### Locale and RTL
- Detect language from `Accept-Language` or `?locale=fa-IR` in the URL
- Apply `dir="rtl"` on `<html>` for Persian/Arabic
- Suggested fonts: `Vazirmatn` (Persian) + `Inter` (English)
- Dates: Display Jalali (Persian calendar) for `locale=fa-IR` using `jalaali-js`

### Price Display
- Always fetch the price in the base currency and convert it according to the selected currency
- Number formatting: `1,234,500 Toman` (based on locale)
- Always divide IRR by 10 if displaying as Toman

---

## 10. Shared Pages with Role-Based Behavior

| Page | Guest | B2C | B2B | Admin |
|------|-------|-----|-----|-------|
| **Product Page** | View + Add to guest cart | + Buy, wishlist, review | + Contract price, MOQ | + Quick Edit button |
| **Category Page**| View + Filter | Same + wishlist | + MOQ filters | + Category sales stats |
| **Checkout** | Redirect to login | Full payment | + Trade credit, Checks | - |
| **Search** | Standard results | + Search history | + Bulk SKU search | + More details and pricing |
