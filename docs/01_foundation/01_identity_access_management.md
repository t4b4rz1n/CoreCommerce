[⬅️ Back to Main Guide](../README.md)

# Module 1: Identity & Access Management (IAM)

## 1. Module Overview & Objectives
The Identity & Access Management (IAM) module acts as the security gateway for the entire multi-tenant Commerce Core platform. It is responsible for user registration, authentication, dynamic role-based access control (RBAC), user session tracking, and extensible customer profiles. All data is isolated by `tenant_id` to support SaaS model out of the box.

---

## 2. Functional Requirements

### Authentication & Recovery
- **Multi-Channel Login**: 
  - SMS OTP: User enters phone number -> gets a 6-digit OTP code.
  - Email OTP: User enters email -> gets a 6-digit OTP code.
  - Username/Password: Standard password-based authentication.
  - OAuth Providers: Google, Apple, and Github integration.
- **Account Verification**: Independent flags for verifying email (`is_email_verified`) and phone (`is_phone_verified`).
- **Account Recovery**: Secure password reset flow using time-limited tokens sent via email or SMS.

### Dynamic Role-Based Access Control (RBAC)
- **Role Management**: Admins can create dynamic roles per tenant (e.g., Warehouse Operator, B2B Agent).
- **Role Inheritance**: Roles can inherit permissions from a parent role (e.g., `Sales Manager` inherits from `Sales Representative`).
- **Granular Permissions**: Permissions are structured around resource + action (e.g., `Order:Read`, `Product:Write`, `Settings:Delete`).

### Session & Security Management
- **Session Tracking**: Track active logins, IP addresses, geographical location (via GeoIP), and user-agent.
- **Active Device Control**: Users can view all active devices/sessions and revoke specific ones (Remote Logout).
- **Brute Force Prevention**: Rate limiting on login attempts (IP and user-based). Block account temporarily after 5 failed attempts.
- **Audit Trails**: Log successful/failed logins and critical security alerts (e.g., "Password Changed from unrecognized IP").

### Flexible User Profile
- **Profile Types**: Support different customer configurations:
  - `individual`: Standard B2C buyers (Rose White).
  - `business` & `wholesale`: B2B buyers (Toctam), requiring tax IDs and corporate info.
  - `organization`: Multi-user business account.
- **Dynamic Fields**: Store dynamic user attributes without schema migrations using a PostgreSQL `JSONB` column.
- **Cross-Site Unified Accounts (Rose White + Toctam)**:
  - Identify when the same customer registers/purchases on both B2C (Rose White) and B2B (Toctam) tenants.
  - Match profiles via verified `phone` or `email` across different `tenant_id` records, allowing store managers to view unified multi-site purchase histories, loyalty stats, and lifetime values (CLV) from the central admin dashboard.

---

## 3. Database Schema (PostgreSQL)

```sql
-- Users Table
CREATE TABLE users (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id UUID NOT NULL,
    phone VARCHAR(20) NULL,
    email VARCHAR(255) NULL,
    username VARCHAR(100) NULL,
    password_hash VARCHAR(255) NULL,
    profile_type VARCHAR(50) DEFAULT 'individual' NOT NULL, -- individual, business, wholesale, organization
    is_active BOOLEAN DEFAULT TRUE NOT NULL,
    is_phone_verified BOOLEAN DEFAULT FALSE NOT NULL,
    is_email_verified BOOLEAN DEFAULT FALSE NOT NULL,
    custom_attributes JSONB DEFAULT '{}'::jsonb NOT NULL,
    created_at TIMESTAMP WITH TIME ZONE DEFAULT CURRENT_TIMESTAMP NOT NULL,
    updated_at TIMESTAMP WITH TIME ZONE DEFAULT CURRENT_TIMESTAMP NOT NULL,
    CONSTRAINT uq_users_email_tenant UNIQUE (email, tenant_id),
    CONSTRAINT uq_users_phone_tenant UNIQUE (phone, tenant_id),
    CONSTRAINT uq_users_username_tenant UNIQUE (username, tenant_id)
);
CREATE INDEX idx_users_tenant_attributes ON users USING gin (custom_attributes);
CREATE INDEX idx_users_tenant_id ON users(tenant_id);

-- Roles Table
CREATE TABLE roles (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id UUID NOT NULL,
    name VARCHAR(100) NOT NULL,
    description TEXT,
    parent_role_id UUID NULL REFERENCES roles(id) ON DELETE SET NULL,
    is_system BOOLEAN DEFAULT FALSE NOT NULL,
    created_at TIMESTAMP WITH TIME ZONE DEFAULT CURRENT_TIMESTAMP NOT NULL,
    updated_at TIMESTAMP WITH TIME ZONE DEFAULT CURRENT_TIMESTAMP NOT NULL,
    CONSTRAINT uq_roles_name_tenant UNIQUE (name, tenant_id)
);
CREATE INDEX idx_roles_tenant_id ON roles(tenant_id);

-- Permissions Table (Global Reference / Dynamic)
CREATE TABLE permissions (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    resource VARCHAR(100) NOT NULL, -- e.g., 'orders', 'products', 'inventory'
    action VARCHAR(50) NOT NULL,    -- e.g., 'create', 'read', 'update', 'delete', 'all'
    description TEXT,
    created_at TIMESTAMP WITH TIME ZONE DEFAULT CURRENT_TIMESTAMP NOT NULL,
    CONSTRAINT uq_permission_res_act UNIQUE (resource, action)
);

-- Role Permissions Mapping Table
CREATE TABLE role_permissions (
    role_id UUID NOT NULL REFERENCES roles(id) ON DELETE CASCADE,
    permission_id UUID NOT NULL REFERENCES permissions(id) ON DELETE CASCADE,
    PRIMARY KEY (role_id, permission_id)
);

-- User Roles Mapping Table
CREATE TABLE user_roles (
    user_id UUID NOT NULL REFERENCES users(id) ON DELETE CASCADE,
    role_id UUID NOT NULL REFERENCES roles(id) ON DELETE CASCADE,
    PRIMARY KEY (user_id, role_id)
);

-- Sessions Table
CREATE TABLE sessions (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    user_id UUID NOT NULL REFERENCES users(id) ON DELETE CASCADE,
    token_hash VARCHAR(255) NOT NULL UNIQUE,
    device_name VARCHAR(100),
    device_type VARCHAR(50), -- mobile, desktop, tablet
    ip_address VARCHAR(45) NOT NULL,
    location VARCHAR(255),
    expires_at TIMESTAMP WITH TIME ZONE NOT NULL,
    is_revoked BOOLEAN DEFAULT FALSE NOT NULL,
    created_at TIMESTAMP WITH TIME ZONE DEFAULT CURRENT_TIMESTAMP NOT NULL,
    last_active_at TIMESTAMP WITH TIME ZONE DEFAULT CURRENT_TIMESTAMP NOT NULL
);
CREATE INDEX idx_sessions_user_id ON sessions(user_id);
CREATE INDEX idx_sessions_expires_at ON sessions(expires_at);

-- OTP Requests Table
CREATE TABLE otp_requests (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id UUID NOT NULL,
    channel VARCHAR(20) NOT NULL, -- 'sms', 'email'
    recipient VARCHAR(255) NOT NULL,
    code_hash VARCHAR(255) NOT NULL,
    is_used BOOLEAN DEFAULT FALSE NOT NULL,
    expires_at TIMESTAMP WITH TIME ZONE NOT NULL,
    created_at TIMESTAMP WITH TIME ZONE DEFAULT CURRENT_TIMESTAMP NOT NULL
);
CREATE INDEX idx_otp_requests_recipient ON otp_requests(recipient);

-- Login History
CREATE TABLE login_history (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id UUID NOT NULL,
    user_id UUID NULL REFERENCES users(id) ON DELETE SET NULL,
    attempted_identity VARCHAR(255) NOT NULL,
    status VARCHAR(20) NOT NULL, -- 'success', 'failed'
    failure_reason VARCHAR(100) NULL,
    ip_address VARCHAR(45) NOT NULL,
    user_agent TEXT,
    created_at TIMESTAMP WITH TIME ZONE DEFAULT CURRENT_TIMESTAMP NOT NULL
);
CREATE INDEX idx_login_history_tenant ON login_history(tenant_id);
```

---

## 4. API Specifications (REST)

| Method | Endpoint | Description | Auth Required |
|--------|----------|-------------|---------------|
| `POST` | `/api/v1/auth/register` | Register standard user | No |
| `POST` | `/api/v1/auth/login` | Email/Password login -> returns JWT & Refresh Token | No |
| `POST` | `/api/v1/auth/otp/send` | Request OTP code (email or SMS) | No |
| `POST` | `/api/v1/auth/otp/verify` | Verify OTP and issue session tokens | No |
| `POST` | `/api/v1/auth/refresh` | Refresh access token | No |
| `POST` | `/api/v1/auth/logout` | Invalidate current session token | Yes |
| `GET`  | `/api/v1/auth/sessions` | View active sessions / devices | Yes |
| `DELETE`| `/api/v1/auth/sessions/:id` | Revoke specific session (remote logout) | Yes |
| `GET`  | `/api/v1/profile` | Retrieve dynamic profile attributes | Yes |
| `PUT`  | `/api/v1/profile` | Update profile fields & custom attributes | Yes |

---

## 5. Technical Pre-requisites & Checklist

- [ ] Select password hashing algorithm (recommended: **Argon2id** or **bcrypt**).
- [ ] Select external SMS gateway API client (e.g., Kavenegar, Twilio, etc.).
- [ ] Decide JWT signing method (symmetric HS256 vs asymmetric RS256/ES256).
- [ ] Setup Redis for temporary rate limit tracking and active token revocation list (blacklist/whitelist).
- [ ] Configure IP detection middleware supporting proxies (e.g., Cloudflare `CF-Connecting-IP`).
