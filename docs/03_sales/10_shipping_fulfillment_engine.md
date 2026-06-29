[⬅️ Back to Main Guide](../README.md)

# Module 10: Shipping & Fulfillment Engine

## 1. Module Overview & Objectives
The Shipping & Fulfillment Engine computes delivery pricing rules, maps available shipping providers (like couriers, postal networks, or local pickup points), and manages physical parcel creation, tracking code assignments, and status updates, fully isolated by `tenant_id`.

---

## 2. Functional Requirements

### Shipping Methods & Carrier Integration
- **Carrier Configuration**: Configure various carriers (e.g. DHL, USPS, local post, self-courier).
- **In-Store Pickup**: Allow customers to select physical warehouse/store locations to pick up products themselves, avoiding delivery fees.

### Shipping Pricing Rules
- **Free Shipping Conditions**: Trigger free shipping on order rules (e.g., cart total > $150).
- **Dimension & Weight Pricing**: Dynamic shipping fee calculators evaluating total package weight (kg) or dimensional weight (length * width * height / constant).
- **Geographic Rates**: Define zone pricing structures (local state vs countrywide vs international zones).
- **Cart-Value Rates**: Graduated shipping fees linked to purchase values (e.g. orders $0-$50 pay $10, $51-$100 pay $5).

### Fulfillment Operations
- **Fulfillment Slips (Shipments)**: A single order can be split into multiple shipments. Each shipment generates a package list and a tracking reference.
- **Tracking Assignation**: Link unique carrier tracking URLs to individual shipments.
- **Delivery Lifecycle**: Monitor transit milestones:
  `pending` -> `packing` -> `in_transit` -> `out_for_delivery` -> `delivered` / `returned`.
- **Carton Volume Optimization**: Auto-calculate dynamic suggestions for packing B2B/B2C order items into standard post box sizes (e.g. standard sizing dimensions 1 to 9). Recommend carton splits based on individual item weights, lengths, widths, and heights.

---

## 3. Database Schema (PostgreSQL)

```sql
-- Shipping Methods Table
CREATE TABLE shipping_methods (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id UUID NOT NULL,
    code VARCHAR(100) NOT NULL, -- e.g., 'dhl', 'local_post', 'store_pickup'
    name VARCHAR(255) NOT NULL,
    description TEXT,
    is_active BOOLEAN DEFAULT TRUE NOT NULL,
    configuration JSONB DEFAULT '{}'::jsonb NOT NULL, -- e.g. API credentials, pickup coordinates
    created_at TIMESTAMP WITH TIME ZONE DEFAULT CURRENT_TIMESTAMP NOT NULL,
    updated_at TIMESTAMP WITH TIME ZONE DEFAULT CURRENT_TIMESTAMP NOT NULL,
    CONSTRAINT uq_shipping_methods UNIQUE (tenant_id, code)
);
CREATE INDEX idx_shipping_methods_tenant ON shipping_methods(tenant_id);

-- Shipping Rates Table (Rule engine for shipping fees)
CREATE TABLE shipping_rates (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id UUID NOT NULL,
    shipping_method_id UUID NOT NULL REFERENCES shipping_methods(id) ON DELETE CASCADE,
    name VARCHAR(255) NOT NULL,
    min_weight DECIMAL(10, 3) DEFAULT 0.000 NOT NULL, -- in kg
    max_weight DECIMAL(10, 3) NULL,
    min_cart_value DECIMAL(15, 4) DEFAULT 0.0000 NOT NULL,
    max_cart_value DECIMAL(15, 4) NULL,
    country VARCHAR(100) NULL, -- NULL represents wildcard/all destinations
    state VARCHAR(100) NULL,
    city VARCHAR(100) NULL,
    rate_fee DECIMAL(15, 4) NOT NULL,
    created_at TIMESTAMP WITH TIME ZONE DEFAULT CURRENT_TIMESTAMP NOT NULL,
    updated_at TIMESTAMP WITH TIME ZONE DEFAULT CURRENT_TIMESTAMP NOT NULL
);
CREATE INDEX idx_shipping_rates_lookup ON shipping_rates(tenant_id, country, state, city);

-- Shipments Table
CREATE TABLE shipments (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id UUID NOT NULL,
    order_id UUID NOT NULL, -- References orders(id)
    shipping_method_id UUID NOT NULL REFERENCES shipping_methods(id) ON DELETE RESTRICT,
    tracking_number VARCHAR(100) NULL,
    tracking_url TEXT NULL,
    status VARCHAR(50) DEFAULT 'pending' NOT NULL, -- pending, packing, in_transit, out_for_delivery, delivered, returned
    shipper_name VARCHAR(150) NULL,
    estimated_delivery_at TIMESTAMP WITH TIME ZONE NULL,
    shipped_at TIMESTAMP WITH TIME ZONE NULL,
    delivered_at TIMESTAMP WITH TIME ZONE NULL,
    created_at TIMESTAMP WITH TIME ZONE DEFAULT CURRENT_TIMESTAMP NOT NULL,
    updated_at TIMESTAMP WITH TIME ZONE DEFAULT CURRENT_TIMESTAMP NOT NULL
);
CREATE INDEX idx_shipments_order ON shipments(order_id);

-- Shipment Items Table (Supports splitting order items into different boxes)
CREATE TABLE shipment_items (
    shipment_id UUID NOT NULL REFERENCES shipments(id) ON DELETE CASCADE,
    order_item_id UUID NOT NULL, -- References order_items(id)
    quantity INT NOT NULL,
    PRIMARY KEY (shipment_id, order_item_id),
    CONSTRAINT chk_shipment_qty CHECK (quantity > 0)
);
```

---

## 4. API Specifications (REST)

| Method | Endpoint | Description | Auth Required |
|--------|----------|-------------|---------------|
| `POST` | `/api/v1/shipping/rates` | Calculate shipping options & prices for a hypothetical cart and address | No |
| `POST` | `/api/v1/admin/shipments` | Create shipment package for order | Yes |
| `PUT`  | `/api/v1/admin/shipments/:id/tracking` | Assign tracking number and trigger transit emails | Yes |
| `PUT`  | `/api/v1/admin/shipments/:id/status` | Advance delivery status milestone | Yes |

---

## 5. Technical Pre-requisites & Checklist

- [ ] Select external shipping API client packages (e.g. Shippo, EasyPost, or local postal endpoints) for real-time tracking webhook verification.
- [ ] Construct algorithms inside the app directory to evaluate multiple applicable shipping rates, selecting the matching lowest or default rate dynamically.
- [ ] Set up tracking webhook endpoints to receive automatic updates from logistics carriers, modifying the local database shipment status accordingly.
