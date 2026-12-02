# DataTable

A dense table for logs and case lists. The header is amber condensed text above a heavy `primary` rule, and the cells are `mono`.

```html
<div class="kk-tablewrap">
  <table class="kk-table">
    <thead><tr><th>Case</th><th class="num">Opened</th></tr></thead>
    <tbody><tr class="is-alert"><td>C-017</td><td class="num">2026.11.27</td></tr></tbody>
  </table>
</div>
```

- `.num` right-aligns a column and uses tabular figures.
- `tr.is-alert` tints a row with `primary-dark` and sets its text in `primary-hot`.
- Wrap the table in `kk-tablewrap` so it scrolls sideways on phones.
- **Consumer provides:** standard table markup. Put tags in status cells.
