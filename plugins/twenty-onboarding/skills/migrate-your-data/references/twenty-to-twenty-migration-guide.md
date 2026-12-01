# Building a Twenty workspace migration tool

This guide is for people who want to write their own tool (a script, a CLI, a Twenty app) that copies one Twenty workspace into another over the public API. It walks through the design decisions, the order of operations, the exact API calls, and the traps that aren't obvious until you hit them.

---

## Contents

1. [Scope and constraints](#1-scope-and-constraints)
2. [Architecture](#2-architecture)
3. [The API surface you'll use](#3-the-api-surface-youll-use)
4. [Id strategy: the decision everything else depends on](#4-id-strategy-the-decision-everything-else-depends-on)
5. [Order of operations](#5-order-of-operations)
6. [Step 1: preflight checks](#6-step-1-preflight-checks)
7. [Step 2: schema sync](#7-step-2-schema-sync)
8. [Step 3: records](#8-step-3-records)
9. [Step 4: files](#9-step-4-files)
10. [Step 5: views](#10-step-5-views)
11. [Step 6: dashboards and page layouts](#11-step-6-dashboards-and-page-layouts)
12. [Step 7: navigation, skills, webhooks, roles](#12-step-7-navigation-skills-webhooks-roles)
13. [Step 8: email campaign data](#13-step-8-email-campaign-data)
14. [Step 9: attachments](#14-step-9-attachments)
15. [Resumability](#15-resumability)
16. [Rate limits and retries](#16-rate-limits-and-retries)
17. [Running as a Twenty app vs a script](#17-running-as-a-twenty-app-vs-a-script)
18. [Testing](#18-testing)
19. [Pitfall reference](#19-pitfall-reference)
20. [Implementation checklist](#20-implementation-checklist)

---

## 1. Scope and constraints

Before writing code, accept these constraints. They come from the platform, not from any design choice, and they shape everything else.

- **You only have the public API.** No database access, no server-side hooks. Every write goes through the same validation and permission checks as a user would.
- **Ids of metadata are generated per workspace.** Object ids, field ids, view ids, page layout ids and role ids differ between workspaces even for "the same" thing. Only `universalIdentifier` on standard objects and fields is stable.
- **Record ids can be chosen by the caller.** `id` is a normal UUID field on every object and the create mutations accept it. This is the most useful fact in this guide; see [section 4](#4-id-strategy-the-decision-everything-else-depends-on).
- **Files are stored per workspace.** A `fileId` from the source means nothing in the target. Bytes have to be downloaded and uploaded again.
- **Some things can't be written with an API key.** Workflow versions, blocklists, personal navigation items, message/calendar sync data, connected accounts, timeline activity and campaign delivery records are either system-only, user-only or tied to OAuth credentials. Decide early that these are out of scope and tell users.
- **Workspace members can't be created through the API.** They must be invited beforehand. You map them by email.
- **Installed apps own their objects and fields.** You can't recreate an app's objects by hand in a meaningful way; the app must be installed in the target at the same version.

---

## 2. Architecture

A migration tool is a pipeline of stages that read from the source, transform, and write to the target, sharing a growing set of id maps:

```
                   ┌────────────────────────── shared state ──────────────────────────┐
                   │ member id map, object id map, field id map, view id map,         │
                   │ page layout id map, migrated record ids, cursors, stage, flags   │
                   └──────────────────────────────────────────────────────────────────┘
 source API ──▶ preflight ──▶ schema ──▶ records ──▶ views ──▶ dashboards ──▶ layouts ──▶ nav/skills/webhooks/roles ──▶ attachments ──▶ target API
```

Design for three properties from day one; retrofitting them is painful:

1. **Idempotent writes.** Every step must be safe to run twice, because you will crash halfway at some point. Either use the source id and upsert, or check for existence before creating.
2. **Persisted progress.** Stage, cursors, and id maps must survive a restart. A real workspace takes longer than any single process should be trusted to run, and in a Twenty app a logic function is hard-killed at its timeout.
3. **Warnings, not failures, for data you can't place.** A view filter on a field that doesn't exist in the target shouldn't stop a million-record migration. Log it, count it, move on. Reserve hard failures for things that would corrupt data (see the id check in [section 8](#8-step-3-records)).

A layout that scales: all shared state in one object, one module per stage, and one module per entity type.

---

## 3. The API surface you'll use

Two GraphQL endpoints, same envelope, same bearer token:

| Endpoint | Used for |
| --- | --- |
| `POST {baseUrl}/metadata` | Objects, fields, views and sub-entities, page layouts, roles, skills, webhooks, navigation items, apps, unsubscribe topics, message suppressions, record counts. |
| `POST {baseUrl}/graphql` | Records (`{namePlural}` queries, `create{NamePlural}` mutations), workspace members, file uploads. |

Every response is `{ data, errors }`. A request can return HTTP 200 with `errors` set, so check `errors` on every call and turn it into an exception.

### Reads

| What | Query |
| --- | --- |
| Billing plan | `currentWorkspace { billingSubscriptions { metadata } }` |
| Installed apps | `findManyApplications { universalIdentifier name version canBeUninstalled applicationRegistration { sourceType } }` |
| Schema | `objects(paging: { first: 1000, after }) { edges { node { ... fieldsList { ... } } } }` (paginate) |
| Record counts | `objectRecordCounts { objectNamePlural totalCount }` |
| Workspace members | `workspaceMembers(first, after) { edges { node { id userEmail } } }` on `/graphql` |
| Records | `{namePlural}(first, after) { edges { node { id ... } } pageInfo { hasNextPage endCursor } }` |
| Views | `getViews { ... viewFields viewFilters viewFilterGroups viewSorts viewGroups viewFieldGroups }` |
| Page layouts | `getPageLayouts(pageLayoutType: DASHBOARD \| RECORD_PAGE) { ... tabs { ... widgets { ... } } }` |
| Navigation items | `navigationMenuItems { ... }` |
| Roles | `getRoles { ... permissionFlags objectPermissions fieldPermissions rowLevelPermissionPredicates rowLevelPermissionPredicateGroups }` |
| Skills, webhooks | `skills { ... }`, `webhooks { ... }` |
| Email | `unsubscribeTopics { ... }`, `messageSuppressions(input: { offset, limit })` |

### Writes

| What | Mutation |
| --- | --- |
| Object | `createOneObject(input: { object })`, `updateOneObject(input: { id, update })` |
| Field | `createOneField(input: { field })`, `updateOneField(input: { id, update })` |
| Records | `create{NamePlural}(data: [...], upsert: true)` |
| Views and parts | `createView`, `createManyViewFields`, `createManyViewFieldGroups`, `createManyViewGroups`, `createViewFilterGroup`, `createViewFilter`, `createViewSort` |
| Page layouts | `createPageLayout`, `updatePageLayoutWithTabsAndWidgets`, `createPageLayoutTab`, `createPageLayoutWidget` |
| Navigation | `createManyNavigationMenuItems` |
| Roles | `createOneRole`, `upsertPermissionFlags`, `upsertObjectPermissions`, `upsertFieldPermissions`, `upsertRowLevelPermissionPredicates` |
| Skills, webhooks | `createSkill`, `createWebhook` |
| Email | `createUnsubscribeTopic`, `createMessageSuppression` |
| Files | `createFileUpload`, then HTTP `PUT` to the returned URL, then `completeFileUpload` |

Note which views sub-entities have bulk mutations and which don't. Filters, filter groups and sorts are one request each, which dominates the run time for workspaces with many saved views.

---

## 4. Id strategy: the decision everything else depends on

There are two ways to handle record ids.

**Option A: let the target generate ids, keep a source-to-target map.** Every relation value is then translated through the map. The map has an entry per record, has to be persisted for resumability, and every page of every object needs lookups. It also makes retries dangerous: if a create succeeds but the response is lost, re-sending creates a duplicate under a new id.

**Option B: send the source id with each record.** The target keeps it. Relations need no translation, and re-sending a page with `upsert: true` updates instead of duplicating.

Use option B, with two adjustments:

- **Workspace members are the exception.** They already exist in the target with their own ids, so build a `sourceMemberId -> targetMemberId` map by email and translate member references through it.
- **You still need to know which records exist in the target**, because a relation pointing at a record that wasn't migrated (soft-deleted, omitted object, failed page) must be dropped rather than written as a dangling id. Store a `Set` of migrated source ids instead of an identity map:

```ts
const resolveTargetRecordId = ({ workspaceMemberIdMap, migratedRecordIds }, sourceId) =>
  workspaceMemberIdMap.get(sourceId)
  ?? (migratedRecordIds.has(sourceId) ? sourceId : undefined);
```

**Verify the assumption at runtime.** After every batch, check that each record came back with the id you sent. If a future server version stopped honouring client ids, every relation you write afterwards would point at nothing, silently. Fail loudly instead:

```ts
const createdIds = new Set(created.map((record) => record.id));
for (const node of nodes) {
  if (!createdIds.has(node.id)) {
    throw new Error(`Record ${node.id} was created under a different id in the target workspace`);
  }
  migratedRecordIds.add(node.id);
}
```

Metadata entities are different. Some create mutations accept an `id` (views, view fields, filters, filter groups, sorts, groups, navigation items, skills, webhooks), and passing the source id gives you free deduplication on re-runs. Others always generate one (objects, fields, page layouts, roles, unsubscribe topics), so you need a map and a natural key to deduplicate on (name, label, title).

---

## 5. Order of operations

Dependencies decide the order. Get this wrong and references can't be resolved.

| # | Step | Needs |
| --- | --- | --- |
| 1 | Preflight: apps, members, plan | nothing |
| 2 | Schema: create objects, then update objects, update fields, create fields | apps installed |
| 3 | Build object and field id maps | schema written |
| 4 | Unsubscribe topics | nothing, but campaigns need the map |
| 5 | Records, in dependency order, then relation fix-up | schema, member map, topic map |
| 6 | Views | field id map |
| 7 | Dashboards | records (dashboard is a record), field and view maps |
| 8 | Record page layouts | field and view maps |
| 9 | Navigation items | dashboards' and layouts' page layout map, view map, records |
| 10 | Skills, webhooks, roles | object and field maps |
| 11 | Message suppressions | topic map |
| 12 | Attachments | every record they can attach to |

Two orderings are worth calling out:

- **Create custom objects before computing field diffs.** A relation field between a custom and a standard object can only be created once both objects exist, and you need the target object's id to build the field.
- **Navigation items go after dashboards and page layouts**, since an item can link to a dashboard's layout or a custom record page layout and you only know their target ids after creating them.

---

## 6. Step 1: preflight checks

Do every check before writing anything, so a failed preflight leaves the target untouched.

### Installed applications

Compare `findManyApplications` on both sides. Ignore applications whose `applicationRegistration` is null or whose `sourceType` is `LOCAL` or `OAUTH_ONLY` (the workspace's own custom app and OAuth clients). Stop if any remaining source app is missing in the target or has a different `version`.

Why stop rather than warn: an app's objects and fields belong to the app. If the app is missing, every record of those objects, every relation into them, every view on them and every permission on them will fail or be dropped. Better to tell the user up front.

Also find the source workspace's own custom application id (`canBeUninstalled === false` and `sourceType === 'LOCAL'`). Objects whose `applicationId` equals it are "user-created custom objects", the only ones you should create yourself.

### Workspace members

Load all members on both sides (paginate), match by `userEmail`, and stop if any source member is missing. Store `sourceMemberId -> targetMemberId`.

Pitfall: exact matching is case-sensitive. If you want to be lenient, normalise emails on both sides, but then make sure two source members can't collapse onto one target member.

### Plan and request budget

Read the plan to size batches. A reasonable budget is 50 requests per checkpoint/batch window on Pro and 100 otherwise. You'll use this number to size attachment pages, checkpoint frequency and the duration estimate.

### Duration estimate

Optional but appreciated by users. Count records per object with `objectRecordCounts`, then add the number of requests that can't be batched: each non-INDEX view (1 + 1 per filter, filter group and sort + 1 per non-empty bulk part), each custom skill, webhook, role (+ up to 3 permission upserts), dashboard (3), custom record page layout (2), attachment (4: download, create upload, PUT, complete) and suppression. Present it as a worst case.

---

## 7. Step 2: schema sync

### Fetching

Paginate `objects` until `hasNextPage` is false. Guard against `endCursor === null` with `hasNextPage === true`; treat it as the end, otherwise you'll loop on page one forever.

Exclude objects you won't migrate (`workflow`, `workflowRun`, `workflowVersion`, `workflowAutomatedTrigger`, `timelineActivity`) at the start, so no field pointing at them gets queued.

### Matching objects

- **Standard objects and app objects**: match by `universalIdentifier`.
- **User-created custom objects**: their `universalIdentifier` is generated per workspace, so match by `nameSingular`.

Create missing custom objects with `createOneObject`. Pass `skipNameField: true` for junction objects (detect them by the label identifier field being `id`), or the server will add a `name` field the source doesn't have.

Read the target's existing object names before creating, so a resumed run doesn't fail on "name already exists" forever. Then refetch the target schema once if you created anything, because you need the new ids.

### Matching fields

- **Fields on user-created custom objects**: match by `name`.
- **Fields on standard objects**: match by `universalIdentifier`.

Pitfall: a custom field a user added to a standard object (say `Company.tier`) has a per-workspace `universalIdentifier`, so it never matches across workspaces. Matching only by `universalIdentifier` means you'll try to create it; a "skip fields that already exist by name" check in the apply phase keeps that from failing, but such fields are then never updated. If you care, match fields on standard objects by `universalIdentifier` first and fall back to `name`.

Skip fields you shouldn't sync: `id`, `position`, `searchVector`, `timelineActivities`, `attachments`, `noteTargets`, `taskTargets`.

Skip `RELATION` fields whose `relation.type` is `ONE_TO_MANY`. Creating the MANY_TO_ONE side creates both sides; trying to create the inverse yourself fails or duplicates.

### Comparing

Compare every property you are going to write in the update, and only those. If your update writes `openRecordIn` but your comparator doesn't look at it, a difference there is never detected. A complete comparison covers:

- objects: `color`, `description`, `isActive`, `isLabelSyncedWithName`, `labelPlural`, `labelSingular`, `nameSingular`, `namePlural`, `openRecordIn`, `icon`,
- fields: the flags, `label`, `name`, `description`, `icon`, `defaultValue`, `options`, `settings` (JSON-compared), and for relations the target object name and inverse field label/icon.

Pitfall: **the field type isn't compared** (and can't be changed by an update anyway). If the target has a field of the same name but a different type, records will fail to insert later. Detect this in the diff and stop with a clear message, rather than letting the record step fail on a cryptic validation error.

Pitfall: `JSON.stringify` comparison is key-order sensitive. Two equal `settings` objects serialised in a different key order compare as different. That only causes a redundant update, which is harmless, but don't rely on the comparison to mean "the workspaces differ".

### Building the create payload

For `RELATION`, translate the target object by name to the target workspace's object id:

```ts
relationCreationPayload: {
  type: 'MANY_TO_ONE',
  targetObjectMetadataId: targetObjectIdByName.get(field.relation.targetObjectMetadata.nameSingular),
  targetFieldLabel: field.relation.targetFieldMetadata.label,
  targetFieldIcon: field.relation.targetFieldMetadata.icon,
}
```

For `MORPH_RELATION`, build one such payload per target into `morphRelationsCreationPayload`. Skip the whole field if any target is missing.

For both, send `options: null`. For everything else, copy `options`, `settings` and `defaultValue` as they are.

### Applying

Order: update objects, update fields, create fields. Before creating, re-read the target schema and filter out fields that exist by `objectId::name`, because your persisted "to create" list only shrinks once per batch and a resume may replay part of it.

Then re-read the target schema once more and build:

- `targetObjectIdBySourceObjectId` (match by `nameSingular`),
- `targetFieldIdBySourceFieldId` (within each matched object, match by `name`).

Every later step uses these two maps. Persist them.

### Pitfalls specific to schema sync

- **"Source wins" overwrites target customisations.** Updating a standard object's label in the target to match the source is what you want for a clean migration, and wrong for a merge. Decide which you're building, and document it.
- **Renamed API names look like new things.** If a custom object or field was renamed in the source, the name-based match fails and you create a duplicate in the target. Detecting renames needs a stable key you don't have; at most, warn when a source object/field has no match but a target one has the same label.
- **Unique constraints can't be added on dirty data.** Updating `isUnique: true` on a target field that already holds duplicates fails. Since source data is assumed clean, this mostly bites when merging into a non-empty target.
- **Select option changes can orphan values.** Removing an option from a field in the target (because the source doesn't have it) fails or leaves records with values that no longer exist, depending on server version.

---

## 8. Step 3: records

### Which objects

Migrate every non-system object, plus the system objects that hold user data: `noteTarget`, `taskTarget`, `callRecording`, `messageList`, `messageListMember`, `messageCampaign`. Exclude `workspaceMember` (already exists), `dashboard` (handled with its page layout) and `attachment` (handled with its file).

Everything else that's system (`message`, `messageThread`, `calendarEvent`, participants, channels, `connectedAccount`, `blocklist`, `timelineActivity`, `recordShare`, AI chat threads, ...) is either tied to integrations or not writable by an API key.

### Dependency order

Topologically sort objects so that for every MANY_TO_ONE relation (including each morph target), the target object comes first. Break cycles arbitrarily; the fix-up pass below handles them. Self-references are ignored for sorting.

The order must be reproducible from persisted data, because you'll store your position in it as an index. Derive it from the persisted source schema rather than persisting the sorted list (which would duplicate the schema in every checkpoint).

### Building the selection set and payload

For each object, compute once:

| Field type | Selected as | Written as |
| --- | --- | --- |
| Scalar | `name` | value as is |
| SELECT, MULTI_SELECT, RATING | `name` | **unquoted enum literal** (see below) |
| Composite | `name { subfields }` | object as is |
| RELATION (MANY_TO_ONE) | `nameId` | resolved id, or left out |
| MORPH_RELATION | `{name}{TargetNameSingular}Id` per target | resolved id, or left out |
| RELATION (ONE_TO_MANY) | not selected | not written |
| FILES | `name { fileId label extension url }` | files copied first, new `{ fileId, label }` list |

Composite subfields (from `twenty-shared/src/constants/CompositeFieldTypeSubFieldsNames.ts`):

| Type | Subfields |
| --- | --- |
| CURRENCY | `amountMicros currencyCode` |
| EMAILS | `primaryEmail additionalEmails` |
| LINKS | `primaryLinkUrl primaryLinkLabel secondaryLinks` |
| PHONES | `primaryPhoneCallingCode primaryPhoneCountryCode primaryPhoneNumber additionalPhones` |
| FULL_NAME | `firstName lastName` |
| ADDRESS | `addressStreet1 addressStreet2 addressCity addressState addressCountry addressPostcode addressLat addressLng` |
| ACTOR | `source name workspaceMemberId context` |
| RICH_TEXT | `blocknote markdown` |

Keep this table in sync with the server. A subfield you don't select is silently lost; a subfield that no longer exists fails the query.

Morph relation naming: the metadata API exposes a morph relation as one field (say `target` on `noteTarget`), but records have one column per target, named `target` + capitalised target `nameSingular` + `Id` (`targetPersonId`, `targetCompanyId`, ...).

Leave out: `createdBy`, `updatedBy` (the server sets them to the caller), `deletedAt`, `searchVector`, and the inverse relation fields.

### Serialising the payload

Record create mutations are named `create{NamePlural}` and take a per-object input type (`PersonCreateInput`, ...). You can either introspect the type name or inline the data as a GraphQL literal. Inlining has two traps:

- **Enum values must be bare identifiers.** `stage: "QUALIFIED"` is rejected for a SELECT field; it has to be `stage: QUALIFIED`. MULTI_SELECT is a list of bare identifiers. RATING values (`RATING_1`, ...) are enums too. Track which keys are enum fields and render them unquoted.
- **Strings must be escaped properly.** Use `JSON.stringify` for string values; it produces valid GraphQL string literals. Hand-rolled escaping breaks on quotes, backslashes, newlines and unicode in user data.

If you use variables with introspected input types instead, enums are handled by the server and you avoid both traps.

### Batching and upsert

```graphql
mutation createPeople {
  createPeople(data: [{ id: "...", name: { firstName: "Ada" } }, ...], upsert: true) { id }
}
```

200 records per page works. Use smaller pages for objects with FILES fields, since each file costs four requests and you want to checkpoint between pages.

`upsert: true` matches on `id`. Replaying a page after a crash updates instead of failing.

### Resolving relations

For each foreign key in a record:

- value is not a string: write `null`,
- value resolves (member map, or id in the migrated set): write the resolved id,
- value doesn't resolve: **leave the key out**, and count it for a warning.

Leaving the key out rather than writing `null` matters on re-runs: with upsert, an omitted key keeps whatever the target already has, while `null` would clear a relation that a previous run (or the fix-up pass) already set.

Log dropped keys aggregated per page and field, not per record. A systematically unresolvable relation on a 500k-record object otherwise produces 500k log lines.

### The fix-up pass

Two kinds of reference can't be satisfied by ordering:

- **self-references**: `company.parentCompanyId` pointing at a company later in the same object,
- **cycles**: A points at B and B points at A; the sort had to put one first.

After all objects are done, for each object in the order, find the foreign keys whose target object is at the same index or later. Only those can have been dropped legitimately. Re-read the source records selecting just those keys, resolve them, and `updateOne{Object}` each record that has something to set. Persist a cursor here too; this pass can be long.

Pitfall: don't run the fix-up for relations whose target was migrated strictly earlier. If those were dropped, the referenced record really doesn't exist, and re-reading the whole object just to confirm that wastes time.

### What doesn't come through

- **Soft-deleted records.** Default record queries exclude them. If you need them, query with a `deletedAt` filter separately and insert them with `deletedAt` set, then handle relations into them consistently.
- **Creator/updater.** Every migrated record shows the API key as creator. There's no way around this through the public API.
- **Custom ACTOR fields.** They're composite, so they're copied as is, including `workspaceMemberId`, which then points at a source member id. Remap `workspaceMemberId` inside ACTOR values through the member map if you want this right.
- **Images inside rich text.** `blocknote` JSON can contain URLs to files in the source workspace's storage. They keep working only as long as the source does. Rewriting them means parsing blocks, copying each file and replacing the URL.

### Pitfalls specific to records

- **Unique conflicts fail the whole page.** If a target record with a different id already has the same unique value (primary email, domain, any `isUnique` field), the batch fails. The only robust answer is an empty target. If you must merge, pre-scan unique fields on both sides and decide per conflict (skip, merge, rename) before inserting.
- **Live source data.** Cursor pagination over a table that's being written to can skip or repeat rows. Ask for a freeze.
- **Automations in the target.** Each created record triggers workflows, webhooks and app event handlers in the target. Tell users to pause them, and create the webhooks you migrate only after records.
- **Search indexing and timeline.** The target will generate its own search vectors and creation timeline events for every record. That's load on the target worth warning about for very large migrations.

---

## 9. Step 4: files

Read FILES values with `{ fileId label extension url }`. The `url` is a signed download URL for the source. To copy one file:

```ts
const bytes = (await axios.get(sourceFile.url, { responseType: 'arraybuffer' })).data;

const { fileId, uploadUrl, contentType } = await createFileUpload(target, {
  filename: sourceFile.extension ? `${sourceFile.label}.${sourceFile.extension}` : sourceFile.label,
  size: bytes.byteLength,
  fileFolder: 'FilesField',
  fieldMetadataId: targetFieldId,        // the TARGET field's metadata id
});

await axios.put(uploadUrl, bytes, { headers: { 'Content-Type': contentType } });
await completeFileUpload(target, fileId);   // only after the PUT succeeded

return { fileId, label: sourceFile.label };
```

Things that will trip you up:

- **`fieldMetadataId` must be the target's id for the target field**, from the field id map. Other `fileFolder` values reject direct uploads.
- **The upload URL carries its own auth.** It's either a presigned S3 URL or a same-server URL with a token in the query string. Don't add your `Authorization` header to the PUT; with S3 it breaks the signature.
- **`completeFileUpload` checks the stored object exists and the size matches.** Call it only after the PUT returned success, and send exactly the bytes you announced.
- **Signed download URLs expire.** Fetch the record page right before copying its files, not at the start of the run.
- **Memory.** Holding a file in memory is fine for documents, risky for large recordings in a memory-limited runtime. Stream if you can.
- **Failures should degrade, not abort.** If one file can't be copied, leave that FILES value out of the payload (don't write the source `fileId`, it points at nothing) and log it.
- **Re-runs upload again.** There's no content-addressed dedup, so a replayed page creates new files and the earlier ones become orphans in storage. If that matters, persist `sourceFileId -> targetFileId` and reuse.

---

## 10. Step 5: views

### INDEX views are special

Every object in the target already has a default "All {objects}" view with `key: 'INDEX'`. Creating another from the source gives the user two. Instead:

- don't create INDEX views,
- apply the source INDEX view's fields, filters and sorts to the target's INDEX view for the same object,
- record `sourceViewId -> targetIndexViewId` in a view id map.

For every other view, create it with the source id and record `sourceViewId -> sourceViewId`. Anything that references a view later (navigation items, widget configurations) resolves through this map, never by copying the id.

### Creating the parts

Translate every `fieldMetadataId` (and `kanbanAggregateOperationFieldMetadataId`, `calendarFieldMetadataId`, `calendarEndFieldMetadataId`, `mainGroupByFieldMetadataId`, `relationTargetFieldMetadataId`) through the field id map. Skip, with a warning, any part whose field didn't make it.

Order within a view:

1. view (single create),
2. view field groups (bulk),
3. view fields (bulk), referencing field groups by their source ids,
4. view filter groups, **parents before children** (single creates),
5. view filters (single creates), referencing filter groups,
6. view sorts (single creates),
7. view groups (bulk), not for INDEX views.

Filter groups form a tree via `parentViewFilterGroupId`. Process them in waves: first those without a parent (or whose parent already exists), then the children of what you just created, and so on. Anything left over has a broken parent chain; skip it with a warning. Write a small generic helper for this pattern; navigation folders and row-level permission groups need the same thing.

### Deduplication for re-runs

- Views, filters, filter groups, field groups, groups: by id.
- View fields and sorts: by `viewId::fieldMetadataId`, because on INDEX views the target already has its own fields with its own ids, and there can only be one per field.

Pitfall: merging into a target INDEX view that was already customised adds the source's filters and sorts next to the target's. That can produce conflicting sorts. In a clean migration this doesn't happen.

---

## 11. Step 6: dashboards and page layouts

### Dashboards

A dashboard is a record (`dashboard`) that points at a page layout (`pageLayoutId`) of type `DASHBOARD`. `createPageLayout` always generates a new id. So for each source dashboard:

1. `createPageLayout({ name, type, objectMetadataId: mapped or null })`,
2. `updatePageLayoutWithTabsAndWidgets(id, { tabs })` with the source tabs and widgets,
3. create the dashboard record with the **source dashboard id** and the **new** `pageLayoutId`,
4. record `sourcePageLayoutId -> targetPageLayoutId`.

Deduplication: before starting, read the target's existing dashboards (`id -> pageLayoutId`). A dashboard id that already exists means a previous run did steps 1 to 3; skip it, but still record its layout in the map so navigation items can resolve. Without this check, every resume mints an extra orphan page layout.

`updatePageLayoutWithTabsAndWidgets` takes the whole tree and replaces whatever was there. Generate fresh UUIDs for tabs and widgets and set each widget's `pageLayoutTabId` to its new tab id.

### Widget configurations

Widget `configuration` is free-form JSON that embeds metadata ids. Known keys that hold field ids: `aggregateFieldMetadataId`, `primaryAxisGroupByFieldMetadataId`, `secondaryAxisGroupByFieldMetadataId`, `groupByFieldMetadataId`, `fieldMetadataId`, `nestedRelationFieldMetadataId`; and `viewId` holds a view id. Translate them through the field and view maps, setting unknown ones to `null`.

Pitfall: this list is a moving target. New widget types add new keys, and a key you don't remap carries a source id that points at nothing. When the server adds widget types, audit their configuration shapes. If you can, walk the configuration and remap any string that's a key in either map, rather than relying on a list.

Pitfall: `VIEW`-type widgets can't be created through the API at the time of writing. Skip them with a warning.

### Record page layouts

Every object has a system `RECORD_PAGE` layout (`isSystemSideEffect: true`) created with the object, with fixed default tabs (home, timeline, tasks, notes, files), each holding one system widget. Its ids differ per workspace.

**Custom record page layouts** (`isSystemSideEffect: false`): create in full like dashboard layouts. Deduplicate by `objectMetadataId::name`.

**System layouts**: never call `updatePageLayoutWithTabsAndWidgets` on them. It's a full replace, so it would delete the target's own default tabs. Only add what users added, with additive mutations:

- tabs that aren't system tabs: `createPageLayoutTab`, then `createPageLayoutWidget` for each widget; dedupe by tab title,
- non-system widgets on a system tab: find the matching target tab and `createPageLayoutWidget`; dedupe by `tabId::title::type`.

To match a source system tab to its target counterpart, use the type of its single system widget, not its title, since users can rename tabs and ids never match.

Record `sourceLayoutId -> targetLayoutId` for system layouts too.

---

## 12. Step 7: navigation, skills, webhooks, roles

### Navigation menu items

Items form a tree via `folderId`. Process in waves like filter groups, using `createManyNavigationMenuItems` per wave. For each item, translate:

| Field | Through |
| --- | --- |
| `targetObjectMetadataId` | object map |
| `viewId` | view map |
| `pageLayoutId` | page layout map |
| `targetRecordId` | record resolution |
| `folderId` | unchanged (folders are created with source ids) |

Skip an item if any non-null reference doesn't resolve. Skip items with `userWorkspaceId` set: those are personal favourites, and an API key can't create them for someone else. Never mark a skipped item as resolved, so its children are skipped too instead of pointing at a folder that doesn't exist.

Deduplicate by id.

### Skills

Only migrate `isCustom` skills. Standard skills are provisioned in every workspace and their ids may differ, so copying them creates duplicates. Create with the source id; dedupe by id.

### Webhooks

Create with the source id, `targetUrl`, `operations`, `description`. **Don't copy `secret`.** Omitting it makes the target generate a new one, so the two workspaces don't share a signing key. Receivers have to be updated with the new secret; say so in your output.

Create webhooks after records, or every migrated record fires an event to the receiver.

### Roles

Role ids are generated by the target, so dedupe by `label`. For each new role:

1. `createOneRole` with the settings flags (`canUpdateAllSettings`, `canReadAllObjectRecords`, ..., `canBeAssignedToUsers/Agents/ApiKeys`),
2. `upsertPermissionFlags` with the flag keys,
3. `upsertObjectPermissions`, translating `objectMetadataId`,
4. `upsertFieldPermissions`, translating object and field ids,
5. `upsertRowLevelPermissionPredicates`, once per object, with predicates and predicate groups.

Row-level predicates:

- are Enterprise-only; the mutation throws on other plans, so catch and warn per role,
- groups form a tree via `parentRowLevelPermissionPredicateGroupId`; send them parents-first,
- each predicate has `fieldMetadataId` and optionally `workspaceMemberFieldMetadataId`; translate both,
- a predicate whose group couldn't be placed gets `rowLevelPermissionPredicateGroupId: null`.

Pitfalls:

- A target role with the same label is left alone entirely. If the target's built-in "Member" role has different permissions than the source's, the source's are lost. Decide whether to update existing roles.
- Role assignments (which member, agent or API key has which role) aren't migrated. There's no reliable way to map agents and API keys, and member assignment needs separate mutations. Users have to reassign.
- Don't migrate a role that would lock out your own API key, or one that removes settings access mid-run.

---

## 13. Step 8: email campaign data

Email campaigns are behind a feature flag and plan check on each side. Every query here can fail because the feature is off; treat that as "nothing to migrate" with a warning, not a failure.

**Unsubscribe topics** (before records): match by name, create missing ones, build `sourceTopicId -> targetTopicId`.

**Campaigns** (during records, they're `messageCampaign` records): before inserting,

- `SCHEDULED` becomes `DRAFT`, since the scheduled send job lives in the source's queue and would never run,
- `SENDING` stays as is. Turning it into a draft would allow re-sending to people the source already reached, and delivery records can't be migrated,
- translate `unsubscribeTopicId`, or set `null` if unmatched.

**Suppressions** (after records): the suppression object itself is system-only. The only way in is `createMessageSuppression({ emailAddress, unsubscribeTopicId })`, the same path as a manual unsubscribe, which always records an UNSUBSCRIBE. So:

- `UNSUBSCRIBE`: recreate with the translated topic,
- `BOUNCE`, `COMPLAINT`: recreate without a topic. They still block every campaign, but no longer block transactional emails. Warn about the downgrade,
- `TRACKING`: skip. Turning it into an unsubscribe would block someone who never opted out,
- unmatched topic: recreate without a topic. That over-blocks (all campaigns), which is the safe direction.

Suppressions paginate by offset, not cursor; persist the offset.

---

## 14. Step 9: attachments

An attachment has one morph-style relation per attachable object (`targetCompanyId`, `targetPersonId`, `targetMyCustomObjectId`, ...). Don't hardcode the list. Discover it from the source `attachment` object's fields: every MANY_TO_ONE target whose field name starts with `target` and whose target object is non-system. That way custom objects and app objects are covered.

For each page:

1. resolve every `target*Id` through record resolution; drop those that don't resolve,
2. skip the attachment if none resolve, or if it has no file,
3. copy the file against the target's `attachment.file` field id,
4. collect `{ id: sourceId, name, file: [{ fileId, label }], ...targetIds }`,
5. create the whole page with `createAttachments(data: [...], upsert: true)`.

If the batch fails, you've already uploaded the page's files. Catch, warn, and move on, accepting those orphans, or create attachments one by one if you prefer isolation over speed.

Page size: about half your request budget divided by 4 requests per attachment, so you checkpoint before the budget runs out.

---

## 15. Resumability

### What to persist

| State | Why |
| --- | --- |
| Current stage | Where to resume. |
| Per-stage "done" flags for multi-part stages | So a resume doesn't redo finished parts. |
| Index into the record migration order | Which object to resume on. |
| Cursor per object (and per fix-up object, namespaced) | Which page to resume on. |
| Member, object, field, view, page layout, topic maps | Every later stage needs them. |
| Migrated record id set | Relation resolution. |
| Remaining schema work (objects/fields to update/create) | Shrinks per batch. |
| Estimate and recent logs | So a status UI can show progress and why it stopped. |

Free what you no longer need: once records are done, nothing reads the schema snapshots, which are the largest thing in the state. Drop them.

### Large id sets

The migrated id set grows to tens of megabytes at a million records. Writing the whole set at every checkpoint gets slow fast. Store it in fixed-size chunks (50,000 ids per key works well) in insertion order, and only rewrite chunks that changed since the last save. Write the chunks before the state record that counts them, so a save interrupted halfway leaves the old state pointing at chunks that are still valid.

### When to checkpoint

- at the end of every stage,
- after every page (save the cursor before moving on),
- every N write requests inside long loops (N = your request budget),
- in the top-level error handler, so the reason a run stopped is persisted.

### Making every step replay-safe

Go through each write and ask "what happens if this runs twice?":

| Write | Replay-safe because |
| --- | --- |
| Records, attachments | `upsert: true` on the source id |
| Custom objects | names read before creating |
| Fields | target schema re-read and filtered by name before creating |
| Views and parts | id or `viewId::fieldId` checks |
| Dashboards | target dashboard ids read first |
| Custom record page layouts | `objectId::name` check |
| Additions to system layouts | title / `tab::title::type` checks |
| Navigation items, skills, webhooks | id checks |
| Roles | label check |
| Topics | name check |
| Files | **not replay-safe**, re-uploads |
| Suppressions | **not deduplicated** |

Be careful with permission upserts on a role: if the run dies between `createOneRole` and the upserts, the resume finds the role by label and skips it, leaving it without permissions. Either do the upserts for existing roles too, or record which roles you finished.

### Time limits

In a Twenty logic function, the platform kills you at `timeoutSeconds` (for example 900 seconds). Don't let that happen mid-request:

- record the start time,
- check the remaining budget at every page/entity boundary, with a margin (60s) for the in-flight request plus the checkpoint,
- when out of budget, checkpoint and hand over to a fresh invocation.

One way to hand over is to call the function's own HTTP route with a short timeout (5s) and treating the timeout as success: it only needs the request to be accepted, not to wait for the next invocation to finish.

In a standalone script, you don't need hand-over, but keep the budget check and checkpointing anyway. Network drops, laptop sleep and deploys will kill long runs.

Retries must also respect the budget: if the backoff delay would run past the remaining time, throw and let the checkpoint handle it.

### Concurrency

Two runs writing the same state will corrupt it: the later checkpoint overwrites the earlier one's progress. Use a lock:

- a lock record with a run id and an expiry,
- a new run is refused while a live lock has a different run id,
- the hand-over passes the run id so the next invocation can take over the lock,
- the lock expires after one invocation's worth of time, so a chain killed by the platform doesn't block forever,
- don't release it in `finally` if you handed over.

Twenty's app key-value store has no compare-and-set, so two starts within milliseconds can both pass. If your storage supports atomic writes, use them.

A "reset" action must refuse while the lock is live, or the running chain's next checkpoint writes the old state back.

Pitfall: in serverless runtimes, a warm container keeps module-level state between invocations. After a reset, explicitly reinitialise in-memory state when no saved state is found, or the previous run's maps leak into the new one.

---

## 16. Rate limits and retries

Retry only what's transient:

- HTTP 429, Cloudflare 1015, "too many requests", "rate limit",
- 502, 503, 504,
- timeouts, `ECONNRESET`, `ECONNREFUSED`, "socket hang up", "fetch failed".

Use exponential backoff with jitter (2s, 4s, 8s, ... capped at 30s, plus up to 1s random), honour a `retry_after` value if the error carries one, and give up after a fixed number of attempts (5).

Don't retry validation errors, permission errors or unique violations. They won't succeed, and retrying hides the real error behind minutes of waiting.

Errors from GraphQL often arrive only as messages, so matching retryable errors by message text is tempting. Prefer status codes and error extensions where you can; message matching breaks when wording changes.

Run independent reads in parallel (source and target schema, the counting queries for the estimate). Keep writes sequential unless you've measured that the target can take more; parallel writes multiply your rate-limit errors and make ordering bugs much harder to reason about.

Set a generous client timeout (60s) for schema reads. The full schema with all fields is a large response.

---

## 17. Running as a Twenty app vs a script

| | Twenty app | Standalone script |
| --- | --- | --- |
| Credentials | App variables, secret flag for keys | Env vars or a secrets manager |
| State | App key-value store | Local file or database |
| Time limit | Hard per-invocation timeout, needs hand-over | None, but still checkpoint |
| UI | Front component status page, start/reset buttons | Logs and exit codes |
| Trigger | HTTP route, authenticated | Command line |
| Network | Platform egress | Your machine; consider running close to the server |

If you build an app:

- declare the four variables (source/target URL and key) as application variables, keys as secret,
- check they're set at the start of the handler and fail with a message pointing at the settings page,
- give the app's own role only what it needs for its own storage; it talks to both workspaces through the API keys, not its own permissions,
- keep a separate small "status" record in storage for the UI to poll, so polling doesn't load the whole state,
- make the HTTP route authenticated.

If you build a script:

- write state atomically (write to a temp file, then rename),
- print the reason for every stop and the exact command to resume,
- consider a `--dry-run` that runs the preflight and schema diff and prints the diff and estimate without writing.

---

## 18. Testing

**Unit tests** for pure logic, which is where most bugs hide:

- dependency sort, including cycles and self-references,
- record field plan per field type (composites, enums, files, morph relations),
- payload building and relation dropping,
- GraphQL literal serialisation (enums, escaping, nested arrays),
- comparators (each property, each relation shape),
- parent-chain processing (deep trees, orphans, cycles),
- state serialisation round-trip, including chunked id sets,
- campaign preparation and suppression reason mapping.

**Integration tests** against two real workspaces on a local server, seeded with:

- custom objects with relations both ways to standard objects,
- a self-referencing relation and a two-object cycle,
- a junction object,
- every composite type, SELECT/MULTI_SELECT/RATING values, FILES values,
- soft-deleted records referenced by live ones,
- views with nested filter groups, INDEX view customisations,
- a dashboard and a custom record page layout, plus a widget added to a default tab,
- nested navigation folders, a personal navigation item,
- roles with object, field and row-level permissions.

Then run the migration, kill it at random points (or force a tiny time budget), resume, and assert that counts match and nothing is duplicated. Run it a second time on the finished target and assert nothing changes except file re-uploads.

---

## 19. Pitfall reference

Grouped by how they show up.

### Silent data loss

| Pitfall | Avoid by |
| --- | --- |
| Relation to a record not migrated is written as a dangling id | Resolve every foreign key; drop unresolved ones |
| Target ignores the client-sent id | Assert returned ids equal sent ids |
| Composite subfield not selected | Keep the subfield table in sync with the server |
| Source `fileId` copied verbatim | Always re-upload; drop the value on failure |
| Widget configuration key not remapped | Audit widget types; remap generically if possible |
| View reference copied instead of mapped (INDEX views) | Resolve every `viewId` through the view map |
| Writing `null` for an unresolved relation on upsert clears previously set values | Omit the key instead |
| Soft-deleted records skipped, relations into them dropped | Document it, or migrate them explicitly |
| Custom ACTOR fields keep source member ids | Remap `workspaceMemberId` inside ACTOR values |
| Rich text images point at source storage | Document it, or rewrite blocknote |
| Children of a skipped folder/filter group point at nothing | Never mark skipped parents as resolved |

### Duplicates

| Pitfall | Avoid by |
| --- | --- |
| Creating INDEX views | Apply to the target's INDEX view |
| Replacing system record page layouts | Additive mutations only |
| Recreating standard skills | Custom skills only |
| New page layout per resumed dashboard | Read existing dashboards first |
| Fields re-created on resume | Re-read the schema and filter by name |
| Renamed objects/fields in the source | Warn on label matches without name matches |
| Files on replay | Persist a file id map, or accept orphans |

### Hard failures

| Pitfall | Avoid by |
| --- | --- |
| Unique conflicts in a non-empty target | Require an empty target, or pre-resolve conflicts |
| Field type mismatch with the same name | Detect in the diff and stop early |
| Enum values sent as quoted strings | Render SELECT/MULTI_SELECT/RATING unquoted, or use typed variables |
| Bad string escaping in inlined literals | Use `JSON.stringify` |
| Missing app or member in the target | Preflight checks before any write |
| `completeFileUpload` before the PUT, or a size mismatch | Strict sequencing, exact byte length |
| Auth header on a presigned upload | No auth on the PUT |
| Infinite schema pagination on `endCursor: null` | Stop when the cursor is null |
| Retrying non-transient errors | Retry by status/type, cap attempts |
| Platform timeout mid-request | Time budget with margin, checkpoint, hand over |
| API key expiring mid-run | Tell users to set a long enough expiry |

### Behaviour users won't expect

| Pitfall | Avoid by |
| --- | --- |
| Target automations fire per record | Tell users to pause them; create webhooks last |
| Source edits during the run are partly lost | Require a freeze |
| Target settings overwritten by the source | Document "source wins", or offer a merge mode |
| Records show the API key as creator | Document it |
| Existing roles with the same label not updated | Document it, or update permissions too |
| Role assignments not migrated | Document it |
| Webhook secrets change | Document it |
| Scheduled campaigns become drafts, bounces become unsubscribes | Warn with counts in the logs |
| Re-running isn't an incremental sync | Document it; deletions in the source aren't propagated |

### Concurrency and state

| Pitfall | Avoid by |
| --- | --- |
| Two runs at once | Run lock with expiry and run id hand-over |
| Reset during a run | Refuse reset while locked |
| Warm container keeps old state after reset | Reinitialise when no saved state is found |
| Huge checkpoints | Chunk the id set, drop schema snapshots when done |
| Half-written checkpoint | Write chunks before the state that references them |
| Role created but permissions not applied before a crash | Track completion per role, or re-apply on existing roles |

---

## 20. Implementation checklist

- [ ] HTTP client per workspace with bearer auth, timeouts, and GraphQL error unwrapping
- [ ] Retry wrapper with backoff, jitter, `retry_after`, attempt cap, transient-only matching
- [ ] Persistent state store, load at start, save at checkpoints, reset action
- [ ] Time budget and hand-over (or at least checkpoint and resume for scripts)
- [ ] Run lock
- [ ] Preflight: apps and versions, members by email, plan
- [ ] Duration estimate (optional)
- [ ] Schema: create custom objects, diff, update objects, update fields, create fields, rebuild maps
- [ ] Unsubscribe topics
- [ ] Records: object order, field plan, enum handling, relation resolution, files, upsert, id assertion, cursors
- [ ] Relation fix-up pass for self-references and cycles
- [ ] Views: INDEX handling, parts in order, filter group tree, dedup
- [ ] Dashboards: layout create, tree replace, record create, dedup by dashboard id
- [ ] Record page layouts: custom in full, system additive only
- [ ] Navigation items: folder tree, reference translation, personal items skipped
- [ ] Skills (custom only), webhooks (new secret), roles (permissions, row-level, Enterprise fallback)
- [ ] Message suppressions with reason mapping
- [ ] Attachments: dynamic target discovery, file copy, batched create
- [ ] Aggregated warnings for every skip, a final summary per entity type
- [ ] Unit tests for the pure parts, integration tests with interruptions and re-runs
- [ ] User-facing documentation of what isn't migrated and what to do after
