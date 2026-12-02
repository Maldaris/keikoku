# Readout

A single large figure with an English label and a kanji label: one key number per box.

```html
<div class="kk-readout">
  <span class="kk-readout__label">Sync ratio <span lang="ja">同調率</span></span>
  <span class="kk-readout__value">41.3<small>%</small></span>
</div>
```

- The value is set in `mono` with `primary-hot` and a `glow-primary` glow. Put the unit in a `<small>`.
- `kk-readout--secondary` sets the figure in amber with no glow, for numbers that are informational rather than live.
- Lay readouts out in a grid with `repeat(auto-fit,minmax(180px,1fr))`.
- **Consumer provides:** the label, an optional kanji label and a pre-formatted value. Pad codes to two digits (`07`).
