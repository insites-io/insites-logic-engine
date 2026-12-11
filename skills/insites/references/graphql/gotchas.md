# GraphQL Gotchas

Common errors, limits, and troubleshooting for GraphQL in Insites.

## Common Errors

### GraphQL in a partial

**The platform runs it.** A partial called with `{% function %}` that holds an inline `{% graphql %}` mutation and returns the result ran on a production instance on 9 October 2026 (`signin/take_slot` in [authentication patterns](../authentication/patterns.md)). No Liquid error forbids the tag in a partial.

**Where it belongs is a convention**, `graphql-in-partials-restricted`: presentation partials (cards, headers, layouts, nav) take their data as parameters, and block, calculation and callback partials may query. A query used in several places goes in a partial called with `{% function %}`. `insites-cli audit` does not check this. `insites-cli check run` (`NestedGraphQLQuery`) follows `function` and `render` calls into partials and flags a query that runs inside a loop.

### "QueryNotFound: 'products/serch'"

**Cause:** The file path in the `{% graphql %}` tag does not match any `.graphql` file. Usually a typo or wrong subdirectory.

**Solution:** Verify the file exists at `app/graphql/products/serch.graphql`. The path is relative to `app/graphql/` without the `.graphql` extension. Check spelling and directory names.

> **Module note:** If the GraphQL file is inside a module, check `modules/<module_name>/public/graphql/` or `private/graphql/` instead.

### "Variable $id of type ID! was provided invalid value"

**Cause:** A required variable (marked with `!`) was not passed or was passed as `nil`/empty.

**Solution:** Ensure the Liquid invocation provides all required variables: `{% graphql result = 'products/find', id: context.params.id %}`. Check that `context.params.id` is not nil. Add a guard: `{% if context.params.id %}...{% endif %}`.

### Query returns empty results when data exists

**Cause:** Missing or incorrect `table` filter. Without `table: { value: "product" }`, the query searches across all tables and may not match expected records.

**Solution:** Always include the `table` filter in `records()` queries. Double-check the table name matches the schema `name` exactly (case-sensitive).

### Property accessor returns null for existing data

**Cause:** Using the wrong accessor type. For example, `property(name: "price")` returns a string, not a number. Or `property_int(name: "price")` on a float field returns null.

**Solution:** Match the accessor to the schema property type. Use `property_float` for `float`, `property_int` for `integer`, `property_boolean` for `boolean`. When in doubt, `property()` always returns the string representation.

### "Cannot query field 'custom_type' on type 'Query'"

**Cause:** Attempting to define or use custom GraphQL types. The Insites schema is closed.

**Solution:** You cannot create custom types. Use the provided root operations (`records`, `record_create`, etc.) with property accessors to shape your response. All data modeling is done through schema YAML files.

### Mutation updates wrong record or all records

**Cause:** Passing a nil or incorrect `$id` to `record_update`. If `id` is nil, behavior is unpredictable.

**Solution:** Always validate the ID exists before calling update mutations. Guard with `{% if id %}` in Liquid.

### "Filter value must be a String" on property filter

**Cause:** Passing a non-string value (integer, boolean, object) directly to a property filter.

**Solution:** All property filter values must be strings. Convert in Liquid if needed: `{{ count | json }}` or simply pass as quoted string in the GraphQL variable.

### related_record returns null

**Cause:** The `join_on_property` value does not contain a valid ID, or the referenced record does not exist in the specified table.

**Solution:** Verify the stored ID value is correct. Check that `join_on_property` names the property on the **current** record. For `related_records`, check that `foreign_property` names the property on the **related** table.

## Limits

| Resource | Limit | Notes |
|----------|-------|-------|
| `per_page` maximum | ~1000 | Use pagination for larger sets |
| Default `per_page` | None | Required (`per_page: Int!` on `records` and `users`); omitting it is a `missingRequiredArguments` error |
| Query depth | ~5 levels | Nested `related_record` / `related_records` |
| Properties per filter | No hard limit | Performance degrades with many conditions |
| Inline query size | Practical only | Long queries should use named files |
| GraphQL file size | No hard limit | Keep operations focused and single-purpose |
| Concurrent queries per request | No hard limit | Each `{% graphql %}` tag is a separate call |
| Sort fields | Multiple allowed | Applied in array order |

## Measured on v6 instances, October 2026

Facts the schema does not state, each measured on a v6 production instance (CRM 6.1.2) while building the Insites Migration Tool (TW#26848218). Where a date is given, that is when it was measured; re-measure before relying on one for a release decision.

### Never pair an import's `ids` with the input by position

- `import_users` with `_id_remap: true` answered its `ids` **out of the order the people were sent**: 232 people loaded again over earlier deletions, and 37 profiles written to the returned ids by position landed on someone else (5 October 2026, TW#26855352). A fresh batch of 12 came back in order, so it is not every batch, which is worse. The payload carries `external_ids` beside `ids`; pair those two arrays with each other, or read each person back by email.
- `import_models` with `_id_remap: true` kept order in every measurement (0 of 10 positional mismatches across repeated batches, 6 October 2026) and echoes `external_ids` in the same order. Pair `ids` with `external_ids`, never with the models you sent: the order is observed, not promised.
- `created_at` and `updated_at` sent on each model are **preserved** on the remapped rows.
- With `_id_remap`, the platform stores the model's `id` field **as the external id** and generates a new row id. `external_id` sent beside it is ignored; a batch sent with only `external_id` came back with a fresh uuid in that field (29 September 2026).
- **Sent twice, a remap import creates a second copy of every row in the batch.** A write whose answer was lost (gateway timeout, empty 200) must be **read back, never resent**: query the table with `filter: { external_id: { value_in: [...] } }` and treat "every id present" as "the write landed".
- Without `_id_remap`, ids are kept as sent, so the same batch twice is idempotent.

### An empty 200 is a rate limit, not an empty result

Under load the admin API can answer **HTTP 200 with an empty body**. Seen on a v6 staging instance in October 2026 on about one call in eight during a sustained read, and handled by the Insites Migration Tool on both stacks. At the status line it is indistinguishable from success, and a reader that parses it as "no records" silently produces a short copy.

Treat a 429 and an empty 200 the same way: retry, spaced and bounded (seconds apart, a handful of times), then stop and say the instance is rate limiting. Never record an empty 200 as zero rows, and for a write, read back before resending (see above).

### Page small on tables that hold large text

A `per_page` the endpoint accepts is not one every table can serve. On a v6 production instance a 1,000-row page of a table holding HTML documents never returned, and 10 rows took 18.3 seconds; there was no error, only a timeout. Start small on wide tables, shrink the page when a request times out, and check that the rows collected equal `total_entries` before treating a read as complete.

Through the Insites proxy, a batch that takes over 25 seconds answers 504 and may still have been applied. See [Limits of the Insites Proxy](../cli/gotchas.md#limits-of-the-insites-proxy).

### `import_models` refuses the whole batch for one unknown property

If any model in an `import_models` batch carries a property the destination table does not have, the entire batch is refused, not just that row. This bites when a table's schema differs between two instances, for example after a module renamed a property. Check every row's property names against the destination table (`admin_tables` with `properties { name }`) before importing, and rename or drop the unknown ones.

### `import_users` writes profiles in a second step

Measured on a v6 production instance on 28 September 2026:

- **Create** applies `encrypted_password` and `created_at`, and **ignores `profiles`**. Write each person's profiles in a second call after the person exists.
- **Update** (an existing id, `_id_remap: false`) **ignores `encrypted_password`**: a person who already existed keeps their password on the instance. It adds a profile the person does not have yet, and fails with `Duplicate values ... instance_profile_type_id` for one they already have **unless that profile's existing `id` is sent** with it. Read the person's profiles first and send their ids.

### Names go in variables, not in the query text

`property_upload(name:)`, `property_upload_presigned_url(table:, property_name:)` and the `table` filter all accept variables. Pass a property or table name as a `String!` variable; a name interpolated into the query text is a GraphQL injection path when the name comes from a schema you did not write (a source instance being migrated, for example).

```graphql
query($t: String, $i: [ID!], $p: String!) {
  records(per_page: 100, filter: { table: { value: $t }, id: { value_in: $i } }) {
    results { id u: property_upload(name: $p) { url } }
  }
}
```

### `admin_table_delete` takes a path, not an id

`admin_table_delete(physical_file_path: String!)`. There is no id form.

### The admin API never lists a module's private files

`admin_liquid_partials` and `admin_liquid_layouts` return a module's `public/` files. The CRM module's private partials are not listed (7 of its partials and layouts appear, 6 October 2026). A page that includes a partial the module does not ship cannot be checked against the listing; only rendering the page shows the error.

The same holds for every admin listing measured on two v6 instances on 7 October 2026: `admin_pages`, `admin_liquid_partials`, `admin_graphql`, `admin_email_notifications` and `admin_authorization_policies` each returned 0 files under a `/private/` path. It holds for tables too: `admin_tables` and `admin_model_schemas` do not list a table whose schema is in `private/schema/`, even filtered by its exact name or id, and every IIA module's tables are there. The error from `record_create` on a table named `~` lists every table instead; see [storing data](../building-on-insites/05-storing-data.md#what-to-check-in-order).

### `/admin/api` does not document admin GraphQL

An instance's `/admin/api` page is the REST reference for module data. Checked on an instance on 13 August 2026, signed in as an administrator: it had no mention of `graphql`, `admin_pages`, `admin_liquid_partials` or `admin_assets`. Admin GraphQL at `POST <instance>/api/graph` exposed 36 queries and 93 mutations, including `admin_pages`, `admin_liquid_partials`, `admin_assets` and `admin_tables` with their create, update and delete mutations. Do not conclude that something cannot be done because `/admin/api` does not mention it.

### A table-not-found error names every table

`record_create` on a table that does not exist answers `Could not find Table with name: <name>. Did you mean one of: <names> ?`. When the name matches no table, `<names>` is every table on the instance, private module tables included, with no cap (350 names measured). When the name is part of some table names, it is only those. `records` filtered by a missing table answers 0 with no error instead, so it cannot tell a missing table from an empty one.

### A policy's `http_status` cannot be written

`AuthorizationPolicy` exposes `http_status` on read, but no input type for creating or updating a policy carries it. A policy created through the admin API answers with the default status.

### A list paged without a sort repeats rows and misses others

`users(page:, per_page:)` with no `sort` pages in no stable order. Read straight after 232 people were imported, the full read came back as 233 rows holding 199 distinct people (TW#26855353). With `sort: [{ id: { order: ASC } }]` the same read was stable. Give every paged read a sort on a unique field, and treat a repeated id in a listing as a sign to read again.

### `encrypted_password` must be bcrypt, and nothing checks it on import

`import_users` stores any string as `encrypted_password` and answers with ids as usual. Only bcrypt (`$2a$`, `$2b$`, `$2y$`, any cost) works afterwards. For anything else (WordPress `$P$`, `$wp$2y$`, MD5, `$6$`, Argon2, Django, plain text) `authenticate { password }` raises `invalid hash` and the **whole query's result is lost**, and `user_session_create` answers that the password "is corrupted, most likely due to the manual import". Measured on a v6 production instance, 10 October 2026 (TW#26866602). How to move other formats safely is in [authentication patterns](../authentication/patterns.md#moving-people-and-their-passwords-from-another-platform).

### `constants` answers at most one page

`constants(per_page: 1000)` returns the first 1000 and no `total_entries`. Page with `page:` until a page comes back short; an instance can hold more than 1000 constants, and a reader that stops at one page sees a constant past it as absent.

### A read-then-write counter lets concurrent requests through; a synced conditional update does not

Measured on a production instance on 9 October 2026 with sixteen sessions posting at once: a count read and written back through `records_update_all` with a filter on the old value let 14 of 16 guesses through a limit of 5, and `increment: 1` let two of sixteen racing requests both win, twice. That run does not record whether `sync: true` was set.

**With `sync: true`, a filtered `records_update_all` is a compare-and-swap.** Measured on a v6 production and a v6 staging instance on 15 October 2026: 16 concurrent conditional updates gave exactly one `count` of 1 in each of 24 rounds, and the stored row matched the winner. Without `sync: true` it is not: in one round all 16 reported a `count` of 1. Filter on the old value, set `sync: true`, and treat `count: 1` as the win and `count: 0` as a loss.

A unique `external_id` is a compare-and-swap too: create one row per slot with `external_id: "<key>-<n>"`, and exactly one racing create succeeds while the rest fail with "External has already been taken". Worked example: [`signin/take_slot`](../authentication/patterns.md#what-both-variants-share).

**`external_id` is unique per instance, across every table, not per table.** Measured on a v6 staging instance on 8 December 2026 (insites-cli 6.6.0, TW#27105064): the errors were `Key (instance_id, external_id) already exists` and, from `record_create`, `External has already been taken`. Put the table or a key name in the value (`"<table>-<key>"`) so two tables cannot collide. `record_update` can overwrite `external_id`; an update that sets other properties and leaves `external_id` out keeps it.

**A deleted record frees its `external_id`.** Measured on a v7 staging instance on 11 December 2026 (TW#27110123): a record made with `record_create` and a fixed `external_id`, then removed with `record_delete` (`table` passed), was made again by a second `record_create` with the same `external_id`, which succeeded. While the first row was live, a second create with that value was refused. So a unique `external_id` holds one live row per key, not one row ever: a key can be reused after a delete, and a check that a key "was never used" cannot rely on it. What the deleted row's own `external_id` reads as afterwards was not measured.

### A property written through `value` is text

A property written with `value` is stored as text, so a later `value_int` filter does not match it; written with `value_int` or `increment`, both filters match. And a **number** passed as `value` fails the whole mutation with no exception: the result holds only an `errors` key and nothing is written. Pass a string (`value: "{{ n }}"`, or `n | append: ''` before binding it as a variable).

### Sorting by a property is lexicographic

`sort: [{ properties: { name: "weight", order: ASC } }]` compares the stored text, so `10` sorts before `2`. There is no error; the order is just wrong. Measured on an instance in September 2026. Sort on a fixed-width value (store `002`, `010`), or read the records and sort them in Liquid on the integer value:

```liquid
{% assign items = result.records.results | sort: 'weight_int' %}
```

where `weight_int` is read with `property_int: "weight"` in the query.

## Measured on staging and production, 22 November 2026

Measured on Insites v6 staging and production (shane-sandbox) while testing an audit log (TW#27012470). Where only one stack is named, the other was not run.

### `admin_versions`: what leaves a version and what does not

- **Leaves a version:** a single `record_create` (`resource` is `{}`), `record_update` (`resource` holds every field before the change, including `properties`), `record_delete` (`resource` holds the record before it was deleted), and a `record_create` made by a background job.
- **Leaves no version:** `records_create` (bulk, two rows tried), `records_update_all`, and a `record_create` inside a rolled-back transaction. A history built from `admin_versions` misses every bulk write.
- **`whodunnit`:** on a page request with no signed-in user it is `null` for create and delete and the text `record_update` for a plain property update. After `{% sign_in user_id: ... %}` (read on the next request, same cookie) create, update and delete all carry the user's id as a string (staging, one run).
- **`sort: [{ id: { order: ASC } }]` is not honoured.** Results came back out of id order.
- **`filter: { id: { range: { gt: "<id>" } } }` is ignored.** It returned versions with lower ids (246 on staging, 48 on production), so there is no usable cursor on `id`.
- **These filters work:** `filter: { item_id: { value: "<record id>" } }` and `filter: { created_at: { gte: "<iso>" } }`. Page with `created_at` and `item_id`.

### `records` query time as a table grows

Measured on Insites v6 staging (shane-sandbox), 22 November 2026: one table with 12 string properties and 201,000 records spread over 50 values of a `site_uuid` property, loaded with `records_create` in 387 batches of 500 (every batch stored 500; 950 to 4,598 ms per batch, median 1,650 ms). Queries filtered on `table` plus one or two `properties`, sorted by `created_at DESC`, `per_page: 50`, each run three times in a row.

| Records in the table | Time per query |
|---|---|
| 7,500, 10,500, 51,000 and 100,500 | 11 to 43 ms every run (first runs up to 58 ms); the unfiltered count took 213 ms on its first run at 100,500 |
| 201,000, queried straight after the load | first run 54 to 946 ms (count 946, latest 50 for one value 312, page 40 401, two-property filter 557, `contains` on a string 54); second and third runs 14 to 32 ms |

So the first query after a large load can be slow and later runs are fast. Time the second run, or warm the query, before judging a page. Not measured: queries on a cold table hours later, or on other property types.

### `record_delete` needs `table`

`record_delete(id: ...)` alone fails with "You must specify table to which the record should belong". Pass `table:` as well. Measured on staging.

### `records_create` properties need a `PropertiesObject` variable

`records_create(records: [{ table: "t", properties: { marker: $a } }])` is refused: "Argument 'properties' ... has an invalid value ({marker: $a}). Expected type 'PropertiesObject'". Pass the whole properties object as one variable of type `PropertiesObject`, or the whole array as one variable of type `[RecordsCreateInputType!]!`. Measured on staging.

### `remote_records` and `remote_users`

From the platform's public documentation, read 22 November 2026, **not measured**: both send a GET only, read only, to an endpoint page you write, and are "not available in requests sent by another instance". The bundled schema lists them as `remote_records(page, per_page!, endpoint!, filter, sort)` and `remote_users(page, per_page!, filter, sort, endpoint!)`.

## Troubleshooting Flowchart

```
GraphQL issue?
├── Query returns error?
│   ├── "QueryNotFound"
│   │   └── Fix: Check file path and spelling (relative to app/graphql/)
│   ├── "Variable ... invalid value"
│   │   └── Fix: Ensure all required (!) variables are provided and non-nil
│   └── "Cannot query field"
│       └── Fix: Use only built-in root types (records, record_create, etc.)
│
├── Query returns empty results?
│   ├── Is table filter present and correct?
│   │   └── Fix: Add filter: { table: { value: "exact_name" } }
│   ├── Are property filters using string values?
│   │   └── Fix: All filter values must be strings
│   └── Is the data deployed?
│       └── Fix: Run insites-cli deploy dev
│
├── Property value is null or wrong type?
│   ├── Is the accessor matching the schema type?
│   │   └── Fix: property_float for float, property_int for integer, etc.
│   └── Is the property name spelled correctly?
│       └── Fix: Case-sensitive match against schema property name
│
└── Related record is null?
    ├── Does the ID property contain a valid value?
    │   └── Fix: Verify stored ID points to existing record
    └── Are join_on_property / foreign_property correct?
        └── Fix: join_on_property = field on THIS record,
            foreign_property = field on RELATED record
```

## See Also

- [README.md](README.md) -- overview and getting started
- [configuration.md](configuration.md) -- file structure and invocation syntax
- [api.md](api.md) -- complete API reference
- [patterns.md](patterns.md) -- correct usage patterns
- [advanced.md](advanced.md) -- advanced techniques
- [../schema/gotchas.md](../schema/gotchas.md) -- schema-related errors
