# Prompt: Implement Setup › Scoping Library in ClearOps

Copy everything below the line into Claude Code, run from the repo root (`clearops/`).

---

## Role and goal

You are working in the ClearOps repo (FastAPI + SQLAlchemy models in `ClearOps_App/app`, mapping-driven CRUD in `app/api/crud.py` driven by `app/column_mapping.json`, domain microservices in `clearops_microservices/services/*`, MS SQL `gold` schema). Implement the **Setup › Scoping Library** feature (backend + frontend contract) exactly as shown in the approved prototype `ClearOps_Scoping_Prototype_AW_v2_Deliverable_1.html`. The Setup module maintains the master data that the Scoping module consumes. Scoping itself is out of scope except where the library feeds it (section 6).

Before coding: read `README.md` in `clearops_microservices`, `app/api/crud.py`, `app/models/mixins.py`, one existing ClearOps-owned model (`rate_card.py`, `passthrough.py`) with its schema, and `column_mapping.json`. Follow those conventions (GoldAuditColumnsMixin for app-owned tables, mapping entry per table, `Create/Update/Response/SortField` schemas, service registered by adding table keys to the `setup` service's `TABLES` set). Do not hand-write routers the generic CRUD already provides; add custom endpoints only where listed in section 4.

## 1. Navigation and screens (Setup module)

```
Setup (home)                      -> tile "Scoping Library"
 └ Scoping Library                -> one page with two tabs: [Deliverables] [Tactics]
```
Navigation is two levels only: **Setup → Scoping Library**. There is no intermediate "Deliverables / Tactics" tile page; Deliverables and Tactics are tabs (default: Deliverables) on the Scoping Library page, each with its own list, filters and edit dialog. Breadcrumb: `Setup › Scoping Library`, with `Setup` clickable. The active tab is reflected in the URL (e.g. `/setup/scoping-library?tab=tactics`) so it can be deep-linked.

### 1.1 Deliverables list
- Columns: **Deliverable** (name), **Description**, **Title #** (count of *distinct* labor titles), **Labor/PT** (`laborLines / nonLaborLines`), **Status** (Active/Inactive badge), **Edit** action. Also show the generated code (`DLV-0001`) and last-updated date.
- Filters: **Library** (All + each library) and **Status** (All / Active / Inactive). Server-side filtering and paging.
- Button **+ New deliverable**. Helper text: "Defaults here load into a scoping; each scoping can then change titles and hours."
- Empty state: "No deliverables match."

### 1.2 Deliverable edit/new dialog
Fields: **Deliverable name** (required), **Library** (select), **Status** (Active/Inactive), **Description**, and a **lines grid**:

| Line type | Title / description | Hours / $ |
|---|---|---|
| `Labor` – Labor (hours) | select from Grade/job-title list | hours |
| `PT` – Other pass-through ($) | free-text description | $ |
| `AS PT` – Research pass-through ($) | free-text | $ |
| `As Fee` – AnswerSuite fee ($) | free-text | $ |
| `Surplus` – Surplus ($) | free-text | $ |

- Changing a line's type resets its title (Labor → first title; others → empty).
- **+ Add line**, ✕ remove line. Values are numeric, `>= 0`.
- Footer note: "Titles come from the Grade table."
- Validation (inline error, dialog stays open, mirrors prototype order):
  1. name required → "Enter a deliverable name."
  2. name unique, case-insensitive, excluding itself → "A deliverable with this name already exists."
  3. at least one line → "Add at least one line."
  4. every line has a title/description → "Every line needs a title or description."
- Save on edit keeps the existing **code**; save on new generates the next `DLV-NNNN` (max existing numeric + 1, zero-padded to 4) **server-side inside the transaction** (guard against races).
- Deliverables are **never hard-deleted**; Inactive hides them from new scopings but old scopings keep working. (The prototype only has Active/Inactive.)
- Name convention: optional size suffix in parentheses, e.g. `Brand audit (S|M|L)`; the UI may parse it for display but it is just part of the name.

### 1.3 Libraries
Two libraries seeded: **AW Deliverables** and **AW Packages (Sprint / Core / Edge)**. Make libraries a small lookup table (not a hard-coded enum) so more can be added; seed these two.

### 1.4 Tactics
List with filter Status (All/Active/Inactive), **+ New tactic**, columns Name, Description, Status, Edit. Dialog: name (required), status, description. Validation: "Enter a tactic name." and "A tactic with this name already exists." (case-insensitive). Inactive tactics are retained for old scopings.

## 2. Data model (new `gold` tables, app-owned → `GoldAuditColumnsMixin`)

Follow existing naming style (`ClearOps_*` table names, `Xxx_Id` column names):

- `ClearOps_ScopingLibrary`: `Library_Id` PK, `Library_Name` (unique), `Sort_Order`, `Is_Active`.
- `ClearOps_ScopingDeliverable`: `Deliverable_Id` PK, `Deliverable_Code` (unique, `DLV-NNNN`), `Deliverable_Name` (unique, case-insensitive collation / unique index on `LOWER`), `Library_Id` FK, `Description`, `Is_Active`.
- `ClearOps_ScopingDeliverableLine`: `Line_Id` PK, `Deliverable_Id` FK (cascade delete with parent), `Line_Type` (CHECK in `Labor|PT|AS PT|As Fee|Surplus`), `Grade_Id` FK → `gold.Grades` (NULL unless Labor), `Line_Description` (text for non-labor lines; denormalised title for Labor), `Value` Numeric(18,4) (hours for Labor, $ otherwise, CHECK `>= 0`), `Sort_Order`.
- `ClearOps_ScopingTactic`: `Tactic_Id` PK, `Tactic_Name` (unique), `Description`, `Is_Active`.

Add Alembic/db-init DDL consistent with how `db-init` creates the dev schema, plus seed data (section 7). Register all four in `column_mapping.json`, create models/schemas, and add them to the `setup` service `TABLES`.

Labor titles are the Grade list: expose `GET /api/setup/grade` (already exists) filtered/formatted as the title picker; the prototype displays titles like `US.AW VP, Group Account Director` with a BU of **AW** vs **Non-AW** (by `US.AW…` vs `US.AD…` prefix; if Grade has no BU column, derive it and document the rule). Do not store rates in the library; rates come from the rate card at scoping time.

## 3. Business rules to implement (server-side, not only UI)

1. Name uniqueness (case-insensitive) for deliverables and tactics.
2. A deliverable must have ≥ 1 line; Labor lines require a valid `Grade_Id`; non-labor lines require a description.
3. Value ≥ 0 on every line.
4. Computed read-only fields on list/get: `title_count` = distinct Grade_Ids among Labor lines; `labor_line_count`; `non_labor_line_count`; `total_default_hours` = sum of Labor values (used by the scoping picker as "N hrs" and "N lines").
5. Code is immutable after creation.
6. Edit is a **full replace of lines** in one transaction (PUT with the entire line list). Lines carry no identity the UI depends on.
7. Inactive items remain readable by id and by existing scopings; they are excluded from "available for scoping" queries.
8. Audit columns (created/updated by + timestamps) populated from the authenticated user via the gateway token, as the existing CRUD does.

## 4. API (served by the `setup` service, routed via gateway `/api/setup/...`)

Generic CRUD from `crud.py` covers simple tables (library, tactic). Add custom routes for the aggregate deliverable:

- `GET  /api/setup/scoping-deliverables?library_id=&status=Active|Inactive&q=&limit=&offset=&sort_by=` → rows with computed fields from rule 4.
- `GET  /api/setup/scoping-deliverables/{id}` → deliverable with ordered `lines[]`.
- `POST /api/setup/scoping-deliverables` → create (generates code); body includes `lines[]`.
- `PUT  /api/setup/scoping-deliverables/{id}` → replace header + all lines.
- `PATCH /api/setup/scoping-deliverables/{id}/status` → activate/deactivate.
- `GET  /api/setup/scoping-deliverables/available?library_id=&q=` → Active only (what the New Scoping wizard and "Add Additional Deliverable" picker call).
- Tactics: `GET/POST/PUT /api/setup/scoping-tactics` (+ status filter), `GET /available`.
- Errors: 422 with `{field, message}` using the exact messages in section 1; 409 for duplicate name.

Gateway: add routes/caching consistent with existing read-cache; invalidate cache entries for these resources on write. Access control: reuse the Admin `Page/Access/Permission` model — register pages `Setup` and `Scoping Library` (tabs inherit its permission); read for all scoping users, write only for roles with Setup edit permission.

## 5. Frontend contract (if/when the React/TS app is in the repo; otherwise deliver typed API clients + a short UI spec)

Reproduce prototype behaviour: tile navigation (Setup → Scoping Library), tabs for Deliverables/Tactics, breadcrumbs, filter bar (Library, Status), list table, modal dialogs for Deliverable and Tactic, inline validation errors, dirty-state free dialogs (no autosave; Save/Cancel), line grid with type-dependent input (Labor → title select; others → text), numeric inputs with min 0, list refresh after save. Keep the prototype's wording for labels and messages.

## 6. How the library feeds Scoping (build the read side now)

The Scoping wizard step 2 and "Add Additional Deliverable" use `…/available` and need per deliverable: code, name, size suffix, description, library, `line_count`, `total_default_hours`, and `lines[]` (title, type, default value). On adding to a scoping, the lines are **copied** (snapshot) into the scoping; later library edits do **not** change existing scopings. Include a unit test asserting this snapshot-copy semantic if a scoping model exists; otherwise document it in the API docs.

Rate card selection in the wizard (UPC → Opportunity LOB → projects with that LOB → distinct `rate_schedule_name`) is a Scoping concern; just confirm `ClearOps_RateCard` can answer it and note any gap (the current model has `Desciption`/`RateType` but no `rate_schedule_name`) — do not redesign it here.

## 7. Seed data (from the prototype)

Libraries: the two above. Deliverables (library, lines as `type: title = value`), codes assigned DLV-0001… in this order:

- **AW Deliverables:** Activation Workshop (M); Affiliate and FMV review (L); Architecture (M); Brand audit (S) / (M) / (L); Blister pack (M); BLT Leadership (M); Brand Accelerator Research (BAR) (M) (includes `AS PT` Research panel pass-through 12000 and `As Fee` AnswerSuite fee 2500); Website (M) (includes `PT` Hosting & licences pass-through 3000).
- **AW Packages (Sprint / Core / Edge):** Sprint package (S); Core package (M).
Use the exact roles/hours/descriptions from the `CAT` object in the prototype HTML (`docs`/upload file). Seed tactics: Sample Tactic A, B, C (Active), D (Inactive, "Retired tactic kept for old scopings."). All seeded deliverables Active.

## 8. Tests and acceptance

- pytest for: create/edit/replace-lines, code generation (including concurrent creates), all four validation messages, case-insensitive uniqueness, filters (library/status/q), computed counts, inactive exclusion from `/available`, status patch, permission denial on write, audit columns set.
- Seed loads idempotently; `docker compose up --build` then `curl localhost:8000/api/setup/scoping-deliverables` returns the 11 seeded rows.
- Acceptance checklist vs prototype: Title# and Labor/PT counts match the prototype for each seeded deliverable (e.g. Activation Workshop (M) → 4 titles, 4/0; BAR (M) → 4 titles, 4/2).

## 9. Delivery

Work on the current feature branch, small logical commits, update `clearops_microservices/README.md` (table list for `setup`) and the DB field docs. Do not open a PR unless asked. At the end, list assumptions and gaps (e.g. Grade lacks BU, RateCard lacks rate schedule name).
