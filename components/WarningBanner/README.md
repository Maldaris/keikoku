# WarningBanner

The top strip of a screen. It has a hazard end, a boxed kanji tag, a red title bar and a hazard end inside the bar.

```html
<header class="kk-banner">
  <span class="kk-hazard" aria-hidden="true"></span>
  <span class="kk-banner__tag" lang="ja">警告</span>
  <span class="kk-banner__text">Statement 01 • Not yet published</span>
  <span class="kk-hazard kk-hazard--inverse" aria-hidden="true"></span>
</header>
```

**Consumer provides:** a tag of one or two kanji (警告 warning, 注意 caution, 緊急 emergency, 待機 standby) and a single line of status in sentence case. The CSS uppercases it.

- Below 600px the hazard ends drop out and the tag shrinks.
- Change `data-theme` on the banner to switch it to amber (`standby`) or green (`sync`).
- **Do** keep it to one per screen, at the very top. **Don't** wrap the text onto two lines. Shorten it instead.
