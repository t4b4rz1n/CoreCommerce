[⬅️ Back to Main Guide](../README.md) | [📋 Developer Index](./19_index.md)

# Frontend Routing Map

> **Target Audience**: Frontend Developers  
> **Objective**: Complete table of all application URLs, parameters, allowed roles, and implementation notes

---

## General Information

- **Framework**: Next.js 14+ (App Router)
- **Route Prefix**: No static prefix (Locale handled via subdirectory: `/fa/...` or `/en/...`)
- **Auth Guard**: Every protected route requires JWT verification middleware

---

## 1. Public Routes (No Login Required)

### Storefront
| Path | Component/Page | Description | SSG/SSR |
|------|--------------|-------|---------|
| `/` | `HomePage` | Homepage: banners, featured products | SSG (revalidate: 60s) |
| `/products` | `ProductListPage` | Product list | SSR |
| `/products?q={query}` | `SearchResultsPage` | Search results | SSR |
| `/products/{slug}` | `ProductDetailPage` | Product details | SSR (revalidate: 30s) |
| `/categories/{slug}` | `CategoryPage` | Products by category | SSR |
| `/brands/{slug}` | `BrandPage` | Products by brand | SSR |
| `/compare` | `ComparePage` | Compare products (state from URL query) | CSR |
| `/vendors/{slug}` | `VendorStorefrontPage` | Public vendor page | SSR |
| `/blog` | `BlogListPage` | Articles list | SSG (revalidate: 300s) |
| `/blog/{slug}` | `BlogPostPage` | Article content | SSG (revalidate: 300s) |
| `/pages/{slug}` | `CmsPage` | Static CMS pages | SSG (revalidate: 600s) |
| `/gift-cards/balance` | `GiftCardBalancePage` | Check gift card balance | CSR |
| `/sitemap.xml` | Auto | Sitemap | Next.js built-in |
| `/robots.txt` | Auto | Robot instructions | Static |

### Auth Pages
| Path | Component | Description | Note |
|------|---------|-------|------|
| `/auth/login` | `LoginPage` | OTP / Password / OAuth Login | Redirect to `/` if already logged in |
| `/auth/register` | `RegisterPage` | Registration | Redirect to `/` if already logged in |
| `/auth/forgot-password` | `ForgotPasswordPage` | Forgot password | |
| `/auth/reset-password` | `ResetPasswordPage` | Reset password with token | Query param: `?token=...` |
| `/auth/verify-email` | `VerifyEmailPage` | Email verification | Query param: `?token=...` |
| `/auth/callback/google` | `OAuthCallbackPage` | Google OAuth callback | |
| `/auth/callback/apple` | `OAuthCallbackPage` | Apple OAuth callback | |

---

## 2. Customer Routes (B2C - Login Required)

> Guard: `isAuthenticated`

| Path | Component | Description |
|------|---------|-------|
| `/cart` | `CartPage` | Shopping cart |
| `/checkout` | `CheckoutPage` | Checkout process (multi-step) |
| `/checkout/success` | `OrderSuccessPage` | Order success page |
| `/checkout/failed` | `OrderFailedPage` | Payment failure page |
| `/orders` | `OrderListPage` | My orders list |
| `/orders/{id}` | `OrderDetailPage` | Order details |
| `/orders/{id}/track` | `OrderTrackingPage` | Shipment tracking |
| `/orders/{id}/return` | `ReturnRequestPage` | Return request form |
| `/orders/{id}/invoice` | Redirect/Download | Download PDF invoice |
| `/wishlist` | `WishlistPage` | Favorite products |
| `/wallet` | `WalletPage` | Wallet balance and transactions |
| `/loyalty` | `LoyaltyPage` | Points, tiers, history |
| `/loyalty/redeem` | `LoyaltyRedeemPage` | Redeem points to credit |
| `/referral` | `ReferralPage` | Invite code and stats |
| `/gift-cards/mine` | `MyGiftCardsPage` | My gift cards |
| `/subscriptions` | `SubscriptionListPage` | Active subscriptions |
| `/subscriptions/{id}` | `SubscriptionDetailPage` | Subscription details |
| `/profile` | `ProfilePage` | User info |
| `/profile/addresses` | `AddressesPage` | Address management |
| `/profile/security` | `SecurityPage` | Active sessions + password change |
| `/profile/notifications` | `NotificationPrefsPage` | Notification preferences |
| `/notifications` | `NotificationsPage` | Notifications inbox |
| `/reviews/write/{order_item_id}` | `WriteReviewPage` | Submit product review |

---

## 3. B2B Customer Routes

> Guard: `isAuthenticated` + `profile_type IN [business, wholesale, organization]` + `company.status = active`

| Path | Component | Description |
|------|---------|-------|
| `/b2b/register` | `B2BRegisterPage` | Corporate registration (without initial login) |
| `/b2b/pending` | `B2BPendingPage` | Pending approval page |
| `/b2b/company` | `CompanyProfilePage` | Company profile |
| `/b2b/company/members` | `CompanyMembersPage` | Manage users (company_admin only) |
| `/b2b/quick-order` | `QuickOrderPage` | Quick form with SKU and quantity |
| `/b2b/quick-order/csv` | `CsvOrderPage` | CSV Upload |
| `/b2b/purchase-lists` | `PurchaseListsPage` | Purchase lists |
| `/b2b/purchase-lists/{id}` | `PurchaseListDetailPage` | View a purchase list |
| `/b2b/invoices` | `B2BInvoicesPage` | Corporate invoices |
| `/b2b/invoices/{id}` | `B2BInvoiceDetailPage` | Invoice details |
| `/b2b/credit` | `CreditStatusPage` | Trade credit status |
| `/b2b/checks` | `CheckPaymentsPage` | Submitted checks list |
| `/b2b/checks/new` | `NewCheckPage` | Submit a new check |

---

## 4. Vendor Dashboard Routes

> Guard: `isAuthenticated` + `vendor.status = active` + `is_vendor_staff`

| Path | Component | Description |
|------|---------|-------|
| `/vendor` | Redirect to `/vendor/dashboard` | |
| `/vendor/dashboard` | `VendorDashboardPage` | Summary stats |
| `/vendor/listings` | `VendorListingsPage` | My products |
| `/vendor/listings/new` | `VendorNewListingPage` | Add new product |
| `/vendor/listings/{id}/edit` | `VendorEditListingPage` | Edit product |
| `/vendor/orders` | `VendorOrdersPage` | Received orders |
| `/vendor/orders/{id}` | `VendorOrderDetailPage` | Order details |
| `/vendor/payouts` | `VendorPayoutsPage` | Payout history |
| `/vendor/payouts/{id}` | `VendorPayoutDetailPage` | Payout statement |
| `/vendor/reviews` | `VendorReviewsPage` | Customer reviews |
| `/vendor/reports` | `VendorReportsPage` | Sales reports |
| `/vendor/settings` | `VendorSettingsPage` | Store settings |
| `/vendor/settings/bank` | `VendorBankSettingsPage` | Banking info |
| `/vendor/apply` | `VendorApplyPage` | Vendor registration | No guard |

---

## 5. Admin Panel Routes

> Guard: `isAuthenticated` + `has_role(tenant_admin OR admin)`  
> Base: `/admin`

### Dashboard
| Path | Component |
|------|---------|
| `/admin` | `AdminDashboardPage` |
| `/admin/reports/sales` | `SalesReportPage` |
| `/admin/reports/products` | `ProductReportPage` |
| `/admin/reports/inventory` | `InventoryReportPage` |
| `/admin/reports/customers` | `CustomerReportPage` |
| `/admin/reports/subscriptions` | `SubscriptionReportPage` |

### Products
| Path | Component |
|------|---------|
| `/admin/products` | `AdminProductListPage` |
| `/admin/products/new` | `AdminProductFormPage` |
| `/admin/products/{id}/edit` | `AdminProductFormPage` |
| `/admin/categories` | `AdminCategoryPage` |
| `/admin/brands` | `AdminBrandsPage` |
| `/admin/attributes` | `AdminAttributesPage` |
| `/admin/inventory` | `AdminInventoryPage` |
| `/admin/inventory/alerts` | `InventoryAlertsPage` |
| `/admin/inventory/movements` | `InventoryMovementsPage` |

### Marketing
| Path | Component |
|------|---------|
| `/admin/promotions` | `AdminPromotionsPage` |
| `/admin/promotions/new` | `AdminPromotionFormPage` |
| `/admin/coupons` | `AdminCouponsPage` |
| `/admin/gift-cards` | `AdminGiftCardsPage` |
| `/admin/gift-cards/campaigns` | `AdminGiftCardCampaignsPage` |
| `/admin/loyalty/config` | `AdminLoyaltyConfigPage` |
| `/admin/loyalty/tiers` | `AdminLoyaltyTiersPage` |

### Orders
| Path | Component |
|------|---------|
| `/admin/orders` | `AdminOrderListPage` |
| `/admin/orders/{id}` | `AdminOrderDetailPage` |
| `/admin/returns` | `AdminReturnListPage` |
| `/admin/returns/{id}` | `AdminReturnDetailPage` |

### Customers
| Path | Component |
|------|---------|
| `/admin/customers` | `AdminCustomerListPage` |
| `/admin/customers/{id}` | `AdminCustomerDetailPage` |
| `/admin/customers/{id}/wallet` | `AdminCustomerWalletPage` |
| `/admin/b2b/companies` | `AdminCompaniesPage` |
| `/admin/b2b/companies/{id}` | `AdminCompanyDetailPage` |
| `/admin/b2b/invoices` | `AdminB2BInvoicesPage` |
| `/admin/b2b/checks` | `AdminCheckPaymentsPage` |

### Finance
| Path | Component |
|------|---------|
| `/admin/billing/transactions` | `AdminTransactionsPage` |
| `/admin/billing/gateways` | `AdminGatewaySettingsPage` |
| `/admin/tax/rules` | `AdminTaxRulesPage` |
| `/admin/tax/invoices` | `AdminTaxInvoicesPage` |
| `/admin/tax/reports` | `AdminTaxReportsPage` |
| `/admin/accounting/export` | `AdminAccountingExportPage` |

### Subscriptions
| Path | Component |
|------|---------|
| `/admin/subscriptions` | `AdminSubscriptionsPage` |
| `/admin/subscriptions/{id}` | `AdminSubscriptionDetailPage` |
| `/admin/subscription-plans` | `AdminSubscriptionPlansPage` |

### Content
| Path | Component |
|------|---------|
| `/admin/cms/pages` | `AdminCmsPagesPage` |
| `/admin/cms/pages/new` | `AdminCmsPageFormPage` |
| `/admin/cms/pages/{id}/edit` | `AdminCmsPageFormPage` |
| `/admin/cms/blog` | `AdminBlogPage` |
| `/admin/cms/blog/new` | `AdminBlogFormPage` |
| `/admin/media` | `AdminMediaLibraryPage` |

### Marketplace
| Path | Component |
|------|---------|
| `/admin/marketplace/vendors` | `AdminVendorListPage` |
| `/admin/marketplace/vendors/{id}` | `AdminVendorDetailPage` |
| `/admin/marketplace/listings/pending` | `AdminPendingListingsPage` |
| `/admin/marketplace/commission` | `AdminCommissionRulesPage` |
| `/admin/marketplace/payouts` | `AdminVendorPayoutsPage` |

### Settings
| Path | Component |
|------|---------|
| `/admin/settings` | `AdminGeneralSettingsPage` |
| `/admin/settings/shipping` | `AdminShippingSettingsPage` |
| `/admin/settings/localization` | `AdminLocalizationPage` |
| `/admin/settings/translations` | `AdminTranslationsPage` |
| `/admin/settings/notifications` | `AdminNotificationTemplatesPage` |
| `/admin/settings/roles` | `AdminRolesPage` |
| `/admin/settings/staff` | `AdminStaffPage` |
| `/admin/settings/api-keys` | `AdminApiKeysPage` |
| `/admin/settings/security-log` | `AdminSecurityLogPage` |
| `/admin/settings/ai` | `AdminAISettingsPage` |

---

## 6. Super Admin Routes

> Guard: `isAuthenticated` + `is_super_admin`  
> Base: `/system`

| Path | Component | Description |
|------|---------|-------|
| `/system/tenants` | `SystemTenantsPage` | List of all stores |
| `/system/tenants/new` | `SystemNewTenantPage` | Create a new store |
| `/system/tenants/{id}` | `SystemTenantDetailPage` | Details + actions |
| `/system/logs` | `SystemLogsPage` | Platform-level logs |

---

## 7. Error Pages

| Path | Component | Display |
|------|---------|-------|
| `/404` | `NotFoundPage` | Page not found |
| `/500` | `ErrorPage` | Server error |
| `/403` | `ForbiddenPage` | Access denied |
| `/maintenance` | `MaintenancePage` | Maintenance mode |

---

## 8. Important Implementation Notes

### Auth Middleware (Next.js Middleware)
```typescript
// middleware.ts
export function middleware(request: NextRequest) {
  const { pathname } = request.nextUrl;
  
  // Protected routes pattern
  const protectedPaths = ['/orders', '/cart', '/profile', '/wallet', '/loyalty'];
  const adminPaths = ['/admin'];
  const vendorPaths = ['/vendor'];
  const b2bPaths = ['/b2b'];
  
  // Check token from httpOnly cookie
  const token = request.cookies.get('access_token');
  
  if (!token && isProtectedPath(pathname)) {
    return NextResponse.redirect('/auth/login?redirect=' + pathname);
  }
}
```

### Standard Query Parameters

| Page | Query Params |
|------|-------------|
| Product List | `q`, `category`, `brand`, `price_min`, `price_max`, `sort`, `order`, `page`, `per_page` |
| Order List | `status`, `date_from`, `date_to`, `page` |
| Admin Orders | `status`, `customer_id`, `date_from`, `date_to`, `q`, `page` |
| Search | `q`, `locale`, `currency`, `filter[*]` |

### Dynamic Locale in URL
```
fa-IR: /fa/products/laptop-xyz
en-US: /en/products/laptop-xyz
```

### Scroll Restoration
- On list pages (products, orders), use `scroll: false` in Next.js navigation to preserve scroll position
