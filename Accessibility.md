**The vondark color scheme is not explicitly designed for accessibility.**

However, it may be worth noting that the foreground/background contrast ratios for the basic syntax groups tend to be at least 4.5:1 ([WCAG 2.0](https://www.w3.org/TR/WCAG20/) level AA). There are some exceptions, like for `Statement` (4.33, AA only for large text) and `Error` (2.4, a complete failure). Several are above the AAA 7:1 ratio.

| Group        | Foreground | Background | Swatch                                                                   | Ratio | WCAG Level                                                 |
|--------------|------------|------------|--------------------------------------------------------------------------|-------|------------------------------------------------------------|
| `Normal`     | `#cccccc`  | `#1a1a1a`  | ![#cccccc on #1a1a1a](https://placehold.it/60x40/1a1a1a/cccccc?text=XXX) | 10.84 | [AAA     ](https://contrastchecker.com/?c=cccccc&b=1a1a1a) |
| `Comment`    | `#999999`  | `#1a1a1a`  | ![#999999 on #1a1a1a](https://placehold.it/60x40/1a1a1a/999999?text=XXX) |  6.11 | [AAA 18pt](https://contrastchecker.com/?c=999999&b=1a1a1a) |
| `Constant`   | `#ffc400`  | `#1a1a1a`  | ![#ffc400 on #1a1a1a](https://placehold.it/60x40/1a1a1a/ffc400?text=XXX) | 10.9  | [AAA     ](https://contrastchecker.com/?c=ffc400&b=1a1a1a) |
| `String`     | `#ffc400`  | `#333333`  | ![#ffc400 on #333333](https://placehold.it/60x40/333333/ffc400?text=XXX) |  7.91 | [AAA     ](https://contrastchecker.com/?c=ffc400&b=333333) |
| `Number`     | `#ff8a50`  | `#1a1a1a`  | ![#ff8a50 on #1a1a1a](https://placehold.it/60x40/1a1a1a/ff8a50?text=XXX) |  7.46 | [AAA     ](https://contrastchecker.com/?c=ff8a50&b=1a1a1a) |
| `Identifier` | `#6ec6ff`  | `#1a1a1a`  | ![#6ec6ff on #1a1a1a](https://placehold.it/60x40/1a1a1a/6ec6ff?text=XXX) |  9.27 | [AAA     ](https://contrastchecker.com/?c=6ec6ff&b=1a1a1a) |
| `Statement`  | `#2978ff`  | `#1a1a1a`  | ![#2978ff on #1a1a1a](https://placehold.it/60x40/1a1a1a/2978ff?text=XXX) |  4.33 | [AA 18pt ](https://contrastchecker.com/?c=2978ff&b=1a1a1a) |
| `PreProc`    | `#9a67ea`  | `#1a1a1a`  | ![#9a67ea on #1a1a1a](https://placehold.it/60x40/1a1a1a/9a67ea?text=XXX) |  4.56 | [AAA 18pt](https://contrastchecker.com/?c=9a67ea&b=1a1a1a) |
| `Type`       | `#80e27e`  | `#1a1a1a`  | ![#80e27e on #1a1a1a](https://placehold.it/60x40/1a1a1a/80e27e?text=XXX) | 10.86 | [AAA     ](https://contrastchecker.com/?c=80e27e&b=1a1a1a) |
| `Special`    | `#dc67ea`  | `#1a1a1a`  | ![#dc67ea on #1a1a1a](https://placehold.it/60x40/1a1a1a/dc67ea?text=XXX) |  5.94 | [AAA 18pt](https://contrastchecker.com/?c=dc67ea&b=1a1a1a) |
| `Underlined` | `#8eacbb`  | `#1a1a1a`  | ![#8eacbb on #1a1a1a](https://placehold.it/60x40/1a1a1a/8eacbb?text=XXX) |  7.27 | [AAA     ](https://contrastchecker.com/?c=8eacbb&b=1a1a1a) |
| `Error`      | `#cccccc`  | `#ff1744`  | ![#cccccc on #ff1744](https://placehold.it/60x40/ff1744/cccccc?text=XXX) |   2.4 | [FAIL    ](https://contrastchecker.com/?c=cccccc&b=ff1744) |
| `DiffAdd`    | `#80e27e`  | `#333333`  | ![#80e27e on #333333](https://placehold.it/60x40/333333/80e27e?text=XXX) |  7.88 | [AAA     ](https://contrastchecker.com/?c=80e27e&b=333333) |
| `DiffDelete` | `#ff1744`  | `#333333`  | ![#ff1744 on #333333](https://placehold.it/60x40/333333/ff1744?text=XXX) |  3.28 | [AA 18pt ](https://contrastchecker.com/?c=ff1744&b=333333) |
| `DiffChange` | `#ffc400`  | `#333333`  | ![#ffc400 on #333333](https://placehold.it/60x40/333333/ffc400?text=XXX) |  7.91 | [AAA     ](https://contrastchecker.com/?c=ffc400&b=333333) |
| `DiffText`   | `#ff8a50`  | `#333333`  | ![#ff8a50 on #333333](https://placehold.it/60x40/333333/ff8a50?text=XXX) |  5.42 | [AAA 18pt](https://contrastchecker.com/?c=ff8a50&b=333333) |
| `Visual`     | `#1a1a1a`  | `#8eacbb`  | ![#1a1a1a on #8eacbb](https://placehold.it/60x40/8eacbb/1a1a1a?text=XXX) |  7.27 | [AAA     ](https://contrastchecker.com/?c=1a1a1a&b=8eacbb) |
| `IncSearch`  | `#1a1a1a`  | `#ff8a50`  | ![#1a1a1a on #ff8a50](https://placehold.it/60x40/ff8a50/1a1a1a?text=XXX) |  7.46 | [AAA     ](https://contrastchecker.com/?c=1a1a1a&b=ff8a50) |
| `Search`     | `#1a1a1a`  | `#ffc400`  | ![#1a1a1a on #ffc400](https://placehold.it/60x40/ffc400/1a1a1a?text=XXX) | 10.9  | [AAA     ](https://contrastchecker.com/?c=1a1a1a&b=ffc400) |

Other combinations occur in the wild, such as `MatchParen` changing the background of some delimiter that may or may not be highlighted in a particular color. The relative contrast between separate syntax elements is also important (e.g., is `PreProc` sufficiently distinguishable from `Type`?). I have not checked these scenarios, so there may be several bad combinations. Even for the basic syntax above, colorblindness checks fail across the board.

The UI elements generally involve greys on top of greys, so the contrast will be much lower outside the bounds of basic syntax. This is done on purpose (e.g., I want `CursorLine` and `LineNr` to be less visible), but may obviously be unsuitable for certain visual needs.
