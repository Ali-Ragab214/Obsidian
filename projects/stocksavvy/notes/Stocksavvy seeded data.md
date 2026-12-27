---

title: StockSavvy Local Testing Guide tags:

- stocksavvy
- spring-boot
- testing
- dev-seed
- swagger project: stocksavvy created: 2026-12-19

---

# StockSavvy Local Testing Guide

You can test with an existing **ACTIVE** tenant, or register a fresh one first.

> [!info] Existing tenants According to `stocksavvy-agent-tasks/HANDOFF_LOG.md`, the dev DB has `tenant_acme`, `tenant_ph1`, and `tenant_iti1`. **acme** is the simplest one to use.

> [!warning] Important The dev seed has **not** been executed against the local DB yet, and it is **disabled by default**.
> 
> - Pick **Option A** if acme already exists and is ACTIVE.
> - Pick **Option B** to create a new tenant.

**Quick links**

- Swagger UI: http://localhost:8080/swagger-ui.html
- Ollama (for RAG): http://localhost:11434

---

## Option A — Use an existing ACTIVE tenant (e.g. acme)

Start the app once with seeding enabled:

```bash
SPRING_PROFILES_ACTIVE=dev \
DEV_SEED_ENABLED=true \
DEV_SEED_TENANT_CODE=acme \
DEV_SEED_PASSWORD='DevLocal123!' \
./mvnw spring-boot:run
```

- Replace `acme` with `ph1` or `iti1` if you prefer another existing ACTIVE tenant.
- Afterwards, restart normally **without** `DEV_SEED_ENABLED=true`.

---

## Option B — Register and approve a brand-new tenant (e.g. demo)

### 1. Start the app normally

- Make sure Postgres is up:

```bash
docker compose up -d
```

- If no platform admin exists yet in `public.users`, export these first:

```bash
export PLATFORM_ADMIN_USERNAME=...
export PLATFORM_ADMIN_EMAIL=...
export PLATFORM_ADMIN_PASSWORD=...
```

### 2. Register tenant

`POST /api/v1/auth/register` (public, via Swagger UI)

```json
{
  "companyName": "Demo Supply Co",
  "companyCode": "demo",
  "email": "company@demo.local",
  "adminFullName": "Demo Admin",
  "adminEmail": "admin@demo.local",
  "adminUserName": "demo.admin",
  "adminPassword": "DevLocal123!"
}
```

> [!caution] Field casing Note the exact casing: `adminUserName` with a capital **N**.

### 3. Login as Platform Admin

`POST /api/v1/auth/login`

```json
{
  "username": "<your PLATFORM_ADMIN_USERNAME>",
  "password": "<your PLATFORM_ADMIN_PASSWORD>"
}
```

Copy `accessToken`, click **Authorize** in Swagger, and paste `Bearer <token>`.

### 4. Find and approve the tenant

This creates schema `tenant_demo` and runs Flyway V1–V10.

1. `GET /api/v1/tenants` → copy the `id` of demo.
2. `POST /api/v1/tenants/{id}/approve`

### 5. Run the dev seed for demo (optional)

Gives you sample categories, SKUs, vendors, stock, a PO, and dev manager/staff users.

```bash
SPRING_PROFILES_ACTIVE=dev \
DEV_SEED_ENABLED=true \
DEV_SEED_TENANT_CODE=demo \
DEV_SEED_PASSWORD='DevLocal123!' \
./mvnw spring-boot:run
```

---

## Login Credentials (after running the seed)

Use `POST /api/v1/auth/login`. Replace `acme` with whatever `DEV_SEED_TENANT_CODE` you used.

|Role|Username|Password|Email|Access|
|---|---|---|---|---|
|Manager (`ROLE_COMPANY_ADMIN`)|`dev.manager.acme`|`DevLocal123!`|dev.manager.acme@stocksavvy.local|Full access|
|Staff (`ROLE_SALES_OPERATOR`)|`dev.staff.acme`|`DevLocal123!`|dev.staff.acme@stocksavvy.local|Read + stock operations; **403** on manager endpoints|

Manager login body:

```json
{
  "username": "dev.manager.acme",
  "password": "DevLocal123!"
}
```

Staff login body:

```json
{
  "username": "dev.staff.acme",
  "password": "DevLocal123!"
}
```

> [!tip] Option B shortcut If you registered via Option B, you can also log in directly with `demo.admin` / `DevLocal123!`.

---

## What to Test in Swagger

Paste the `accessToken` from `/api/v1/auth/login` into the **Authorize** button.

### Checklist

- [ ] **1. Auth check**
    - `GET /api/v1/auth/me`
- [ ] **2. Catalog** (Manager or Staff)
    - `GET /api/v1/categories` → Fasteners, Valves
    - `GET /api/v1/products` → SKU-118 (Steel Bolt M8), SKU-204 (Brass Hex Nut M8), SKU-305 (Gate Valve 2in)
- [ ] **3. Low-stock dashboard** (Manager only; Staff gets 403)
    - `GET /api/v1/dashboard/low-stock`
    - Returns: SKU-118 (onHand: 8, threshold 20) and SKU-305 (onHand: 10, threshold 10)
    - Does **not** return: SKU-204 (onHand: 120, threshold 50)
- [ ] **4. Vendors and catalog**
    - `GET /api/v1/vendors` → VEND-ACME, VEND-GLOB
    - `GET /api/v1/vendors/{acmeId}/products` → SKU-118 (11.2500), SKU-204 (2.8000)
- [ ] **5. Stock history and balance**
    - `GET /api/v1/stock/products/{sku118Id}/balance` → onHand: 8
    - `GET /api/v1/stock/products/{sku118Id}/movements` → IN 15 (OPENING_BALANCE), OUT 7 (SALE)
- [ ] **6. Purchase order and approval flow** (Manager only)
    - `GET /api/v1/purchase-orders` → 1 DRAFT PO for VEND-ACME (2 lines)
    - `POST /api/v1/purchase-orders/{poId}/submit-for-approval`
    - Then inspect `GET /api/v1/approvals` and approve/reject
- [ ] **7. RAG / Knowledge** (P4-T1, Manager only)
    - Requires Ollama running locally with `nomic-embed-text` (`OLLAMA_BASE_URL`, default `http://localhost:11434`)
    - `POST /api/v1/knowledge/reindex` with `{}` to index the seeded catalogs and stock reports
    - `POST /api/v1/knowledge/documents` (multipart/form-data, `sourceType=CONTRACT`) to upload a PDF/DOCX/TXT contract
    - `GET /api/v1/knowledge/documents` to verify `status=READY` and `chunkCount`

---

## Seeded Data Reference

|SKU|Name|onHand|Threshold|In low-stock?|
|---|---|---|---|---|
|SKU-118|Steel Bolt M8|8|20|Yes|
|SKU-204|Brass Hex Nut M8|120|50|No|
|SKU-305|Gate Valve 2in|10|10|Yes|

|Vendor|Notes|
|---|---|
|VEND-ACME|SKU-118 (11.2500), SKU-204 (2.8000)|
|VEND-GLOB|—|

---

> [!note] Stop the seed on future startups Just run `./mvnw spring-boot:run` **without** `DEV_SEED_ENABLED=true`.