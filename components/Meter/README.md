# Meter

A segmented level bar. `kk-gauge` wraps it with a label and a value.

```html
<div class="kk-gauge">
  <span class="kk-gauge__label">Internal power</span>
  <span class="kk-gauge__value">72%</span>
  <span class="kk-meter" style="--value:.72" role="meter"
        aria-valuenow="72" aria-valuemin="0" aria-valuemax="100" aria-label="Internal power"></span>
</div>
```

- Set `--value` from 0 to 1. Empty segments show in `primary-dark`.
- Fill modifiers are `--secondary`, `--go` and `--hot`. `--tall` makes the bar 32px with finer segments.
- **Consumer provides:** `--value` and the matching `aria-value*` attributes. Always show the number as text too.
