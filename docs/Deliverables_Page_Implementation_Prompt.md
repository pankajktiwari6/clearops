# Prompt: Group the Deliverables list and add Title# and Labor/PT

Copy everything below the line into Claude Code, run from the repo root. Attach the screenshot of the current list, and add the base application's frontend repository (or folder) to the session.

---

## Goal

The existing **Deliverables** list repeats each deliverable once per title (for example, `Activation Workshop (M)` appears 4 times). Show **one row per deliverable**, with two count columns. Keep the base application's UI.

## Grouping

- Group by deliverable name **and size**. `Brand audit (S)`, `(M)` and `(L)` are three separate rows.
- Group on the server, before sorting, filtering and paging, so a deliverable never splits across pages and the total counts deliverables, not lines.

## Columns

| Column | Content |
|---|---|
| Deliverable Name (Size) | As today: name, size badge, and `code · library` underneath |
| Categories | As today. If lines in a group have different categories, show each one once |
| Deliverable Description | As today, truncated with `...` |
| Title# | **New.** Number of distinct titles (roles) on the group's Labor lines |
| Labor/PT | **New.** `<Labor line count> / <PT line count>`, e.g. `4 / 2` |

- A line of type `Labor` counts under Labor. Every pass-through or other non-labor type counts under PT.
- Count all of the group's lines, not only those on the current page.
- Show `0` when there are none, e.g. `4 / 0`.
- Right-align both new columns.

## Rules

- Edit the existing list. Reuse its table component, column header controls (sort, drag handle), badges, fonts and spacing.
- Change only the display and the list query. Do not delete or merge stored records.
- Leave the title, filters, buttons, dialogs and any other columns as they are. If a row action such as Edit or Delete works on a single line, stop and ask how it should work on a grouped row.
- If you cannot find the frontend or this list, stop and ask. Do not build a new page. The `clearops` repo contains only backend code.

## Done when

- Each deliverable appears once.
- With 4 Labor lines and no others, `Activation Workshop (M)` shows Title# `4` and Labor/PT `4 / 0`.
- With 4 Labor lines and 2 pass-through lines, a deliverable shows Title# `4` and Labor/PT `4 / 2`.
- Tests cover grouping by name and size, both counts, a repeated title, a group with no Labor lines and a page boundary.
- Attach a before and after screenshot. Do not edit data to force a count; report differences.
