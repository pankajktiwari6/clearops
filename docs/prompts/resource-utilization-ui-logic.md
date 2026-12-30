# Prompt: optimize Resource Utilization by Month (UI and business logic only)

---

Optimize the existing **Reports > Resource Utilization by Month** screen (`/reports/resource-utilization`). Work on the current code. Do not rebuild it.

## Scope
- **In:** UI components, client state, and the business logic that filters and calculates the report.
- **Out:** database schema, data pipeline, authentication and roles, deployment, new libraries, the grid version of the report, and other reports.
- Keep API endpoints and response fields unchanged. If a change below cannot be done without altering them, stop and ask me.

## Resource LOB source (required)
- Resource LOB comes from the employee master table, `gold.Employee_Master`, joined to the report's people by HRID. Do not take it from `gold.Resources.LOB_Id`.
- Name: `Employee_Master.LOB_ID` -> `gold.LOB.LOB_Name`. If `LOB_ID` is empty, use `Employee_Master.Line_Of_Business`. If both are empty, the person has no resource LOB.
- Use this one value everywhere: the Resource LOB filter and its options, the name line under each person, the person panel, the Cross-LOB flag and percentage, saved views and the Excel export.
- The filter lists the distinct resource LOBs of people in scope. Several selections are OR; it is AND with the other filters. Apply it to the people before calculating tiles, footer and counts.
- Project LOB still comes from the project, not from the employee.
- Before editing, report how many people have a different LOB in `Employee_Master` and in `Resources`, and how many have none.

This changes where the value is read from, in the business logic. Keep the response field names the same.

## Step 1: review before editing
Read the report's code and `docs/resource-utilization/` if present. List what you found (duplicated calculations, unnecessary re-renders or requests, slow loops, large components, bugs) and your plan. Wait for my approval.

## Step 2: business logic
1. Put utilization, totals, bands, summary tiles and footer averages in one set of pure functions, used by the heatmap, tiles and person panel. The Excel export must give the same hours.
2. Utilization = allocated hours ÷ capacity. Allocated = actual hours before the current month, forecast hours from the current month on. Group values are total allocated ÷ total capacity, never an average of percentages. Show "–" when there is no capacity or no hours.
3. Add a table filter for **Project LOB**. It only chooses which people are listed (anyone with hours on a project in that LOB). Their cells, totals and panel still use all their hours.
4. Leave the top Project LOB filter's behaviour as it is.
5. Tiles, footer average and the "N people" count must follow whatever people are listed, including "0 people" when nothing matches.
6. Calendar year options: `max(2025, current year - 3)` to next year.

## Step 3: UI
1. Remove the "Find person, client or project in the results" box. Keep the Person dropdown.
2. Person column: name, then "resource LOB · country · N proj." No separate LOB or country columns. Keep h/wk.
3. Rename "Window" to "Total".
4. Footer: "Average utilization (N people)", per month and Total, visible while scrolling.
5. No horizontal scrolling at 1280, 1440 and 1920 px. Vertical scrolling is fine.
6. Person panel: footer rows are Allocated, Capacity, Utilization. Remove Spare.
7. Mark inactive or retired people with a red indicator and a text tooltip, in the row and panel header. If the status is not in the current API response, tell me first.
8. Export: plain Excel, header row styled only.

## Step 4: performance and cleanup
- Index assignments by person and project once, and memoize derived rows, tiles and totals.
- Sorting and table filtering must not call the API again.
- Keep the existing paging (50 rows with "Show 50 more").
- Split oversized components and remove dead code, within this report only.
- Keep the existing design components and colours.

## Done when
- Numbers are unchanged for the same filters, except where a rule above changes them. Record a before/after comparison.
- Unit tests cover the calculations, the table filter, the empty result and the year range.
- A row, its person panel and the export show the same hours.
- You report what you changed, what you measured and what you did not do.
