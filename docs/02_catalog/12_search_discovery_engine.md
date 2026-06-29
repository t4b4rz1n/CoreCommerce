[⬅️ Back to Main Guide](../README.md)

# Module 12: Search & Discovery Engine

## 1. Module Overview & Objectives
The Search & Discovery Engine provides lightning-fast search capabilities, faceted navigation (filtering), autocomplete suggestions, and tolerance for user spelling mistakes. In production, this module is powered by an indexing engine (such as Elasticsearch, Meilisearch, or Typesense) that operates in parallel to the main relational database, isolated by `tenant_id`.

---

## 2. Functional Requirements

### Search Functionality
- **Full-Text Search**: Search matches titles, descriptions, SKUs, brand names, and category names.
- **Typo Tolerance**: Return accurate results even if search query contains minor typos (Levenshtein distance calculation).
- **Autocomplete & Suggestions**: Real-time pop-up queries displaying potential matching phrases and preview products as the user types.
- **Synonyms Support**: Map custom synonyms per tenant (e.g. searching "phone" also returns results for "mobile" or "smartphone").

### Filtering & Facets
- **Faceted Search**: Compute dynamically changing result counters on sidebars for attributes, price ranges, brands, and categories based on the current search results.
- **Dynamic Filters**: Show category-specific filters (e.g. screen sizes only when in the "TVs" category).

### Analytics & Redirects
- **Popular Queries Tracking**: Track search keywords to detect trends, zero-result queries, or misspelled terms.
- **Search Redirects**: Redirect specific keywords straight to URLs (e.g. searching "help" redirects straight to `/faq`).

---

## 3. Database Schema / Index Schema (PostgreSQL & Elasticsearch Schema)

Since primary search operations read from a search index (e.g. Elasticsearch or Typesense), we define two schemas: the tracking tables in PostgreSQL, and the document mapping structure in JSON.

### Database Tracking Tables (PostgreSQL)

```sql
-- Search Synonyms
CREATE TABLE search_synonyms (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id UUID NOT NULL,
    source_term VARCHAR(255) NOT NULL,
    synonyms JSONB DEFAULT '[]'::jsonb NOT NULL, -- Array of strings e.g. ["mobile", "cellphone"]
    created_at TIMESTAMP WITH TIME ZONE DEFAULT CURRENT_TIMESTAMP NOT NULL,
    CONSTRAINT uq_synonym_term_tenant UNIQUE (source_term, tenant_id)
);

-- Search Query Logs (for business intelligence analytics)
CREATE TABLE search_query_logs (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id UUID NOT NULL,
    query_string VARCHAR(255) NOT NULL,
    results_count INT DEFAULT 0 NOT NULL,
    user_id UUID NULL REFERENCES users(id) ON DELETE SET NULL,
    created_at TIMESTAMP WITH TIME ZONE DEFAULT CURRENT_TIMESTAMP NOT NULL
);
CREATE INDEX idx_search_query_tenant ON search_query_logs(tenant_id, query_string);

-- Search Redirects
CREATE TABLE search_redirects (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id UUID NOT NULL,
    search_term VARCHAR(255) NOT NULL,
    redirect_url TEXT NOT NULL,
    is_active BOOLEAN DEFAULT TRUE NOT NULL,
    created_at TIMESTAMP WITH TIME ZONE DEFAULT CURRENT_TIMESTAMP NOT NULL,
    CONSTRAINT uq_redirect_term_tenant UNIQUE (search_term, tenant_id)
);
```

### Search Index Mapping (Elasticsearch Document Format)
Every product variant is indexed as a flat document matching this JSON structure:

```json
{
  "id": "variant_uuid",
  "product_id": "product_uuid",
  "tenant_id": "tenant_uuid",
  "name": "Samsung Galaxy S24 Ultra",
  "sku": "SAMS-S24U-512G",
  "brand": "Samsung",
  "categories": ["Electronics", "Smartphones"],
  "description": "Latest Samsung flagship phone...",
  "price": 1299.99,
  "in_stock": true,
  "created_at": "2026-06-29T12:00:00Z",
  "attributes": [
    { "code": "color", "value": "Titanium Gray" },
    { "code": "storage", "value": "512GB" }
  ]
}
```

---

## 4. API Specifications (REST)

| Method | Endpoint | Description | Auth Required |
|--------|----------|-------------|---------------|
| `GET`  | `/api/v1/search` | Full product search with pagination, filters, and sorting | No |
| `GET`  | `/api/v1/search/suggest` | Autocomplete recommendations as characters are typed | No |
| `POST` | `/api/v1/admin/search/reindex` | Force rebuild of search database indexes | Yes |
| `POST` | `/api/v1/admin/search/synonyms` | Register search synonym rule | Yes |

---

## 5. Technical Pre-requisites & Checklist

- [ ] Select engine (Elasticsearch, OpenSearch, Typesense, Meilisearch, or postgres `tsvector` fields for MVP/low cost).
- [ ] Build event subscribers listening to catalog modifications (Module 2) to automatically sync changes (title, price, stock) into the search index asynchronously.
- [ ] Implement text normalization middleware (converting Farsi characters to uniform Unicode, removing stop words) to ensure matching accuracy.
