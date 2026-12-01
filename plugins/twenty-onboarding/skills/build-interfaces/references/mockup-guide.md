# Mockup guide — Twenty record pages

## Principle: native first

Every block of the mockup should map to a widget Twenty can show natively. In order of preference:

1. **Native widgets** from the layout editor's widget picker:
   - *This record*: a group of fields, a single field, a note, static text.
   - *Related records*: table, Kanban, list or calendar of related records (its deals, its contacts, its contracts), automatically scoped to the current record, with filters, sorts and grouping.
   - Built-in blocks: timeline, emails, calendar, tasks, notes, files.
   - An iFrame of an external page (a dashboard, a document).
2. **Front components already installed** in the workspace that the user likes.
3. **Custom** front component (an app, pillar 4): only when nothing native fits. Label it "Custom".

Known limits to check before promising (they may have been fixed; check `search_help_center`):
- There may be no per-record chart or KPI widget in the widget picker; a chart may aggregate the whole workspace rather than the current record.
- Some related lists (for example tasks) may not scope correctly to the current record.

## Page structure to draw

- Left: a record summary column (key fields and relations).
- Top: a tab bar; each tab title says what it is for ("Overview", "Deals", "Contracts", "Activity").
- In each tab: widgets stacked vertically, most used first.
- Tables with compact rows and a clear column header.

## Look and feel (match Twenty)

- Font Inter around 13 px, spacing on a 4 px grid.
- Greys: #333 text, #666 secondary, #999 tertiary, #EBEBEB borders, #F1F1F1 backgrounds.
- Radius 4 px for tags and buttons, 8 px for cards.
- Tags in the colours of the workspace's select options; accent blue #3E63DD.

## Annotations

On each block, a small pill:
- green **Native · <widget type, filter, sort, grouping>**
- orange **Custom · <what it requires>**

## Typical pages

**Company / account:** summary (owner, segment, ARR or size, status) · Overview tab (open deals table grouped by stage, key contacts list, next meeting) · Activity tab (timeline, emails) · Contracts or Projects tab (related list) · Files.

**Opportunity / deal:** summary (amount, stage, close date, owner, next step) · Qualification tab (fields group for the qualification method) · Stakeholders tab (related people with role) · Activity tab (timeline, emails, tasks) · Documents tab (files, quote).

**Person / contact:** summary (role, company, email, phone, last contact) · Deals they're involved in · Activity (emails, meetings) · Notes.

## Testing and finishing in the browser

The MCP builds the layout; the browser shows whether it works. Use both, in this order:

1. **MCP first.** Make every change you can with the page-layout and view tools, then read it back (`list_record_page_layouts`, `get_views`).
2. **Then open the page in the browser** (built-in browser or Claude in Chrome, whichever this conversation has; load its skill first if one is listed). Ask once: "Can I take control of your browser to test the page on a sample record?" Then:
   - Open the user's workspace and check it is the right one. If a sign-in is needed, let the user sign in themselves: never type a password.
   - Open a sample record (" [Sample]") of the object, at a desktop window size, and go through every tab: data present, related lists scoped to this record only, filters, sorts and grouping as in the mockup, nothing from other records.
   - Screenshot each tab and show it next to the mockup; list the gaps.
3. **Finish in the layout editor what the MCP can't do**, through the browser: **Cmd+K** (Ctrl+K) → **Edit Layout** on the record, then grouping and "hide empty groups" in the widget panel, widget titles (the layout editor can overwrite titles set through the MCP: set them last), widget order and size. Check menu names with `search_help_center` before clicking.
4. **Confirm before saving.** A layout change applies to every record of that object: say so and wait for a yes before clicking save. Never delete a tab or widget the user wants to keep.
5. **Retest after saving**, then hand over to the user for their own adjustment ("you do").

Known MCP traps worth testing in the browser (they may have been fixed):
- Replacing a view's filters through the MCP can remove the hidden filter that scopes a related list to the current record: the list then shows every record. Add it back (the relation field, `IS`, current record).
- Grouping and "hide empty groups" set through the MCP may have no visible effect: set them in the widget panel.
- Widget titles set through the MCP may be overwritten the next time the layout editor saves.

If the browser can't reach the page after two tries, stop, say what was attempted, and guide the user to check it themselves.
