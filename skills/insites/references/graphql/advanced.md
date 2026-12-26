# GraphQL Advanced Topics

Optimization techniques, advanced query patterns, edge cases, and performance considerations.

## Avoiding N+1 Queries

The most important optimization in Insites GraphQL. Instead of querying related data in a Liquid loop:

**Bad (N+1 problem):**

```liquid
{% graphql orders = 'orders/list' %}
{% for order in orders.records.results %}
  {% graphql customer = 'users/find', id: order.user_id %}
  {{ customer.users.results.first.email }}
{% endfor %}
```

**Good (single query with related_record):**

```graphql
query orders($page: Int = 1) {
  records(page: $page, per_page: 20, filter: { table: { value: "order" } }) {
    results {
      id
      total: property_float(name: "total")
      customer: related_record(table: "user", join_on_property: "user_id") {
        email
      }
    }
  }
}
```

This resolves all relationships in a single database operation.

## Deep Nesting Strategy

You can nest `related_record` and `related_records` up to approximately 5 levels. Plan your query shape carefully:

```graphql
results {
  id                                                          # Level 0
  items: related_records(                                     # Level 1
    table: "order_item", join_on_property: "id", foreign_property: "order_id"
  ) {
    product: related_record(table: "product", join_on_property: "product_id") {  # Level 2
      title: property(name: "title")
      category: related_record(table: "category", join_on_property: "category_id") {  # Level 3
        name: property(name: "name")
      }
    }
  }
}
```

**Recommendation:** If you need data beyond 3 levels deep, consider denormalization or restructuring your schema.

## Bulk Operations with Pagination Loops

For operations spanning all records (exports, mass updates), paginate through the entire dataset:

```liquid
{% liquid
  assign current_page = 1
  assign has_more = true
%}
{% liquid
  while has_more
    graphql batch = 'products/search', page: current_page, limit: 100
    for product in batch.records.results
      comment Process each record endcomment
      graphql _ = 'products/update', id: product.id, status: "archived"
    endfor
    assign current_page = current_page | plus: 1
    assign has_more = batch.records.has_next_page
  endwhile
%}
```

**Caution:** This pattern works for moderate datasets (hundreds to low thousands). For truly large datasets (tens of thousands+), use the Data Import/Export API instead.

## Dynamic Filtering with args

Build filters dynamically in Liquid and pass them as a single hash:

```liquid
{% parse_json search_args %}
  {
    "page": {{ context.params.page | default: 1 | plus: 0 }},
    "limit": 20
  }
{% endparse_json %}

{% if context.params.status %}
  {% assign search_args = search_args | add_hash_key: "status", context.params.status %}
{% endif %}

{% graphql result = 'products/search', args: search_args %}
```

In the GraphQL file, declare all possible variables with defaults:

```graphql
query search($page: Int = 1, $limit: Int = 20, $status: String) {
  records(
    page: $page
    per_page: $limit
    filter: {
      table: { value: "product" }
      properties: [
        { name: "status", value: $status }
      ]
    }
  ) {
    results { id }
  }
}
```

When `$status` is `null` or an empty string, the property filter is skipped (measured, see the next section).

## Null and Empty Values in Filters

A filter whose value is `null` or an empty string is **ignored**: the query answers every row of the table. An id or a name that arrives empty therefore does not find "nothing", it finds everything.

Measured on 27 December 2026 on `iia-v7-uat.staging-insites.io`, with `insites-cli exec graphql` and inline values, on a table that held 11 rows (7 with `system_field` = `order_status`, 4 with `quote_status`):

| Filter | Rows answered |
|--------|---------------|
| No filter but the table | 11 of 11 |
| `properties: [{ name: "system_field", value: null }]` | 11 of 11 (ignored) |
| `properties: [{ name: "system_field", value: "" }]` | 11 of 11 (ignored) |
| `properties: [{ name: "system_field", value: " " }]` (one space) | 0 of 11 |
| `properties: [{ name: "system_field", value: "brand" }]` (a value no row holds) | 0 of 11 |
| `id: { value: null }` | 11 of 11 (ignored) |
| `id: { value: "" }` | 11 of 11 (ignored) |
| `id: { value: 0 }` | 0 of 11 |
| `id: { value: "abc" }` | 0 of 11 |
| `id: { value: "39046abc" }` | 1 of 11: the row whose id is 39046. Leading digits are read as the id and the rest is dropped |
| `id: { value_in: null }` | 11 of 11 (ignored) |
| `id: { value_in: [] }` | 0 of 11 |
| `external_id: { value: null }` | 11 of 11 (ignored) |
| `external_id: { value: "" }` | 11 of 11 (ignored) |
| `external_id: { value: "no_such_xyz" }` | 0 of 11 |

The same results for `null`, an empty string, a `null` id list and an empty id list were measured the same day on `isa-v7-cms-test.staging-insites.io`, through `.graphql` files called with variables (11 of 11, 11 of 11, 11 of 11 and 0).

An earlier version of this section said an empty string "matches records where status is empty string". That was measured to be wrong.

Not measured: `value: "null"` (the four-letter string); other filter kinds such as `contains`, `range` or `exists`; a property of a type other than string; mutations (`records_update_all`, `records_delete_all`). Inferred, not measured: a mutation that takes the same filter would ignore an empty value the same way, so treat it as if it does until someone measures it.

What to do about it:

- **An optional filter works by leaving the variable out**, or passing `null` or an empty string. That is the useful side.
- **A required id or name must be checked before the query runs.** If `context.params.id` is blank and goes into `id: { value: $id }`, the query answers the first rows of the whole table, and code that then edits or deletes "the record it found" acts on a row nobody named. Answer 404 for a blank or malformed id before the query.
- **Check the format of an id, not only that it is present.** `"39046abc"` finds record 39046. Compare the id of the row found with the id that was sent, and act on the row found.
- **Refuse a delete or update of a list that names no ids.** A `null` list matches every row; only an empty list matches none.
- **To find rows where a property really is empty**, do not pass an empty string. Use the `exists` filter (not measured here).

## Optimizing per_page for Different Use Cases

| Use Case | Recommended per_page | Rationale |
|----------|---------------------|-----------|
| User-facing list pages | 10-25 | Good UX, fast response |
| Admin dashboards | 25-50 | More data density needed |
| API-style data fetch | 50-100 | Batch efficiency |
| Background processing | 100-200 | Throughput over latency |
| Existence check | 1 | Only need to know if any match |

```graphql
# Existence check pattern
query exists($email: String!) {
  records(
    per_page: 1
    filter: {
      table: { value: "user_profile" }
      properties: [{ name: "email", value: $email }]
    }
  ) {
    total_entries
  }
}
```

## Multiple Mutations in One File

You can execute multiple mutations in a single GraphQL operation:

```graphql
mutation transfer($from_id: ID!, $to_id: ID!, $from_balance: String!, $to_balance: String!) {
  debit: record_update(
    id: $from_id
    record: { properties: [{ name: "balance", value: $from_balance }] }
  ) {
    id
  }
  credit: record_update(
    id: $to_id
    record: { properties: [{ name: "balance", value: $to_balance }] }
  ) {
    id
  }
}
```

**Important:** These are **not** atomic transactions. If the second mutation fails, the first is not rolled back. For critical operations, implement compensation logic.

**Measured on Insites v6 staging and production (shane-sandbox), 22 November 2026:** one request with `first: record_create(...)` and `second: record_update(id: <missing>)` returned an error and the first record was saved. To get all-or-nothing, put separate `{% graphql %}` calls inside `{% transaction %}` (see [liquid/tags/api.md](../liquid/tags/api.md#transaction--rollback)).

## Sorting by Multiple Fields

```graphql
sort: [
  { properties: { name: "featured", order: DESC } }
  { properties: { name: "title", order: ASC } }
  { created_at: { order: DESC } }
]
```

Records are sorted by the first field; ties are broken by subsequent fields.

## Querying Across Tables

While each query typically targets one table, you can omit the `table` filter to search across all tables:

```graphql
query global_search($term: String) {
  records(
    per_page: 20
    filter: {
      properties: [{ name: "title", value: $term }]
    }
  ) {
    results {
      id
      table
      title: property(name: "title")
    }
  }
}
```

**Use with caution:** Cross-table queries can be slow and return mixed results. The `table` field on results tells you which schema each record belongs to.

## Caching Strategies

Insites does not have built-in GraphQL response caching, but you can use Liquid-level caching:

```liquid
{% cache 'products_homepage', expire: 300 %}
  {% graphql products = 'products/search', limit: 6, status: "featured" %}
  {% for product in products.records.results %}
    {{ product.title }}
  {% endfor %}
{% endcache %}
```

The `expire` value is in seconds. Use caching for:
- Homepage content blocks
- Navigation menus built from data
- Infrequently changing reference data

Do **not** cache user-specific or frequently changing content.

## Error Handling in Liquid

GraphQL errors do not raise Liquid exceptions. Always check for results:

```liquid
{% graphql result = 'products/find', id: context.params.id %}
{% assign product = result.records.results.first %}

{% if product == blank %}
  {% comment %} Handle not found {% endcomment %}
  {% render 'errors/404' %}
{% else %}
  <h1>{{ product.title }}</h1>
{% endif %}
```

For mutations, check the returned `id`:

```liquid
{% graphql created = 'products/create', title: "New Product" %}
{% if created.record_create.id %}
  {% comment %} Success {% endcomment %}
{% else %}
  {% comment %} Creation failed {% endcomment %}
{% endif %}
```

## See Also

- [README.md](README.md) -- overview and getting started
- [configuration.md](configuration.md) -- file structure and invocation syntax
- [api.md](api.md) -- complete API reference
- [patterns.md](patterns.md) -- common workflows
- [gotchas.md](gotchas.md) -- common errors and limits
- [../schema/advanced.md](../schema/advanced.md) -- advanced schema design for query optimization
- [../migrations/advanced.md](../migrations/advanced.md) -- advanced migration techniques
