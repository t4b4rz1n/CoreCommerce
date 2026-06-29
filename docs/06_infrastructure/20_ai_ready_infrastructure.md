[⬅️ Back to Main Guide](../README.md)

# Module 20: AI Ready Infrastructure

## 1. Module Overview & Objectives
The AI Ready Infrastructure provides database hooks, semantic indexing layouts (using vector databases or PostgreSQL `pgvector`), and event capture stores needed to deploy machine learning services. It supports semantic search, product recommendations, inventory forecasting, and AI sales chat agents, isolated by `tenant_id`.

---

## 2. Functional Requirements

### Semantic Search & Recommendation Mappings
- **Vector Embeddings**: Store high-dimensional embeddings (e.g., 1536-dimensional OpenAI embeddings) of product names, specs, and descriptions to enable concept-based (semantic) search, bypassing simple keyword comparisons.
- **Product Relationships (Vector Proximity)**: Query items matching cosine distance thresholds to run recommendations (e.g. "Find items similar to this description").

### Machine Learning Analytics Records
- **Behavior logs capture**: Track sequential interaction paths (Product view -> Cart Add -> Purchase) as time-series datasets to train predictive models (Customer Behavior Prediction & Customer Churn forecasting).
- **Demand Forecasting Log**: Keep prediction metrics mapping expected sales volume estimates against timelines to automate stock ordering.
- **AI Agent Context Hook**: Provide developer interfaces to pull live pricing, stock, and descriptions data, formatting it into JSON context segments for LLM chat agents.

---

## 3. Database Schema (PostgreSQL with pgvector)

Ensure PostgreSQL has the `vector` extension loaded (`CREATE EXTENSION IF NOT EXISTS vector;`).

```sql
-- Product Vector Embeddings Table
CREATE TABLE product_embeddings (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id UUID NOT NULL,
    product_id UUID NOT NULL REFERENCES products(id) ON DELETE CASCADE,
    variant_id UUID NULL, -- References product_variants(id). Can be null if embedding is product-wide
    embedding vector(1536) NOT NULL, -- Supporting OpenAI text-embedding-3-small format
    updated_at TIMESTAMP WITH TIME ZONE DEFAULT CURRENT_TIMESTAMP NOT NULL,
    CONSTRAINT uq_product_variant_embedding UNIQUE (product_id, variant_id)
);
-- Create HNSW Index for rapid Cosine similarity searches
CREATE INDEX idx_product_embeddings_hnsw ON product_embeddings USING hnsw (embedding vector_cosine_ops);

-- AI Demand Forecast Aggregations (for stock automation)
CREATE TABLE ai_demand_forecasts (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id UUID NOT NULL,
    variant_id UUID NOT NULL, -- References product_variants(id)
    forecast_date DATE NOT NULL,
    predicted_quantity DECIMAL(12, 4) NOT NULL,
    confidence_interval_low DECIMAL(12, 4) NOT NULL,
    confidence_interval_high DECIMAL(12, 4) NOT NULL,
    generated_at TIMESTAMP WITH TIME ZONE DEFAULT CURRENT_TIMESTAMP NOT NULL
);
CREATE INDEX idx_forecast_lookup ON ai_demand_forecasts(tenant_id, variant_id, forecast_date);

-- User Recommendations Cache (Holds calculated recommendations to prevent real-time ML queries)
CREATE TABLE ai_recommendations_cache (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id UUID NOT NULL,
    user_id UUID NOT NULL REFERENCES users(id) ON DELETE CASCADE,
    recommended_product_ids UUID[] NOT NULL, -- Array of recommended product UUIDs
    score_metadata JSONB DEFAULT '{}'::jsonb NOT NULL, -- Match probability metadata
    updated_at TIMESTAMP WITH TIME ZONE DEFAULT CURRENT_TIMESTAMP NOT NULL,
    CONSTRAINT uq_recommendations_user UNIQUE (user_id)
);
```

---

## 4. API Specifications (REST)

| Method | Endpoint | Description | Auth Required |
|--------|----------|-------------|---------------|
| `GET`  | `/api/v1/recommendations` | Get personalized recommendations list for active session | Optional |
| `POST` | `/api/v1/admin/ai/embeddings/sync` | Force recalculate embeddings for catalog | Yes |
| `GET`  | `/api/v1/admin/ai/forecasting/:variant_id` | View projected demand statistics | Yes |
| `GET`  | `/api/v1/ai-agent/product-context` | Extract raw text catalog descriptions for LLM feeds | Special Token |

---

## 5. Technical Pre-requisites & Checklist

- [ ] Select vector storage database engine (PostgreSQL with `pgvector` extension, or external cloud vector DBs like Qdrant/Pinecone).
- [ ] Determine LLM/Embedding API client (e.g. LangChain, LlamaIndex, or raw OpenAI/Gemini SDKs).
- [ ] Setup event subscribers that automatically calculate and update vector embeddings when products are added or edited.
