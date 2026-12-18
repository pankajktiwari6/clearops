# Prompt: Implement the Scoping module (placed before Reports)

Copy everything below the line into Claude Code, run from the repo root (`clearops/`). Prerequisite: the Setup › Scoping Library prompt (`docs/Setup_Scoping_Library_Implementation_Prompt.md`) is implemented or implemented first; Scoping reads its deliverable/tactic library.

---

## Role and goal

You are working in the ClearOps repo (FastAPI + SQLAlchemy in `ClearOps_App/app`, mapping-driven CRUD in `app/api/crud.py` + `app/column_mapping.json`, domain microservices in `clearops_microservices/services/*` behind the gateway, MS SQL `gold` schema). Implement the **Scoping** module (backend, DB, API and the frontend contract) as shown in the approved prototype `ClearOps_Scoping_Prototype_AW_v2_Deliverable_2.html`, whose Requirements tab holds the user stories used below. Follow repo conventions (app-owned tables use `GoldAuditColumnsMixin`, one mapping entry per table, `Create/Update/Response/SortField` schemas; read `clearops_microservices/README.md`, `crud.py`, `mixins.py`, `rate_card.py`, `salesforce_opportunity.py`, `project.py` first). Add a new `scoping` domain service (port 8005) in `docker-compose.yml`, `k8s/services.yaml` and the gateway routes (`/api/scoping/...`), unless the team prefers it inside `project`; state the choice in your final notes.

## 1. Navigation (left rail)

Order must be: **Home, Projects, Time, STP, Scoping, Reports, Setup, Admin**. Scoping sits immediately **before Reports** (icon consistent with the rail; active item highlighted). Register a `Scoping` page in the Admin `Page/Access/Permission` model.

```
Scoping (tiles)                    -> "Deliverables", "Tactics"
 ├ Deliverables  list → editor
 └ Tactics       list (tactic scoping is a separate Advertising prototype; build list + stub, see §9)
```
Breadcrumbs clickable at every level (`Scoping › Deliverables › {Client} {UPC}`). Leaving the editor with unsaved changes asks "Discard unsaved changes?".

## 2. Scoping list (Deliverables)

Columns: UPC, Client, Product, Version (`V{n}` badge + status: **Final** / **Draft in progress** / **Not finalized**), Deliverables (count), Hours, AW Fee, Total, Opportunity Stage, Prepared by, Date, delete (✕, confirm "Delete this scoping?"). Row click opens the editor. Server-side paging/sort/search. Stage, client come from the opportunity (read-only).

## 3. New Scoping wizard (2 steps)

1. **Pick UPC**: searchable list of opportunities (UPC, SF id, client, stage, amount, LOB). Search over UPC/client/id/stage. Next enabled only after selection. (All opportunities for now; stage/LOB/owner filters later.)
2. **Pick deliverables**: header shows UPC · client · stage. **Rate card** dropdown, **Library** dropdown, search, multi-select list (code, name, size suffix, description, `N lines`, `N hrs`). Create enabled when ≥1 selected. Only **Active** deliverables are offered.

Rate card rule: `UPC → Opportunity LOB → projects in Project_Master with that LOB → distinct rate_schedule_name`; first value preselected; project list is never shown. Fallback to all schedules if none. **Gap to resolve:** `gold.ClearOps_RateCard` has no `rate_schedule_name`; add it (or the proper table/column) via migration and document it; rates are looked up by **(job title/Grade, rate schedule)**. A title with no rate → rate 0 plus a visible warning.

On Create: insert scoping (status Draft, no version), copy each selected deliverable's lines as an **independent snapshot** (later library edits never change an existing scoping), open the editor (dirty).

## 4. Estimate editor

Header: Client, SF Code/UPC (read-only), Product (text), **Rate card** (dropdown of LOB schedules + current value; changing it recalculates all rates/totals), Date prepared, Prepared by (read-only), Notes. Badge: `Draft (based on V{n}[, restored from V{m}])`, `V{n} · Final`, or `Viewing V{n} – read-only`. "Unsaved changes" indicator.

Summary cards (recalculate live): Hours, AW Fee, Non-AW Fee, Other PTs, Research PTs, AnswerSuite Fee, Surplus, Total.

Grid, one collapsible section per deliverable (code, name, 🔒 for library items, subtotal row), columns: Deliverable/Title, BU/Type, Notes, Hours, Rate, AW Fee, Non-AW Fee, Other PTs, Research PTs, AnswerSuite, Surplus, Total; grand total row. Buttons: Collapse all, + Add Additional Deliverable, Export.
- **Title – PrePopulated** rows (copied lines): hours/$ editable (≥ 0), delete ✕ on every row. Labor rows show BU badge (AW/Non-AW); non-labor rows show type.
- **Title – Additional** rows (+ Add role): title select (from Grade/rate list), hours, plus Other PT, Research PT, AnswerSuite, Surplus $ inputs and a note; deletable.
- **Add Additional Deliverable** dialog: tab *Pick from library* (library filter, search, multi-select, active only) or *Add new* (custom name, `code = CUSTOM`, name editable, one additional role row to start).

### Calculation rules (implement once, server-side, and mirror in the client)
For a line:
- Labor: `rate = round(base_rate(title, schedule))`; `fee = hours × rate`; fee goes to **AW Fee** if title BU = AW else **Non-AW Fee**. Additional rows may also carry `pt`, `rpt`, `asf`, `sur` amounts.
- Non-labor by type: `PT → Other PTs`, `AS PT → Research PTs`, `As Fee → AnswerSuite`, `Surplus → Surplus`.
- `Total = AW + Non-AW + PT + RPT + ASF + SUR`. Deliverable subtotal and grand total are sums of lines. Hours = Σ labor hours.
- BU rule: title prefix `US.AW…` → AW, `US.AD…` → Non-AW (or the BU column if added to Grades; document it).
- Use Decimal; round only per the prototype (rate rounded to whole currency units).
The server returns computed values on every GET so exports and summaries never disagree with the editor.

## 5. Summaries (read-only, derived from the estimate)

- **Summary Account Lead**: one row per deliverable: #, Deliverable, Code, Hours, AW, Non-AW, PT, RPT, ASF, SUR, Total, Description, Notes (joined), Grand Total.
- **Summary PM Lead**: one row per **deliverable + role** (lines with the same deliverable and role are added together; non-labor rows show the type tag): #, Deliverable, Role, same fee columns, Description, Notes, Grand Total.
Both have **Copy table** (tab-separated to clipboard) and **Export to Excel**. Provide `GET /scopings/{id}/summary/account-lead` and `/pm-lead` (JSON) and `?format=xlsx|csv`.

## 6. Versions and lifecycle

State machine per scoping: `draft` ⇄ `final`; versions are immutable snapshots `{n, at, by, comment, snapshot}` where snapshot = product, rate card, date, notes, items (with lines).
- **Save Draft**: persists working copy; enabled only when dirty.
- **Finalize**: dialog "Finalize as V{n}"; **comment required**; creates version n = count+1, locks the scoping (`final`), clears `restoredFrom`. Final scopings are read-only; versions can never be edited or deleted.
- **Create new draft** (from final): back to draft based on latest version.
- **Discard draft**: confirm "Discard the draft and go back to the latest version?" → working copy reset to latest snapshot, state final. Only offered if ≥1 version exists.
- **View V{n}**: read-only render of that snapshot with "Back to latest" and "Restore as new draft".
- **Restore as new draft**: confirm if a draft would be replaced; loads snapshot into working copy, `restoredFrom = n`, state draft; old versions untouched.
- **Versions tab**: list (newest first) with Latest tag, by, at, comment, total (computed at that snapshot's rate card), View/Restore; **Compare A with B** (versions or Current draft): per deliverable status (added/removed/changed/same), hours A/B/Δ, total A/B/Δ, roles added/removed; headline total change (+/−, or "none").
- Concurrency: optimistic locking with a row version; 409 on stale save.

## 7. Data model (new `gold` tables, `GoldAuditColumnsMixin`)

- `ClearOps_Scoping`: `Scoping_Id` PK, `Opportunity_Id`/`UPC` FK to the Salesforce opportunity table, `Client`, `Product`, `Rate_Schedule_Name`, `Date_Prepared`, `Prepared_By`, `Notes`, `State` (draft/final), `Restored_From_Version` null, `Row_Version`.
- `ClearOps_ScopingItem`: `Item_Id`, `Scoping_Id` FK (cascade), `Deliverable_Id` FK null (null = custom), `Item_Code` (DLV-… or CUSTOM), `Item_Name`, `Sort_Order`.
- `ClearOps_ScopingLine`: `Line_Id`, `Item_Id` FK (cascade), `Section` (`prepopulated`/`additional`), `Line_Type` (`Labor|PT|AS PT|As Fee|Surplus`), `Grade_Id` null, `Title`, `Value` (hours or $), `PT_Amount`, `RPT_Amount`, `ASF_Amount`, `SUR_Amount`, `Note`, `Sort_Order`; CHECKs ≥ 0.
- `ClearOps_ScopingVersion`: `Version_Id`, `Scoping_Id` FK, `Version_No` (unique with scoping), `Finalized_At`, `Finalized_By`, `Comment` (NOT NULL), `Snapshot_Json` (full snapshot incl. rate schedule), plus stored `Total` for list speed.
Soft-delete scopings (`Is_Deleted`) so version history survives; list hides deleted. Register all in `column_mapping.json`; custom aggregate endpoints where the generic CRUD does not fit.

## 8. API (`/api/scoping/...`)

`GET /opportunities?q=` · `GET /rate-schedules?upc=` · `GET /scopings` (list + computed hours/AW/total/stage/version/status) · `POST /scopings` (upc, rate schedule, deliverable ids) · `GET /scopings/{id}` (full tree + computed values) · `PUT /scopings/{id}` (save draft, full replace, row_version) · `DELETE /scopings/{id}` · `POST /scopings/{id}/finalize {comment}` · `POST /scopings/{id}/new-draft` · `POST /scopings/{id}/discard-draft` · `POST /scopings/{id}/restore/{n}` · `GET /scopings/{id}/versions` · `GET /scopings/{id}/versions/{n}` · `GET /scopings/{id}/compare?a=&b=` · `GET /scopings/{id}/summary/{account-lead|pm-lead}` · `GET /scopings/{id}/export?format=xlsx` (START HERE layout in the prototype; produce a sensible Estimate workbook and note that the exact template needs sign-off). Library reads reuse `/api/setup/scoping-deliverables/available` and `/scoping-tactics/available`. Errors: 422 `{field,message}`, 409 stale/locked (editing a final scoping returns 409).

Security: Admin Page/Access model; Open question from the prototype: which roles can create, finalize and view scopings? Implement permissions `scoping.view`, `scoping.edit`, `scoping.finalize` and flag the default role mapping as an assumption. Users see scopings per their access (state the rule you pick; default: all scoping users can view, creator/editors can edit).

## 9. Tactic scoping (Advertising) — scope boundary

The prototype defers tactic-based scoping to a separate Advertising prototype (`ClearOps_Scoping_Prototype_v4_Tactic.html`, not provided). Implement only: the Tactics tile, a list page (empty state: "No tactic scopings here."), `+ New Scoping` that is disabled/stubbed with a TODO, and the data hooks (role pools from Employee, tactic library from Setup). Do not invent the tactic estimating logic.

## 10. Frontend contract

If a React/TS app exists in the repo, build the pages there; otherwise deliver typed API clients (generated from OpenAPI) and a UI spec. Match prototype wording, validation messages and states: numeric inputs min 0, read-only mode disables all inputs, dirty tracking, confirmations, live recalculation, collapsible sections, Copy/Export buttons.

## 11. Tests and acceptance

- Unit tests for the calculation engine (AW vs Non-AW split, each PT type, rate card factor, rounding, missing-rate warning).
- Lifecycle tests: save → finalize (comment required) → locked → new draft → discard → restore → compare; versions immutable; snapshot independence from later library edits.
- API tests: rate-schedule lookup by UPC/LOB, inactive deliverables excluded, optimistic-lock 409, permission denial, soft delete.
- Seed two demo scopings matching the prototype (AbbVie "Brand Refresh" with a finalized V1 plus a draft with an extra PM row; Novo Nordisk "Insulin Pen Packaging" Final) for dev only.
- Acceptance: with seed data the list, cards, summaries and compare output equal what the prototype shows for the same inputs (use the prototype's `CAT`, `TITLES` and `RATECARDS` for fixtures).

## 12. Delivery

Small logical commits on the current feature branch; update `clearops_microservices/README.md`, docker-compose/k8s, and the DB field docs. No PR unless asked. End with a list of assumptions and gaps (rate schedule column, Grade BU, role permissions, Excel template, tactic scoping).
