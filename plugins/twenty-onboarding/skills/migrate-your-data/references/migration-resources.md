# Migration resources

## Maintained by Twenty's support

- **Nine CRMs into Twenty — migration survey** (maintained by Bob, Twenty support): https://claude.ai/artifact/TwhBurVuvx2KAAUHDfWWsm
  For each source CRM (HubSpot, Pipedrive, Attio, Zoho CRM, Dynamics 365, Close, Folk, Copper, Freshsales; Salesforce in a companion map): how to read its schema, whether it has a bulk export, its rate limits, how its objects map to Twenty, the trap that costs a day, and a machine-readable JSON schema per source with a `twentyTarget` for each object.
  Use it to tell the user the one trap that matters for their source, and give the JSON schema to Claude Code when building a migration script. Check it is still current before relying on a figure: rate limits change.
- **Workspace-to-workspace migration guide**: `twenty-to-twenty-migration-guide.md` in this folder. For copying one Twenty workspace into another over the public API (cloud ↔ self-host, merging workspaces): order of operations, id strategy, resumability, pitfalls.

## Twenty documentation (check with `search_help_center` before quoting)

- Data migration overview: CSV import up to 10,000 records per file (CSV, XLSX or XLS, one object per file); API import for larger volumes. https://docs.twenty.com/user-guide/data-migration/overview
- Prepare your CSV files: https://docs.twenty.com/user-guide/data-migration/how-tos/prepare-your-csv-files
- Import relations (link people to companies by domain URL): https://docs.twenty.com/user-guide/data-migration/capabilities/import-relations
- Migrating from other CRMs (what to keep, what to leave behind): https://docs.twenty.com/user-guide/data-migration/how-tos/migrating-from-other-crms
- Import via API: https://docs.twenty.com/user-guide/data-migration/how-tos/import-data-via-api
- Export FAQ (what can't be migrated: workflows, dashboards, settings; message and calendar data re-sync once accounts are connected): https://docs.twenty.com/user-guide/data-migration/how-tos/export-faq

## Things that come up every time (from the survey)

- Objects other CRMs have and a standard Twenty workspace usually doesn't: Lead, Case or Ticket, Product and Line item, Quote, Order or Invoice, Campaign. Create the ones the user needs as custom objects in pillar 1 before importing.
- Computed fields (formulas, roll-ups, "smart" fields) import as frozen values: say so, and rebuild the logic with a workflow if it matters.
- Activity history (calls, emails, meetings logged in the old tool) is the awkward part: decide with the user whether it becomes notes or a custom Activity object.
- Pipedrive and Attio are the simplest sources; Zoho and Dynamics 365 are heavy. Close stores companies as "Leads": map them to companies, not to a Lead object.
