KEIKOKU (警告, "warning") is a CSS library for building screens that look like late-90s anime command-centre displays: hazard bands, compressed serif titles with a kanji column beside them, red hex displays, amber status bars and glowing phosphor text on black. It is plain CSS with no JavaScript. Every class starts with `kk-`.

The look draws on Evangelion's on-screen UI but contains none of its marks. Do not add the show's logos, the NERV fig leaf, character names or unit names to work built on this system.

## Setup

- Load `tokens.css`, then `components/bundle.css`. The bundle imports its Google Fonts itself.
- Put `class="kk"` on the root (or `<body>`). It sets the `bg-000` ground, `phosphor` ink and the `body` face.
- Choose the signal colour with `data-theme` on any element: `alert` (red, the default), `standby` (amber) or `sync` (green). Themes nest, so one alert panel can sit on a standby page.
- Mark Japanese with `lang="ja"`. Tags and labels switch to the `jp` face through `:lang(ja)`.

## Voice and copy

- **Terse and official.** Write like a classified notice: `STATEMENT 01 • NOT YET PUBLISHED`, `ADVISES ON DISCLOSURE, COMMUNICATION AND RESILIENCE`. Use no exclamation marks, no "we're excited", and no emoji.
- **Uppercase is set by CSS.** Write copy in normal case and let `kk-cond`, banner, label and micro styles uppercase it, so screen readers don't spell it out.
- **Pair English with kanji.** A title gets a vertical kanji column, a banner gets a kanji tag (警告, 注意, 緊急), and a status gets a kanji verdict (承認 approve, 否決 reject, 未発表 unpublished, 待機 standby). The kanji restates the English and never replaces it.
- **Number with archaic numerals in kickers:** 第壱項, 第弐項, 第参項 (item 1, 2, 3). Use two-digit Arabic codes elsewhere: `01`, `02`.
- **Write dates as `2026.11.29`** and times as `04:59:82`, always in `mono`. Prefix data with a short label: `DATA 2026.11.29`, `21 MEMBERS`.
- **Separators:** use `•` inside a banner line and a slanted rule between info-bar items (drawn by `kk-infobar`, not typed).

## Colour

- The ground is always `bg-000`, pure black. Panels use `bg-100` and header rows `bg-200`. There is no light mode, because the look depends on the dark ground.
- Each theme has one signal hue, `primary`, in four steps. `primary-hot` is for the brightest cell and for coloured text. `primary` is for fills and stripes. `primary-deep` is for resting cells. `primary-dark` is for dim cells and empty segments.
- `secondary` is the counter-signal: amber in `alert` and `sync`, red in `standby`. Keep it for the info bar, notes (`secondary-text`) and secondary buttons.
- Text on any filled colour is `ink`, never white. Text on black is `phosphor` for titles, `phosphor-dim` for body copy and `muted` for labels. Every pair meets 4.5:1.
- `signal-go`, `signal-pattern` and `signal-unit` are state colours. Always show them with a word (承認 / NOMINAL / PATTERN BLUE), never as colour alone. Use at most one of them per screen besides `primary`.
- Large areas stay black. Colour arrives in bands (banner, info bar, hazard) and in the hex field, not as tinted backgrounds behind text.

## Type

- **`display`** (Noto Serif Display, weight 800, compressed with `font-stretch:72%`) is for titles only, in uppercase with phosphor glow. Use `display-xl` once per screen.
- **`jp`** (Noto Serif JP 900) is for kanji columns, tags and verdicts. Set columns with `kk-vertical` or `.kk-title__jp`.
- **`cond`** (Barlow Condensed 700) is for every label, button, banner and bar, always in uppercase with positive tracking (`banner` .02em, `label` .04em, `micro` .06em).
- **`body`** (Barlow Semi Condensed) is for running text: `body-lg` for ledes and `body` inside panels.
- **`mono`** (Share Tech Mono) is for every number a person reads as data: readouts, timers, tables, inputs and dates.
- The smallest size is `micro`, 13px. Line height is tight on display (.86) and comfortable on body (1.5).

## Shape and layout

- **Corners are square** (`radius-none`) or cut on the diagonal (`cut-sm` on buttons, `cut-lg` on `kk-panel--cut`). Never round them. `radius-lamp` is only for status lamps.
- **Rules carry the structure:** use `hair` for edges, `frame` for brackets and banners, and `rule-heavy` under table heads. Panels mark two opposite corners with `primary` brackets.
- **A screen is built as stacked bands:** a banner on top, the title card and a display field in the middle, the info bar below it and a hazard band at the very bottom. See the *Statement poster* preview.
- **Hazard stripes** run at 45° with a pitch of `stripe-pitch`. Use them at edges and band ends, never behind text.
- **Hex fields** are flat-topped with `hex-w` cells. Light a short path through the middle (`--hot`, `--live`) and let the edges fall to `--dim` under the vignette.
- **Spacing steps:** use `space-4` for page gutters, `space-6` between panels and `space-12` between poster sections.

## Glow, scanlines and motion

- Titles and kickers use `glow-phosphor`, and readouts and timers use `glow-primary`. Use glow on text only. Nothing casts a drop shadow.
- Put `kk-crt` on a wrapper to lay scanlines over a whole screen. Add `kk-vignette` to darken the edges. Do not put either on an element whose own `::before` or `::after` is already in use (`kk-panel`, `kk-btn`, `kk-hexgrid`).
- Motion is limited to `kk-blink` (critical states only) and `kk-flicker` (one title at most). Both stop under `prefers-reduced-motion`.

## Iconography

- KEIKOKU has no icon font. Use kanji tags, hex cells, hazard bands, lamps and two-digit codes instead.
- If an icon is unavoidable, use a single-weight geometric outline drawn in `currentColor` at the `frame` stroke weight. Never use emoji.

## Focus and accessibility

- The focus ring is a solid 2px `primary-hot` outline at a 3px offset (`phosphor` on buttons), which shows on every ground.
- Controls are at least 44px tall, except `kk-btn--sm` (32px), which is only for dense toolbars.
- Vertical kanji columns are decorative restatements. Give them `aria-hidden="true"` when the English beside them says the same thing.
