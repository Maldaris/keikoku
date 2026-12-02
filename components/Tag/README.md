# Tag

A boxed label for status, category or a kanji stamp.

```html
<span class="kk-tag">Statement</span>
<span class="kk-tag" lang="ja">未発表</span>
```

| Modifier | Use |
| --- | --- |
| *(none)* | `primary-hot` outline: the default status |
| `--solid` | filled `primary`, `ink` text: critical |
| `--secondary` | amber or red counter-signal |
| `--go` / `--pattern` | approve / identified state; always pair with a word |
| `--muted` | inactive |
| `--hex` | black hex badge for use on a `primary` field, like 未発表 in a hex grid |

With `lang="ja"`, the tag switches to the `jp` face and stops uppercasing. **Consumer provides:** one to three words, or two to four kanji.
