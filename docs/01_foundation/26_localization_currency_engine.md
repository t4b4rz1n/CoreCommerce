[⬅️ Back to Main Guide](../README.md)

# Module 26: Localization & Currency Engine

## 1. Module Overview & Objectives
The Localization & Currency Engine enables the platform to serve customers in multiple languages, currencies, and regional formats without requiring separate deployments. It manages product content translations, real-time exchange rate synchronization, per-locale formatting rules (numbers, dates, addresses), and locale-aware routing, all fully isolated per `tenant_id` while sharing a common translation infrastructure.

---

## 2. Functional Requirements

### Locale & Language Management
- **Supported Locales**: Each tenant configures a set of active locales (e.g., `fa-IR`, `en-US`, `ar-SA`).
- **Default Locale**: Define a primary locale for the storefront; used as fallback when a translation is missing.
- **Locale Detection & Routing**:
  - Auto-detect preferred locale from `Accept-Language` HTTP header.
  - Allow explicit locale selection via URL prefix (e.g., `/en/products/...`) or subdomain (e.g., `en.store.com`).
  - Persist user's locale preference to their profile.
- **RTL / LTR Support**: Automatically apply right-to-left layout for RTL locales (Arabic, Hebrew, Persian).
- **Number Formatting**: Format numbers according to locale conventions:
  - Persian: `12,345,678` with Persian-Indic digits (example omitted).
  - English: `12,345,678`.
- **Date & Time Formatting**:
  - Jalali (Shamsi) calendar support for `fa-IR` locale.
  - Gregorian format for `en-US` (`06/29/2026`).
  - Hijri calendar support for `ar-SA`.
- **Address Format**: Render address forms and labels according to country-specific address schemas (e.g., Iran: Province → City → Street → Postal Code; US: Street → City → State → ZIP).

### Content Translation (Translatable Entities)
- **Translatable Fields**: The following entities have translatable text fields:
  - **Products**: `name`, `short_description`, `description`.
  - **Product Variants**: `name`.
  - **Categories**: `name`, `description`, `meta_title`, `meta_description`.
  - **Attributes & Values**: `name` (e.g., `Color` → `Color-FA`; `Red` → `Red-FA`).
  - **CMS Pages & Blocks**: `title`, `content`, `meta_title`, `meta_description`.
  - **Shipping Methods**: `name`, `description`.
  - **Notification Templates**: `subject`, `body`.
  - **Return Reasons**: `label`.
- **Translation Completeness**: Track which fields have been translated per locale, surfacing untranslated content to admins.
- **Fallback Strategy**: If a translation is missing for a requested locale, serve the default locale content rather than returning empty values.
- **Machine Translation Assist**: Optionally integrate with DeepL or Google Translate API to generate a draft translation for admin review.

### Currency Management
- **Multiple Currencies**: Each tenant can enable multiple display currencies (e.g., IRR, USD, EUR, AED).
- **Base Currency**: All prices are stored in the tenant's base currency (e.g., IRR). Prices in other currencies are computed dynamically via exchange rates.
- **Exchange Rate Sources**:
  - **Automatic**: Fetch rates from a live exchange rate API (e.g., Open Exchange Rates, Fixer.io, or Bank Markazi Iran API for IRR rates) on a configurable schedule (hourly, daily).
  - **Manual Override**: Admins can manually set exchange rates (e.g., for businesses wanting to control displayed foreign prices).
- **Rate Snapshots**: Store a history of exchange rates; orders record the rate at the time of purchase to allow accurate reconciliation.
- **Currency Rounding Rules**: Define rounding precision per currency (e.g., IRR to nearest 1,000; USD to nearest cent).
- **Currency-Specific Pricing (Optional)**: Allow merchants to set explicit prices for specific currencies instead of using auto-converted rates (e.g., price in USD is $9.99 explicitly, not auto-calculated from IRR).

---

## 3. Database Schema (PostgreSQL)

```sql
-- Tenant Active Locales
CREATE TABLE tenant_locales (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id UUID NOT NULL,
    locale_code VARCHAR(10) NOT NULL,   -- e.g., 'fa-IR', 'en-US', 'ar-SA'
    name VARCHAR(100) NOT NULL,         -- e.g., 'Persian (Iran)'
    is_default BOOLEAN DEFAULT FALSE NOT NULL,
    is_active BOOLEAN DEFAULT TRUE NOT NULL,
    created_at TIMESTAMP WITH TIME ZONE DEFAULT CURRENT_TIMESTAMP NOT NULL,
    CONSTRAINT uq_tenant_locale UNIQUE (tenant_id, locale_code)
);
CREATE INDEX idx_tenant_locales_tenant ON tenant_locales(tenant_id);

-- Translations Table (Universal - covers all translatable entities)
CREATE TABLE translations (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id UUID NOT NULL,
    entity_type VARCHAR(100) NOT NULL,  -- e.g., 'product', 'category', 'attribute_value'
    entity_id UUID NOT NULL,
    locale_code VARCHAR(10) NOT NULL,
    field_name VARCHAR(100) NOT NULL,   -- e.g., 'name', 'description', 'meta_title'
    value TEXT NOT NULL,
    is_machine_translated BOOLEAN DEFAULT FALSE NOT NULL,
    translated_by UUID NULL,            -- References users(id)
    created_at TIMESTAMP WITH TIME ZONE DEFAULT CURRENT_TIMESTAMP NOT NULL,
    updated_at TIMESTAMP WITH TIME ZONE DEFAULT CURRENT_TIMESTAMP NOT NULL,
    CONSTRAINT uq_translation UNIQUE (entity_type, entity_id, locale_code, field_name)
);
CREATE INDEX idx_translations_lookup ON translations(entity_type, entity_id, locale_code);
CREATE INDEX idx_translations_tenant ON translations(tenant_id);
-- GIN Index for full-text search within translation values
CREATE INDEX idx_translations_value_fts ON translations USING gin(to_tsvector('simple', value));

-- Tenant Active Currencies
CREATE TABLE tenant_currencies (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id UUID NOT NULL,
    currency_code VARCHAR(10) NOT NULL,  -- ISO 4217, e.g., 'IRR', 'USD', 'EUR'
    name VARCHAR(100) NOT NULL,
    symbol VARCHAR(10) NOT NULL,         -- e.g., '﷼', '$', '€'
    decimal_places INT DEFAULT 2 NOT NULL,
    rounding_unit DECIMAL(15, 4) DEFAULT 1 NOT NULL, -- e.g., 1000 for IRR
    is_base BOOLEAN DEFAULT FALSE NOT NULL,
    is_active BOOLEAN DEFAULT TRUE NOT NULL,
    CONSTRAINT uq_tenant_currency UNIQUE (tenant_id, currency_code)
);
CREATE INDEX idx_tenant_currencies_tenant ON tenant_currencies(tenant_id);

-- Exchange Rates
CREATE TABLE exchange_rates (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id UUID NOT NULL,
    from_currency VARCHAR(10) NOT NULL,  -- Base currency
    to_currency VARCHAR(10) NOT NULL,    -- Target currency
    rate DECIMAL(20, 8) NOT NULL,        -- e.g., 0.00002381 (1 IRR in USD)
    is_manual_override BOOLEAN DEFAULT FALSE NOT NULL,
    source VARCHAR(100) NULL,            -- e.g., 'open_exchange_rates', 'manual'
    fetched_at TIMESTAMP WITH TIME ZONE DEFAULT CURRENT_TIMESTAMP NOT NULL,
    CONSTRAINT uq_exchange_rate_tenant UNIQUE (tenant_id, from_currency, to_currency)
);
CREATE INDEX idx_exchange_rates_lookup ON exchange_rates(tenant_id, from_currency, to_currency);

-- Exchange Rate History (For order reconciliation)
CREATE TABLE exchange_rate_history (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id UUID NOT NULL,
    from_currency VARCHAR(10) NOT NULL,
    to_currency VARCHAR(10) NOT NULL,
    rate DECIMAL(20, 8) NOT NULL,
    recorded_at TIMESTAMP WITH TIME ZONE DEFAULT CURRENT_TIMESTAMP NOT NULL
);
CREATE INDEX idx_exchange_rate_history_lookup ON exchange_rate_history(tenant_id, from_currency, to_currency, recorded_at DESC);

-- Explicit Currency Prices (Optional product-level currency overrides)
CREATE TABLE variant_currency_prices (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id UUID NOT NULL,
    variant_id UUID NOT NULL,           -- References product_variants(id)
    currency_code VARCHAR(10) NOT NULL,
    price DECIMAL(15, 4) NOT NULL,
    compare_at_price DECIMAL(15, 4) NULL,
    updated_at TIMESTAMP WITH TIME ZONE DEFAULT CURRENT_TIMESTAMP NOT NULL,
    CONSTRAINT uq_variant_currency_price UNIQUE (variant_id, currency_code)
);
```

---

## 4. API Specifications (REST)

| Method | Endpoint | Description | Auth Required |
|--------|----------|-------------|---------------|
| `GET`  | `/api/v1/locales` | Get list of active locales for the current tenant | No |
| `GET`  | `/api/v1/currencies` | Get list of active currencies with current exchange rates | No |
| `GET`  | `/api/v1/products/:id?locale=fa-IR&currency=USD` | Get product with translated fields and converted prices | Optional |
| `GET`  | `/api/v1/admin/locales` | List configured locales | Yes (Admin) |
| `POST` | `/api/v1/admin/locales` | Add a new locale | Yes (Admin) |
| `DELETE`| `/api/v1/admin/locales/:code` | Deactivate a locale | Yes (Admin) |
| `GET`  | `/api/v1/admin/translations/:entity_type/:entity_id` | Get all translations for an entity | Yes (Admin) |
| `PUT`  | `/api/v1/admin/translations/:entity_type/:entity_id` | Save translations for an entity (bulk upsert) | Yes (Admin) |
| `GET`  | `/api/v1/admin/translations/missing` | List entity fields with missing translations | Yes (Admin) |
| `POST` | `/api/v1/admin/translations/machine-translate` | Request machine translation draft for an entity | Yes (Admin) |
| `GET`  | `/api/v1/admin/currencies` | List configured currencies | Yes (Admin) |
| `POST` | `/api/v1/admin/currencies` | Add a new display currency | Yes (Admin) |
| `GET`  | `/api/v1/admin/exchange-rates` | Get current exchange rates | Yes (Admin) |
| `PUT`  | `/api/v1/admin/exchange-rates` | Manually set an exchange rate override | Yes (Admin) |
| `POST` | `/api/v1/admin/exchange-rates/sync` | Force fetch latest rates from external API | Yes (Admin) |

---

## 5. Technical Pre-requisites & Checklist

- [ ] Integrate with a Jalali calendar library (e.g., `jalaali-js` for Node.js or `jdatetime` for Python) for date conversion and formatting in `fa-IR` locale.
- [ ] Select exchange rate data provider: evaluate **Open Exchange Rates**, **Fixer.io**, or **CBI (Central Bank of Iran) API** for IRR rates. Configure automatic sync with a cron job (e.g., every 6 hours).
- [ ] Design translation retrieval as a middleware layer: when an API request includes a `locale` parameter, automatically join the `translations` table for all translatable fields before returning the response. Use a generic ORM mixin or query builder plugin.
- [ ] Implement a locale detection middleware: priority order is (1) URL prefix, (2) `Accept-Language` header, (3) user profile preference, (4) tenant default locale.
- [ ] Ensure all product price endpoints accept an optional `currency` query parameter and return a `converted_price` field alongside the base currency price, using the latest exchange rate from cache (Redis).
- [ ] Seed standard address format schemas for key markets (Iran, UAE, USA) in a JSON config file. Use schema to render dynamic address forms on the frontend.
- [ ] Cache translated content aggressively (Redis, keyed by `entity_type:entity_id:locale`). Invalidate cache on translation update via an event listener.
- [ ] Store the exchange rate used on each order in `orders.currency_rate_snapshot` (add this field to the orders table) for accurate historical financial reporting.
