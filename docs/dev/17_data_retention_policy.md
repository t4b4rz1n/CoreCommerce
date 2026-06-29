[⬅️ Back to Main Guide](../README.md) | [📋 Developer Index](./19_index.md)

# Data Retention Policy

> **Target Audience**: Backend, DevOps, and Legal/Compliance Teams  
> **Objective**: Define policies for data retention, archiving, and deletion

---

## 1. General Principles

1. **Storage Cost Optimization**: Do not store unnecessary data in the primary database.
2. **Compliance**: Adhere to privacy laws and financial document retention regulations (Iran E-Commerce / GDPR).
3. **Performance**: Keep heavily used tables (like carts and logs) small.
4. **Soft Delete vs Hard Delete**: Use Soft Delete for interconnected data, and Hard Delete after the Retention period ends.

---

## 2. Data Retention Schedule

### 🛒 Cart & Checkout
| Data Type | Primary DB Period | Action After Period | Reason |
|----------|-----------------|------------------|------|
| **Guest Carts** | 30 days | Hard Delete | Cleanup abandoned carts |
| **User Carts (Abandoned)** | 90 days | Hard Delete | - |
| **User Carts (Purchased)** | Immediately | Hard Delete (Converted to Order) | - |

### 📦 Orders & Financial
| Data Type | Primary DB Period | Action After Period | Reason |
|----------|-----------------|------------------|------|
| **Orders (Successful)** | 5 years | Archive (Cold Storage) | Legal requirement for financial docs |
| **Orders (Cancelled/Failed)** | 2 years | Archive | Behavioral analysis |
| **Invoices (PDFs)** | 10 years | Store in S3 | Tax law |
| **Payment Logs** | 1 year | Archive | Bank reconciliation |

### 👤 Users & IAM
| Data Type | Primary DB Period | Action After Period | Reason |
|----------|-----------------|------------------|------|
| **Active Users** | Until deletion requested | - | - |
| **Deleted Users** | 6 months | Hard Delete/Anonymize | Account recovery grace period + GDPR |
| **OTP Codes** | 24 hours | Hard Delete | Security and volume issues |
| **Sessions/Tokens** | 30 days | Hard Delete | - |

### 📊 Logs & Analytics
| Data Type | Primary DB Period | Action After Period | Reason |
|----------|-----------------|------------------|------|
| **API Access Logs** | 30 days (Elastic/Loki) | Archive (S3) for 1 year | Security audit |
| **Security Audit Logs** | 1 year (DB) | Archive for 5 years | Track admin actions |
| **AI Behavior Tracking** | 6 months (DB) | Rollup (Aggregation) & Delete | High data volume |
| **Inventory Movements** | 2 years | Archive | Inventory history |

### ✉️ Communications
| Data Type | Primary DB Period | Action After Period | Reason |
|----------|-----------------|------------------|------|
| **Notifications (Sent)** | 3 months | Hard Delete | No need for long history |
| **Emails/SMS Logs** | 6 months | Archive | Track message delivery |

---

## 3. Data Anonymization Process

When a user requests account deletion (or must be deleted by law), but their financial documents (orders) must be retained, the data is Anonymized:

```sql
-- Sample update during anonymization
UPDATE users
SET 
  first_name = 'Deleted',
  last_name = 'User',
  email = CONCAT('deleted_', id, '@anonymized.local'),
  phone = NULL,
  national_id = NULL,
  is_active = false,
  deleted_at = NOW()
WHERE id = 'user-uuid';
```
*Shipping addresses in past orders remain untouched (accounting requirement).*

---

## 4. Background Jobs for Data Retention

These jobs run as Cron tasks (defined in `06_background_jobs.md`):

1. **`cron_cleanup_carts`**: Nightly - Delete carts matching the policy.
2. **`cron_cleanup_otps`**: Hourly - Delete expired OTPs.
3. **`cron_archive_logs`**: Monthly - Move old logs to S3 (Parquet or CSV format).
4. **`cron_anonymize_users`**: Daily - Apply Anonymization to users whose 6-month soft-delete period has ended.
