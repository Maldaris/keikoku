# Panel

A framed container with `primary` corner brackets, a header strip holding a code, a title and a kanji label, and a body.

```html
<section class="kk-panel">
  <header class="kk-panel__head">
    <span class="kk-panel__code">01</span>
    <h3>Disclosure window</h3>
    <span class="kk-panel__jp" lang="ja">開示</span>
  </header>
  <div class="kk-panel__body">…</div>
</section>
```

- `kk-panel--alert` fills the header strip with `primary` and outlines the panel in `primary`.
- `kk-panel--cut` cuts two corners at `cut-lg` instead of drawing brackets. Its children get the panel fill.
- The panel's `::before` and `::after` draw the brackets, so put `kk-crt` on a wrapper rather than on the panel itself.
- **Consumer provides:** the heading level that fits the page, a two-digit code and any body content.
- **Do** keep one alert panel per screen.
