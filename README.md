# RPOS — Retail POS System

A multi-tenant retail point-of-sale system with integrated ML-powered insights.

## Key Features (Planned)
- **Billing & Transactions** — full POS transaction lifecycle with multiple payment methods
- **Product Management** — products, variants, categories, barcode/SKU, bulk import
- **Inventory Tracking** — real-time stock levels, movements, low-stock alerts, batch/lot tracking
- **Ordering** — purchase orders, supplier management, auto-reorder rules
- **Accounting** — double-entry bookkeeping, automatic journal entries, AR/AP
- **Tax Engine** — configurable multi-jurisdiction tax rules (GST, VAT, sales tax)
- **Security & RBAC** — JWT auth, role-based access (Owner → Manager → Cashier → Viewer), audit logging
- **Reporting** — pre-built + custom reports, scheduled delivery, real-time dashboards
- **Custom Fields** — tenant-defined fields on any entity via JSONB, no schema migrations
- **ML System** — demand forecasting, recommendations, dynamic pricing, anomaly detection with real-time incremental learning

## Tech Stack
- **Backend:** Python + FastAPI
- **Frontend:** TypeScript + React (Next.js admin dashboard, Vite + React POS terminal)
- **Database:** PostgreSQL (multi-tenant via Row-Level Security)
- **Cache / Broker:** Redis
- **Async Tasks:** Celery
- **ML:** scikit-learn, PyTorch, River (online learning), MLflow (model registry)
- **Local POS:** Tauri (Rust + React) with SQLite offline cache
- **Infra:** Docker Compose (dev), Kubernetes (prod)

## Project Structure
```
RPOS/
├── backend/              # FastAPI modular monolith
│   ├── app/
│   │   ├── main.py
│   │   ├── config.py
│   │   ├── database.py
│   │   ├── middleware/
│   │   ├── modules/      # billing, products, inventory, ordering, accounting, tax, auth, reporting, custom_fields
│   │   ├── events/       # in-process event bus
│   │   └── shared/       # base models, pagination, exceptions
│   ├── migrations/       # Alembic
│   └── tests/
├── ml_service/           # Separate FastAPI service for ML
├── frontend/
│   ├── admin-dashboard/  # Next.js
│   └── pos-terminal/     # Vite + React
├── terminal-app/         # Tauri wrapper
├── docs/                 # Architecture & design docs
└── docker-compose.yml
```

## Getting Started

### Prerequisites
- Python 3.12+
- Docker & Docker Compose
- Node.js 20+ (for frontend, later phases)

### Setup
```bash
# Install backend dependencies
cd backend
pip install -e .

# Start Postgres & Redis
cd ..
docker compose up -d

# Run migrations (once set up)
cd backend
alembic upgrade head

# Start the dev server
uvicorn app.main:app --reload
```

## Architecture
See [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md) for the full system architecture.

## Build Phases
See [docs/NEXT_STEPS.md](docs/NEXT_STEPS.md) for the phased implementation plan and current progress.
