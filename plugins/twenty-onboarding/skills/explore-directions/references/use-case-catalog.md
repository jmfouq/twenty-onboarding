# Typical pains, and where they're solved

Last reviewed: 2026-12-01. Show the user **only the short pain** (translate it). Keep "Where it's solved" and the status for the plan that follows. Before saying something is 🔜 or not possible, check `search_help_center` when available.

Status: ✅ ready now · 🧩 app to activate (Settings → Apps → Marketplace) · 🔜 coming soon · 🛠️ to build (pillar 4)

## Where reps lose time

| # | Pain (short) | Long form, if the user asks | Where it's solved | Status |
|---|---|---|---|---|
| 1 | Deal risk is hidden in conversations | Reps fill in the opportunity fields, but the real risk is buried in customer conversations; managers dig in every 1:1 to assess the true probability. | Pillar 3: AI coach skill reading emails, meetings, notes; qualification fields (pillar 1) | ✅ |
| 2 | The CRM is never up to date | Admin comes after the field, so data is incomplete and nobody trusts it. | Pillar 3: update the CRM by chatting (Twenty AI chat, Claude via MCP); pillar 2: fewer, better-placed fields | ✅ |
| 3 | 20 minutes of prep before every meeting | Reps dig through emails, notes and history to know where things stand. | Pillar 2: record page; pillar 3: meeting brief (Claude or scheduled workflow with AI) | ✅ |
| 4 | Follow-ups go out late, or never | Quality depends on who writes it. | Pillar 3: workflow with AI draft + review task | ✅ |

## Where information gets lost

| # | Pain (short) | Long form | Where it's solved | Status |
|---|---|---|---|---|
| 5 | Half-empty company and contact records | Size, industry, job titles: nobody has time to fill them. | Pillar 3: enrichment workflow with an AI step | ✅ |
| 6 | Inbound leads wait for hours | And everyone qualifies them differently. | Pillar 3: qualification and routing workflow; pillar 2: "new leads" view | ✅ |
| 7 | What's said on calls never reaches the CRM | Commitments, objections and next steps stay in the rep's head. | Marketplace call-recording / notes apps; workaround: Claude summarises pasted notes onto the record | 🧩 |
| 8 | Customer history lives in individual mailboxes | When a rep leaves or is away, we start from scratch. | Pillar 1: email and calendar sync | ✅ |

## Where tools work against you

| # | Pain (short) | Long form | Where it's solved | Status |
|---|---|---|---|---|
| 9 | LinkedIn and WhatsApp escape the CRM | A big share of customer conversations happens there. | App-based messaging channels in beta; workaround: Claude summarises a pasted conversation onto the record | 🔜 |
| 10 | Important news arrives too late | Deal won, lead assigned, renewal due: the team lives in Slack or Teams. | Integrations coming (Teams bot for self-hosted); pillar 3 workaround: workflow → webhook or email | 🔜 |
| 11 | Retyping between billing, ERP and CRM | Silos that don't talk to each other. | Pillar 4: API, webhooks or a small app | 🛠️ |
| 12 | Five tools open to know where an account stands | Emails, documents, call notes, CRM… | Pillar 3 block C: apps via MCP (from Claude today; from Twenty's AI chat when available) | 🔜 / ✅ |

## Where revenue slips away

| # | Pain (short) | Long form | Where it's solved | Status |
|---|---|---|---|---|
| 13 | Renewals discovered too late | Renewals and re-orders are handled in a rush, or lost. | Pillar 1: contract/subscription object; pillar 3: reminder workflow 60 days ahead | ✅ |
| 14 | Teams sell to the same customer without knowing | Cross-selling opportunities fall through the cracks. | Pillar 1: entities and relations; pillar 2: shared account view; pillar 3: signal workflow | ✅ |
| 15 | Pipeline reporting rebuilt by hand every week | From spreadsheets and chasing reps. | Pillar 2: dashboard; pillar 3: weekly AI digest | ✅ |
| 16 | Slow quotes, unapproved discounts | Quotes in Word or Excel, pricing mistakes, days of delay. | Pillar 4: quote engine (configuration + app) | 🛠️ |

## Where management and coaching fall short

| # | Pain (short) | Long form | Where it's solved | Status |
|---|---|---|---|---|
| 17 | Proposal approvals: nobody knows who signs off on what | Management must approve proposals, but the rules (thresholds, who approves, in what order) are fuzzy: deals stall waiting for a yes, or go out unapproved. | Pillar 1: approval status and approver on the opportunity or quote; pillar 3: approval workflow with rules by amount or discount, the request landing in the approver's inbox (**Send to Inbox** step); pillar 4: quote engine | ✅ |
| 18 | Managers coach on gut feel, not facts | Coaching depends on what the rep says in the 1:1, not on what happened with the customer. | Pillar 2: manager dashboard (stage age, last activity, next step); pillar 3: AI coach skill reading emails, meetings and notes | ✅ |
| 19 | Everyone qualifies deals their own way | The qualification method (MEDDIC, BANT, SPICED…) exists on paper but isn't applied the same way by everyone. | Pillar 1: qualification fields on the opportunity; pillar 3: AI coach challenging the gaps; validation rules to require fields at a stage (Organization plan) | ✅ |
| 20 | New reps take months to ramp up | Playbook, objections and best practices stay in the top performers' heads. | Pillar 3: AI coach skill holding the playbook and objection handling; pillar 2: record page guiding the next step | ✅ |
| 21 | 1:1s go to reviewing the pipeline, not coaching | Managers spend the meeting finding out where deals stand instead of helping win them. | Pillar 2: deal-review view and dashboard; pillar 3: weekly AI digest of deals at risk, ready before the 1:1 | ✅ |
| 22 | Discovery calls miss key questions | Budget, decision process, timing: gaps discovered at the proposal stage. | Pillar 3: AI coach scoring a call from its notes or transcript against the method; call-recording apps from the marketplace | ✅ / 🧩 |

## Tools people want to keep

| Tool | How it fits |
|---|---|
| Gmail / Google Calendar, Outlook / Microsoft 365, other IMAP mail | ✅ native sync |
| Claude, ChatGPT, Cursor, other AI assistants | ✅ through the Twenty MCP |
| Slack, Microsoft Teams | 🔜 integrations coming; webhook workaround |
| LinkedIn, WhatsApp | 🔜 see #9 |
| Calling and meeting-recording tools | 🧩 check the marketplace; otherwise API/webhook |
| Spreadsheets, Airtable, Notion | CSV import; API for continuous sync |
| ERP, billing, data warehouse | 🛠️ API/webhooks or a small app |
| Previous CRM (HubSpot, Salesforce, Freshsales, Pipedrive…) | Data migration (CSV import or partner); keep only what's used |
