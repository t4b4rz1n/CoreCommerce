[⬅️ Back to Main Guide](../README.md)

# Module 13: Content & SEO Engine

## 1. Module Overview & Objectives
The Content & SEO Engine manages structural metadata, landing pages, banners, custom blogging layouts, canonical URLs, static informational content (FAQs, Terms), and URL redirection rules, optimized for fast loading and search engine crawling, fully isolated by `tenant_id`.

---

## 2. Functional Requirements

### SEO Configuration
- **Metadata Management**: Set custom meta titles, meta descriptions, and Open Graph cards (Facebook/Twitter sharing previews) for products, categories, or blogs.
- **Canonical URLs**: Avoid duplicate content issues by forcing strict single-source paths.
- **Structured Schema Markup**: Generate JSON-LD schemas (Product schema, FAQ schema, Breadcrumb schema) automatically for crawlers.
- **Redirection Manager**: Allow admins to declare HTTP `301` (Permanent) and `302` (Temporary) redirection paths.
- **Sitemap Generator**: Automatically generate `/sitemap.xml` listing all active product, category, and content URLs dynamically.

### Content Management System (CMS)
- **Landing Pages Builder**: Manage layout structures using JSON widgets (banners, product lists, grids) rather than hardcoded HTML.
- **Dynamic Banners**: Render promotional sliders and grid images, scheduled by date/time and linked to custom campaigns.
- **Blogging & Articles**: Support full-featured rich-text blog publishing with authors, summaries, tags, and status schedules.
- **Static Pages & FAQs**: Manage institutional layouts (e.g. "About Us", "Privacy Policy", grouped FAQ pages).

---

## 3. Database Schema (PostgreSQL)

```sql
-- SEO Metadata Table (Polymorphic mapping to other entities)
CREATE TABLE seo_metadata (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id UUID NOT NULL,
    entity_type VARCHAR(100) NOT NULL, -- 'product', 'category', 'blog_post', 'landing_page', 'custom_route'
    entity_id UUID NOT NULL, -- UUID matching target table
    meta_title VARCHAR(255) NULL,
    meta_description TEXT NULL,
    canonical_url TEXT NULL,
    schema_markup JSONB DEFAULT '{}'::jsonb NOT NULL, -- Structured JSON-LD markup
    og_title VARCHAR(255) NULL,
    og_description TEXT NULL,
    og_image VARCHAR(512) NULL,
    created_at TIMESTAMP WITH TIME ZONE DEFAULT CURRENT_TIMESTAMP NOT NULL,
    updated_at TIMESTAMP WITH TIME ZONE DEFAULT CURRENT_TIMESTAMP NOT NULL,
    CONSTRAINT uq_seo_entity UNIQUE (tenant_id, entity_type, entity_id)
);
CREATE INDEX idx_seo_lookup ON seo_metadata(tenant_id, entity_type, entity_id);

-- URL Redirects Table
CREATE TABLE url_redirects (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id UUID NOT NULL,
    source_path TEXT NOT NULL,
    target_path TEXT NOT NULL,
    status_code INT DEFAULT 301 NOT NULL, -- 301, 302
    is_active BOOLEAN DEFAULT TRUE NOT NULL,
    created_at TIMESTAMP WITH TIME ZONE DEFAULT CURRENT_TIMESTAMP NOT NULL,
    CONSTRAINT uq_redirect_source UNIQUE (tenant_id, source_path)
);

-- Landing Pages Table
CREATE TABLE landing_pages (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id UUID NOT NULL,
    title VARCHAR(255) NOT NULL,
    slug VARCHAR(255) NOT NULL,
    layout_data JSONB DEFAULT '[]'::jsonb NOT NULL, -- Structure schema: blocks, grids, banners, carousels
    is_active BOOLEAN DEFAULT TRUE NOT NULL,
    created_at TIMESTAMP WITH TIME ZONE DEFAULT CURRENT_TIMESTAMP NOT NULL,
    updated_at TIMESTAMP WITH TIME ZONE DEFAULT CURRENT_TIMESTAMP NOT NULL,
    CONSTRAINT uq_landing_page_slug UNIQUE (tenant_id, slug)
);

-- Banners Table
CREATE TABLE banners (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id UUID NOT NULL,
    name VARCHAR(255) NOT NULL,
    position_code VARCHAR(100) NOT NULL, -- e.g., 'home_header_slider', 'sidebar_middle'
    image_url VARCHAR(512) NOT NULL,
    link_url TEXT NULL,
    sort_order INT DEFAULT 0 NOT NULL,
    start_at TIMESTAMP WITH TIME ZONE NULL,
    end_at TIMESTAMP WITH TIME ZONE NULL,
    is_active BOOLEAN DEFAULT TRUE NOT NULL,
    created_at TIMESTAMP WITH TIME ZONE DEFAULT CURRENT_TIMESTAMP NOT NULL,
    updated_at TIMESTAMP WITH TIME ZONE DEFAULT CURRENT_TIMESTAMP NOT NULL
);

-- Blog Posts Table
CREATE TABLE blog_posts (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id UUID NOT NULL,
    title VARCHAR(255) NOT NULL,
    slug VARCHAR(255) NOT NULL,
    summary TEXT,
    content TEXT NOT NULL,
    author_name VARCHAR(150) NULL,
    featured_image_url VARCHAR(512) NULL,
    status VARCHAR(50) DEFAULT 'draft' NOT NULL, -- draft, published
    published_at TIMESTAMP WITH TIME ZONE NULL,
    created_at TIMESTAMP WITH TIME ZONE DEFAULT CURRENT_TIMESTAMP NOT NULL,
    updated_at TIMESTAMP WITH TIME ZONE DEFAULT CURRENT_TIMESTAMP NOT NULL,
    CONSTRAINT uq_blog_slug UNIQUE (tenant_id, slug)
);

-- Static Pages (e.g. Terms, Privacy)
CREATE TABLE static_pages (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id UUID NOT NULL,
    title VARCHAR(255) NOT NULL,
    slug VARCHAR(255) NOT NULL,
    content TEXT NOT NULL,
    is_active BOOLEAN DEFAULT TRUE NOT NULL,
    created_at TIMESTAMP WITH TIME ZONE DEFAULT CURRENT_TIMESTAMP NOT NULL,
    updated_at TIMESTAMP WITH TIME ZONE DEFAULT CURRENT_TIMESTAMP NOT NULL,
    CONSTRAINT uq_static_page_slug UNIQUE (tenant_id, slug)
);
```

---

## 4. API Specifications (REST)

| Method | Endpoint | Description | Auth Required |
|--------|----------|-------------|---------------|
| `GET`  | `/api/v1/content/pages/:slug` | Retrieve layout and metadata for a custom landing page | No |
| `GET`  | `/api/v1/content/blog` | Fetch list of published blog posts | No |
| `GET`  | `/api/v1/content/blog/:slug` | Read a specific blog article | No |
| `POST` | `/api/v1/admin/content/pages` | Create or update page layout configuration | Yes |
| `POST` | `/api/v1/admin/seo/redirects` | Declare a new URL redirect rule | Yes |

---

## 5. Technical Pre-requisites & Checklist

- [ ] Select rich-text editor widget (e.g., Editor.js, Quill, or Tiptap) for admin dashboard layout content input.
- [ ] Implement middleware to check all incoming requests against `url_redirects` database table to execute redirects instantly.
- [ ] Configure dynamic XML builder logic to compile sitemaps asynchronously, storing generated files inside cache or S3 directory for public requests.
