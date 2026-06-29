[⬅️ Back to Main Guide](../README.md)

# Module 25: Media & Asset Management

## 1. Module Overview & Objectives
The Media & Asset Management module provides a centralized service for uploading, processing, organizing, and delivering all digital assets across the platform: product images, category banners, CMS page media, seller avatars, return evidence photos, and user-generated content. It handles image optimization, CDN delivery, secure signed URLs, and tenant-isolated storage, ensuring fast delivery and efficient storage utilization.

---

## 2. Functional Requirements

### File Upload
- **Multi-Source Upload**:
  - Direct browser upload via pre-signed URLs (bypasses the application server for large files).
  - Server-side upload from URLs (import product images from external URLs).
  - Programmatic upload via Admin API (bulk import workflows).
- **Supported Formats**:
  - Images: `JPEG`, `PNG`, `GIF`, `WebP`, `AVIF`, `SVG`.
  - Documents: `PDF` (for invoices, spec sheets).
  - Videos: `MP4`, `WebM` (for product video demos, return evidence).
- **File Size Limits**: Configurable per tenant and per file type (e.g., images: 20MB, videos: 500MB).
- **Duplicate Detection**: Compute SHA-256 hash on upload. If identical file already exists under the same tenant, return the existing asset URL without storing a duplicate.
- **Tenant Isolation**: All assets are stored under a path prefixed by `tenant_id` (e.g., `/tenants/{tenant_id}/products/{uuid}/...`) to prevent cross-tenant access.

### Image Processing Pipeline
- **Automatic Format Conversion**: Convert all uploaded JPEG/PNG images to WebP and optionally AVIF for modern browsers; serve the best supported format via `Accept` header negotiation.
- **Responsive Variants**: Automatically generate multiple size variants upon upload:
  - `thumbnail`: 150×150px (cropped, squared for product grids)
  - `small`: 400px wide (mobile product views)
  - `medium`: 800px wide (standard product pages)
  - `large`: 1600px wide (zoom/lightbox views)
  - `original`: Preserved without upscaling
- **Smart Cropping**: Use focal point data (set by admin when uploading) for intelligent subject-aware cropping on thumbnail generation.
- **Image Quality Optimization**: Strip EXIF metadata; apply quality compression (WebP at 85%, JPEG at 90%) without visible quality degradation.
- **Watermarking**: Optionally overlay a tenant logo or watermark on product images before serving (configurable per tenant).
- **Processing Queue**: Offload all image processing to a background job queue (e.g., BullMQ/Celery) to avoid blocking the upload response.

### Video Processing (Optional)
- **Thumbnail Extraction**: Extract a poster/thumbnail frame from uploaded video.
- **Transcoding**: Convert videos to optimized web formats (HLS streaming for large product videos).

### Asset Organization
- **Media Library**: Admin-facing media library UI with folder/tag-based organization.
- **Folders**: Group assets into virtual folders (e.g., `banners`, `products/summer-2026`, `blog-posts`).
- **Tags**: Assign multiple tags to each asset for cross-folder discoverability.
- **Alt Text & Metadata**: Store SEO-friendly `alt_text`, `title`, and `caption` per asset.
- **Usage Tracking**: Track which entities (products, categories, pages) reference each asset to prevent accidental deletion of in-use files.

### CDN Delivery
- **CDN Integration**: All assets are served via a CDN (e.g., Cloudflare R2, AWS CloudFront, Arvan CDN) for low-latency global delivery.
- **Signed URLs**: Generate time-limited signed URLs for private/sensitive assets (e.g., return evidence photos, invoice PDFs) to prevent unauthorized direct access.
- **Cache Invalidation**: Provide an API to purge CDN cache for specific files after updates (e.g., when a product image is replaced).
- **Responsive Image URLs**: Generate srcset-ready URLs for all size variants:
  - `https://cdn.example.com/tenants/{id}/products/{asset_id}/medium.webp`

### Asset Security
- **Access Control**: Private assets (e.g., return photos, user documents) require authentication and authorization before generating a signed URL.
- **Public vs. Private Classification**: Each asset has a visibility setting: `public` (CDN-served freely) or `private` (signed URL required).
- **Malware Scanning**: Scan uploaded files for malware or malicious content before making them available (integration with an antivirus API, e.g., VirusTotal or ClamAV).

---

## 3. Database Schema (PostgreSQL)

```sql
-- Media Assets Table
CREATE TABLE media_assets (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id UUID NOT NULL,
    filename VARCHAR(512) NOT NULL,
    original_filename VARCHAR(512) NOT NULL,
    mime_type VARCHAR(100) NOT NULL,
    file_size_bytes BIGINT NOT NULL,
    sha256_hash VARCHAR(64) NOT NULL,        -- For deduplication
    visibility VARCHAR(20) DEFAULT 'public' NOT NULL, -- public, private
    storage_path VARCHAR(1024) NOT NULL,     -- Base path in object storage (without variant suffix)
    cdn_base_url VARCHAR(512) NOT NULL,      -- CDN origin for this asset
    alt_text VARCHAR(512) NULL,
    title VARCHAR(255) NULL,
    caption TEXT NULL,
    focal_point_x DECIMAL(5, 4) NULL,        -- 0.0 to 1.0 (relative position)
    focal_point_y DECIMAL(5, 4) NULL,
    folder_id UUID NULL REFERENCES media_folders(id) ON DELETE SET NULL,
    processing_status VARCHAR(50) DEFAULT 'pending' NOT NULL,
    -- pending, processing, completed, failed
    metadata JSONB DEFAULT '{}'::jsonb NOT NULL,
    -- width, height, duration (for video), exif data, etc.
    uploaded_by UUID NULL,                   -- References users(id)
    created_at TIMESTAMP WITH TIME ZONE DEFAULT CURRENT_TIMESTAMP NOT NULL,
    updated_at TIMESTAMP WITH TIME ZONE DEFAULT CURRENT_TIMESTAMP NOT NULL
);
CREATE UNIQUE INDEX idx_media_assets_hash_tenant ON media_assets(sha256_hash, tenant_id);
CREATE INDEX idx_media_assets_tenant ON media_assets(tenant_id);
CREATE INDEX idx_media_assets_folder ON media_assets(folder_id);

-- Image Variants (Generated size/format variants per asset)
CREATE TABLE media_asset_variants (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    asset_id UUID NOT NULL REFERENCES media_assets(id) ON DELETE CASCADE,
    variant_name VARCHAR(50) NOT NULL,  -- thumbnail, small, medium, large, original
    format VARCHAR(20) NOT NULL,        -- webp, avif, jpeg, png
    width INT NOT NULL,
    height INT NOT NULL,
    file_size_bytes BIGINT NOT NULL,
    storage_path VARCHAR(1024) NOT NULL,
    cdn_url VARCHAR(1024) NOT NULL,
    created_at TIMESTAMP WITH TIME ZONE DEFAULT CURRENT_TIMESTAMP NOT NULL,
    CONSTRAINT uq_variant_asset_name_format UNIQUE (asset_id, variant_name, format)
);
CREATE INDEX idx_media_variants_asset ON media_asset_variants(asset_id);

-- Media Folders (Virtual directory structure)
CREATE TABLE media_folders (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id UUID NOT NULL,
    name VARCHAR(255) NOT NULL,
    parent_folder_id UUID NULL REFERENCES media_folders(id) ON DELETE CASCADE,
    created_at TIMESTAMP WITH TIME ZONE DEFAULT CURRENT_TIMESTAMP NOT NULL,
    CONSTRAINT uq_folder_name_parent UNIQUE (tenant_id, parent_folder_id, name)
);
CREATE INDEX idx_media_folders_tenant ON media_folders(tenant_id);

-- Asset Tags
CREATE TABLE media_asset_tags (
    asset_id UUID NOT NULL REFERENCES media_assets(id) ON DELETE CASCADE,
    tag VARCHAR(100) NOT NULL,
    PRIMARY KEY (asset_id, tag)
);
CREATE INDEX idx_asset_tags_tag ON media_asset_tags(tag);

-- Asset Usage References (Tracks which entities use each asset)
CREATE TABLE media_asset_references (
    asset_id UUID NOT NULL REFERENCES media_assets(id) ON DELETE CASCADE,
    entity_type VARCHAR(50) NOT NULL, -- product, category, page, user, return_request
    entity_id UUID NOT NULL,
    field_name VARCHAR(100) NOT NULL, -- e.g., 'cover_image', 'gallery_image_3'
    PRIMARY KEY (asset_id, entity_type, entity_id, field_name)
);
CREATE INDEX idx_asset_refs_entity ON media_asset_references(entity_type, entity_id);
```

---

## 4. API Specifications (REST)

| Method | Endpoint | Description | Auth Required |
|--------|----------|-------------|---------------|
| `POST` | `/api/v1/media/upload/presign` | Request a pre-signed URL for direct browser upload to storage | Yes |
| `POST` | `/api/v1/media/upload/confirm` | Confirm upload completion and trigger processing pipeline | Yes |
| `POST` | `/api/v1/media/upload/url` | Import an asset from an external URL (server-side fetch) | Yes (Admin) |
| `GET`  | `/api/v1/media` | Browse media library (filterable by folder, tag, type) | Yes (Admin) |
| `GET`  | `/api/v1/media/:id` | Get asset details and all variant URLs | Yes |
| `PUT`  | `/api/v1/media/:id` | Update asset metadata (alt text, title, focal point, tags) | Yes (Admin) |
| `DELETE`| `/api/v1/media/:id` | Delete asset (blocked if asset is in use) | Yes (Admin) |
| `POST` | `/api/v1/media/:id/signed-url` | Generate a time-limited signed URL for a private asset | Yes |
| `POST` | `/api/v1/media/:id/cdn-purge` | Invalidate CDN cache for a specific asset | Yes (Admin) |
| `GET`  | `/api/v1/media/folders` | List folder tree structure | Yes (Admin) |
| `POST` | `/api/v1/media/folders` | Create a new folder | Yes (Admin) |
| `DELETE`| `/api/v1/media/folders/:id` | Delete empty folder | Yes (Admin) |
| `GET`  | `/api/v1/media/:id/usage` | List entities referencing this asset | Yes (Admin) |

---

## 5. Technical Pre-requisites & Checklist

- [ ] Select object storage backend: **MinIO** (self-hosted), **AWS S3**, **Cloudflare R2**, or **Arvan Cloud Object Storage**. Ensure S3-compatible API for portability.
- [ ] Set up a CDN layer in front of the object storage (Cloudflare, AWS CloudFront, or Arvan CDN) and configure cache-control headers for static assets (long TTL with cache-busting via asset IDs in URLs).
- [ ] Choose image processing library: **Sharp** (Node.js, high performance) or **Pillow** (Python). Run processing in a background worker queue (BullMQ / Celery) to not block API responses.
- [ ] Configure pre-signed URL generation with a short expiry (e.g., 15 minutes) for uploads. Validate file type and size constraints server-side after upload confirmation.
- [ ] Implement SHA-256 deduplication check at the `upload/confirm` step: if hash exists, skip storage and processing; return existing asset record.
- [ ] Integrate ClamAV or VirusTotal API to scan uploaded files before marking `processing_status = 'completed'`.
- [ ] Design the `media_asset_references` system so that all modules (Product, CMS, User Profile, etc.) register their asset references on save, enabling safe deletion validation.
- [ ] Write a signed URL generation service using HMAC-SHA256 with a configurable secret and expiry timestamp, served through the application (not directly exposing storage credentials).
