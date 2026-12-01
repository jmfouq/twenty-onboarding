---
name: build-interfaces
description: >
  This skill should be used when the user wants to "set up my views", "create a pipeline board",
  "make a kanban", "build a dashboard", "customize the company page", "redesign the opportunity or
  contact page", "mock up a record page", "organize the sidebar", "set up roles and permissions",
  or is at pillar 2 (interfaces) of the Twenty onboarding. It puts the right information in front
  of the right person at the right moment of the customer cycle: work queues, views, dashboard, record
  pages designed on a mockup then configured, and optionally roles.
metadata:
  version: "0.6.2"
---

# Pillar 2 — A user experience that perfectly fits your users

Goal: each person who opens Twenty sees what they need for their job and for where the customer stands (prospect, deal in progress, customer to onboard, renewal). Four blocks, in any order, plus one optional: **views**, **work queues**, **dashboard**, **record pages**, and *optionally* **roles and permissions**. Start with the blocks that answer the user's critical pains (context document).

Explain in plain words first: "A view is a saved way of looking at a list. A Kanban board shows records as cards moving through stages. A dashboard turns your data into live charts. A record page is what you see when you open a company, a deal or a contact. Roles decide who sees what."

## Before touching the workspace

1. Load the Twenty MCP's instructions: `load_skills` with `view-building` and `dashboard-building` (check `list_skills` for others relevant to layouts or roles). Follow them for every tool call.
2. Read what exists: `get_views`, `list_navigation_menu_items`, `list_dashboards`, `list_record_page_layouts`.
3. Before naming a menu or button, check it with `search_help_center` when available.

## 0. Map who needs what, when

Short interview (each question with a *why I'm asking*), reusing pillar 1 (teams, process, problems) and the user's directions:
- "Who uses the CRM, and what does each person need first thing in the morning?" *Why: each answer becomes a view.*
- "At each moment of the customer cycle (new lead, deal in progress, signed, onboarding, renewal), what must the person in charge see?" *Why: this tells us which views and which record page tabs matter.*
- "What numbers does a manager check every week?" *Why: these become the dashboard.*

Turn this into a short plan: 2–4 views, the main work queue, a dashboard of 3–4 widgets, one record page to redesign. Tie each item to a confirmed problem. Wait for a clear yes. Patterns: `references/ui-patterns.md`.

## Block A — Work queues (I do)

Build the 1–2 queues the team works from every day, taken from the process the user described: a deal pipeline, prospects to work, leads to process, an account's relationship map, business signals to act on… A Kanban grouped by stage when the work moves through stages, otherwise a filtered list. Show 3–4 fields per card or column. Ask the user to open it (view name at the top left) and act on one record.

## Block B — Views (we do, then you do)

Create one view together (the user picks filters and columns). Then the user builds one by hand, one instruction per message: open the object → click the view name → **+ Add view** → name, **View type**, **Create** → add a filter, a sort, choose fields (**Options → Fields**) → **Update view**. Check with `get_views` and say what you see. Then propose sidebar favourites or folders (ask before changing the shared menu).

## Block C — Dashboard (I do, you adjust)

Build one dashboard of 3–4 widgets following `dashboard-building`, titled by purpose ("Sales pipeline — weekly"). Ask the user to open it and change one widget by hand; check with `get_dashboard`. Mention: dashboards are visible to everyone in the workspace; filters are set per widget.

## Block D — Record page: mockup, then configuration

1. Pick one page: Company (account), Opportunity (deal) or Person (contact). Ask: "When a rep opens this page, what are the first three things they need? What do they do next from it? What does a manager look for?"
2. Read the object and related fields (`get_field_metadata`), current layout (`list_record_page_layouts`), and `list_front_components` if available. For every block wanted, find the field behind it; if missing, offer to create it (pillar 1 rules).
3. **Draw a mockup** with the visual tool available in this conversation (artifact or design canvas if offered, inline visual otherwise, text wireframe as last resort), following `references/mockup-guide.md`. Label each block **Native** or **Custom**. Iterate until the user says "approved". Do not build before approval.
4. **Configure: MCP first, then the browser.** Try every change through the page-layout tools first (`add_page_layout_tab`, `add_page_layout_widget`, `update_page_layout_widget`). For related-record widgets, keep the hidden filter that scopes the list to the current record. Use the sample records seeded in pillar 1 (names ending in " [Sample]"); if there are none, offer to seed them first (pillar 1, step 4), watching for workflows they may trigger.
   Then **don't hesitate to take control of the browser** when a browser tool is available in this conversation (the built-in browser or Claude in Chrome): to test the custom layout on a sample record, to apply what the MCP can't set (grouping, "hide empty groups", widget titles the layout editor overwrites), and to compare the result with the approved mockup. Follow `references/mockup-guide.md`, section "Testing and finishing in the browser". If no browser tool is available, guide the user screen by screen instead and ask for a screenshot.
5. **You do:** the user adjusts one widget by hand: open a record, **Cmd+K** (Ctrl+K) → **Edit Layout** (or **Settings → Data Model** → object → **Layout** → **Customize**), move, resize or change fields, save. Grouping and "hide empty groups" are set this way. Check with `list_record_page_layouts`. Say before saving that layout changes apply to every record of that object.

Custom blocks need an app: point to pillar 4, never present them as native.

## Optional block E — Roles and permissions

Natural follow-up to "the right information to the right person". Read `references/roles.md`. Key message: on the **Pro** plan, members have the built-in **Admin** and **Member** roles (Member can be adjusted); custom roles, field and record restrictions and SSO come with the **Organization** plan. If the user is on Pro, encourage them to try Organization to really understand roles (**Settings → Billing → Plans → Upgrade to Organization**): it is their decision, never do it for them.

## Checkpoint

- List what exists (views, Kanban, dashboard, record page, roles) in 5 lines max, with what was built by hand.
- The 4 blocks done mark pillar 2 as done. Update `twenty-project-context.md` (user experience decisions, built so far).
- Show the progress block, give 1–2 tips (for example "Describe what the rep does from the page, not where the boxes go").
- Propose pillar 3 (`automate-with-ai`).

## Guardrails

- Never delete or rename a view, dashboard, tab or widget someone else created without asking. Prefer creating new ones.
- Keep default "All …" views intact. Name views by purpose, not by filter.
