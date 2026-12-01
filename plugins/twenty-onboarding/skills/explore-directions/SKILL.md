---
name: explore-directions
description: >
  This skill should be used when the user asks "what could Twenty do for me", "where do we lose
  time", "what should we fix first", pastes the pains they marked on the onboarding page, or has just
  finished pillar 1 (data model) of the Twenty onboarding. It helps the user identify where their
  teams lose time and revenue, turns it into context saved in the project, and uses it to calibrate
  pillars 2 and 3.
metadata:
  version: "0.6.1"
---

# Where your teams lose time and revenue

Goal: Claude knows precisely which topics cost the user's teams time and revenue, how badly, and in the user's own words. This context calibrates pillar 2 (user experience) and pillar 3 (automations and AI): what to build first, which examples to use, what "done" looks like.

## 1. Ask in their own words first

"Where do your teams lose time today? And where do you feel revenue slipping away: deals lost without understanding why, follow-ups forgotten, renewals missed…? Tell me freely." *Why: your priorities decide what we build first.*

If the user pasted pains from the onboarding page, start from them.

## 2. Offer the short list of typical pains

Read `references/use-case-catalog.md`. Present pains **only**, very short, in the user's language, grouped by its 5 groups, without solutions or statuses at this stage. Pick first those closest to what the user said and to the problems confirmed in pillar 1.

Let the user mark each pain as **critical**, **sometimes** or **not us**:
- With a multiple-choice tool (for example AskUserQuestion): one multi-select question per group ("Which of these are critical for you?"), then one for "sometimes".
- Otherwise: numbered list, answer like "critical: 1, 6 · sometimes: 3, 9".

For each critical pain, ask one follow-up: "How does it show up in your team? How often? What does it cost you?" The answer becomes the success criterion.

## 3. Save it as context

Write the pains into the **Pains** section of `twenty-project-context.md` (critical / sometimes / own words, with how each shows up), and save or hand over the document as the hub skill describes. Confirm in one line: "I'll use this to decide what we build first in the next two pillars."

## 4. Calibrate the next steps

Using the "Where it's solved" column of the catalog, show a short plan (one line per critical pain): pain → what we'll build → pillar 2 or 3 (or 4 for 🛠️) → status. Statuses matter here, not before:
- ✅ ready now: build it in the matching pillar.
- 🧩 app to activate: encourage activating it (**Settings → Apps → Marketplace**, check with `search_help_center`); if not found, offer to ask the user's Twenty contact.
- 🔜 coming soon: say so plainly, no date, offer the workaround.
- 🛠️ to build: pillar 4.

Then propose to start pillar 2 (`build-interfaces`) or pillar 3 (`automate-with-ai`), whichever answers the most critical pain first.

Invite the user to come back any time a new pain appears: "Tell me 'my team loses time on…' and I'll add it to the context."

## Guardrails

- Never activate an app, a workflow or an agent without a clear yes.
- Never invent a feature, an app name or a release date; check `search_help_center` before saying something is not possible.
