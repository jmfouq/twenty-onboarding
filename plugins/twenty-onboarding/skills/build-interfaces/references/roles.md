# Roles and permissions (optional block of pillar 2)

Explain first: "A role is a set of rights given to a group of people: which records they can see, edit or delete, which fields stay hidden, and who can change the workspace settings. Each person has exactly one role."

## What the plan allows (check `search_help_center`: plans evolve)

- **Pro (Cloud):** built-in **Admin** and **Member** roles; the Member role's permissions can be edited, Admin's are fixed. AI agents can have custom roles on any plan.
- **Organization (Cloud):** custom roles for members, field permissions, row-level permissions (e.g. "each rep sees only their accounts"), SSO, audit logs.
- **Pro (Early)** keeps custom roles; **self-hosted** has custom roles on every plan (row-level and SSO need the Organization license).

Ask the user to check their plan in **Settings → Billing**.

## If on Pro

"To really understand roles and permissions, the Organization plan is the one to try: it's where you create roles per team, hide sensitive fields and restrict records to their owner." Show what Pro already allows (adjust the Member role). The switch is **Settings → Billing → Plans → Upgrade to Organization**: the user decides; suggest asking their Twenty contact about testing conditions. Offer to design the roles now so they're ready.

## Design (short interview)

- "Which groups use the CRM? (reps, managers, customer service, marketing, partners…)"
- "What must some people not see or change? (amounts, margins, personal data, other teams' accounts)"
- "Who may change the workspace itself (fields, views, workflows)?"

Present a table: role · who · can see · can edit · hidden fields · settings access. Wait for a yes.

## Build

Load the Twenty MCP `roles` skill, then `create_role`, `upsert_object_permissions` (and `upsert_row_level_permission_rules` on Organization). If refused for plan reasons, explain plainly. **You do:** the user opens **Settings → Members → Roles**, checks the role's **Permissions** tab and assigns it to one member; check with `list_roles`.

## Guardrails

Never change billing or someone's role without a clear yes. Always keep at least one Admin. Never lock the user out: check their own role first. Deleting a role moves its members to the default role: say so.
