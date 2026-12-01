# UI patterns that work

Pick from these to fill the plan; adapt names to the user's vocabulary and language.

## Views by role

Examples to adapt, not a template: start from the process the user described.

| Role | View | Object | Type | Filter / sort |
|---|---|---|---|---|
| Salesperson | My pipeline | Opportunity | Kanban by stage | Owner = me |
| SDR | Leads to process | Person or custom Lead object | Table | Status new; sort by created date |
| Account manager | Relationship map | Person, on the company page | Related-records table | Grouped by role or influence |
| Anyone | Signals to act on | Custom signal object | Kanban by status | Status new; sort by date |
| Salesperson | To follow up this week | Opportunity | Table | Close date this week, stage not won/lost; sort by close date |
| Manager | Team pipeline | Opportunity | Kanban by stage | All open; card shows amount and owner |
| Manager | Stuck deals | Opportunity | Table | Not updated for 14+ days, stage open; sort by amount |
| Account manager | My customers | Company | Table | Owner = me, customer status |
| Operations | Onboardings in progress | Custom post-sale object | Kanban by status | Status not done |
| Anyone | Upcoming renewals | Subscription / contract | Table or Calendar | Renewal date in next 90 days |

## Columns

- Show 5–8 columns, the ones people actually read; hide the rest.
- Put the record name first, then status/stage, owner, amount, next date.
- On Kanban cards, show 3–4 fields max (amount, owner, close date).

## Sidebar

- One folder per team or per routine ("Sales", "Customer success").
- Favourites for the 2–3 views each person opens daily.
- Custom objects from pillar 1 should be visible in the menu; hide what nobody uses.

## Dashboards

Keep the first one to 3–4 widgets, chosen from what the user checks every week:
- Pipeline amount by stage (bar)
- Deals won this month (aggregate number)
- New companies or leads per week (line)
- Deals by owner (bar)
- Open deals by source (pie)
- A Kanban or table widget of "deals closing this month"

For a customer-service or post-sale team: open onboardings by status, renewals in the next 90 days, tickets per week.

## Teaching notes

- After each view, ask the user to open it and do one real action (drag a card, change a filter). Doing beats watching.
- When the user builds a view by hand, check it and name precisely what is right ("Your filter on Owner and your sort on Close date are saved").
