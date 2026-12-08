# Schema Gotchas

Common errors, limits, and troubleshooting for schema files.

## Common Errors

### "Table not found" or "Unknown table" in GraphQL

**Cause:** The schema file has not been deployed, or the `table` value in your GraphQL filter does not match the schema `name`.

**Solution:** Verify the `name` field in your YAML matches exactly what you use in `filter: { table: { value: "..." } }`. Run `insites-cli deploy dev` to push schema changes from a module repo; on a site, the table is created and edited in the IIA Databases screen instead (see [A Site Repo Does Not Commit Its Schema Files](#a-site-repo-does-not-commit-its-schema-files)). Names are case-sensitive.

### The `name:` Key Decides the Table, Not the Filename

**Symptom:** a query for the table named after the file finds nothing, or two files you expected to be two tables are one.

**Cause:** when a schema file has a `name:` key, that key is the table name, whatever the file is called. Measured on a v6 production instance on 24 October 2026: syncing `app/schema/a.yml` holding `name: b` was accepted with no error and created a table named `b`, recorded against the file `schema/a.yml`. One v6 IIA module ships exactly this (a schema file whose name has a typo, with the correct spelling in `name:`), and the module queries the table by the `name:` value. Through the admin API (`admin_table_create`), which has no `name` argument, the table name comes from `physical_file_path`.

**Solution:** keep `name:` equal to the filename so the two cannot disagree, and when they do, query by `name:`.

### "Property not found" or null values in query results

**Cause:** The property name in your GraphQL accessor does not match the property name in the schema, or you are using the wrong accessor type.

**Solution:** Check spelling and case. Use the correct accessor -- `property_int()` for integers, `property_float()` for floats, `property_boolean()` for booleans. Using `property()` for a boolean field returns the string `"true"` or `"false"`, not an actual boolean.

### Upload returns null URL

**Cause:** The file was not uploaded correctly, or the property was set with a string value instead of an actual file upload through a form.

**Solution:** Uploads must come through multipart form submissions using the `file` input type. You cannot set upload properties via GraphQL string values. Ensure your form has `enctype="multipart/form-data"`.

### "Array values must be JSON"

**Cause:** Setting an `array` property with a plain string instead of a JSON array string.

**Solution:** Pass array values as JSON strings: `{ name: "tags", value: "[\"tag1\", \"tag2\"]" }`. In Liquid, use `| json` filter to serialize arrays.

### Removing a property from schema does not delete data

**Cause:** Schema deploys are additive. Removing a property from the YAML file does not drop the column or delete existing data.

**Solution:** This is by design. Old data remains accessible. If you need to clean up data, use a migration to null out or delete records. You can re-add the property later and existing data will still be there.

Measured on a v6 staging instance on 8 December 2026 (insites-cli 6.6.0, TW#27105064): after a deploy removed a field from the schema, its stored values were still in each row's `properties`, `property(name: "x")` still read them, and a `records` filter with `exists` still matched them. Adding the field back in a later deploy, with a different type, kept the stored values (see [A Property's Type Cannot Be Changed While It Holds Values](#a-propertys-type-cannot-be-changed-while-it-holds-values)).

Reading a removed field works; writing it does not. See [A Write That Names a Removed Property Saves Nothing](#a-write-that-names-a-removed-property-saves-nothing).

### Boolean filter not working

**Cause:** Filtering with `properties: [{ name: "active", value: true }]` -- passing a boolean literal instead of a string.

**Solution:** All property filter values must be strings: `{ name: "active", value: "true" }`.

## Limits

| Resource | Limit | Notes |
|----------|-------|-------|
| Properties per schema | ~200 | Practical limit; no hard cap documented |
| Property name length | 255 chars | Must be valid identifier |
| String property value | No limit stated in the schema | `string` holds long text; do not use `text` |
| `text` type | Deprecated | The schema's `PropertyTypeEnum` says "Deprecated, use string instead" |
| Upload max file size | Configurable | Set via `max_size` in options |
| Schema files per app | No hard limit | Limited by deploy time |
| Array property values | JSON array | Must be valid JSON string |
| Nested objects | Not supported | Use a `string` holding JSON (it reads back as a string; see below), or separate tables |

## Troubleshooting Flowchart

```
Schema issue?
├── Deploy error?
│   └── YAML syntax error
│       └── Fix: Validate YAML (check indentation, colons, dashes)
│
├── Data not appearing?
│   ├── Is the table name correct in your GraphQL filter?
│   │   └── Fix: Must match schema name exactly (case-sensitive)
│   ├── Was the schema deployed?
│   │   └── Fix: Run insites-cli deploy dev
│   └── Are you using the right property accessor?
│       └── Fix: Match accessor to type (property_int for integer, etc.)
│
├── Upload not working?
│   ├── Is the form multipart?
│   │   └── Fix: Add enctype="multipart/form-data"
│   ├── Is the file within size/type limits?
│   │   └── Fix: Check max_size and content_type in schema options
│   └── Is acl set correctly?
│       └── public = CDN URL, private = signed URL; no acl option means public
│
└── Relationship not resolving?
    ├── Is the _id property storing the correct ID?
    │   └── Fix: Verify the stored value matches the target record ID
    └── Are related_record arguments correct?
        └── Fix: Check table, join_on_property, foreign_property
```

## `updated_at` is a stamp, not a change log

Measured on v5 and v6 instances between 28 September and 6 October 2026 (TW#26848289):

- An import that **clears** a property does not move `updated_at`; one that changes a value does. A `record_update` can leave it where it was.
- Two edits inside the same second carry the same `updated_at`.
- A row is only listed while it exists: a table whose rows were all deleted drops out of a `records` listing entirely, so a count of rows with `updated_at` after a point in time cannot show deletions.

So `filter: { updated_at: { gt: $since } }` is a guard, not a proof of "nothing changed". Anything that must know for certain (a final sync before a cutover, an audit) compares content, or freezes the source first.

## A deleted row keeps its id reserved

`record_delete` and `records_delete_all` set `deleted_at` and keep the row under its id (see `api.md`). The consequence for anyone re-importing: **that id cannot be imported again**. A row deleted and then imported under the same id comes back under a **new** id, with the old one in `external_id` when `_id_remap` is used (measured 28 September 2026: faqs row 4965, deleted and re-imported, returned as 17714 with `external_id` 4965).

## An Upload Property Can Hold an Upload, an Address or Nothing

Three states, three different reads (TW#26855355, measured on the v6 Ecommerce module's `product_image`, 5 October 2026):

| The property holds | `property(name:)` returns | `property_upload(name:) { url }` |
|---|---|---|
| a file uploaded through the platform | the upload's hash | the CDN `url` |
| an address a module's admin stored as text | that address, as a String | fails: `Property upload should contain only hash ... given of class String` |
| nothing | the text `{}` | null |

Writing the empty `{}` into another upload property is refused (`tried to store {} in property upload which is not a valid URL`). Read with `property(name:)` first and branch on the shape before copying one upload property into another.

## A Property's Type Cannot Be Changed While It Holds Values

Two paths were measured, and both refuse the change.

**Through a schema deploy.** Measured on a v6 staging instance on 8 December 2026 (insites-cli 6.6.0, TW#27105064): a deploy that changed the type of a field that holds values was refused with `Conversion ... not supported`, and the whole deploy failed, not only that schema file. string to datetime, integer to datetime and float to integer were each refused. A field that holds no values changed type in the same kind of deploy.

A migration in the same deploy cannot empty the field first, because the schema is checked before migrations run (see [migrations gotchas](../migrations/gotchas.md#the-schema-is-checked-before-migrations-run)).

**To change the type of a field that holds values, use two deploys:**

1. **Deploy one:** remove the field from the schema, and stop every write that names it (`record_create`, `record_update`, forms, imports). The stored values stay in the rows.
2. **Deploy two:** add the field back with the new type, restore the writes, and add a migration that converts any stored value whose shape does not fit the new type.

Measured on the same date: the field added back kept its stored values, and they filtered as the new type (a datetime range filter matched values that had been rewritten in the datetime shape). Deploy one must remove the writes as well as the field: a write that names a field no longer in the schema saves nothing (see [A Write That Names a Removed Property Saves Nothing](#a-write-that-names-a-removed-property-saves-nothing)). The two deploys were measured for scalar types only. For a change to `upload`, follow the steps below.

**Through the admin API, to `upload`.** `admin_property_update` refuses string to upload (`conversion of attribute from string to upload not supported`), and settings for the new type are accepted silently while the column stays the old type. Presigned upload URLs need the column to really be `upload` (otherwise `Could not find Property with type upload`).

To convert, in this order:

1. Back up each row's value.
2. **While the property is still `string` (or `text`), write `null` to every row.** Null clears any text at this stage.
3. Delete the property and create it as `upload`.
4. Re-upload the files.

Never create the upload property first and null afterwards. Measured on a v6 instance (shane-sandbox prod01, scratch table, 5 November 2026, TW#26961444): once the property is an upload, a row still holding text that is not a plain URL refuses **every** write. `record_update` with `null`, `""`, JSON such as `{"type":"file","id":"...","name":"x.pdf","hostedUrl":"https://..."}`, JSON with a `url` key, and plain words all fail with `tried to store ... in property upload which is not a valid URL`. A plain URL does clear to `{}` when nulled. Rows left holding non-URL text also make every `property_upload` read on the table fail (`Property upload should contain only hash`).

## A Write That Names a Removed Property Saves Nothing

Measured on a v6 staging instance on 8 December 2026 (insites-cli 6.6.0, TW#27105064): a `record_update` or `record_create` that names a property no longer in the table's schema fails as a whole with `Unknown properties: <name>`. None of the other properties in that write are saved.

So stop writing a field **before** the deploy that removes it from the schema, or in the same deploy. Code that still writes it after the field is gone loses every write it makes to that table, not just the removed field. `import_models` behaves the same way for a whole batch (see [GraphQL gotchas](../graphql/gotchas.md#import_models-refuses-the-whole-batch-for-one-unknown-property)).

## What a `datetime` Field Stores

Measured on a v6 staging instance on 8 December 2026 (insites-cli 6.6.0, TW#27105064), writing with `record_create` and `record_update`:

- **An offset is kept, not converted to UTC.** A value written with `+08:00` is stored with `+08:00`. A value written as `2026-11-19T08:20:07Z` reads back as `2026-11-19T08:20:07Z`. A `datetime` field reads back in the shape it was written.
- **An empty string is accepted.** Writing `""` to a `datetime` field succeeds, the field holds `""`, and the row still matches `exists: true`. So `exists: true` does not tell a real date from a blank.

Write every value of a field in one shape (for example UTC with `Z`), so values compare and sort as text the same way. The CRM API is different: its `start_date_time` sent with `+08:00` comes back in UTC (see [CRM controller gotchas](../crm-controllers/gotchas.md#times-are-stored-in-utc)).

## Use `string` for All Text

Use `string` for all text, short or long. It has no 255-character limit, and `text` is deprecated. For long text, set `metadata.ui_element: multi_line`.

## A Table With No Metadata Looks Broken in the Admin

The IIA Databases screen reads the table and field `metadata` (see `schema-table-metadata` in `logic-engine/rules/schema.md`, and [configuration.md](configuration.md#table-and-field-metadata)). This matters for the tables that screen lists, which are a project's own `app/schema` tables. On a site, set the metadata in that screen rather than in a committed file (see [A Site Repo Does Not Commit Its Schema Files](#a-site-repo-does-not-commit-its-schema-files)). It does not list tables whose name starts with `modules/insites_` (every IIA module private table), nine named custom field tables, or tables whose metadata has `insites_databases_hidden`. Read from module-v6-data v6.0.2, not measured on an instance:

- **No `metadata.label` on the table:** the "Database Table Name" column in the table list is blank. It has no fallback to the table's `name`.
- **A field with no `group_id`:** it is placed after every group, so it sinks to the bottom of the item form. A `group_id` that matches no group is treated the same way, which is what happens when a group's uuid changes between deploys.
- **No groups at all:** the items list sorts its columns on a `weight` outside `metadata`, so `metadata.weight` is not used there.
- **Updating metadata through the admin API:** the admin's own save sends the whole metadata object, starting from what the table already has. Do the same, and send every key of a field's `metadata`, so nothing you did not mean to change is dropped.

## A `string` Holding JSON Reads Back as a String

A `string` property that stores JSON comes back from `property(name: ...)` as text, not as an object, and `property_object` does not parse it: that accessor is for properties stored as objects, not for a `string` column. Measured on an instance in September 2026. Parse it in the template:

```liquid
{% assign settings = row.settings | parse_json %}
```

## Restricted Property Names: `errors` and `model`

A property named `errors` or `model` is refused at deploy with `Name not allowed name, list of restricted names: errors, model`. Measured on an instance in September 2026. Rename it (`car_model`, `validation_errors`).

## A Property Name Can Start With a Digit

Measured on a v6 production instance on 24 October 2026: `admin_table_create` accepted a property named `1abc`, and `record_create` wrote it and `property(name: "1abc")` read it back. This was checked through the admin API only, not through a schema file deployed by the CLI. A name starting with a letter is still the safer choice for anything that turns property names into identifiers (generated forms, exports, JavaScript).

## A Module's Private Tables Are Not in `admin_tables`

Measured on a v6 staging instance on 12 November 2026: a module with 13 schema files under `private/schema/` had rows in all 13 tables (the admin `records` query, filtered on `modules/<module>/<table>`, returned them), and `admin_tables` listed none of the 13. It listed 13 other tables, all of them created on the instance. `admin_liquid_partials` treats private partials the same way.

Seen again on a v6 staging instance on 8 December 2026 (insites-cli 6.6.0, TW#27105064): `admin_tables` listed the site's own app tables only, and no `modules/<name>/<table>` table. Whether a module's `public/schema` tables are listed was not checked.

So a deploy of a private schema file cannot be confirmed by listing tables. Confirm it by using the table: read or write a row through the module, or count its rows with the `records` query.

## A Site Repo Does Not Commit Its Schema Files

**Symptom:** a field someone added, renamed or relabelled in the IIA Databases screen disappears after a deploy, or a table's settings go back to an older version.

**Cause:** on a site, tables are edited in the admin, in the IIA Databases screen. Those edits change the table on the instance only. Nothing writes them back to the repo, so a schema file committed to the site's repo (`app/schema/*.yml`, or `modules/<name>/public/schema/*.yml` in the site's own module) goes stale as soon as someone edits the table in the admin. The next deploy that includes the file writes the file's older definition over the admin change. Confirmed on 20 November 2026 while moving a site from v5 to v6.

**Solution:**

- **Keep schema `.yml` files out of a site's repo.** The table lives on the instance and is edited in the IIA Databases screen. Give it its name, groups, labels and tooltips there (rule `schema-table-metadata`, INS-SCHM-002).
- **A schema file already committed to a site's repo is a fault.** Flag it for removal, and before removing it, check that the table on the instance holds everything the file did.
- **Deploy a site with a partial deploy** (`insites-cli deploy --partial-deploy <environment>`). A full deploy deletes files that are not in the release ([cli/api.md](../cli/api.md#deploy)), and a site's tables are deliberately not in its release. That the full deploy would remove those tables is inferred from the flag's description, not measured.
- **When you compare an instance with a site's repo**, for example while bringing a site's code back into its repo or moving it to a new instance, a table that exists only on the instance is expected. It is not a gap to commit.
- **Module repos are the exception.** A module ships its tables, so its schema files belong in the module's repo (`modules/<name>/public/schema/` or `private/schema/`). The rule `schema-files-out-of-site-repos` (INS-SCHM-003) covers site repos only.

## The Search Index Types a Property From Its Values

**Symptom:** the instance log shows `ElasticsearchIndexError ... failed to parse field [properties.string__<name>] of type [date]` on every write to a table.

**Cause:** the search index decides a property's type from the values it sees. Measured on a v6 production instance on 18 November 2026: a `string` property named `period` held date-shaped values such as `2026-10`, and the index typed it as a date. Rows whose `period` was plain text (`last30`, `now`) then logged the error on every write, in a new table and in an older one alike.

**What it did and did not break:** the rows were written and stayed readable. A `records` query filtered on a different property returned all of them (40 rows, measured). Not measured: whether a `records` filter on the affected property with a text value works, and whether search misses those rows.

**Solution:** keep every value of a property in one shape. If a `string` property must hold both dates and words, store the words as stand-in values in the date shape, or use two properties. When you see `ElasticsearchIndexError`, run the read your page uses and count what comes back before concluding that rows are missing.

## See Also

- [README.md](README.md) -- overview and getting started
- [configuration.md](configuration.md) -- full YAML format reference
- [api.md](api.md) -- GraphQL operations
- [patterns.md](patterns.md) -- recommended schema patterns
- [advanced.md](advanced.md) -- advanced techniques
