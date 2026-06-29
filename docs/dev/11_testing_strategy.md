[⬅️ Back to Main Guide](../README.md) | [📋 Developer Index](./19_index.md)

# Testing Strategy

> **Target Audience**: All Developers  
> **Objective**: Testing approach and tools at various levels

---

## 1. Test Pyramid

```
           /\
          /E2E\          ← Few, Slow, Expensive (Critical user flows)
         /------\
        /  Integration \  ← Medium (API endpoints + DB)
       /----------------\
      /    Unit Tests    \  ← Many, Fast, Cheap (Business logic)
     /--------------------\
```

### Coverage Goals
| Level | Target Coverage |
|-----|-------------|
| Unit Tests | ≥ 80% |
| Integration Tests | All critical endpoints |
| E2E Tests | All Critical User Flows |

---

## 2. Unit Tests

### Tools
- **Node.js**: Vitest or Jest
- **Python**: pytest

### What is unit tested?

- Function business logic (calculations, transformations)
- Validation functions
- Helper utilities
- Event handlers (isolated)

### Critical Examples

```typescript
// pricing
describe('PricingEngine', () => {
  it('should apply percentage discount correctly', () => {
    expect(applyDiscount(100000, { type: 'percentage', value: 20 })).toBe(80000);
  });
  
  it('should not apply discount exceeding original price', () => {
    expect(applyDiscount(100000, { type: 'fixed', value: 150000 })).toBe(0);
  });
  
  it('should calculate tax exclusive correctly', () => {
    expect(calculateTax(100000, 0.09, 'exclusive')).toBe(9000);
  });
  
  it('should extract tax from inclusive price correctly', () => {
    expect(extractTaxFromInclusive(109000, 0.09)).toBe(9000);
  });
});

// loyalty
describe('LoyaltyEngine', () => {
  it('should calculate points for purchase with gold tier multiplier', () => {
    const points = calculatePoints({ amount: 1000000, multiplier: 2, rate: 1 });
    expect(points).toBe(2000); // 1000000 / 1000 * 2
  });
  
  it('should expire correct points when partial balance remains', () => {
    // ...
  });
});

// validation
describe('IranianValidation', () => {
  it('should validate correct national ID', () => {
    expect(isValidNationalId('0012345678')).toBe(true);
  });
  it('should reject all-same-digit national ID', () => {
    expect(isValidNationalId('1111111111')).toBe(false);
  });
  it('should validate correct IBAN', () => {
    expect(isValidIBAN('IR820540102680020817909002')).toBe(true);
  });
});
```

---

## 3. Integration Tests

### Tools
- **Node.js**: Supertest + Vitest
- **Python**: pytest + httpx
- **Database**: Test DB with migrate + seed before each test suite

### Principles
- Each test must be **isolated** (cleanup after each test)
- Use a **real database** (not a mock)
- Use a **real Redis** (Redis test instance)
- Each test suite must run in a **transaction** and rollback

### Test Groups (By Priority)

#### Group 1: Auth Flow ⭐⭐⭐
```
POST /api/v1/auth/otp/send           → 200 + OTP saved
POST /api/v1/auth/otp/verify         → 200 + tokens returned
GET  /api/v1/profile                 → 200 (with token)
POST /api/v1/auth/refresh            → 200 + new access token
POST /api/v1/auth/logout             → 200 + token invalidated
GET  /api/v1/profile (after logout)  → 401
POST /api/v1/auth/login (wrong pass) → 401 AUTH_INVALID_CREDENTIALS
POST /api/v1/auth/login (5x wrong)   → 429 AUTH_BRUTE_FORCE_LOCKED
```

#### Group 2: Order Lifecycle ⭐⭐⭐
```
POST /api/v1/cart/items              → 200 (add to cart)
POST /api/v1/cart/coupons            → 200 (apply coupon)
POST /api/v1/checkout/initiate       → 200 (create order + payment intent)
[Simulate gateway callback]
GET  /api/v1/orders/{id}             → 200, status=confirmed
[Verify inventory reduced]
[Verify loyalty points queued]
[Verify invoice generated]
```

#### Group 3: Payment ⭐⭐⭐
```
POST /api/v1/checkout/initiate       → payment_url returned
[Simulate successful callback]
GET  /api/v1/orders/{id}             → status=confirmed
[Simulate failed callback]
GET  /api/v1/orders/{id}             → status=pending_payment
```

#### Group 4: Inventory ⭐⭐⭐
```
[Order confirmed with 5 units]
GET  /api/v1/products/{id}/variants  → available_quantity reduced by 5
[Order cancelled]
GET  /api/v1/products/{id}/variants  → available_quantity restored
[Concurrent order test: 2 users buy last 1 unit]
→ Only one should succeed
```

#### Group 5: Wallet ⭐⭐
```
POST /api/v1/admin/wallet/adjust     → balance increased
GET  /api/v1/wallet                  → correct balance shown
[Checkout with wallet payment]
GET  /api/v1/wallet                  → balance reduced
[Concurrent checkout test]
→ Should not allow overdraft
```

#### Group 6: Returns ⭐⭐
```
POST /api/v1/returns                 → RMA created
PUT  /api/v1/admin/returns/{id}/approve → approved
PUT  /api/v1/admin/returns/{id}/received → received
PUT  /api/v1/admin/returns/{id}/inspect → condition logged
POST /api/v1/admin/returns/{id}/resolve (store_credit) → wallet credited
[Verify inventory restocked if applicable]
```

#### Group 7: Multi-Tenant Isolation ⭐⭐⭐
```
[Create product in Tenant A]
[Login as Tenant B user]
GET /api/v1/products/{tenant_a_product_id} → 404 (not visible)
[Login as Tenant A user]
GET /api/v1/products/{tenant_a_product_id} → 200
```

#### Group 8: RBAC ⭐⭐⭐
```
[As customer]
GET /api/v1/admin/orders             → 403 FORBIDDEN
[As admin]
GET /api/v1/admin/orders             → 200
[As vendor]
GET /api/v1/vendor/orders            → 200 (only own sub-orders)
GET /api/v1/vendor/orders (other vendor's orders) → 403
```

---

## 4. E2E Tests

### Tools
- **Playwright** (Recommended for Next.js)

### Critical User Flows

| Flow | Steps | Priority |
|------|-------|--------|
| **Guest → Successful Purchase** | Search → Product → Cart → Checkout → Payment → Confirmation | ⭐⭐⭐ |
| **Registration with OTP** | Form → OTP → Profile | ⭐⭐⭐ |
| **Admin: New Order** | login → orders → confirm → ship | ⭐⭐⭐ |
| **Full Return** | Request → Admin Approval → Refund | ⭐⭐ |
| **B2B: Quick Order** | login B2B → quick order form → checkout | ⭐⭐ |
| **Vendor: Ship Order** | login vendor → orders → add tracking | ⭐⭐ |
| **Purchase with Wallet** | Top-up wallet → checkout with wallet | ⭐⭐ |

---

## 5. Performance Tests

### Tools
- **k6** or **Artillery**

### Scenarios

```javascript
// k6 example
export const options = {
  scenarios: {
    browse_products: {
      executor: 'ramping-vus',
      startVUs: 0,
      stages: [
        { duration: '1m', target: 100 },
        { duration: '3m', target: 100 },
        { duration: '1m', target: 0 },
      ],
    },
    checkout_flow: {
      executor: 'constant-vus',
      vus: 20,
      duration: '3m',
    },
  },
  thresholds: {
    http_req_duration: ['p(95)<500'],  // 95% below 500ms
    http_req_failed: ['rate<0.01'],    // Less than 1% errors
  },
};
```

### Load Test Scenarios

| Scenario | Concurrent Users | Target |
|--------|-----------------|------|
| Product listing | 500 | p95 < 200ms |
| Product detail | 500 | p95 < 300ms |
| Search | 200 | p95 < 500ms |
| Checkout initiate | 50 | p95 < 1000ms |
| Payment callback | 100 | p95 < 500ms |
| Admin dashboard | 20 | p95 < 1000ms |

---

## 6. CI/CD Pipeline

```yaml
# .github/workflows/test.yml
jobs:
  lint:
    - ESLint / Pylint
    - TypeScript type check
  
  unit-tests:
    - npm run test:unit
    - coverage report (fail if < 80%)
  
  integration-tests:
    services:
      - postgres:16
      - redis:7
    - npm run test:integration
    - Report results
  
  e2e-tests:
    - Start dev server
    - npx playwright test
    - Upload screenshots on failure
  
  security-scan:
    - npm audit --audit-level=high
    - Trivy container scan
  
  deploy-staging:  # Only on merge to main
    - Build Docker image
    - Push to registry
    - Deploy to staging
    - Run smoke tests
```

---

## 7. Test Data & Fixtures

### Standard Test Fixtures

```typescript
// fixtures/tenant.ts
export const TEST_TENANT = {
  id: 'test-tenant-uuid',
  slug: 'test-store',
  status: 'active',
  plan_code: 'startup',
};

// fixtures/users.ts
export const TEST_CUSTOMER = { role: 'customer', profile_type: 'individual' };
export const TEST_B2B_CUSTOMER = { role: 'customer', profile_type: 'business' };
export const TEST_ADMIN = { role: 'admin' };
export const TEST_VENDOR = { vendor_status: 'active' };

// fixtures/products.ts
export const TEST_PRODUCT_SIMPLE = { /* ... */ };
export const TEST_PRODUCT_WITH_VARIANTS = { /* ... */ };
export const TEST_PRODUCT_OUT_OF_STOCK = { stock_quantity: 0 };
```

### Database Seeding

```bash
# Reset + seed test database
npm run db:test:reset
npm run db:test:seed

# Seed specific fixtures
npm run db:seed -- --fixture products
```

---

## 8. Mock Strategies

### What is Mocked?
| Service | Mock in Unit | Mock in Integration |
|-------|-------------|---------------------|
| Payment Gateway | ✅ Mock | ✅ Mock (sandbox) |
| SMS Gateway | ✅ Mock | ✅ Mock (log to console) |
| Email Service | ✅ Mock | ✅ Mock (mailhog) |
| OpenAI API | ✅ Mock | ✅ Mock (fixture responses) |
| Exchange Rate API | ✅ Mock | ✅ Mock (static rates) |
| PostgreSQL | ❌ Real | ❌ Real |
| Redis | ❌ Real | ❌ Real |

### Payment Gateway Sandbox
All Iranian gateways (Zarinpal, Mellat, etc.) have sandbox environments. Use the sandbox in integration tests.
