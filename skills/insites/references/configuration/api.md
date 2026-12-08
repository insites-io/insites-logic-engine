# Configuration API Reference

## context.environment

Access current deployment environment.

**Type:** String

**Values:** `'staging'` or `'production'`. An Insites instance has no other environment.

**Example:**

```liquid
<!-- Get current environment -->
{{ context.environment }}

<!-- Conditional logic by environment -->
{% if context.environment == 'production' %}
  Production Mode
{% else %}
  Staging Mode
{% endif %}
```

## context.config

> **Unverified.** No Insites source seen shows nested sections in `app/config.yml` (`app:`, `features:`, `modules:`, `constants:`, `database:`, per-environment blocks) or a `context.config` object that reads them; every `app/config.yml` in the v6 modules holds flat flags only (see [README](README.md#appconfigyml-feature-flags)). Keep your own settings in constants (`context.constants`) until these are measured on an instance.

Access application configuration from `app/config.yml`.

**Type:** Object (hash)

**Example:**

```liquid
<!-- Access nested config -->
{{ context.config.app.name }}
{{ context.config.app.version }}

<!-- Access feature flags -->
{% if context.config.features.enable_reviews %}
  Reviews are enabled
{% endif %}

<!-- Access module config -->
{{ context.config.modules.shipping.enabled }}
{{ context.config.modules.seo.max_title_length }}
```

## context.constants

Access defined constants from configuration.

**Type:** Object (hash)

**Example:**

```liquid
<!-- Access constants -->
{{ context.constants.MAX_PRODUCTS_PER_PAGE }}
{{ context.constants.FREE_SHIPPING_THRESHOLD | money }}

<!-- Use in calculations -->
{% assign items_per_page = context.constants.MAX_PRODUCTS_PER_PAGE %}
{% assign shipping_free = total | >=: context.constants.FREE_SHIPPING_THRESHOLD %}
```

## context.cdn_url

Access CDN base URL from `.insites` configuration.

**Type:** String

**Example:**

```liquid
<!-- Get CDN URL -->
{{ context.cdn_url }}

<!-- Use for assets -->
<img src="{{ context.cdn_url }}/images/logo.png" alt="Logo">

<!-- Combine with asset filter -->
{{ 'images/logo.png' | asset_url }}
```

## context.app_url

Access application URL from `.insites` configuration.

**Type:** String

**Example:**

```liquid
{{ context.app_url }}
<!-- https://app.example.com -->

<!-- Use for internal links -->
<a href="{{ context.app_url }}/products">Products</a>
```

## Changing Configuration

The CLI has no `config` command, so it cannot show, set or validate configuration. Edit `app/config.yml` in the repository and apply it with a deploy (`insites-cli deploy <env>`, or `insites-cli sync <env>` while you work); read a value back with `insites-cli exec liquid <env> "{{ context.config.<key> }}"`. A deploy logs an unknown or missing `app/config.yml` property as a warning rather than failing (see [configuration](README.md)).

```bash
insites-cli env list          # the environments in .insites, with stack, instance and email
insites-cli deploy staging    # applies app/config.yml with the rest of the build
```

Values that differ per environment, and secrets, belong in constants (`insites-cli constants set`, `list` and `unset`), not in `app/config.yml`.

## Accessing Module Configuration

### Module-Specific Config

```liquid
<!-- Check if module enabled -->
{% if context.config.modules.seo.enabled %}
  {% graphql seo = 'get_seo_data' %}
{% endif %}

<!-- Use module settings -->
<meta name="description" content="{{ seo.description | truncate: context.config.modules.seo.max_description_length }}">
```

## Environment Variable Access

Access `.insites` environment variables in templates:

```liquid
<!-- Environment is set from .insites -->
{% if context.environment == 'production' %}
  Using production API
{% else %}
  Using staging API
{% endif %}
```

## Configuration Error Handling

Check if configuration key exists:

```liquid
{% if context.config.modules.custom_module %}
  {{ context.config.modules.custom_module.setting }}
{% else %}
  Module not configured
{% endif %}
```

Use conditional checks for optional configuration.

## See Also

- [Configuration Guide](./configuration.md)
- [Patterns Guide](./patterns.md)
- [Advanced Techniques](./advanced.md)
- [Gotchas & Issues](./gotchas.md)
