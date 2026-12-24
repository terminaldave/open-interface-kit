# Input Field

A reusable form field pattern with a visible label, optional supporting text, validation feedback, and disabled styling.

## Files
- `input.html` — semantic HTML examples.
- `input.css` — component styles.

## Installation
Copy `input.css` into your project and include it in your page:

```html
<link rel="stylesheet" href="input.css">
```

## Basic usage

```html
<div class="oik-field">
  <label class="oik-field__label" for="email">Email address</label>
  <input class="oik-field__control" id="email" name="email" type="email" autocomplete="email">
  <p class="oik-field__hint" id="email-hint">Use an address you can access.</p>
</div>
```

## Available classes
| Class | Purpose |
| --- | --- |
| `oik-field` | Wrapper for the label, control, and supporting text. |
| `oik-field__label` | Visible field label. |
| `oik-field__control` | Input or textarea base style. |
| `oik-field__hint` | Supporting or instructional text. |
| `oik-field__error` | Validation message. |
| `oik-field__control--textarea` | Larger, vertically resizable textarea. |

## States
- Default and hover
- Keyboard focus
- Invalid: add `aria-invalid="true"` and connect the error message with `aria-describedby`.
- Disabled: use the native `disabled` attribute.

## Accessibility
Always provide a visible `<label>` associated with the control using matching `for` and `id` values. Do not rely on placeholder text as the label. Connect hints and errors with `aria-describedby`; set `aria-invalid="true"` when the field has a validation error. Use the correct input `type` and autocomplete token where appropriate.

This component provides presentation only. Form validation, submission, and error logic belong to the application using it.

See [input.html](input.html) for more examples and the [project showcase](../../index.html) for a visual preview.
