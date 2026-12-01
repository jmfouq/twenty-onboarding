# Connection map — tools, how they connect, prompts and skills to propose

Last reviewed: 2026-12-01. Check `search_help_center` before stating that something is not available.

| Tool | How it connects to Twenty | Status |
|---|---|---|
| Gmail / Google Calendar | Native sync: Settings → Apps preferences → Accounts → Connect with Google | Available |
| Outlook / Microsoft 365 | Native sync: Connect with Microsoft | Available |
| Other email (IMAP/SMTP), CalDAV calendars | Native: Connect via IMAP/SMTP | Available |
| Slack | Notifications integration coming; workaround: workflow → incoming webhook | Coming |
| Microsoft Teams | Bot available for self-hosted workspaces; cloud coming; workaround: workflow → incoming webhook | Partly available |
| LinkedIn, WhatsApp | Messaging channels for apps in beta | Coming |
| Apps with an MCP server, used from Twenty's AI chat | External MCP servers for the workspace AI were in beta in late 2026 | Check / coming |
| Apps with an MCP server, used from Claude | Connect the app in Claude next to Twenty; Claude combines both | Available |
| Spreadsheets, Airtable, Notion | CSV import; API for continuous sync | Available |
| ERP, billing, data warehouse | API, webhooks, or a small app (pillar 4) | To build |

## Prompts to propose (Claude with Twenty + another connector)

Run read-only first; confirm before writing anything to Twenty.

- **Gmail / Outlook:** "Look at my email threads with <company> this week, summarise where we stand, and propose an update for the deal in Twenty (next step and date)."
- **Google Calendar / Outlook calendar:** "For each of my meetings tomorrow, prepare a one-page brief from Twenty: who, history, open deals, what to ask."
- **Slack / Teams:** "Summarise what my team said about <company> in #sales this week and add it as a note on the company in Twenty."
- **Google Drive / Notion:** "Find the latest proposal we sent to <company> and attach a short summary to the deal in Twenty."
- **Calling or meeting-notes tool:** "Take the notes of my last call with <person>, extract next steps and the qualification points, and update the deal in Twenty."
- **Old CRM (HubSpot, Salesforce, Freshsales…):** "Compare the deals open in <old CRM> with Twenty and list what's missing."

## Skill to propose for Twenty's AI chat (once an app is connected to it)

```
Name: inbox-to-crm
When a rep asks "what's new with <company>?", read the latest emails and meetings with that company,
summarise them in 5 lines, list commitments made by either side, and propose updates to the deal
(stage, next step, date). Never update a record without the rep's explicit yes.
```

Adapt the skill to the app connected (a call-notes app: extract next steps after each call; a document app: summarise the last proposal; a chat app: digest of the week's mentions of the account).
