# Button

A flexible button for primary actions, supporting actions, and lower-emphasis actions.

## Files
- `button.html` — semantic HTML examples.
- `button.css` — component styles.

## Installation
Copy `button.css` into your project and include it in your page:

```html
<link rel="stylesheet" href="button.css">
```

Then use the component classes:

```html
<button class="oik-button oik-button--primary" type="button">Save changes</button>
```

## Variants
| Class | Use |
| --- | --- |
| `oik-button--primary` | Main action in a section or flow. |
| `oik-button--secondary` | Supportive action with quieter visual weight. |
| `oik-button--outline` | Lower-emphasis action with a visible border. |

## Sizes
The default is medium. Add `oik-button--small` or `oik-button--large` alongside a variant class.

## Other options
- Add `oik-button--full` to fill the available container width.
- Use the native `disabled` attribute when an action is unavailable.
- Use `type="button"` for non-submit actions and `type="submit"` for form submission.

## Accessibility
Use a native `<button>` for actions and an `<a>` for navigation. Native buttons provide keyboard interaction without extra JavaScript. Keep the visible focus style, use a clear action label, and prefer the native `disabled` attribute over simulated disabled states.

## Customization
The component uses CSS custom properties for background, text, and border colors. Override them in your own stylesheet or modifier class.

See [button.html](button.html) for markup examples and the [project showcase](../../index.html) for a visual preview.
