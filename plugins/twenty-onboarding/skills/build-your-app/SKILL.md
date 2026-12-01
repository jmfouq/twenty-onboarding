---
name: build-your-app
description: >
  This skill should be used when the user wants to "build a Twenty app", "vibe code", "ship an app
  with Claude Code", "build a quote engine", "generate quotes or PDFs from Twenty", "code something
  Twenty can't do by configuration", asks "what's the difference between configuring and coding",
  or is at pillar 4 (your own apps) of the Twenty onboarding. It explains configuration vs code and
  when to code, then builds a first app with Claude Code, with a quote engine as the worked example.
metadata:
  version: "0.6.1"
---

# Pillar 4 — Vibe-code your own business apps

Goal: the user understands what an app adds to configuration, knows when it is worth it, and ships a first app with Claude Code. The worked example is a **quote engine**; use another idea only if the user prefers.

## 1. Configuration vs code — explain it first

Read `references/config-vs-code.md` and explain in plain words, with the user's own examples from pillars 1–3:
- **Configuration** = arranging what Twenty already knows how to do: objects, fields, views, dashboards, record pages, workflows, AI steps, skills. No code, done in minutes by the team or with Claude.
- **An app** = adding something Twenty doesn't do yet: a new widget or button, a calculation with business rules, a generated document, a connection to another system. It is code, but with **vibe coding** the user describes what they want in plain words and Claude Code writes the code; the user judges the result, not the code.
- **When to code:** only when configuration can't do it. Walk through the checklist in the reference with the user's need.

Show how one need usually mixes both: in the quote engine, the products, quotes and approval workflow are configuration; the quote builder and the PDF are the app.

## 2. Describe the quote process — the brief starts here

Use `references/quote-engine.md`. Interview, one or two questions at a time, each with a *why I'm asking*:
1. **Today's process:** who makes quotes, from what, in which tool, how long it takes, what goes wrong.
2. **A real quote:** ask the user to share a typical quote as a PDF (anonymised). Read it and list what's on it: header, customer block, line items, discounts, taxes, totals, terms, signature, numbering.
3. **Catalog and prices:** products or services, price lists, units, currencies, taxes; where they live today.
4. **What a rep can do alone:** pick products, quantities, discounts up to X %, payment terms within a range.
5. **What needs approval, and by whom:** discount above X %, custom terms, below a margin, above an amount; who approves and how fast.
6. **After the quote:** sent by email from Twenty, attached to the deal, signed, turned into an order or invoice; how the deal stage changes.

Play the process back as a short flow (draft → approval if needed → sent → accepted/refused) and wait for a yes.

## 3. Build the configuration part first (with the MCP)

With pillar 1's rules (load `metadata-building`, confirm before creating): objects **Product**, **Quote** (linked to Opportunity and Company; status, total, validity date, approval status) and **Quote line** (product, quantity, unit price, discount, line total); a **Quotes** tab on the Opportunity page (pillar 2); an **approval workflow** (pillar 3): when a quote's discount exceeds the threshold, set it to "Pending approval" and create a task for the approver. Tell the user: "everything so far is configuration; now comes the part that needs code."

## 4. Write the app brief

Fill `references/app-brief-template.md` with the exact object and field names from the workspace, the rules from section 2, and the PDF layout read from the sample. Scope the first version: a "Build quote" widget or button on the Opportunity page, line totals and discount checks, PDF generated from the template and attached to the quote. Show the brief in a code block, offer to save it as a file.

Mention that Twenty's documentation has a "document generator" example app (templates turned into PDFs) that Claude Code can start from.

## 5. Build it with Claude Code (one step at a time)

Prerequisites (from Twenty's documentation): macOS or Linux (Windows through WSL 2); Node.js 24 (24.5+) or 26 and Yarn 4 through Corepack (`corepack enable`); Claude Code installed (check docs.claude.com for the current install command rather than guessing). If neither the user nor a colleague is comfortable with a terminal, suggest a screen-share with their Twenty contact (`../twenty-onboarding/references/help.md`).

In a new empty folder:
1. `npx skills add https://github.com/twentyhq/twenty/tree/agent-skills --skill create-app`
2. `npx skills add https://github.com/twentyhq/twenty/tree/agent-skills --skill develop-app`
3. Start Claude Code (`claude`) and paste the brief. Guided by the Twenty skills, it scaffolds the app, signs the CLI in to the workspace and develops it with live sync.

Claude Code asks before running commands: reading what it proposes and saying yes is part of the learning.

## 6. Ship safely

- Run `twenty app plan` before `twenty app apply` to preview changes.
- Warn clearly: things the app defined and no longer contains are removed on apply, and removing objects or fields deletes their data. The app must not redefine the objects created by configuration in section 3.
- Test on a fake opportunity: build a quote under the threshold (straight to PDF) and one above it (approval task appears).

## 7. Checkpoint

- Verify through the MCP when tools allow (`list_front_components`), congratulate the user.
- Recap in 3 lines what was configuration and what was code, and update `twenty-project-context.md` (apps decisions, built so far).
- Show the progress block, the full list of tips collected, and 2–3 next ideas the user can now build alone.
- Then ask the question the onboarding was built for: "After these sessions, is Twenty the right CRM for you?" If yes, hand off to `migrate-your-data` (pillar 5). If not, ask what is missing, write it in the context document, and offer a call (`../twenty-onboarding/references/help.md`).
