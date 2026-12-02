# Field

A labelled text input or textarea. It has a `primary` bottom rule, `mono` text and an optional kanji label.

```html
<label class="kk-field">
  <span class="kk-field__label">Case code <span lang="ja">案件番号</span></span>
  <input class="kk-input" id="case" value="C-017">
  <span class="kk-field__hint">Format C-000</span>
</label>
```

- Adding `is-error` to the field tints the input `primary-dark` and sets the hint in `primary-hot`. Also set `aria-invalid="true"`.
- `kk-input` also works on `textarea` and `select`. The input text is 16px, so mobile browsers won't zoom in on focus.
- **Consumer provides:** a label, a stable `id` and the hint or error text.
