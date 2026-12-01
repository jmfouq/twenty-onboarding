# Twenty Onboarding for Claude

A Claude plugin that guides you, hands-on, through building a CRM that fits your business in Twenty. In a few hours, on realistic sample data shaped like your business, you find out whether Twenty is the right platform for you. Then Claude helps you migrate your real data.

The journey:

| Step | What you get |
|---|---|
| Connect | Claude and Twenty connected in 5 minutes |
| 1 | A data model that fits your customer engagement, filled with realistic sample data |
| 2 | A user experience that fits your users: views, Kanban, dashboard, record pages |
| 3 | Custom automations and AI for your sales machine |
| 4 | Your own business apps, vibe-coded with Claude Code |
| 5 | Your data migrated, once you've decided |

## Install

Video walkthrough: https://www.loom.com/share/4921f481f4a64c2b94aa4f4691d11e88

You need a paid Claude plan (Pro, Max, Team or Enterprise). Plugins work in Claude on the web and in the desktop app.

0. Create your Twenty workspace at https://app.twenty.com and connect it to Claude (Customize → Connectors → Add custom connector, address `https://<your-workspace>/mcp`).
1. In Claude, open **Customize → Plugins** and click **Add**.
2. Choose **Add marketplace**, then **Add from a repository**, and enter `jmfouq/twenty-onboarding`.
3. Add the **twenty-onboarding** plugin from that marketplace.
4. In a dedicated Claude project, start a new conversation and type **Start my Twenty onboarding**.

The companion page with your progress, the prompts to copy and help: https://claude.ai/artifact/Ga2xDnHJJJ9B2cGHhZw4PS

## Contents

- `.claude-plugin/marketplace.json`: the marketplace that lists the plugin
- `plugins/twenty-onboarding/`: the plugin (8 skills)
