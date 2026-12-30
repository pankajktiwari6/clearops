# Prompt: Change the columns on the Deliverables list

Copy everything below the line into Claude Code, run from the repo root. Attach the screenshot of the columns, and add the base application's frontend repository (or folder) to the session.

---

## Goal

Change the columns of the existing **Deliverables** list so they match the attached screenshot. Change nothing else.

## Columns

| Column | Content | Alignment |
|---|---|---|
| Deliverable | Deliverable name, bold | left |
| Description | Deliverable description | left |
| Title# | Number of distinct job titles on the deliverable's labor lines | right |
| Labor/PT | `<labor lines> / <non-labor lines>`, e.g. `4 / 2` | right |

- Use these headers, in this order.
- Labor lines are of type `Labor`. All other line types count as non-labor (PT).
- A deliverable with no lines of a kind shows `0`, e.g. `4 / 0`.

## Rules

- Find the existing Deliverables list and edit it. Keep the base application's table component, fonts, spacing, row dividers and column header style.
- Leave the title, filters, buttons, dialogs, sorting and any `Status` or `Edit` columns as they are. The screenshot is cropped after `Labor/PT`.
- If the API does not return the two counts, add them to the existing list response, computed in one query.
- If you cannot find the frontend or the Deliverables list, stop and ask. Do not build a new page. The `clearops` repo contains only backend code.

## Done when

| Deliverable | Title# | Labor/PT |
|---|---|---|
| Activation Workshop (M) | 4 | 4 / 0 |
| Affiliate and FMV review (L) | 4 | 4 / 0 |
| Architecture (M) | 4 | 4 / 0 |
| Brand audit (S) | 4 | 4 / 0 |
| Brand audit (M) | 5 | 5 / 0 |
| Brand audit (L) | 5 | 5 / 0 |
| Blister pack (M) | 6 | 6 / 0 |
| BLT Leadership (M) | 2 | 2 / 0 |
| Brand Accelerator Research (BAR) (M) | 4 | 4 / 2 |
| Website (M) | 4 | 4 / 1 |

- Where these deliverables exist in the data, the list shows these counts. Do not edit data to force a match; report differences.
- A test covers the two counts, including a deliverable with repeated job titles and one with no lines.
- Attach a before and after screenshot.
