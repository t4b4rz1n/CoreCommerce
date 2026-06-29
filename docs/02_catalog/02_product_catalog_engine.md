[⬅️ Back to Main Guide](../README.md)

# Module 2: Product & Catalog Engine

## 1. Module Overview & Objectives
The Product & Catalog Engine governs the creation, organization, and display of products in a multi-tenant e-commerce platform. It provides flexibility to support multiple business models (B2C, B2B, digital goods, subscriptions) using dynamic attributes, high-performance variant generation, and hierarchical category structures, all isolated by `tenant_id`.

---

## 2. Functional Requirements

### Product Types
- **Simple**: Standard physical items (e.g., a book).
- **Variable**: Products with different options like size, color, etc. (e.g., clothing).
- **Digital**: Downloadable files or license keys (e.g., software, PDF ebooks).
- **Subscription**: Recurring billing items (e.g., SaaS license, monthly subscription box).
- **Bundle**: Combinations of multiple existing products sold together.
- **Service**: Non-tangible items with booking/appointment requirements.

### Dynamic Attribute System
- **Custom Attributes**: Define fields (e.g., "CPU Speed", "Fabric Weight") with variable input types (text, select, boolean, multiselect).
- **Attribute Groups**: Group attributes for clean display on frontend specification tables.
- **Category-Based Filtering**: Map specific attributes to categories so that only relevant attributes show up for products in those categories.

### Product Variant Management
- **Matrix Generation**: Auto-generate all permutations of variants when attributes (e.g., Color Red/Blue + Size S/M) are selected.
- **Variant Identity**: Each variant has its own SKU, barcode (UPC/EAN), pricing, stock tracking, assets (images), and dimensions (weight/volume).
- **Variant Specific Attributes**: Define distinct warranties (`warranty_info`), expiration dates (`expiration_date`), colors, and volume capacities at the individual variant level (e.g. cosmetical items with varying expiry timelines).
- **Accounting Price Source**: Variant price lists (cooperation B2B, retail B2C, tiered) are read-only views synchronized directly from the primary accounting system.
- **Multimedia (Images & Videos)**: Store multiple product images and multiple product video URLs (`video_urls` as a JSONB array) at the variant level.

### Catalog Structure & Relationships
- **Categories**: Hierarchical tree-like structure with infinite depth nesting.
- **Collections & Tags**: Group products across categories for promotions, landing pages, or search tags.
- **Product Relationships**: Configure product relations for upselling/cross-selling:
  - Related Products: Alternative items.
  - Similar Products: Alternatives in the same price range.
  - Frequently Bought Together: Suggestive cross-selling items.

---

## 3. Database Schema (PostgreSQL)

```sql
-- Categories Table
CREATE TABLE categories (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id UUID NOT NULL,
    parent_id UUID NULL REFERENCES categories(id) ON DELETE SET NULL,
    name VARCHAR(255) NOT NULL,
    slug VARCHAR(255) NOT NULL,
    description TEXT,
    image_url VARCHAR(512),
    status VARCHAR(50) DEFAULT 'active' NOT NULL, -- active, draft, archived
    order_index INT DEFAULT 0 NOT NULL,
    created_at TIMESTAMP WITH TIME ZONE DEFAULT CURRENT_TIMESTAMP NOT NULL,
    updated_at TIMESTAMP WITH TIME ZONE DEFAULT CURRENT_TIMESTAMP NOT NULL,
    CONSTRAINT uq_categories_slug_tenant UNIQUE (slug, tenant_id)
);
CREATE INDEX idx_categories_tenant ON categories(tenant_id);

-- Brands Table
CREATE TABLE brands (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id UUID NOT NULL,
    name VARCHAR(255) NOT NULL,
    slug VARCHAR(255) NOT NULL,
    logo_url VARCHAR(512),
    description TEXT,
    status VARCHAR(50) DEFAULT 'active' NOT NULL,
    created_at TIMESTAMP WITH TIME ZONE DEFAULT CURRENT_TIMESTAMP NOT NULL,
    updated_at TIMESTAMP WITH TIME ZONE DEFAULT CURRENT_TIMESTAMP NOT NULL,
    CONSTRAINT uq_brands_slug_tenant UNIQUE (slug, tenant_id)
);
CREATE INDEX idx_brands_tenant ON brands(tenant_id);

-- Attribute Groups Table
CREATE TABLE attribute_groups (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id UUID NOT NULL,
    name VARCHAR(255) NOT NULL,
    description TEXT,
    created_at TIMESTAMP WITH TIME ZONE DEFAULT CURRENT_TIMESTAMP NOT NULL
);

-- Attributes Table
CREATE TABLE attributes (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id UUID NOT NULL,
    group_id UUID NULL REFERENCES attribute_groups(id) ON DELETE SET NULL,
    name VARCHAR(255) NOT NULL,
    code VARCHAR(100) NOT NULL, -- e.g., 'color', 'cpu_speed'
    type VARCHAR(50) DEFAULT 'text' NOT NULL, -- text, textarea, number, select, boolean, date
    is_filterable BOOLEAN DEFAULT TRUE NOT NULL,
    is_required BOOLEAN DEFAULT FALSE NOT NULL,
    created_at TIMESTAMP WITH TIME ZONE DEFAULT CURRENT_TIMESTAMP NOT NULL,
    CONSTRAINT uq_attributes_code_tenant UNIQUE (code, tenant_id)
);

-- Attribute Options (For select/multiselect types)
CREATE TABLE attribute_options (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    attribute_id UUID NOT NULL REFERENCES attributes(id) ON DELETE CASCADE,
    value VARCHAR(255) NOT NULL,
    label VARCHAR(255) NOT NULL
);

-- Category Attributes mapping (which attributes belong to which category)
CREATE TABLE category_attributes (
    category_id UUID NOT NULL REFERENCES categories(id) ON DELETE CASCADE,
    attribute_id UUID NOT NULL REFERENCES attributes(id) ON DELETE CASCADE,
    PRIMARY KEY (category_id, attribute_id)
);

-- Products Table
CREATE TABLE products (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id UUID NOT NULL,
    brand_id UUID NULL REFERENCES brands(id) ON DELETE SET NULL,
    type VARCHAR(50) DEFAULT 'simple' NOT NULL, -- simple, variable, digital, subscription, bundle, service
    name VARCHAR(255) NOT NULL,
    slug VARCHAR(255) NOT NULL,
    summary TEXT,
    description TEXT,
    status VARCHAR(50) DEFAULT 'draft' NOT NULL, -- draft, active, archived
    metadata JSONB DEFAULT '{}'::jsonb NOT NULL, -- digital links, subscription duration, service duration details
    created_at TIMESTAMP WITH TIME ZONE DEFAULT CURRENT_TIMESTAMP NOT NULL,
    updated_at TIMESTAMP WITH TIME ZONE DEFAULT CURRENT_TIMESTAMP NOT NULL,
    CONSTRAINT uq_products_slug_tenant UNIQUE (slug, tenant_id)
);
CREATE INDEX idx_products_tenant ON products(tenant_id);
CREATE INDEX idx_products_metadata ON products USING gin (metadata);

-- Product Category Mapping
CREATE TABLE product_categories (
    product_id UUID NOT NULL REFERENCES products(id) ON DELETE CASCADE,
    category_id UUID NOT NULL REFERENCES categories(id) ON DELETE CASCADE,
    PRIMARY KEY (product_id, category_id)
);

-- Product Variants
CREATE TABLE product_variants (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id UUID NOT NULL,
    product_id UUID NOT NULL REFERENCES products(id) ON DELETE CASCADE,
    sku VARCHAR(100) NOT NULL,
    barcode VARCHAR(100),
    price DECIMAL(15, 4) NOT NULL, -- Synchronized from accounting system
    compare_at_price DECIMAL(15, 4) NULL, -- Retail/Original price if on discount. Synced from accounting.
    is_default BOOLEAN DEFAULT FALSE NOT NULL,
    images JSONB DEFAULT '[]'::jsonb NOT NULL, -- List of image URLs
    video_urls JSONB DEFAULT '[]'::jsonb NOT NULL, -- List of product variant video links
    warranty_info VARCHAR(255) NULL, -- Warranty info specific to variant
    expiration_date DATE NULL, -- Expiry info for cosmetics/perishables
    weight DECIMAL(10, 3) NULL, -- In kg
    length DECIMAL(10, 2) NULL, -- In cm
    width DECIMAL(10, 2) NULL,
    height DECIMAL(10, 2) NULL,
    status VARCHAR(50) DEFAULT 'active' NOT NULL,
    created_at TIMESTAMP WITH TIME ZONE DEFAULT CURRENT_TIMESTAMP NOT NULL,
    updated_at TIMESTAMP WITH TIME ZONE DEFAULT CURRENT_TIMESTAMP NOT NULL,
    CONSTRAINT uq_variants_sku_tenant UNIQUE (sku, tenant_id)
);
CREATE INDEX idx_variants_product ON product_variants(product_id);

-- Product Variant Attribute Values Mapping
CREATE TABLE product_variant_attributes (
    variant_id UUID NOT NULL REFERENCES product_variants(id) ON DELETE CASCADE,
    attribute_id UUID NOT NULL REFERENCES attributes(id) ON DELETE CASCADE,
    option_id UUID NULL REFERENCES attribute_options(id) ON DELETE SET NULL,
    custom_value TEXT NULL, -- fallback for text input attributes
    PRIMARY KEY (variant_id, attribute_id)
);

-- Product Relationships Table
CREATE TABLE product_relationships (
    product_id UUID NOT NULL REFERENCES products(id) ON DELETE CASCADE,
    related_product_id UUID NOT NULL REFERENCES products(id) ON DELETE CASCADE,
    type VARCHAR(50) NOT NULL, -- related, similar, bought_together
    PRIMARY KEY (product_id, related_product_id, type)
);
```

---

## 4. API Specifications (REST)

| Method | Endpoint | Description | Auth Required |
|--------|----------|-------------|---------------|
| `GET`  | `/api/v1/catalog/products` | Paginated product search, filter, and list | No |
| `GET`  | `/api/v1/catalog/products/:slug` | Retrieve detailed product and variants | No |
| `POST` | `/api/v1/admin/products` | Create a new product (Admin/Sales) | Yes |
| `PUT`  | `/api/v1/admin/products/:id` | Update product base data | Yes |
| `POST` | `/api/v1/admin/products/:id/variants` | Generate/create variants | Yes |
| `GET`  | `/api/v1/catalog/categories` | Retrieve hierarchical categories tree | No |
| `POST` | `/api/v1/admin/categories` | Create a category | Yes |
| `GET`  | `/api/v1/admin/attributes` | List custom attributes | Yes |
| `POST` | `/api/v1/admin/attributes` | Define a new custom attribute | Yes |

---

## 5. Technical Pre-requisites & Checklist

- [ ] Select media storage solution (e.g., S3-compatible MinIO, Cloudflare R2, AWS S3) to host catalog images.
- [ ] Determine SEO Slug generation rules (e.g., handle non-Latin characters, Persian Unicode slugs normalization).
- [ ] Build variant generator helper function (Cartesian product of attribute options arrays) in the application layer.
- [ ] Prepare caching strategy (e.g., cache products and category trees in Redis, invalidating on update/delete).
