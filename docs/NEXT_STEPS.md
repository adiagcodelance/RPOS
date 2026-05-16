# RPOS — Implementation Plan & Next Steps

## Phase 1 — Foundation (Weeks 1-3) ← CURRENT

### Step 1: Project Scaffolding
- [x] Initialize git repo
- [x] Create `backend/` directory structure
- [x] Set up `backend/pyproject.toml` with dependencies
- [ ] Create `docker-compose.yml` with PostgreSQL 16 and Redis
- [ ] Add `.gitignore` (Python + .env)
- [ ] Create `.env` file with local dev config

### Step 2: Database + Multi-Tenancy
- [ ] `backend/app/config.py` — pydantic-settings for DATABASE_URL, REDIS_URL, JWT_SECRET
- [ ] `backend/app/database.py` — async SQLAlchemy engine + session factory + RLS context middleware
- [ ] `backend/app/shared/models.py` — BaseModel with id (UUID), tenant_id, created_at, updated_at
- [ ] Set up Alembic (`alembic init migrations`)
- [ ] Write initial migration: enable pgcrypto, create tenants table
- [ ] Verify: `docker compose up -d`, run migration, confirm table exists

### Step 3: Auth Module
- [ ] `modules/auth/models.py` — User table (id, tenant_id, email, hashed_password, role enum, is_active, pin)
- [ ] `modules/auth/schemas.py` — RegisterRequest, LoginRequest, TokenResponse, UserResponse
- [ ] `modules/auth/service.py` — password hashing (passlib), JWT creation/validation (python-jose)
- [ ] `modules/auth/router.py` — POST /auth/register, POST /auth/login, POST /auth/refresh, GET /auth/me
- [ ] `middleware/auth.py` — JWT extraction dependency, sets RLS tenant context
- [ ] RBAC `require_role()` dependency
- [ ] Verify: register user, login, hit /auth/me with token

### Step 4: Product Management Module
- [ ] `modules/products/models.py` — Product table (with custom_fields JSONB), Category table (with parent_id)
- [ ] `modules/products/schemas.py` — ProductCreate, ProductUpdate, ProductResponse
- [ ] `modules/products/repository.py` — async CRUD with pagination
- [ ] `modules/products/service.py` — business logic (SKU uniqueness, category assignment, custom field validation)
- [ ] `modules/products/router.py` — GET/POST/PUT/DELETE /products, protected with auth
- [ ] Verify: create product with custom fields, list, filter by category

### Step 5: Custom Fields Engine
- [ ] `custom_field_definitions` table (tenant_id, entity_type, field_name, field_type, validation_rules, is_required)
- [ ] Validation function: validate JSONB custom_fields against definitions
- [ ] Wire into product service (validate before save)
- [ ] CRUD endpoints under /custom-fields/

### Step 6: Event Bus
- [ ] `events/bus.py` — in-process pub/sub (dict of event_name → handler list)
- [ ] Product module emits product.created, product.updated events
- [ ] Pattern established for all future modules

### Step 7: Wire It Together
- [ ] `main.py` — create FastAPI app, add middleware (CORS, tenant, auth), include routers
- [ ] `dependencies.py` — shared deps (get_db_session, get_current_user, get_current_tenant)
- [ ] Run with `uvicorn app.main:app --reload`

---

## Phase 2 — Core POS (Weeks 4-6)
- [ ] Billing module — transaction lifecycle, payments, receipts, refunds
- [ ] Tax engine — configurable rules per jurisdiction, multi-tax, exemptions
- [ ] Basic inventory tracking — stock levels per location, movements
- [ ] POS terminal UI (web-based first, Tauri later)

## Phase 3 — Operations (Weeks 7-9)
- [ ] Ordering module — purchase orders, supplier management, auto-reorder
- [ ] Stock movements — receive, transfer, adjust, count
- [ ] Accounting — double-entry bookkeeping, journal entries
- [ ] Reporting engine — pre-built reports, export (PDF/CSV/Excel)

## Phase 4 — ML Foundation (Weeks 10-12)
- [ ] ML service scaffolding (separate FastAPI service)
- [ ] Feature store — computed features from transaction data
- [ ] Base model training on public datasets (start with demand forecasting)
- [ ] MLflow integration — experiment tracking, model registry

## Phase 5 — Online Learning & Sync (Weeks 13-16)
- [ ] River online learner integration — incremental learning per transaction
- [ ] Event-driven ML updates via event bus
- [ ] Remaining ML models: recommendations, anomaly detection, dynamic pricing
- [ ] Cloud ↔ terminal sync (WebSocket + REST batch)
- [ ] Tauri desktop app with SQLite offline cache

## Phase 6 — Polish (Weeks 17+)
- [ ] Dashboard refinements and real-time widgets
- [ ] Scheduled reports (Celery + email)
- [ ] ML model monitoring and drift detection
- [ ] Performance optimization
- [ ] CI/CD deployment pipeline
