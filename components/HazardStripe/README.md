# HazardStripe

A diagonal warning band at 45°, drawn entirely in CSS. Use it to cap the ends of banners and to close a screen along its bottom edge.

```html
<span class="kk-hazard" aria-hidden="true"></span>
```

| Modifier | Effect |
| --- | --- |
| `kk-hazard--reverse` | stripes lean the other way (45° instead of −45°) |
| `kk-hazard--secondary` | `secondary` stripes instead of `primary` |
| `kk-hazard--inverse` | black stripes on `primary` (sits inside a red bar) |
| `kk-hazard--thin` / `--thick` | 10px / 48px tall, pitch scaled to match |
| `kk-hazard--framed` | `frame` rules above and below with a black gap, like the bottom of a statement poster |

**Consumer provides:** an empty element, usually a `span` or `div`. Set the height with `height` or `--hazard-h`, and override the colours with `--kk-a` and `--kk-b`.

**Do** use it only at edges and as band ends. **Don't** put text on it, and don't stack more than two bands per screen. Always mark it `aria-hidden`.
