[⬅️ Back to Main Guide](../README.md) | [📋 Developer Index](./19_index.md)

# Security Checklist

> **Target Audience**: Backend, DevOps, and Security Review Teams  
> **Objective**: Comprehensive security checklist prior to launch and during development

---

## 1. Authentication & Session Management

- [ ] **JWT signing**: Use the **RS256** (asymmetric) algorithm, not HS256
- [ ] **Access token TTL**: Maximum 15 minutes
- [ ] **Refresh token**: Store only in `httpOnly`, `Secure`, `SameSite=Strict` cookies
- [ ] **Token blacklist**: On logout, blacklist the token's `jti` in Redis (until expiration)
- [ ] **Refresh token rotation**: Issue a new token and invalidate the old one every time a refresh token is used
- [ ] **Passwords**: Hash with **Argon2id** (memory: 65536, iterations: 3, parallelism: 4)
- [ ] **Brute force protection**: Temporary 15-minute lock after 5 failed attempts (per IP + per user)
- [ ] **OTP**: OTP codes must be stored hashed in the DB, not in plain text
- [ ] **OTP expiry**: Maximum 5 minutes
- [ ] **Password reset tokens**: Single-use, maximum 1-hour validity
- [ ] **OAuth state parameter**: Use to prevent CSRF in OAuth flows
- [ ] **MFA**: Ready to add TOTP (Google Authenticator) in future versions

---

## 2. Authorization

- [ ] **RBAC**: Each endpoint must have specific permissions checked by a middleware
- [ ] **Ownership check**: Users only have access to their own resources (same `user_id` and `tenant_id`)
- [ ] **Tenant isolation**: All queries must include `WHERE tenant_id = $tenant_id`
- [ ] **Cross-tenant check**: An Admin of one tenant cannot access another tenant's data
- [ ] **Vendor isolation**: Vendors only have access to their own orders and listings
- [ ] **Super admin separation**: `/system/*` endpoints must be isolated and highly protected
- [ ] **Read-only API keys**: API keys should have limited scopes (e.g., `products:read` only)

---

## 3. Input Validation & Sanitization

- [ ] **Whitelist validation**: Validate every input against a schema (Zod / Joi / Pydantic)
- [ ] **SQL Injection**: Never build raw string queries; use ORM parameterized queries
- [ ] **XSS**: Any user-provided content displayed in HTML must be **sanitized**
  - Use `DOMPurify` on the frontend and `sanitize-html` on the backend
- [ ] **HTML fields**: Fields accepting HTML (e.g., CMS content) must be whitelist-based sanitized
- [ ] **File upload**: Check actual MIME types (not just extensions), scan for malware, enforce size limits
- [ ] **Path traversal**: File paths must be normalized and bounded (no `../` allowed)
- [ ] **Regex DoS (ReDoS)**: Avoid complex regexes on user input
- [ ] **Mass assignment**: Never pass the body directly to the ORM; whitelist allowed fields

---

## 4. API Security

- [ ] **Rate limiting**: Every endpoint must have appropriate limits (API Standards Section 9)
- [ ] **Idempotency**: Financial operations must use an `idempotency-key`
- [ ] **CORS**: Allow only specific origins, not wildcards (`*`)
- [ ] **Content-Type validation**: Reject requests with incorrect Content-Types
- [ ] **Request size limit**: Maximum 1MB for JSON bodies (excluding file uploads)
- [ ] **Sensitive data in logs**: Never log `password`, `token`, or `card_number`
- [ ] **Idempotency replay**: Ensure replay attacks are prevented with idempotency keys

---

## 5. HTTP Security Headers

All HTTP responses must include these headers:

```nginx
# Nginx config
add_header X-Content-Type-Options "nosniff" always;
add_header X-Frame-Options "DENY" always;
add_header X-XSS-Protection "1; mode=block" always;
add_header Referrer-Policy "strict-origin-when-cross-origin" always;
add_header Permissions-Policy "geolocation=(), microphone=(), camera=()" always;
add_header Strict-Transport-Security "max-age=31536000; includeSubDomains; preload" always;
add_header Content-Security-Policy "default-src 'self'; ..." always;
```

### Content Security Policy (CSP)
```
default-src 'self';
script-src 'self' 'nonce-{random}';
style-src 'self' 'unsafe-inline' fonts.googleapis.com;
font-src 'self' fonts.gstatic.com;
img-src 'self' data: cdn.store.com;
connect-src 'self' api.store.com;
frame-ancestors 'none';
```

- [ ] CSP headers are configured
- [ ] HSTS is enabled with preload
- [ ] TLS 1.2 minimum (TLS 1.3 only recommended)
- [ ] HTTP → HTTPS redirect

---

## 6. Financial & Payment

- [ ] **Never store bank card details** (PCI-DSS compliance)
- [ ] **Payment token**: Store only the gateway token
- [ ] **HTTPS in all payment flows**: No HTTP redirects allowed
- [ ] **Callback signature**: Verify that callbacks genuinely come from the gateway (IP whitelist + signature)
- [ ] **Double-spend protection**: Use locks on orders to ensure an order is not paid twice
- [ ] **Wallet debit atomicity**: Debit wallet and create order within a single transaction
- [ ] **Amount verification**: Compare callback amounts with order amounts (never trust the callback)
- [ ] **Gift card concurrent use**: Use `SELECT FOR UPDATE` to prevent over-redemption

---

## 7. Sensitive Data

- [ ] **Encrypt payment tokens** in the DB (AES-256-GCM, key in environment variables)
- [ ] **API key hashing**: Store only SHA-256 hashes, not plain text
- [ ] **Encryption at rest**: Disk encryption enabled (usually handled by cloud provider)
- [ ] **Encryption in transit**: All connections via SSL/TLS
- [ ] **Database connection**: Use SSL for connections to PostgreSQL
- [ ] **Secrets management**: No secrets in the codebase or git (use Vault or a cloud secrets manager)
- [ ] **Backup encryption**: DB backups must be encrypted

---

## 8. Infrastructure & DevOps

- [ ] **Principle of least privilege**: Each service accesses only what it needs
- [ ] **Private network**: DB and Redis should not be directly accessible from the internet
- [ ] **Firewall rules**: Only ports 80/443 exposed to the internet, everything else internal
- [ ] **Docker image scanning**: Scan images before deploy (Trivy, Snyk)
- [ ] **Dependency audit**: Run `npm audit` / `pip-audit` weekly
- [ ] **Secrets rotation**: Rotate keys and tokens every 90 days
- [ ] **Security updates**: Update immediately upon release of security patches
- [ ] **Access logging**: All API access must be logged

---

## 9. Audit and Monitoring

- [ ] **Security events log**: Log successful/failed logins, password changes, permission changes
- [ ] **Anomaly detection**: Alert on logins from unusual IPs
- [ ] **Failed payment spike**: Alert if more than X failed payments occur in less than Y minutes
- [ ] **Admin action log**: All admin actions must be logged
- [ ] **Real-time alerting**: Sentry or PagerDuty for critical errors

---

## 10. OWASP Top 10 Checklist (2023)

| Vulnerability | Status | Action |
|------------|-------|-------|
| A01: Broken Access Control | - | RBAC + ownership check |
| A02: Cryptographic Failures | - | Argon2id, TLS 1.3, encrypt sensitive fields |
| A03: Injection | - | ORM parameterized queries, input validation |
| A04: Insecure Design | - | Threat modeling before development |
| A05: Security Misconfiguration | - | Security headers, no debug in prod |
| A06: Vulnerable Components | - | Weekly audit, automated update PRs |
| A07: Auth Failures | - | Rate limit, brute force protection, MFA ready |
| A08: Software Integrity Failures | - | Signed commits, verified dependencies |
| A09: Logging Failures | - | Structured logging, no sensitive data |
| A10: Server-Side Request Forgery | - | Validate/whitelist URLs in media import |

---

## 11. System-Specific Security

- [ ] **Referral fraud**: Prevent self-referrals and simultaneous referrals from one device
- [ ] **Gift card brute force**: Rate limit gift card balance check endpoints
- [ ] **B2B credit manipulation**: Ensure `outstanding_balance` is checked with a database lock
- [ ] **Subscription over-billing**: Enforce idempotency in billing jobs to prevent double billing
- [ ] **Media signed URL**: Private asset URLs should not be guessable
- [ ] **Vendor cross-access**: Vendors cannot view other vendors' orders
- [ ] **Sayad ID validation**: Sayad IDs must only be validated via the official API
