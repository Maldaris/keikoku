# Button

A command button with two corners cut on the diagonal at `cut-sm`. The label is condensed uppercase.

```html
<button class="kk-btn">Publish statement</button>
<button class="kk-btn kk-btn--secondary">Save draft</button>
<button class="kk-btn kk-btn--ghost">Cancel</button>
```

| Variant | Use |
| --- | --- |
| *(none)* | `primary` fill, `ink` text: the main action, one per view |
| `--secondary` | counter-signal fill |
| `--ghost` | `primary` outline on black: cancel and other low-emphasis actions |
| `--sm` | 32px tall, for dense toolbars only |

- `:disabled` or `aria-disabled="true"` greys the button out.
- The shape is drawn on `::before`/`::after`, so the focus outline stays a plain rectangle and is never clipped.
- Works on `<button>` and `<a>`. The rows show the `alert`, `standby` and `sync` themes.
