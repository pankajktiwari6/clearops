# Prompt: Resource Utilization by Month (Reports module)

Paste everything below this line into the coding agent, inside the codebase that has the Reports module.

---

Implement the changes below in **Reports > Resource Utilization by Month** (route `/reports/resource-utilization`).

## Before you write code
1. Read `docs/resource-utilization/RESOURCE_UTILIZATION_SPEC.md` and `RESOURCE_UTILIZATION_CHANGES.md` if present.
2. Find the existing report, its API and its shared components. Extend them; do not rebuild what works.
3. If the report does not exist yet, build it from "Base behaviour" below.
4. Where "Changes agreed in review" conflicts with the spec or base behaviour, the changes win.
5. Tell me your plan and any missing tables or endpoints before editing.

## Resource LOB source (required)
- Resource LOB comes from the employee master table, `gold.Employee_Master`, joined to the report's people by HRID. Do not take it from `gold.Resources.LOB_Id`.
- Name: `Employee_Master.LOB_ID` -> `gold.LOB.LOB_Name`. If `LOB_ID` is empty, use `Employee_Master.Line_Of_Business`. If both are empty, the person has no resource LOB.
- Use this one value everywhere: the Resource LOB filter and its options, the name line under each person, the person panel, the Cross-LOB flag and percentage, saved views and the Excel export.
- The filter lists the distinct resource LOBs of people in scope. Several selections are OR; it is AND with the other filters. Apply it to the people before calculating tiles, footer and counts.
- Project LOB still comes from the project, not from the employee.
- Before editing, report how many people have a different LOB in `Employee_Master` and in `Resources`, and how many have none.

## Changes agreed in review

### 1. Project LOB filtering
- Keep the top filter bar's **Project LOB** filter as it is today: it counts only hours on the chosen LOBs and shows the note "Showing part of each person's load: utilization counts only the matching project hours."
- Add a **table filter** for Project LOB above the heatmap. It only decides WHICH PEOPLE are listed (anyone with hours on a project in the chosen LOB). Their cells, totals, tiles and person panel still use ALL their hours.
- Example: Resource LOB = ADV UK, then table filter Project LOB = PR UK lists only the ADV UK people who worked on PR UK projects, each with their full utilization.
- Do not add a Project LOB column.

### 2. Remove the free-text search
Remove "Find person, client or project in the results". Keep the Person dropdown.

### 3. Heatmap layout
- No separate Resource LOB, Country or Project LOB columns. The Person column stays combined: name, then "resource LOB · country · N proj."
- Keep the h/wk column.
- Rename the **Window** column to **Total**.
- No horizontal scrolling: Person, h/wk, 12 months and Total must fit the screen (verify at 1280, 1440 and 1920 px). Vertical scrolling is fine.
- Footer row: average utilization of everyone in the results, per month and in Total (total allocated ÷ total capacity). Label it "Average utilization (N people)" and keep it visible while scrolling.
- Keep this custom panel/heatmap design. Do not convert it to the standard data grid.

### 4. Inactive and retired people
- Keep people who have left in the results.
- Mark them beside the name with a small red indicator and a tooltip "Inactive" or "Retired", taken from the status on the resource record. Do not rely on colour alone.
- Show the same marker in the person panel header.

### 5. Year dropdown (Calendar year mode)
- Options run from `max(2025, current year - 3)` to next year. In 2028: 2025 to 2029. In 2029: 2026 to 2030.
- The API must accept every year the dropdown offers.

### 6. Person panel
- The project table footer shows **Allocated, Capacity, Utilization** only. Remove the **Spare** row.
- The panel always lists every project for the person, including projects outside their own LOB, each tagged with its project LOB and marked Cross-LOB where it differs from the resource LOB.

### 7. Export
Keep it a plain Excel export: one row per person × project, one "Capacity" row after each person, one column of hours per month, and a total. Hours only, no percentages or cell colours. Style the header row only.

## Base behaviour (keep, or build if missing)

**Purpose:** how booked is each person, month by month, and on what.

**Periods:** "Rolling 12 months" (default: current month plus the next 11) or "Calendar year" (Jan to Dec).
Months before the current month use actual hours. The current month and later use forecast hours. A dashed line separates them and each header says ACTUAL or FORECAST.

**Filters:** Team, Resource country, Resource LOB, Project LOB, Person. All multi-select, searchable, with checkboxes.
- Team lists the Time Planner teams, grouped "My teams" (user is manager or lead) then "Other teams". Selecting a team alone is enough to run the report.
- Country comes from the resource record. Resource LOB comes from the employee master (see "Resource LOB source"). Project LOB comes from the project.
- OR within one filter, AND across filters. A person in two teams appears once.
- The page opens empty. Apply loads data; with no filter chosen show "Select at least one filter before applying." Clear resets.
- Saved views (private per user, report key `resource_utilization`) store the filters and period.

**Calculations**
- Actual hours: `gold.Project_Timecard.HOURS`.
- Forecast hours: `gold.ClearOps_ProjectSTP.Monthly_Hours`.
- Capacity: `gold.Workday_Employee_Capacity.Available_Hours`; if missing, weekly hours × weekdays in month ÷ 5 (40 h/week if weekly hours are missing).
- Utilization: allocated ÷ capacity.
- Target: `Employee_Master.Budget_Percent` when `Budget_Override` is on, else Workday FTE × 100, else 80%. Group targets are capacity-weighted.
- Bands: under 50%; 50% to target; target to 100%; over 100%. Always show the % with the colour.
- Joins: timecard `EMPLOYEE_NUMBER` = `Employee_Master.HRID` (compare as integers); timecard `PROJECT_NUM` = `Project_Master.project_number`; STP `Employee_Number` = HRID; STP `task_id` → `Project_WBS` → `Project_Master`; team members `Resource_Id` = `Employee_Master.Row_Id`.

**Summary tiles:** People (capacity hours) · Utilization (allocated hours) · On target (at or above own target and at most 100%) · Over capacity (at least one month over 100%; note person-months) · Under 50%.

**Heatmap:** each month cell shows % and hours, "–" when empty, hover shows hours by project. Sort: highest utilization (default), highest forecast ahead, most spare capacity ahead, name. 50 rows at a time with "Show 50 more".

**Person panel (opens from the right on name click):** header; KPIs (projects, allocated, capacity, actual to date, forecast ahead, cross-LOB %, months over 100%); monthly hours vs capacity chart; "Where their hours go" by project LOB; utilization-by-month strip; project table.

**Access:** screen `reports.resource_utilization`, read only. Every role except Staff/Resource. Enforce on the route and both APIs (403).

**API**
- `GET /reports/v1/resource-utilization?start=YYYY-MM&team=&country=&resourceLob=&projectLob=&person=` (repeat keys for several values; 422 for a bad `start`).
  Returns `months`, `current_month`, `people[]` (with 12-value capacity), `projects[]`, `assignments[]` (12-value `actual` and `forecast`), `unmatched_hours`.
- `GET /reports/v1/resource-utilization/filter-options` returns countries, resource_lobs, project_lobs, people, teams.
- Build the 12-month grid once per window per day, cache it, and filter the cached grid per request. Target under 1 s for 5,000 people after the first build.

## Done when
- The table Project LOB filter narrows the list without changing anyone's percentages.
- A person's row, their panel and the export agree on hours.
- Inactive people appear with the marker.
- No horizontal scrollbar at 1280 px and wider.
- Past months show actuals and current and future months show forecast.
- Staff/Resource gets 403.
- Tests cover the calculations, both kinds of Project LOB filtering, the year range and access.
