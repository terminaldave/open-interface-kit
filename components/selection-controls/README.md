# Checkbox and Radio Controls

A lightweight, framework-agnostic selection-control pattern built with semantic HTML and CSS.

## Included
- Checkbox controls for selecting one or more options.
- Radio controls for choosing one option from a group.
- Checked, unchecked, and disabled examples.
- Supporting hint and error text.
- Visible keyboard focus styles.

## Files
- `selection-controls.html` — copy-ready markup examples.
- `selection-controls.css` — component styles.

## Usage

Import the stylesheet:

```html
<link rel="stylesheet" href="selection-controls.css">
```

Use a `fieldset` and `legend` to give related controls a shared accessible name. Each input should have an associated label. Checkbox inputs in the same group can share a name; radio inputs that belong to the same choice group must share a name and have distinct values.

For validation, set `aria-invalid="true"` on the relevant control and connect the explanatory message with `aria-describedby`. Do not rely on color alone to communicate an error.

Native inputs are intentionally retained so keyboard interaction and assistive-technology support work without custom JavaScript.

## Customization

Adjust the `accent-color`, spacing, typography, and focus outline in the stylesheet to match your product. Keep focus indicators visible and disabled states understandable.
