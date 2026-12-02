# TitleCard

The main title of a screen: a compressed serif in uppercase that glows phosphor, with a vertical kanji column beside its lower lines and a kanji kicker above.

```html
<p class="kk-kicker" lang="ja">第壱項</p>
<div class="kk-title">
  <h1 class="kk-title__lead">Cryptography</h1>
  <p class="kk-title__en">Incident<br>Review<br>Group</p>
  <p class="kk-title__jp" lang="ja" aria-hidden="true">暗号事<br>案審査</p>
</div>
<p class="kk-lede">…</p>
<p class="kk-note">…</p>
```

- `kk-title__lead` is the first line and spans the full width. Type scales with the card's width (`--kk-fit`, default `13cqw`, which fits a 12-letter line). Lower it for longer words: `style="--kk-fit:10cqw"`. `kk-title__en` holds the remaining lines, and the kanji column sits to its right.
- `kk-title__jp` is written vertically, right to left. Each `<br>` starts a new column, so `暗号事<br>案審査` reads 暗号事 in the right column, then 案審査.
- Follow the title with `kk-lede` (`body-lg`) and an optional `kk-note` in `secondary-text`.
- **Consumer provides:** 2–4 short English lines, a kanji restatement split into columns of equal length, and a kicker numbered with archaic numerals (第壱項, 第弐項).
- **Do** use it once per screen. **Don't** use it for more than four lines, and don't set the title in lowercase.
