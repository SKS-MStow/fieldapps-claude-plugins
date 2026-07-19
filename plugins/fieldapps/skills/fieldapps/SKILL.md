---
name: fieldapps
description: How to work with the SKS Field Apps tools (Dashboard, Quotes, Commissioning, Ideas Board). Use whenever a task involves SKS projects, tasks, shifts, clients, tickets, quotes, the pricelist, commissioning checks, or the ideas board.
---

# SKS Field Apps

Field Apps is SKS's internal suite. This plugin connects four tool groups,
all hosted at `fieldapps.verdalecres.xyz`:

- **Dashboard** — projects, tasks, timeline, clients, tickets, shifts,
  equipment, attachments and notes from the Field Apps Dashboard.
- **Quotes** — search the pricelist, build and manage quotes.
- **Commissioning** — commissioning projects, rooms, equipment checks and tests.
- **Ideas Board** — the two-level kanban ideas board.

## How access works

Every call runs **as the signed-in user with their normal Field Apps
permissions** — the server enforces this on every request, so never assume a
capability exists; just try the tool and report a permission error honestly if
one comes back. If an expected tool is not listed at all, the user's account
either lacks that app or does not have MCP access enabled — tell them to
contact their Field Apps administrator (Mark) rather than retrying.

## Conventions

- Prefer reading before writing: list/search tools first, then create/update.
- IDs from list results are canonical — never guess project, task or quote IDs.
- Every suite includes shared reporter tools: `fieldapps_report_issue` to file
  a bug or feature request against Field Apps itself, `fieldapps_edit_issue`
  to correct an open report you own, and `fieldapps_delete_issue` to withdraw
  one. Offer these when the user hits something broken or missing.
- Timestamps are Australian Eastern time unless stated otherwise.
