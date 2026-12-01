---
name: migrate-your-data
description: >
  This skill should be used when the user wants to "migrate my data", "import my data into Twenty",
  "move from HubSpot / Salesforce / Pipedrive / Zoho / another CRM", "import a CSV or Excel file",
  "replace the sample data with my real data", "copy one Twenty workspace into another", or is at
  pillar 5 of the Twenty onboarding. It checks the test was conclusive, removes the sample data,
  picks the right import path for the source and volume, and imports real data in a safe order.
metadata:
  version: "0.6.1"
---

# Pillar 5 — Migrate your data

Goal: once the user has decided that Twenty fits their business, their real data replaces the sample data, cleanly, without losing relations, and without bringing the clutter of the old tool.

Explain in plain words first: "Until now we tested on fake data. Now we bring your real companies, contacts and deals. We go object by object, in an order that keeps the links between them (a contact belongs to a company, a deal to a contact), and we check each step before the next one."

## Before anything

1. **Is the test conclusive?** Ask: "After these sessions, is Twenty the right platform for you?" If the user hesitates, list what's missing and go back to the matching pillar, or offer a call (`../twenty-onboarding/references/help.md`). Do not migrate a doubt.
2. Read `twenty-project-context.md` (data model decisions, tools in use) and the workspace structure (`list_object_metadata_names`, `get_field_metadata`). Load the Twenty MCP's `data-manipulation` and `metadata-building` skills with `load_skills`.
3. Ask where the data lives today: a spreadsheet, another CRM (which one), another Twenty workspace, several sources. And roughly how many records per object.

## 1. Remove the sample data

Find the sample records seeded in pillar 1 (names ending in " [Sample]", emails and domains on `example.com`) with `find_records`. Show the count per object, say they will be deleted (soft delete: they go to the deleted records and can be restored for a while) and wait for a clear yes naming what will be removed. Delete in reverse order of dependency: opportunities and custom objects, then people, then companies. Check that no real record was caught by the filter before deleting.

## 2. Clean before you import

Say it: "A migration is a fresh start. Let's not bring the clutter." Help the user decide what to leave behind (contacts with no activity for 2+ years, duplicates, test data, fields nobody uses), following Twenty's own advice (check with `search_help_center`, "Migrating from other CRMs"). Map each source field to a Twenty field in a short table; create any missing field first (pillar 1 rules), because an import creates records, never fields.

## 3. Pick the path

Read `references/migration-resources.md` and pick one path with the user, in plain words:

| Source and volume | Path | Who does it |
|---|---|---|
| Spreadsheet or CRM export, up to 10,000 records per object | **CSV / Excel import in Twenty**: on the object, **⋮ → Import [Object]**, map the columns, check errors, **Confirm** | The user, guided step by step; Claude prepares and checks the files |
| A few hundred records, or a quick top-up | **Claude through the MCP** (`upsert_records`, up to 200 per call) | Claude, after a yes on a sample of 5 records |
| Another CRM, large volume, history to keep | **A migration script** built with Claude Code over Twenty's API, using the per-CRM survey maintained by Twenty's support | Claude Code with the user, or a Twenty implementation partner |
| Another Twenty workspace (cloud ↔ self-host, merge) | **Workspace-to-workspace migration** following `references/twenty-to-twenty-migration-guide.md` | Claude Code, or Twenty's support |

Check every menu name with `search_help_center` before giving it. If the source is a CRM, open the migration survey (link in `references/migration-resources.md`) and tell the user the one trap that matters for their source.

## 4. Import in the right order — we do, then you do

1. Companies first (unique key: domain), then people (unique key: email, linked to the company by its domain URL), then opportunities, then custom objects, then notes and tasks.
2. **We do:** start with a small test file (10–20 rows) for the first object; check the result together in Twenty before the full file.
3. **You do:** the user runs the next import by hand; check counts and a few records through the MCP (`find_records`, small limits).
4. After each object: compare the record count with the source, open 3 records with the user, and fix mapping errors before moving on.

Never read or summarise the user's records beyond what the check needs. Never paste personal data into the context document.

## 5. Finish the switch

- Connect mailboxes and calendars if not done yet (pillar 1, step 5), and invite the team.
- Say what does not migrate by import (workflows, dashboards, settings, email history tied to an old tool) and what is synchronised again by connecting accounts.
- Agree with the user on a switch date and on freezing the old tool, so nobody keeps writing in two places.

## Checkpoint

- Update `twenty-project-context.md`: sources, path chosen, objects imported with counts, what was left behind, switch date.
- Pillar 5 is done when the sample data is gone, the main objects are imported and checked, and the user knows the switch date.
- Show the progress block and congratulate the user: the CRM they tested is now their real CRM.

## Guardrails

- Confirm before every delete and every full import; a test file always comes first.
- Never ask for, store or paste API keys or passwords in the conversation or the context document. For a script, the user creates the API key in Twenty and puts it in the script's environment themselves.
- Before a full import, list the active workflows triggered when a record is created or updated on that object, and offer to deactivate them during the import (Twenty's advice): otherwise thousands of runs, emails or tasks can fire. Reactivate them after, with the user's yes.
- Respect API limits for scripts (requests per minute depend on the plan; up to 200 records per request) and make every step safe to rerun.
- If a migration is large, risky or blocked after two attempts, offer a call with Twenty (`../twenty-onboarding/references/help.md`).
