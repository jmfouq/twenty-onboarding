# App brief template

Fill every section with the user's real workspace names (read through the MCP). Keep it under one screen. For the quote engine, add the business rules (what a rep can do, what needs approval) and the PDF layout read from the sample quote.

```
# Twenty app brief: <app name>

## Goal
<One sentence: what the app does and for whom.>

## Workspace
- Twenty workspace: https://<workspace-address>
- Objects involved (API names → labels):
  - <objectName> → <Label>: fields used: <fieldName (type)>, …
  - …

## What to build
- Type: <front component on the <Object> record page | logic function triggered by <event> | scheduled function | command menu action>
- Behaviour: <step by step, 3–6 bullets>
- What the user sees: <where, what it looks like>

## Business rules
- <what a rep can do alone; what needs approval and by whom>

## Rules for Claude Code
- Build with the official Twenty agent skills (create-app, develop-app) and the twenty-sdk.
- Do NOT redefine or modify existing objects or fields listed above; only read/write their records.
- Run `twenty app plan` and show me the result before any `twenty app apply`.
- Test on sample records only (names ending in " [Sample]", seeded in pillar 1).
- Explain each command in one plain sentence before running it; I am not a developer.

## Done when
- <Observable result in Twenty, e.g. "the widget shows on a Deal page with the right colour">
```
