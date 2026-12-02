# HexGrid

A honeycomb display field of flat-topped hex cells. It lights a short path through the centre and fades to dark at the edges under a vignette.

```html
<div class="kk-hexgrid" role="img" aria-label="Status: statement 01 unpublished">
  <div class="kk-hexcol">
    <i class="kk-hex kk-hex--dim"></i>
    <i class="kk-hex"></i>
  </div>
  <div class="kk-hexcol">
    <i class="kk-hex kk-hex--live">Statement</i>
    <i class="kk-hex kk-hex--void"><span lang="ja">未発表</span></i>
  </div>
  …
</div>
```

- The grid is made of columns (`kk-hexcol`), and every even column is pushed down half a cell, so give each column the same number of cells.
- Size the cells with `--hex-w` on the grid (default `hex-w`, 72px).

| Cell | Look |
| --- | --- |
| `kk-hex` | resting, `primary-deep` |
| `--dim` | `primary-dark`, for the edges of the field |
| `--live` | `primary` fill, `ink` text |
| `--hot` | `primary-hot` centre glow |
| `--void` | black cell ringed in `primary`, for a kanji stamp. Wrap the text in a `span` |
| `--value` | large `mono` number. Combine it with `--live` |

- `kk-hexgrid--flat` removes the vignette.
- **Do** keep it decorative or summarising and give the grid a `role="img"` with a label. **Don't** use it as a data chart or for navigation.
