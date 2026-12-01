# Progress check — signals

Use only metadata tools. Twenty tool names may carry a server prefix; use whichever Twenty server is connected. If several are connected, ask which workspace is the user's. If a listed tool does not exist on the workspace, skip that signal and ask instead.

## Before you start — Connected

`list_object_metadata_names` answers → done. No Twenty tool or an authentication error → hand off to `connect-twenty-mcp`.

## Pillar 1 — Data model

- `get_object_metadata` (compact), `get_field_metadata` on company, person, opportunity and custom objects: custom objects, custom fields, adapted pipeline stages.
- `find_connected_accounts`: the user's mailbox connected.
- Sample data: `find_records` with a small limit on opportunities, searching names ending in " [Sample]" (count only, never summarise records).
- **Done** when there is at least 1 custom object or 5+ custom fields, the user confirmed "this reflects my business" (ask once per session), and sample data is in place (or the user declined it, or real data is already there).

## Pillar 2 — User experience (4 blocks + 1 optional)

- Views: `get_views` → at least one custom view, and the user built one by hand (ask).
- Work queue: a Kanban or filtered view on the object the team works from.
- Dashboard: `list_dashboards` → at least one.
- Record page: `list_record_page_layouts` → customised tabs or widgets on Company, Opportunity or Person.
- Optional, roles: `list_roles` → custom role or adjusted Member role, or skipped.
- **Done** when the 4 blocks are done.

## Pillar 3 — Automation and AI (3 blocks)

- Workflow: `list_workflows` / `list_workflow_runs` → at least one active or run, opened by the user in the builder (ask).
- AI coach: `list_skills` (or `list_agents`) → a coaching skill or agent, tried by the user (ask).
- Apps connected: ask whether the user connected another app (MCP from Twenty's AI or from Claude, Slack/Teams webhook) and tried a combined prompt.
- **Done** when the 3 blocks are done.

## Pillar 4 — Your business apps

When the tools exist: `list_front_components`, `list_logic_function_tools`. Otherwise ask.
- **Done** when a first app (for example the quote engine) is installed and tested, or the user decided they don't need one yet.

## Pillar 5 — Migrate your data

- Starts only when the user said Twenty is the right fit (context document, or ask).
- Sample data gone (no " [Sample]" records left), main objects holding real records (counts only), switch date in the context document.
- **Done** when the three are true.

## Pains

Read the Pains section of `twenty-project-context.md`. If empty once pillar 1 is done, hand off to `explore-directions`.

## Output

Show the progress block from the hub skill with one concrete detail per completed block (counts, names), the critical pains, and one concrete next action.
