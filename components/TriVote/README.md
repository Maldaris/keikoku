# TriVote

Three deciding units shown side by side, each with a kanji verdict, plus a result row. Use it for consensus, approvals and multi-party checks.

```html
<div class="kk-vote">
  <div class="kk-vote__unit kk-vote__unit--yes">
    <span class="kk-vote__name">Reviewer 1</span>
    <span class="kk-vote__verdict" lang="ja">承認</span>
    <span>Approve</span>
  </div>
  … two more units …
  <div class="kk-vote__result"><span>Majority 2 / 3</span><span class="kk-lamp kk-lamp--on">Disclosure approved</span></div>
</div>
```

- Unit states are `--yes` (`signal-go`), `--no` (`primary`), `--pending` (dashed, muted) and none (neutral).
- Every verdict carries an English word under the kanji, so colour is never the only signal.
- The units stack in one column below 420px.
- **Consumer provides:** exactly three units and their names. Use the word pairs 承認 / Approve, 否決 / Reject and 審議中 / Deliberating.
