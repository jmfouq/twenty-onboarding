# Configuration vs code

| | Configuration | An app (code) |
|---|---|---|
| What it is | Arranging what Twenty already does | Adding something new to Twenty |
| Examples | Objects and fields, views, Kanban, dashboards, record page tabs, workflows, AI steps, skills, roles | A new widget or button, business calculations, document/PDF generation, a connection to another system, a custom screen |
| Who | Anyone on the team, by hand or by asking Claude | Claude Code writes it; the user describes and tests |
| Time | Minutes | Hours to days |
| Maintenance | Nearly none | Some: it is software; keep the brief and the code |

## Vibe coding, in one sentence

You describe what you want in plain words, Claude Code writes and runs the code, you look at the result and say what to change. You judge the behaviour, not the code.

## When to code — checklist

Go to code only if at least one is true, **and** configuration has been tried:
1. A **calculation with business rules** that a workflow can't express cleanly (pricing grids, discounts by volume, margins).
2. **Generating a document** (quote, proposal, contract) from a template.
3. A **new interaction on screen**: a widget, a button, a guided form on a record page.
4. A **connection to another system** that needs logic (ERP, billing, data warehouse), beyond a simple webhook.
5. The same logic must be **reused in several places** (button, workflow, AI agent).

Otherwise: configure. Most needs (fields, views, alerts, reminders, AI summaries) are configuration.

## Mixing both

Most good apps sit on top of configuration: the data model, views and approval workflow are configured; only the missing piece is coded. Example, the quote engine: Product / Quote / Quote line objects, a Quotes tab and an approval workflow are configuration; the quote builder widget and the PDF generation are the app.
