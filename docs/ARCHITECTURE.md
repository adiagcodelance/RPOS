# RPOS — System Architecture

## 1. Tech Stack

**Backend:** Python + FastAPI
- Best-in-class ML ecosystem (PyTorch, scikit-learn, River for online learning)
- Async-first, high performance, auto-generated OpenAPI docs
- Clean dependency injection for multi-tenancy

**Frontend:** TypeScript + React
- Next.js for the **admin dashboard** (reporting, management, ML insights)
- Vite + React for the **POS terminal UI** (lightweight, fast startup)

**Database:** PostgreSQL
- JSONB columns for custom fields (no schema migration needed per-tenant)
- Row-level security for multi-tenant isolation
- Excellent full-text search, time-series extensions (TimescaleDB) for ML feature data

**Cache / Message Broker:** Redis
- Session management, caching, pub/sub for real-time sync between cloud ↔ local terminals

**Async Tasks:** Celery + Redis
- Background jobs: report generation, ML training, stock sync, accounting reconciliation

**ML Tooling:** MLflow + River + scikit-learn + PyTorch
- MLflow for experiment tracking and model registry
- River for online/incremental learning (learns row-by-row, no retraining)
- scikit-learn / PyTorch for batch-trained base models

**Local POS Terminal:** Tauri (Rust + React)
- Lightweight desktop app, offline-capable, syncs to cloud when connected
- SQLite local cache for offline transactions

**Containerization:** Docker + Docker Compose (dev), Kubernetes (prod)

## 2. High-Level Architecture

```
┌─────────────────────────────────────────────────────────────┐
│                        CLOUD LAYER                          │
│                                                             │
│  ┌──────────┐  ┌──────────┐  ┌──────────┐  ┌────────────┐  │
│  │ API      │  │ Admin    │  │ ML       │  │ Sync       │  │
│  │ Gateway  │  │ Dashboard│  │ Service  │  │ Service    │  │
│  │ (FastAPI)│  │ (Next.js)│  │ (FastAPI)│  │ (WebSocket)│  │
│  └────┬─────┘  └──────────┘  └────┬─────┘  └─────┬──────┘  │
│       │                           │               │         │
│  ┌────┴───────────────────────────┴───────────────┴──────┐  │
│  │              Core Application Layer                   │  │
│  │  ┌─────────┬──────────┬──────────┬──────────────────┐ │  │
│  │  │Billing  │Products  │Inventory │ Ordering         │ │  │
│  │  │Module   │Module    │Module    │ Module           │ │  │
│  │  ├─────────┼──────────┼──────────┼──────────────────┤ │  │
│  │  │Account- │Tax       │Security  │ Reporting        │ │  │
│  │  │ing      │Engine    │& RBAC    │ Engine           │ │  │
│  │  ├─────────┴──────────┴──────────┴──────────────────┤ │  │
│  │  │         Custom Fields Engine (JSONB)             │ │  │
│  │  └─────────────────────────────────────────────────-┘ │  │
│  └───────────────────────┬───────────────────────────────┘  │
│                          │                                  │
│  ┌───────────┐  ┌────────┴──┐  ┌──────────┐  ┌──────────┐  │
│  │ PostgreSQL│  │   Redis   │  │  Celery  │  │  MLflow  │  │
│  │ (Primary) │  │Cache/Queue│  │ Workers  │  │ Registry │  │
│  └───────────┘  └───────────┘  └──────────┘  └──────────┘  │
└─────────────────────────────────────────────────────────────┘
              │ WebSocket + REST sync │
┌─────────────┴───────────────────────┴───────────────────────┐
│                    LOCAL POS TERMINALS                       │
│  ┌──────────────────────────────────────────────────────┐   │
│  │  Tauri App (Rust + React)                            │   │
│  │  ┌──────────┐  ┌──────────┐  ┌────────────────────┐  │   │
│  │  │ POS UI   │  │ Offline  │  │ Local SQLite Cache │  │   │
│  │  │ (React)  │  │ Queue    │  │ (transactions,     │  │   │
│  │  │          │  │          │  │  products, prices)  │  │   │
│  │  └──────────┘  └──────────┘  └────────────────────┘  │   │
│  └──────────────────────────────────────────────────────┘   │
└─────────────────────────────────────────────────────────────┘
```

## 3. Architecture Pattern: Modular Monolith → Microservices

Start as a **modular monolith** — one deployable FastAPI app with strict module boundaries. Each module has its own:
- Router (API endpoints)
- Service layer (business logic)
- Repository layer (data access)
- Domain models
- Event emitters (for cross-module communication)

Modules communicate via an **internal event bus** (in-process), not direct imports. This means any module can be extracted into its own service later by simply swapping the in-process event bus for Redis pub/sub or a message queue.

## 4. Core Modules Detail

### 4.1 Billing Module
- Transaction lifecycle: create → add items → apply discounts/tax → payment → receipt
- Multiple payment methods (cash, card, split payments)
- Receipt generation (thermal printer support via ESC/POS protocol)
- Refund/void/exchange workflows
- Holds and layaways

### 4.2 Product Management Module
- Product CRUD with variants (size, color, etc.)
- Categories and hierarchical tagging
- Barcode/SKU management
- Bulk import/export (CSV, Excel)
- **Custom fields** via JSONB `metadata` column — no schema changes needed

### 4.3 Inventory / Stock Tracking Module
- Real-time stock levels per location (store/warehouse)
- Stock movements: receive, transfer, adjust, count
- Low-stock alerts (configurable thresholds)
- Batch/lot tracking, expiry date tracking
- Inventory valuation (FIFO, LIFO, weighted average)

### 4.4 Ordering Module
- Purchase orders to suppliers
- Order lifecycle: draft → submitted → partial receive → complete
- Supplier management
- Auto-reorder rules (min stock triggers)
- **ML integration**: demand forecasting feeds suggested order quantities

### 4.5 Accounting Module
- Double-entry bookkeeping (chart of accounts)
- Automatic journal entries from sales, purchases, adjustments
- Accounts receivable/payable
- Period close and reconciliation
- Export to common formats (QuickBooks, Xero integration later)

### 4.6 Tax Engine
- Configurable tax rules per jurisdiction
- Tax-inclusive and tax-exclusive pricing
- Multi-tax support (GST, VAT, sales tax, compound taxes)
- Tax exemptions per customer or product
- Tax report generation

### 4.7 Security & User Access (RBAC)
- JWT-based auth with refresh tokens
- Role-based access control: Owner → Manager → Cashier → Viewer
- Per-module permissions (e.g., "can_view_reports", "can_modify_inventory")
- Audit log: every state-changing action logged with who/when/what
- PIN-based quick auth for POS terminal switching between users
- Rate limiting, IP allowlisting for admin routes

### 4.8 Reporting Engine
- Pre-built reports: sales summary, inventory valuation, profit/loss, tax collected
- Custom report builder (select dimensions, measures, filters, date ranges)
- Export: PDF, CSV, Excel
- Scheduled reports via Celery (email delivery)
- Real-time dashboard widgets (WebSocket-fed)

### 4.9 Custom Fields Engine

Design pattern for extensibility without schema migrations:

```
products table:
  id | name | price | ... | custom_fields (JSONB)

custom_field_definitions table:
  id | tenant_id | entity_type | field_name | field_type | validation_rules | is_required
```

- Supports: text, number, date, boolean, select (dropdown), multi-select
- Validation rules stored as JSON (min/max, regex, allowed values)
- Custom fields appear dynamically in UI forms
- Queryable via PostgreSQL JSONB operators (indexed with GIN)

## 5. Multi-Tenancy Design

**Approach: Shared database, shared schema, tenant_id column**

- Every table has a `tenant_id` column
- PostgreSQL Row-Level Security (RLS) policies enforce isolation at the DB level — even buggy code can't leak data
- Tenant context set per-request via FastAPI middleware
- Tenant-specific config stored in a `tenant_settings` table (tax rules, currency, timezone, etc.)

```sql
-- Example RLS policy
ALTER TABLE products ENABLE ROW LEVEL SECURITY;
CREATE POLICY tenant_isolation ON products
  USING (tenant_id = current_setting('app.current_tenant')::uuid);
```

## 6. Hybrid Sync Architecture (Cloud ↔ Local Terminals)

The local POS terminals must work **offline** and sync when connectivity is restored.

**Sync Strategy:**
- **Cloud → Terminal:** Product catalog, prices, promotions, tax rules pushed via WebSocket. Terminal keeps a local SQLite copy.
- **Terminal → Cloud:** Transactions queued locally in SQLite, synced to cloud via REST batch upload when online.
- **Conflict resolution:** Cloud is source of truth. Transactions are append-only (no conflicts). Product edits use last-write-wins with timestamps.
- **Heartbeat:** Terminals send health pings every 30s. Dashboard shows terminal status (online/offline/last seen).

## 7. ML System Architecture

The ML system operates as a **separate FastAPI service** that shares the same PostgreSQL database (read replicas for training queries).

### 7.1 Architecture

```
┌────────────────────────────────────────────────────────┐
│                    ML Service                          │
│                                                        │
│  ┌─────────────┐   ┌──────────────┐   ┌─────────────┐ │
│  │ Feature     │   │ Model        │   │ Prediction  │ │
│  │ Store       │──→│ Training     │──→│ API         │ │
│  │ (computed   │   │ Pipeline     │   │ (real-time  │ │
│  │  features)  │   │              │   │  inference) │ │
│  └──────┬──────┘   └──────┬───────┘   └─────────────┘ │
│         │                 │                            │
│  ┌──────┴──────┐   ┌──────┴───────┐                    │
│  │ Online      │   │ MLflow       │                    │
│  │ Learner     │   │ Model        │                    │
│  │ (River)     │   │ Registry     │                    │
│  └─────────────┘   └──────────────┘                    │
└────────────────────────────────────────────────────────┘
```

### 7.2 Base Models (Batch-Trained)

Trained on public retail datasets (e.g., Kaggle Walmart sales, UCI Online Retail, Instacart) then fine-tuned on tenant data.

- **Demand Forecasting:** Time-series model (Prophet or LightGBM) predicts future sales per product/category
- **Customer Segmentation:** Clustering (K-Means/DBSCAN) on purchase patterns → RFM analysis
- **Product Recommendations:** Collaborative filtering + association rules (market basket analysis)
- **Dynamic Pricing:** Regression model using demand elasticity, competitor pricing, stock levels, seasonality
- **Anomaly Detection:** Isolation Forest / Autoencoders for unusual transaction patterns (fraud, shrinkage)

### 7.3 Online / Incremental Learning

This is where **River** (Python library for online ML) shines. Unlike batch models that retrain periodically, River models learn from each new data point:

```python
# Conceptual example — River online learning
from river import compose, preprocessing, linear_model, metrics

model = compose.Pipeline(
    preprocessing.StandardScaler(),
    linear_model.LinearRegression()
)

# Every time a transaction completes:
def on_transaction(transaction):
    features = extract_features(transaction)
    # Predict first (for monitoring)
    prediction = model.predict_one(features)
    # Then learn from actual outcome
    model.learn_one(features, actual_value)
```

**How it works in practice:**
1. Transaction completes → event published to internal event bus
2. ML service receives event → extracts features
3. Online model makes prediction (logged for monitoring)
4. Model learns from the new data point (updates weights incrementally)
5. No downtime, no retraining — the model continuously adapts

**Hybrid approach (recommended):**
- **Batch base models** retrained nightly/weekly on full dataset (higher accuracy baseline)
- **Online models** update continuously for fast adaptation to recent trends
- **Ensemble:** Final prediction = weighted average of batch + online model outputs
- **Drift detection:** Monitor prediction accuracy over time; trigger batch retrain if online model diverges too far

### 7.4 Per-Tenant ML

- Each tenant gets their own model instances (stored in MLflow, keyed by tenant_id)
- New tenants start with the base model (pre-trained on public data)
- Models personalize as tenant data accumulates
- Minimum data thresholds before enabling certain predictions (e.g., need 30 days of data for demand forecasting)
