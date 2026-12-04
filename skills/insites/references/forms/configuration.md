# Forms Configuration

Insites forms use standard HTML `<form>` tags with several key configuration requirements to ensure security, proper parameter handling, and feature support.

## Basic Form Structure

All forms must use HTML `<form>` elements rather than Insites-specific tags. This provides full control and compatibility with standard web patterns.

```html
<form method="POST" action="/products">
  <!-- form fields here -->
</form>
```

## CSRF Token

CSRF protection is mandatory for all state-changing forms (POST, PUT, DELETE). Include the authenticity token as a hidden input field:

```html
<form method="POST" action="/products">
  <input type="hidden" name="authenticity_token" value="{{ context.authenticity_token }}">
  <input type="text" name="product[title]" placeholder="Product title">
  <button type="submit">Create</button>
</form>
```

**Important:** Without the authenticity token, `context.current_user` will be `null` during form processing, causing authentication to fail.

## Field Naming Conventions

Use bracket notation for field names to create nested parameter structures. This maps directly to `context.params` access:

```html
<!-- Bracket notation in HTML -->
<input type="text" name="product[title]">
<input type="text" name="product[description]">
<input type="number" name="product[price]">

<!-- Access in Liquid -->
{{ context.params.product.title }}
{{ context.params.product.description }}
{{ context.params.product.price }}
```

Complex nesting is supported:

```html
<input type="text" name="product[variant][0][sku]">
<input type="text" name="product[variant][0][size]">

<!-- Access -->
{{ context.params.product.variant[0].sku }}
{{ context.params.product.variant[0].size }}
```

## HTTP Method Override

HTML forms only support GET and POST natively. To send PUT or DELETE requests, use a hidden `_method` field:

```html
<!-- PUT request -->
<form method="POST" action="/products/{{ product.id }}">
  <input type="hidden" name="authenticity_token" value="{{ context.authenticity_token }}">
  <input type="hidden" name="_method" value="PUT">
  <input type="text" name="product[title]" value="{{ product.title }}">
  <button type="submit">Update</button>
</form>

<!-- DELETE request -->
<form method="POST" action="/products/{{ product.id }}">
  <input type="hidden" name="authenticity_token" value="{{ context.authenticity_token }}">
  <input type="hidden" name="_method" value="DELETE">
  <button type="submit">Delete</button>
</form>
```

## File Upload Setup

File uploads require two components: a schema definition with `upload` type and the upload component in your form.

### Schema Configuration

Define an upload field in your module's schema:

```yaml
name: product
fields:
  - name: title
    type: string
  - name: image
    type: upload
```

### Form Component

There is no upload component. The file goes to storage through a presigned upload, and the form saves only the resulting URL in the `upload` field: see [File Upload](README.md#file-upload) for the three steps (`property_upload_presigned_url`, a browser POST to `upload_url`, then `record_create` or `record_update` with the URL).

## Spam Protection

Spam protection has two parts, and a form needs both:

1. **The form's front matter turns verification on**: `spam_protection: { recaptcha_v2: }`, or `spam_protection: { recaptcha_v3: { action: signup, minimum_score: 0.5 } }` (`minimum_score` is optional, default 0.5). The platform checks the token when the form is posted to `/api/customizations`, and on failure re-renders the form with a 200 and saves nothing.
2. **The `{% spam_protection %}` tag only renders the widget** (the provider's script and the hidden `g-recaptcha-response` field). It verifies nothing on its own.

The tag without the front matter key protects nothing. Measured on a v6 production instance on 3 December 2026: a platform form with the tag and no `spam_protection:` key saved two posts whose token was blank. A plain HTML `<form>` posting to your own page has no form configuration to carry the key, so expect it to be unchecked unless an authorization policy checks it (see [api.md](api.md#hcaptcha-filter)); not measured.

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

The reCAPTCHA keys come from the instance's Integrations screen in the IIA admin, not from a module manifest or environment variables. Only one reCAPTCHA version can be on per instance: the Insites reCAPTCHA page (docs.insites.io, read 3 December 2026) says turning on v2 turns off v3, and the reverse. So every reCAPTCHA form on an instance must use the version that is on there, in both its `spam_protection:` key and its tag. The reason, read from the IIA source and measured on a v6 production instance on 4 December 2026: the platform holds one site key and secret, and the Integrations screen replaces them when you turn on a version, so every form gets that key whatever its version. A form set to the other version cannot be submitted (see [gotchas](gotchas.md#spam-protection-not-validating), Cause 3).

## Form Attributes

Common form attributes and their usage:

| Attribute | Value | Purpose |
|-----------|-------|---------|
| `method` | POST (default), GET | HTTP method for submission |
| `action` | URL path | Form submission endpoint |
| `enctype` | `multipart/form-data` | Required for file uploads |
| `novalidate` | Boolean flag | Disable browser validation |
| `autocomplete` | on/off | Enable/disable autocomplete |
| `target` | `_blank` | Open in new window |

## Form Methods

Override HTTP method for state-changing operations:

```html
<!-- Implicit POST (default) -->
<form action="/products">
  <!-- becomes POST /products -->
</form>

<!-- Explicit GET (for searches/filters) -->
<form method="GET" action="/products">
  <!-- becomes GET /products?q=value -->
</form>

<!-- PUT override -->
<form method="POST" action="/products/123">
  <input type="hidden" name="_method" value="PUT">
</form>

<!-- DELETE override -->
<form method="POST" action="/products/123">
  <input type="hidden" name="_method" value="DELETE">
</form>
```

## See Also

- [Forms: API Reference](api.md)
- [Forms: Patterns](patterns.md)
- [Forms: Gotchas](gotchas.md)
- [Forms: Advanced Techniques](advanced.md)
