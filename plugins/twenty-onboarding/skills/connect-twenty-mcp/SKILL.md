---
name: connect-twenty-mcp
description: >
  This skill should be used when the user wants to "connect Claude to Twenty", "set up the Twenty MCP",
  "plug my CRM into Claude", asks why Claude "can't see my Twenty workspace", or is at the very start
  of the Twenty onboarding. It recommends a dedicated Claude project, guides a non-technical user through
  connecting their own Twenty workspace to Claude, and runs a first live test.
metadata:
  version: "0.6.2"
---

# Before you start — Connect Claude to Twenty

Goal: Claude can read and edit the user's Twenty workspace. At the end, the user has seen Claude answer a real question about their own workspace.

Explain the idea in one sentence before starting: "MCP is the cable between Claude and your Twenty workspace: once it's plugged in, I can read your CRM's structure and make changes you approve."

## Set up a dedicated Claude project first

Recommend, before anything else, running the whole onboarding in **one dedicated Claude project**, for example "Twenty CRM — <Company>". Why, in one sentence: "everything you tell me (your business, your pains, your decisions) stays available in every future conversation of the project, so we never start from scratch."

Guide the user to create the project in Claude (if unsure of the exact menu names in the current version of Claude, search support.claude.com for "projects" rather than guessing), then to paste these project instructions:

```
This project is about our Twenty CRM workspace (<workspace address>).
Always use the Twenty connector for this workspace.
Keep the file twenty-project-context.md up to date: read it at the start of each conversation, and update it at the end of each session.
Explain technical words in plain language. Ask before changing anything in Twenty.
```

Then continue the onboarding inside that project. The context document (`../twenty-onboarding/references/project-context-template.md`) is created at the end of this first session and grows with each one. If the user prefers not to use a project, continue anyway and give them the context document at the end of each session to keep.

## 0. Check whether it is already connected

If a Twenty tool is available, call `list_object_metadata_names`. If it answers, skip to **4. First live test**. If several Twenty workspaces are connected, ask which one is theirs.

## 1. Find the workspace address

If the user has no Twenty workspace yet, guide them to create one first: go to **app.twenty.com**, sign up with Google, Microsoft or email; Twenty creates the workspace, they can skip connecting their mailbox for now (pillar 1 covers it), then pick a trial (30 days with a card, 7 days without). Check these steps with `search_help_center` ("Signup") if anything looks different.

Ask for the address they use to open Twenty in their browser (for example `acme.twenty.com`, or their own domain if self-hosted). Explain why: the connection address is built from it.

The MCP address is `https://<workspace-address>/mcp`.

## 2. Get the connection settings from Twenty

Guide the user, one instruction per message, and wait for "done":

1. In Twenty, open **Settings → AI → MCP**.
2. Choose **OAuth** (recommended: no secret to copy, you just log in). The page shows a ready-made configuration that already contains the workspace address.

Never ask the user to paste an API key, token or password into the chat. If they want to use an API key, tell them to keep it out of the conversation and paste it only into the configuration screen.

## 3. Add Twenty to Claude

- **Claude app (web or desktop):** **Customize → Connectors**, then **+ / Add → Add custom connector**; name it "Twenty", paste the MCP address from point 1, click **Add**, then **Connect** and sign in to Twenty in the window that opens. Menu names change: if what the user sees differs, search support.claude.com for "custom connector" rather than guessing.
- **Claude Code (terminal):** run `claude mcp add --transport http twenty https://<workspace-address>/mcp`, then start Claude Code and follow the sign-in prompt.

After adding it, the user usually needs to start a new conversation (or refresh) for the Twenty tools to appear. Tell them to come back with "Resume my Twenty onboarding".

### Self-hosted workspaces

Connectors added in the Claude app run from Anthropic's cloud, so a workspace only reachable on a private network or VPN will not answer. Explain this plainly and offer two routes: use Claude Code on a computer that can reach the workspace, or ask their IT team / Twenty contact for help. Do not attempt network workarounds yourself.

## 4. First live test

Once connected, run three quick reads and show the results in plain words:

1. `list_object_metadata_names` → "Your workspace has these kinds of records: …"
2. `get_field_metadata` on the object they care most about (often companies or opportunities) → "A Company has these fields: …"
3. Ask the user to choose one question about their workspace's structure (for example "what stages does my pipeline have?") and answer it.

Then let them try it: "Ask me something about your workspace in your own words." Answer it.

## 5. Checkpoint

- Create the first version of `twenty-project-context.md` (workspace address, what you saw in the workspace) and save it to the project, or give it to the user to add.
- Show the progress block (connected ✅).
- Give one tip for talking to Claude (for example "Ask Claude to check things for you: it can read your workspace").
- Propose pillar 1 (`design-data-model`), the foundation, and start it if the user agrees.

## Troubleshooting

| Symptom | Likely cause | What to do |
|---|---|---|
| No Twenty tools after adding the connector | Conversation started before the connection | Start a new conversation |
| Sign-in window loops or fails | Wrong workspace address or browser blocking pop-ups | Re-check the address from the browser bar; allow pop-ups |
| "Forbidden" / permission errors on writes | The connector is signed in with another Twenty account than the workspace creator's | Disconnect and reconnect the connector, signing in with the account that created the workspace |
| Self-hosted workspace not reachable | Private network | See "Self-hosted workspaces" above |

After two failed attempts on the same symptom, offer human help (see the hub skill's help reference: `../twenty-onboarding/references/help.md`, or tell the user to contact their Twenty account executive).
