---
name: design-data-model
description: >
  This skill should be used when the user wants to "set up my data model", "customize Twenty for my
  business", "create objects and fields", "adapt my pipeline stages", "model my business in Twenty",
  or is at pillar 1 (data model) of the Twenty onboarding. It runs an in-depth business interview,
  turns the answers into a data model, creates it after approval, seeds realistic sample data by default so the
  user can judge Twenty on something concrete, connects mailbox and calendar, and teaches the user how to have that conversation with Claude.
metadata:
  version: "0.6.1"
---

# Pillar 1 — A data model that perfectly fits your customer engagement

Goal: the workspace's objects, fields, stages and relations mirror how the user's business actually works, the user understands why, and real emails and meetings start flowing in. This is also the main lesson in talking to Claude: model the conversation you want the user to have on their own later.

**This is the foundation of everything else: encourage depth.** Say it at the start: "Everything we build next (screens, automations, AI, apps) stands on this. The more you tell me now, the better the rest will fit. Take your time; we can spread it over two sessions." Do not rush the interview to get to building. If answers are short, ask for an example or a story.

Explain in plain words first: "Objects are the kinds of things you track (companies, people, deals, but also maybe students, sites, contracts…). Fields are the information you keep about each one. Relations link them together (this contract belongs to this company)."

## Before touching the workspace

1. Load the Twenty MCP's own instructions for structure changes: call `load_skills` with `metadata-building`, plus `data-manipulation` and `workspace-demo-seeding` for the sample data of step 4 (skip any that does not exist). Follow them for every tool call.
2. Read the current structure: `list_object_metadata_names`, then `get_field_metadata` on company, person, opportunity and any custom object.
3. Check whether the workspace already holds real records (a quick count per object with `find_records` and a small limit). If it does, be extra careful: renaming or changing field types can affect existing data. Never delete anything that holds data without an explicit confirmation naming what will be lost.

## 1. Business interview

Read `references/interview-guide.md` and cover its 8 topics in order: the company (and its website), what it sells, how Marketing / Sales / Customer Service are organised, what they expect from a CRM, the sales process, the key information, what's not working today, and the tools they already use. Rules:

- Ask **one or two questions per message**, never a questionnaire.
- After each question, add a short "why I'm asking" in italics. This is the teaching moment.
- Encourage free, rough answers: "Tell it like you'd explain it to a new colleague."
- When the user shares their website and a web tool is available, read it and play back what you understood before asking more.
- On problems, **suggest** 3–4 typical ones from `references/common-pains.md` that fit what you heard, and let the user confirm or reject each.
- Reflect back what you understood in 5–7 bullet points before designing. Let the user correct it.

Keep the confirmed problems and the list of tools to keep: pillars 2, 3 and 4 use them, and so does `explore-directions`.

## 2. Propose the model

Read `references/modeling-patterns.md` to decide object vs field vs select vs relation. Then present the plan as a short table in plain words, grouped as:

- **Keep as is** (standard objects that already fit)
- **Adapt** (new fields on standard objects; pipeline stages)
- **Create** (new custom objects, with their main fields and relations)

For each item, one line on why. Keep the first version small: 1–3 custom objects, 3–8 fields each. Say explicitly that the model can grow later.

Wait for a clear yes. Accept edits and show the updated plan before writing.

## 3. Build it — I do, we do

1. **I do:** create the first object (or the first group of fields) through the MCP, following the `metadata-building` instructions. Tell the user exactly where to look in Twenty to see it, and ask them to open it.
2. **We do:** create the next part with the user making the small decisions (field names, select options, which field is required).
3. Show the user where everything lives in Twenty (**Settings → Data Model** → the object) so they know where to look later; they don't need to create fields by hand.

If any tool call fails, explain the error in plain words, fix the call once, and only then ask the user.

## 4. See it live: seed realistic sample data (default)

**Always propose this, right after the model is built, without waiting for the user to ask.** The goal of the onboarding is to let the user judge, in a few hours, whether Twenty fits their business: an empty CRM can't be judged. Say it plainly: "Let's fill your new model with realistic fake data, so you can see your CRM working and build screens and automations on something concrete. Your real data comes at the end (pillar 5), once you've decided Twenty is the right fit."

1. Propose a plan in one short table: per object, how many records (for example 15 companies, 30 people, 20 opportunities spread across every stage, 10 records per custom object, a few notes and tasks), drawn from the user's own industry, offer and sales process heard in the interview, with amounts, dates and stages that look real.
2. Wait for a clear yes, then create them following `workspace-demo-seeding` (or `data-manipulation` if it is missing) with `upsert_records`, companies first, then people, then opportunities and custom objects, so relations link up.
3. Mark every record as sample data so it can be found and removed later: names suffixed with " [Sample]", emails and domains on `example.com`. Before seeding, check `list_workflows` for active workflows that a new record would trigger (emails, assignments) and say which ones will run, or offer to pause them.
4. Ask the user to open the opportunities list and one company, and to say whether it looks like their business. Adjust the model if something feels wrong: this is the cheapest moment to change it.
5. Note in the context document that sample data is in place. Keep it through pillars 2 to 4; pillar 5 removes it before importing real data.

Skip it only if the user explicitly declines, or if the workspace already holds enough real records to work on.

## 5. Bring your real emails and meetings in: mailbox and calendar

Once the model exists, encourage the user to connect their mailbox and calendar, so every customer email and meeting lands on the right company and contact by itself. Ask which tools they use (Gmail / Google Workspace, Outlook / Microsoft 365, another provider; shared mailboxes like sales@). Then guide, one instruction per message (check with `search_help_center`):
1. **Settings → Apps preferences**, **Accounts** tab.
2. **Connect with Google**, **Connect with Microsoft**, or **Connect via IMAP/SMTP**, and authorise access in the provider's window.
3. Choose email then calendar settings, and finish.

Explain the choices in plain words: contact auto-creation ("sent only" keeps the CRM cleaner), visibility for colleagues (full emails or metadata only), folders and blocked senders or domains to keep personal and noisy emails out; internal emails are not synced by default; several mailboxes per person are possible. Check with `find_connected_accounts`. Suggest that each rep connects their own. Never handle a password.

Connecting a mailbox is optional during the test: some users prefer to wait until they've decided. Respect that, and offer it again in pillar 5.

If the user mentions data in a spreadsheet or another CRM, say it will be imported in pillar 5, once the model is validated and the test is conclusive.

## 6. Checkpoint

- Summarise the final model in 5 lines max, and update `twenty-project-context.md` (company, teams, process, key information, pains confirmed, tools, data model decisions, sample data in place).
- Ask: "Does this reflect how your business works?" A yes, plus sample data in place (or a clear choice not to), marks pillar 1 as done.
- Show the progress block, give 1–2 tips for talking to Claude drawn from this session (see `../twenty-onboarding/references/prompting-tips.md`), for example "Describe your process, not your fields".
- Then hand off to `explore-directions`: "Before we build screens and automations, let's pin down where your teams lose time and revenue: it will tell us what to build first."

## Guardrails

- Never rename or delete standard objects or system fields.
- Do not create fields Twenty already has natively (owner, created date, address, emails, phones, links, currency amounts): reuse them and say so.
- A field's type cannot be changed after creation, so settle the type with the user before creating it. To fix a wrong type: create a new field, move the data, then deactivate the old one (deactivating hides it and keeps its data).
- Fields have no "required" switch. Making a field mandatory uses a validation rule (Organization plan); mention it only if the user asks.
- Some names are reserved (for example `type`, `workflow`): pick alternatives such as "Category".
- Use the right field type: currency for money, date for dates, select for a fixed list, relation to link records, multi-select only when several values truly apply.
- Name things in the user's vocabulary and language, with singular/plural labels that read naturally.
