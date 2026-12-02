# Scanlines

Screen effects: CRT scanlines, an edge vignette, a flicker and a blink.

```html
<div class="kk-crt kk-vignette">…whole screen…</div>
<span class="kk-blink">● Transmitting</span>
```

| Class | Effect |
| --- | --- |
| `kk-crt` | 1px dark scanlines every 3px over the element (`::after`) |
| `kk-vignette` | darkens the edges (`::before`) |
| `kk-flicker` | an occasional brightness dip. Use it on one title at most |
| `kk-blink` | a hard 1s blink, for critical states only |
| `kk-glow` / `kk-glow-primary` | phosphor or signal text glow |

- Both animations stop under `prefers-reduced-motion`.
- Put `kk-crt` and `kk-vignette` on a wrapper, never on a `kk-panel`, `kk-btn` or `kk-hexgrid`, because those already use their pseudo-elements.
