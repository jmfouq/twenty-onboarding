# Modeling patterns — how to decide

Explain the decision to the user in one plain sentence each time; this is how they learn to model on their own.

## Object, field or select?

| If the thing… | Model it as | Example |
|---|---|---|
| Has its own life, status, several pieces of information, or can be listed on its own | **Custom object** | Contract, Site, Project, Student, Subscription |
| Is one piece of information about something else | **Field** | Contract end date, number of employees |
| Takes one value from a short, stable list | **Select field** | Lead source, Industry, Priority |
| Takes several values from a short list | **Multi-select field** | Products interested in |
| Points to another record | **Relation** | A Contract belongs to a Company |
| Can appear several times for the same record (with its own details) | **Separate object + relation**, not repeated fields | Several Sites per Company, not "Site 1, Site 2, Site 3" |

Rule of thumb: if the user says "a list of…" or "each one has its own…", it is probably an object.

## Pipeline stages

- Use the opportunity **stage** select for the sales journey. Rename and reorder the stages to the user's words; 4–7 stages is usually right.
- Keep stage names as states ("Proposal sent"), not actions ("Send proposal").
- A post-sale or operational process (onboarding, delivery, support) usually gets its own object with its own stage/status select, so the sales pipeline stays clean.

## Relations

- One-to-many is the default (a Company has many Contracts).
- Ask "can one X belong to several Y?" to detect many-to-many; model it with a junction object only if truly needed, and explain it simply.

## Reuse before creating

Standard objects already include, among others: owner, created/updated dates, address, emails, phones, links (website, LinkedIn), amount (currency), close date, point of contact. Reuse them instead of creating duplicates.

## Keep it small

First version: 1–3 custom objects, 3–8 fields each. A model the team actually fills in beats a perfect model nobody uses. Say so to the user.

## Common business shapes (for inspiration, never impose)

- **Services / agencies:** Company → Opportunity → Project (status, start/end dates, budget).
- **Subscriptions / SaaS:** Company → Subscription (plan, MRR, renewal date, status).
- **Multi-site networks (franchises, schools, branches):** Company (network) → Site/Agency → People; opportunities linked to a Site.
- **Training / education:** Person (student) → Enrolment (course, dates, status, amount paid).
- **Real estate / energy projects:** Site or Asset → Contract → Parties (people/companies).
