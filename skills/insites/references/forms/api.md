# Forms: API Reference

Complete reference for form-related Liquid APIs, context variables, and filters available in Insites.

## Context Variables

### context.params

Access form submission parameters using dot notation or bracket access:

```liquid
{{ context.params.email }}
{{ context.params.product.title }}
{{ context.params.product.variant[0].size }}
{{ context.params['product']['color'] }}
```

Parameter structure matches form field names. Bracket notation in HTML (`name="product[title]"`) creates nested structure in `context.params`.

```html
<!-- Form with nested parameters -->
<input type="text" name="product[title]">
<input type="text" name="product[price]">
<input type="text" name="tags[0]">
<input type="text" name="tags[1]">

<!-- Liquid access -->
Product: {{ context.params.product.title }} - ${{ context.params.product.price }}
Tag 1: {{ context.params.tags[0] }}
Tag 2: {{ context.params.tags[1] }}
```

### context.authenticity_token

The CSRF protection token. Include in all state-changing forms:

```html
<input type="hidden" name="authenticity_token" value="{{ context.authenticity_token }}">
```

**Note:** Without this token, `context.current_user` is `null` and form submissions will fail authentication.

### context.current_user

Contains authenticated user information. Only populated if:
1. A valid authenticity token is present in the form submission
2. User session exists
3. Form method is not GET

```liquid
{% if context.current_user %}
  Welcome, {{ context.current_user.email }}
{% else %}
  Please log in
{% endif %}
```

## Tags

### spam_protection

Spam protection has two parts, and a form needs both:

1. **The form's front matter turns verification on**: `spam_protection: { recaptcha_v2: }`, or `spam_protection: { recaptcha_v3: { action: signup, minimum_score: 0.5 } }` (`minimum_score` is optional, default 0.5). The platform checks the token when the form is posted to `/api/customizations`, and on failure re-renders the form with a 200 and saves nothing.
2. **The `{% spam_protection %}` tag only renders the widget** (the provider's script and the hidden `g-recaptcha-response` field). It verifies nothing on its own.

The tag without the front matter key protects nothing. Measured on a v6 production instance on 3 December 2026: a platform form with the tag and no `spam_protection:` key saved two posts whose token was blank. A plain HTML `<form>` posting to your own page has no form configuration to carry the key, so expect it to be unchecked unless an authorization policy checks it (see below); not measured.

```liquid
{% spam_protection "recaptcha_v2" %}
{% spam_protection "recaptcha_v3", action: "signup" %}
{% spam_protection "hcaptcha" %}
```

A complete reCAPTCHA v2 form (`app/forms/contact.liquid`):

```liquid
---
name: contact
resource: contact
resource_owner: anyone
spam_protection:
  recaptcha_v2:
configuration:
  properties:
    email:
    message:
---
{% form %}
  <input type="email" name="{{ form_builder.fields.properties.email.name }}" required>
  <textarea name="{{ form_builder.fields.properties.message.name }}" required></textarea>
  {% spam_protection "recaptcha_v2" %}
  <button type="submit">Send</button>
{% endform %}
```

The reCAPTCHA keys are not set in a module manifest or in environment variables. Each instance holds its own, entered in the Integrations screen of the IIA admin, and they do not move when a site moves to a new instance. `hcaptcha` uses the platform's key and needs no setup. Only one reCAPTCHA version can be on per instance: the Insites reCAPTCHA page (docs.insites.io, read 3 December 2026) says turning on v2 turns off v3, and the reverse. So every reCAPTCHA form on an instance must use the version that is on there, in both its `spam_protection:` key and its tag. The reason, read from the IIA source and measured on a v6 production instance on 4 December 2026: the platform holds one site key and secret, and the Integrations screen replaces them when you turn on a version, so every form gets that key whatever its version. A form set to the other version cannot be submitted (see [gotchas](gotchas.md#spam-protection-not-validating), Cause 3).

## Filters

### hcaptcha Filter

The only CAPTCHA-checking filter. It takes the whole params hash and no arguments, and returns `true` or `false`. platformOS uses it as the body of an authorization policy, to protect a plain HTML form that posts to a page:

`app/authorization_policies/check_hcaptcha.liquid`:

```liquid
---
name: check_hcaptcha
redirect_to: /unauthorized
---
{{ context.params | hcaptcha }}
```

On a v6 production instance on 3 December 2026, `{{ context.params | hcaptcha }}` rendered `false` for a request with no token. There is **no reCAPTCHA filter**: `spam_protection`, `recaptcha_v3` and `recaptchav3` are all `undefined filter` on v6 (measured the same day). To check a reCAPTCHA token, post to a form configuration that has the `spam_protection:` key.

## Related Liquid Tags

### include

Reuse form components:

```liquid
{% include 'components/upload',
  name: 'product[image]',
  accept: 'image/*'
%}

{% include 'components/form-errors',
  object: product,
  field: 'title'
%}
```

### if/unless

Conditional form rendering based on user or params:

```liquid
{% if context.current_user %}
  <!-- Show form only to authenticated users -->
  <form>...</form>
{% endif %}

{% unless context.params.id %}
  <!-- Create form (no ID parameter) -->
{% else %}
  <!-- Update form (has ID parameter) -->
{% endunless %}
```

### assign/capture

Store form-related values:

```liquid
{% assign product_title = context.params.product.title %}
{% capture full_name %}
  {{ context.params.first_name }} {{ context.params.last_name }}
{% endcapture %}
```

### for

Iterate form arrays:

```liquid
{% for tag in context.params.tags %}
  Tag: {{ tag }}
{% endfor %}
```

## Command Tags (Validation)

Execute validation during form processing:

```liquid
{% graphql %}
  mutation CreateProduct($product: ProductInput!) {
    product_create(product: $product) {
      product { id title }
      errors
    }
  }
{% endgraphql %}
```

Use in check stage for form validation:

```yaml
check_queries:
  - name: validate_product
    query: check/validate_product.graphql
    result: validation_result
```

## Form-Related Endpoints

### JSON Endpoints

Create AJAX-compatible endpoints with `.json.liquid` extension:

```
/products/create.json.liquid
/products/123/update.json.liquid
/products/123/delete.json.liquid
```

Example implementation:

```liquid
{% comment %}products/create.json.liquid{% endcomment %}
{% graphql %}
  mutation CreateProduct($product: ProductInput!) {
    product_create(product: $product) {
      product { id title }
      errors
    }
  }
{% endgraphql %}

{% if graphql.errors %}
  {
    "success": false,
    "errors": {{ graphql.errors | json }}
  }
{% else %}
  {
    "success": true,
    "product": {{ graphql.product_create.product | json }}
  }
{% endif %}
```

### Form Action Endpoints

Standard form endpoints handle POST, PUT, DELETE:

```
POST /products -> Create
PUT /products/:id -> Update (via _method field)
DELETE /products/:id -> Delete (via _method field)
GET /products -> List/search
```

## See Also

- [Forms: Configuration](configuration.md)
- [Forms: Patterns](patterns.md)
- [Forms: Gotchas](gotchas.md)
- [Forms: Advanced Techniques](advanced.md)
