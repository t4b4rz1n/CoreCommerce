[⬅️ Back to Main Guide](../README.md)

# Module 24: Tax & Accounting Engine

## 1. Module Overview & Objectives
The Tax & Accounting Engine handles automated tax calculation at checkout, management of tax rules by region and product category, generation of legal tax invoices (Official Invoice), and structured accounting exports for integration with ERP or accounting software. It ensures compliance with Iranian VAT (Value Added Tax) regulations as well as international tax frameworks for multi-region deployments, all isolated by `tenant_id`.

---

## 2. Functional Requirements

### Tax Rules & Jurisdiction Management
- **Tax Rate Configuration**: Define tax rates per (jurisdiction + product category) combination.
  - Example: Electronics taxed at 9% VAT in Iran; Books taxed at 0% (exempt).
- **Tax Jurisdictions**: Map tax zones to countries, regions (provinces), or cities.
- **Tax Exemption Classes**: Classify products as `standard`, `reduced`, `zero_rated`, or `exempt`.
- **Customer Tax Exemption**: Mark specific B2B companies or customers as tax-exempt (e.g., government entities, NGOs); exempt customers are not charged tax at checkout.
- **Multiple Tax Lines**: Support stacking multiple tax types on a single line item (e.g., VAT + Municipal Tax).

### Checkout Tax Calculation
- **Real-Time Calculation**: At checkout, determine the customer's tax jurisdiction from their shipping address. Look up applicable rates. Apply to each line item individually based on its product tax class.
- **Tax-Inclusive vs. Tax-Exclusive Pricing**: Support both modes:
  - **Exclusive**: Displayed price does not include tax; tax is added at checkout.
  - **Inclusive**: Displayed price already includes tax; tax portion is extracted for reporting.
- **Shipping Tax**: Optionally apply tax to shipping charges based on jurisdiction rules.
- **Tax Rounding**: Apply configurable rounding rules (round half up per line item vs. round total tax).

### Legal Invoice Generation
- **Formal Tax Invoice (Official Invoice)**: Generate a compliant tax invoice for every completed order containing:
  - Seller's legal name, address, tax registration number.
  - Buyer's name, address, and national/tax ID.
  - Line items with unit prices, quantities, discounts, tax amounts, and totals.
  - Sequential invoice serial number.
  - QR code for digital verification.
- **Credit Note (Return Invoice)**: Generate a credit note for refunded orders.
- **Proforma Invoice**: Generate non-binding proforma invoices for B2B quote requests.
- **PDF Generation**: Render invoices as downloadable, print-ready PDF files.
- **Invoice Archiving**: Store all generated invoice PDFs for a legally required retention period (7 years per Iranian tax law).

### Tax Reporting & Accounting Exports
- **VAT Return Summary**: Aggregate taxable sales, exempt sales, and total VAT collected per reporting period (monthly/quarterly).
- **Tax Liability Report**: Show total tax collected, tax owed, and reconciliation notes.
- **Chart of Accounts Mapping**: Map revenue, discount, tax, and refund amounts to standard accounting ledger codes.
- **ERP/Accounting Export Formats**:
  - Excel/CSV export of tax transactions.
  - JSON export compatible with common accounting APIs (e.g., HesabFA, Donya, Quickbooks).
- **IRSST/e-Invoice Compliance** (Iran): Support for future integration with Iran's electronic invoicing system (Taxpayer System / IRSST) for digital tax submission.

---

## 3. Database Schema (PostgreSQL)

```sql
-- Tax Jurisdictions
CREATE TABLE tax_jurisdictions (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id UUID NOT NULL,
    name VARCHAR(255) NOT NULL,           -- e.g., 'Iran - Nationwide', 'Tehran Province'
    country_code VARCHAR(10) NOT NULL,    -- ISO 3166-1 alpha-2, e.g., 'IR', 'US'
    region_code VARCHAR(50) NULL,         -- Province/State code, e.g., 'IR-TEH'
    city VARCHAR(100) NULL,
    created_at TIMESTAMP WITH TIME ZONE DEFAULT CURRENT_TIMESTAMP NOT NULL,
    CONSTRAINT uq_jurisdiction_tenant UNIQUE (tenant_id, country_code, region_code, city)
);
CREATE INDEX idx_tax_jurisdictions_tenant ON tax_jurisdictions(tenant_id);

-- Product Tax Classes
CREATE TABLE tax_classes (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id UUID NOT NULL,
    name VARCHAR(100) NOT NULL,   -- e.g., 'Standard', 'Digital Goods', 'Books (Exempt)'
    description TEXT NULL,
    created_at TIMESTAMP WITH TIME ZONE DEFAULT CURRENT_TIMESTAMP NOT NULL,
    CONSTRAINT uq_tax_class_name_tenant UNIQUE (name, tenant_id)
);

-- Tax Rates (Junction of Jurisdiction + Tax Class)
CREATE TABLE tax_rates (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id UUID NOT NULL,
    jurisdiction_id UUID NOT NULL REFERENCES tax_jurisdictions(id) ON DELETE CASCADE,
    tax_class_id UUID NOT NULL REFERENCES tax_classes(id) ON DELETE CASCADE,
    name VARCHAR(100) NOT NULL,           -- e.g., 'Iranian VAT', 'Municipal Surcharge'
    rate DECIMAL(6, 4) NOT NULL,          -- e.g., 0.0900 = 9%
    is_compound BOOLEAN DEFAULT FALSE,    -- If true, applies on top of previous taxes
    is_inclusive BOOLEAN DEFAULT FALSE,   -- Price already includes this tax
    valid_from DATE NOT NULL,
    valid_to DATE NULL,                   -- NULL = indefinitely active
    created_at TIMESTAMP WITH TIME ZONE DEFAULT CURRENT_TIMESTAMP NOT NULL,
    CONSTRAINT uq_tax_rate_jurisdiction_class UNIQUE (jurisdiction_id, tax_class_id, valid_from)
);
CREATE INDEX idx_tax_rates_tenant ON tax_rates(tenant_id);
CREATE INDEX idx_tax_rates_lookup ON tax_rates(jurisdiction_id, tax_class_id);

-- Tax Exempt Entities (Companies or customers that are tax-exempt)
CREATE TABLE tax_exemptions (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id UUID NOT NULL,
    entity_type VARCHAR(50) NOT NULL,     -- user, company
    entity_id UUID NOT NULL,             -- user_id or company_id
    exemption_certificate VARCHAR(255) NULL,
    valid_until DATE NULL,
    created_at TIMESTAMP WITH TIME ZONE DEFAULT CURRENT_TIMESTAMP NOT NULL,
    CONSTRAINT uq_exemption_entity_tenant UNIQUE (entity_id, tenant_id)
);

-- Order Tax Lines (Immutable snapshot of taxes applied to each order item)
CREATE TABLE order_tax_lines (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id UUID NOT NULL,
    order_id UUID NOT NULL,         -- References orders(id)
    order_item_id UUID NULL,        -- References order_items(id). NULL = shipping tax
    tax_rate_id UUID NOT NULL REFERENCES tax_rates(id) ON DELETE RESTRICT,
    tax_name VARCHAR(100) NOT NULL, -- Snapshot of tax name at time of purchase
    rate DECIMAL(6, 4) NOT NULL,    -- Snapshot of rate at time of purchase
    taxable_amount DECIMAL(15, 4) NOT NULL,
    tax_amount DECIMAL(15, 4) NOT NULL,
    created_at TIMESTAMP WITH TIME ZONE DEFAULT CURRENT_TIMESTAMP NOT NULL
);
CREATE INDEX idx_order_tax_lines_order ON order_tax_lines(order_id);
CREATE INDEX idx_order_tax_lines_tenant_date ON order_tax_lines(tenant_id, created_at);

-- Generated Invoices
CREATE TABLE tax_invoices (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id UUID NOT NULL,
    order_id UUID NOT NULL UNIQUE,  -- References orders(id)
    invoice_type VARCHAR(50) DEFAULT 'tax_invoice' NOT NULL,
    -- tax_invoice, credit_note, proforma
    invoice_number VARCHAR(100) NOT NULL,
    serial_number BIGINT NOT NULL,  -- Sequential counter per tenant per year
    buyer_name VARCHAR(255) NOT NULL,
    buyer_tax_id VARCHAR(100) NULL,
    buyer_address TEXT NULL,
    subtotal DECIMAL(15, 4) NOT NULL,
    total_discount DECIMAL(15, 4) DEFAULT 0 NOT NULL,
    total_tax DECIMAL(15, 4) NOT NULL,
    grand_total DECIMAL(15, 4) NOT NULL,
    pdf_url VARCHAR(512) NULL,      -- URL to stored PDF in file storage
    irsst_submission_id VARCHAR(255) NULL, -- Iran e-invoice system reference ID
    irsst_status VARCHAR(50) NULL,         -- pending, submitted, confirmed, rejected
    issued_at TIMESTAMP WITH TIME ZONE DEFAULT CURRENT_TIMESTAMP NOT NULL,
    CONSTRAINT uq_invoice_number_tenant UNIQUE (invoice_number, tenant_id),
    CONSTRAINT uq_serial_number_tenant UNIQUE (serial_number, tenant_id)
);
CREATE INDEX idx_tax_invoices_tenant ON tax_invoices(tenant_id);
CREATE INDEX idx_tax_invoices_order ON tax_invoices(order_id);

-- Accounting Ledger Entries (Chart of Accounts mapping)
CREATE TABLE accounting_ledger_entries (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id UUID NOT NULL,
    invoice_id UUID NULL REFERENCES tax_invoices(id),
    order_id UUID NULL,
    entry_type VARCHAR(50) NOT NULL,
    -- revenue, discount, vat_payable, shipping_revenue, refund_expense, gift_card_liability
    ledger_code VARCHAR(50) NOT NULL,   -- e.g., '4000' for Sales Revenue
    description TEXT NULL,
    amount DECIMAL(15, 4) NOT NULL,
    direction VARCHAR(10) NOT NULL,     -- debit, credit
    transaction_date DATE NOT NULL,
    created_at TIMESTAMP WITH TIME ZONE DEFAULT CURRENT_TIMESTAMP NOT NULL
);
CREATE INDEX idx_ledger_entries_tenant_date ON accounting_ledger_entries(tenant_id, transaction_date);
```

---

## 4. API Specifications (REST)

| Method | Endpoint | Description | Auth Required |
|--------|----------|-------------|---------------|
| `POST` | `/api/v1/tax/calculate` | Calculate tax for a given cart/address (used at checkout) | Yes |
| `GET`  | `/api/v1/invoices/:order_id` | Download the PDF tax invoice for an order | Yes |
| `GET`  | `/api/v1/admin/tax/jurisdictions` | List all configured tax jurisdictions | Yes (Admin) |
| `POST` | `/api/v1/admin/tax/jurisdictions` | Create a new tax jurisdiction | Yes (Admin) |
| `GET`  | `/api/v1/admin/tax/rates` | List all tax rates | Yes (Admin) |
| `POST` | `/api/v1/admin/tax/rates` | Create a new tax rate for a jurisdiction + class | Yes (Admin) |
| `GET`  | `/api/v1/admin/tax/classes` | List tax classes | Yes (Admin) |
| `POST` | `/api/v1/admin/tax/classes` | Create a new product tax class | Yes (Admin) |
| `POST` | `/api/v1/admin/tax/exemptions` | Grant tax exemption to a user or company | Yes (Admin) |
| `GET`  | `/api/v1/admin/reports/tax/vat-return` | Generate VAT return summary for a period | Yes (Admin) |
| `GET`  | `/api/v1/admin/reports/tax/liability` | Get total outstanding tax liability | Yes (Admin) |
| `GET`  | `/api/v1/admin/reports/accounting/export` | Export accounting ledger in CSV/JSON for a date range | Yes (Admin) |
| `POST` | `/api/v1/admin/invoices/:id/reissue` | Re-generate and re-deliver a tax invoice PDF | Yes (Admin) |

---

## 5. Technical Pre-requisites & Checklist

- [ ] Choose PDF generation library: **Puppeteer** (HTML→PDF) or **WeasyPrint** (Python/HTML→PDF) for rendering formal tax invoice templates.
- [ ] Design a sequential invoice serial number generator per tenant per fiscal year (e.g., using a `tax_invoice_counters` table with row-level locking: `SELECT counter FOR UPDATE; UPDATE counter SET value = value + 1`).
- [ ] Store all generated invoice PDFs in the file storage system with a 7-year retention policy (do not allow deletion before retention period expires).
- [ ] Implement tax calculation as a pure function that accepts `(line_items[], shipping_address, customer_id)` and returns `tax_lines[]` to allow testing without side effects.
- [ ] Cache tax rate lookups in Redis with a short TTL (e.g., 5 minutes) to avoid repeated database queries during high-traffic checkout periods.
- [ ] Research Iran IRSST (Taxpayer System) integration requirements for digital invoice submission; plan for future webhook-based status updates.
- [ ] Define Chart of Accounts codes in a configuration file (not hard-coded) to allow tenants to customize ledger mapping for their accounting software.
- [ ] Handle tax-inclusive pricing edge cases: when `is_inclusive = true`, extract tax from the stored price using `tax = price - (price / (1 + rate))` to avoid double-counting.
