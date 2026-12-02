# InfoBar

An amber status strip of short facts, divided by slanted rules. It sits under the main content of a screen, above the final hazard band.

```html
<div class="kk-infobar">
  <a href="https://cirg.org">cirg.org</a>
  <span>21 members</span>
  <span>Data 2026.11.29</span>
</div>
```

- The CSS draws the dividers, so don't type `/`.
- Items share the width equally and wrap on narrow screens.
- Children can be `a` elements. They underline on hover.
- Uses `secondary`, which is amber in `alert` and `sync` and red in `standby`.
- **Consumer provides:** 2–5 items of no more than about 20 characters each.
