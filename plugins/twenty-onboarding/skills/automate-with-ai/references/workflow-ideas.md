# First workflow ideas, by problem

Pick the 3 that match the problems confirmed in pillar 1 and the user's directions.

| Problem | Workflow | Trigger → steps |
|---|---|---|
| Follow-ups fall through the cracks | **Quiet deal reminder** | Schedule (every Monday) → find open deals with no update for 14 days → create a task for each owner |
| Follow-ups after meetings | **Post-meeting follow-up draft** | Deal moves to "Meeting done" (or a note is added) → AI drafts a follow-up email from the notes → task for the owner to review and send |
| Inbound leads wait too long | **Inbound lead qualification** | New lead or person created by a form/API → AI scores or classifies it from its fields → update a "Qualification" field → assign owner / create task |
| Hand-overs lose context | **Won deal hand-over** | Deal stage becomes "Won" → create the onboarding/project/contract record linked to the company → task for the customer-service owner |
| Renewals are missed | **Renewal alert** | Schedule (daily) → contracts whose end date is in 60 days → task for the account owner |
| Data is incomplete | **Company enrichment** | Company created or updated with a website → AI step fills industry, size, description from public sources → update the record |
| No visibility for managers | **Weekly pipeline digest** | Schedule (Friday) → AI summarises deals that moved this week → email or task to the manager |

Each AI step consumes workspace credits; mention it once when proposing one.
