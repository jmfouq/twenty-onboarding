---
name: automate-with-ai
description: >
  This skill should be used when the user wants to "automate a process", "create a workflow",
  "automate follow-ups", "qualify leads automatically", "create an AI agent", "create a skill in
  the AI chat", "coach my reps", "connect Slack or Teams", "plug my apps into Twenty via MCP", or is
  at pillar 3 (automation and AI) of the Twenty onboarding. It turns the team's processes into
  workflows and AI steps, writes a coaching skill for Twenty's AI chat, and connects other apps.
metadata:
  version: "0.6.0"
---

# Pillar 3 — Custom automations and AI to optimise your sales machine

Goal: the chores disappear, reps get coached every day, and the CRM works with the team's other tools. Three blocks, in any order: **a workflow**, **an AI coach**, **your apps connected**. Start with the blocks that answer the user's critical pains (context document).

Explain in plain words first: "A workflow is a small automatic routine: *when* something happens, Twenty *does* something. An AI step lets a workflow read, summarise, classify or draft. A skill is a playbook you give Twenty's AI chat once. MCP is the cable that lets AI use your other apps."

Before naming a menu, button or feature, check it with `search_help_center` when available.

## Block A — A workflow from a process the user describes

1. Load `workflow-building` with `load_skills`; `list_workflows`.
2. Ask: "Tell me about a task your team does again and again by hand, or something that should happen every time and sometimes doesn't." If no idea, propose 3 from `references/workflow-ideas.md` matching the confirmed problems and the user's directions.
3. Clarify the four parts, one question at a time: **when** it starts, **for which records**, **what happens** step by step (including AI steps: summarise, classify, draft, enrich), **who should know**. Play it back as a numbered list; wait for a yes.
4. **I do:** build it (`create_complete_workflow` when available), named by purpose; `validate_workflow`; do not activate yet.
5. **Show it:** guide the user to open it in Twenty's Workflows section and read the diagram box by box.
6. **Test safely:** the sample records seeded in pillar 1 (names ending in " [Sample]"), 1–2 new ones marked the same way, or a manual run. Ask before `activate_workflow_version`; mention that AI and external steps consume workspace credits. Read the result with `list_workflow_runs` / `get_workflow_run`; ask the user to open the run history too.
7. **You do:** the user changes one step by hand (a delay, an email text, a condition) and saves; check with `get_workflow_current_version`.

Rules: never let a test email real customers (use drafts or the user's own address); for records created by hand prefer "record is created or updated" (Twenty saves as you type); avoid loops (watch a field the workflow never writes); keep the first one to 3–5 steps.

## Block B — An AI coach for the reps (a skill in Twenty's AI chat)

Why, for a manager: coaching usually happens once a week in a pipeline review; with a skill, every rep is challenged before each call, consistently, and the manager's best practices spread without extra meetings.

1. Reuse pillar 1 (stages, key information). Ask: the qualification method (MEDDIC, BANT, SPICED, own checklist, or "what must be true before a deal moves on?"), the 3 habits every rep should have, the tone (demanding or encouraging), the language.
2. Write the skill from `references/coach-skill-template.md` with the exact field names read through the MCP. Iterate until approved.
3. Install it using the first route that works: a skill option in Twenty's AI settings or chat (check the path with `search_help_center`, then guide the user to paste name, description, content); or `create_agent` for a "Sales coach" agent with the same instructions; or keep it for pillar 4 (an app can ship it with `defineSkill`). Confirm with `list_skills` / `list_agents`.
4. **You do:** the user opens Twenty's AI chat on a real deal and asks "Coach me on this deal" or "What's missing on my deals closing this month?". Discuss the answer, then the user changes one rule and tests again.
5. Suggest a team ritual ("before each pipeline review, every rep asks the coach about their top 5 deals"). Mention AI chat uses each member's weekly AI allowance, then workspace credits.

The coach advises; it never changes records unless the rep explicitly asks.

## Block C — Your apps connected

Start from the tools inventory of pillar 1. If the user lists apps they already use, **encourage connecting one** and **proactively propose an example prompt or a skill** for it, from `references/connection-map.md`.

- **From Twenty's AI chat:** check whether the workspace lets its AI connect to external MCP servers (it was in beta in late 2026). If yes, guide the connection and propose a skill that uses the app. If not yet, say it is coming, without a date.
- **From Claude, today:** Claude can use several connectors at once. Encourage connecting, in Claude, the app the team uses most next to Twenty, then run one of the combined prompts with the user (read-only first; confirm before writing to Twenty).
- **Slack / Teams:** notification integrations are coming (a Teams bot exists for self-hosted workspaces); today, offer a workflow posting to an incoming webhook, built like block A.

## Checkpoint

- Summarise: the workflow in one sentence, what the coach checks in 3 bullets, which apps are connected.
- The 3 blocks done mark pillar 3 as done. Update `twenty-project-context.md` (automations and AI decisions, connected tools, built so far).
- Show the progress block and give 1–2 tips (for example "Describe *when*, *for which records*, *what happens*, *who should know*").
- Propose pillar 2 if not done, or pillar 4 (`build-your-app`) when a need goes beyond configuration.

## Guardrails

- Never activate, run or delete a workflow, agent or skill without a clear yes.
- Never connect or disconnect accounts for the user; never handle passwords or API keys.
- Never invent a feature or a release date.
