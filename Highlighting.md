This page gives a visually guided tour through the highlighting features of the vondark color scheme. It goes over the specific choices made given the [[Design]]. All the screenshots show [MacVim](https://macvim-dev.github.io/macvim/) GUI windows. The font is [Menlo](https://en.wikipedia.org/wiki/Menlo_%28typeface%29) normal 11pt.

## Intro

![Screenshot showing the standard Vim intro message.](https://raw.githubusercontent.com/ajvondrak/vondark/images/intro.png)

As soon as you start Vim, you can see the core highlight groups at work in the standard intro message.

* Normal text is light on a dark background (grey80 on grey10).
* The default cursor blinks, alternating the same foreground & background colors.
* The special keys `<Enter>` and `<F1>` are highlighted as *active text* in Material Blue Grey 500 (light).
* The end of buffer `~` markers are highlighted as *inactive text* in a medium grey (grey40). [`EndOfBuffer`](https://vimhelp.org/syntax.txt.html#hl-EndOfBuffer) is normally linked to [`NonText`](https://vimhelp.org/syntax.txt.html#hl-NonText), but the latter is treated as [special text](#special-text), whereas we want the EOB markers to command less attention.

## Special text

![Screenshot showing various special text scenarios, as well as visual mode.](https://raw.githubusercontent.com/ajvondrak/vondark/images/special-text.png)

Various forms of "special" text are highlighted in Material Blue Grey 500 (light). The same color is used for *active* highlighting actions, such as the various visual modes.

The screenshot shows:
* the [`NonText`](https://vimhelp.org/syntax.txt.html#hl-NonText) group highlighting the `@` markers at the end of the window and the `...` characters from [`'showbreak'`](https://vimhelp.org/options.txt.html#%27showbreak%27).
* the [`Conceal`](https://vimhelp.org/syntax.txt.html#hl-Conceal) group highlighting the specially-concealed "lambda" keyword, which shows as the blue-grey λ in the `:syn keyword lambda conceal cchar=λ` line.
* the [`Visual`](https://vimhelp.org/syntax.txt.html#hl-Visual) highlighting, which is also a good opportunity to show the [`ModeMsg`](https://vimhelp.org/syntax.txt.html#hl-ModeMsg) highlighting in the `-- VISUAL BLOCK --` message at the bottom of the window.

## Passive highlighting

![Screenshot showing the cursor line, cursor column, and color column.](https://raw.githubusercontent.com/ajvondrak/vondark/images/passive-highlighting.png)

Some lines & columns can be highlighted *passively* without the user making an overt selection (as in visual mode). These subdued stripes use a very dim grey20  background, allowing you to continue reading the text underneath. The screenshot shows the highlighting you get from [`'cursorline'`](https://vimhelp.org/options.txt.html#'cursorline') and [`'cursorcolumn'`](https://vimhelp.org/options.txt.html#%27cursorcolumn%27), which follow the line & column of the cursor. It also shows the [`'colorcolumn'`](https://vimhelp.org/options.txt.html#'colorcolumn'), which highlights a static column in the window.

![Screenshot of parentheses being matched.](https://raw.githubusercontent.com/ajvondrak/vondark/images/matchparen.png)

Bracket matching would conceptually fit the mold of this same passive highlighting. However, the normal passive grey (grey20) proves too hard to see when highlighting only a single character like a parenthesis. Instead, a brighter grey (grey40) is used.
