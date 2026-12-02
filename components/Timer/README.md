# Timer

A countdown display: large `mono` digits that glow `primary-hot` inside a `primary` frame, with a kanji caption and mode tags.

```html
<div class="kk-timer" role="timer" aria-label="Time remaining 4 minutes 59 seconds">
  <div class="kk-timer__head">
    <span lang="ja">活動限界まで</span>
    <span class="kk-tag kk-tag--solid">Internal</span>
    <span class="kk-tag kk-tag--muted">External</span>
  </div>
  <div class="kk-timer__digits">04:59<small>:82</small></div>
</div>
```

- `is-critical` brightens the frame and blinks the digits. It stops blinking under reduced motion.
- **Consumer provides:** the formatted time (update it yourself, roughly every 10ms for hundredths), the kanji caption (活動限界まで "until activity limit", 残り時間 "time remaining") and an `aria-label`. Update the label at most once a second.
