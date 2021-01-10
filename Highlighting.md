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

## Gutter

![Screenshot of the line number gutter in two different configurations. On the left, absolute and relative numbers are enabled, but not the cursor line. On the right, only absolute numbers are enabled, but so is the cursor line.](https://raw.githubusercontent.com/ajvondrak/vondark/images/gutter.png)

The left column of the window, often referred to as the "gutter", contains line numbers as well as other possible markers. The [`FoldColumn`](https://vimhelp.org/syntax.txt.html#hl-FoldColumn) highlighting is shown in the [Folds](#folds) section. The [`SignColumn`](https://vimhelp.org/syntax.txt.html#hl-SignColumn) highlighting is not shown. Typically it gets overwritten, such as by [vim-gitgutter](https://github.com/airblade/vim-gitgutter), but the default will be highlighted just like regular line numbers.

Line numbers themselves shouldn't draw that much attention, so they're highlighted as *inactive text* in a medium grey (grey40). This goes for both absolute and relative line numbers, as can be seen in the left vertical split of the screenshot. If [`'cursorline'`](https://vimhelp.org/options.txt.html#'cursorline') is enabled, the passive highlight (grey20) will extend into the gutter and the absolute/relative number will be (comparatively) emphasized using the normal foreground color (grey80), as can be seen in the right vertical split of the screenshot.

## Diff mode

![Screenshot showing all the different highlighting scenarios in diff mode.](https://raw.githubusercontent.com/ajvondrak/vondark/images/diff-mode.png)

Diff mode is like its own little microcosm of syntax highlighting, so we dip into the chromatic colors. All changes are passively highlighted in grey20 for emphasis, and deletions/changes/additions follow the traffic light red/yellow/green pattern. 🚦 Orange is used within changed lines to emphasize the altered text. In terms of the actual [[Color Palette]]:

* red is Material Red A400,
* yellow is Material Amber A400,
* green is Material Green 500 (light), and
* orange is Material Deep Orange 500 (light).

## Folds

![Screenshot of folds in various states with the fold column enabled for illustration.](https://raw.githubusercontent.com/ajvondrak/vondark/images/folds.png)

While many color schemes choose to draw attention to folds using loud highlighting, this never made sense to me. I use folds to **get rid** of things I don't want to see! I even go so far as to set a custom [`'foldtext'`](https://vimhelp.org/options.txt.html#'foldtext') that does away with all the extraneous text and just shows the first line of the fold completely unaltered. This setting is used in the screenshot, just to illustrate what I'm designing against.

Because of my strong feelings about folds, they're highlighted as *inactive text* in grey40. They're like comments (cf. the [Syntax](#syntax) section), but even dimmer. This makes them pretty low-contrast against the background, but that's intentional: they're designed to be less visible than any "real" text.

However, there's an unintrusive way to draw slightly more attention to folds, in case they're too subtle. The [`'foldcolumn'`](https://vimhelp.org/options.txt.html#%27foldcolumn%27), while arguably a form of [passive highlighting](#passive-highlighting), is important for noticing where you have folded text (especially if you pare down your `'foldtext'` like I have). As such, its highlighting is elevated to an *active* Material Blue Grey 500 (light). This has much better contrast, so it's easier to spot, but it still doesn't get in the way too much. The fold column is shown in the screenshot, but if it's disabled you'll just have the grey40 text. The column might also be easier to see if you enable line numbers alongside it (cf. the [Gutter](#gutter) section).

## Search

![Screenshot of the term "needle" being searched for in a lot of "haystack" text. It highlights the incremental search as well as the non-incremental results.](https://raw.githubusercontent.com/ajvondrak/vondark/images/search.png)

Though search is a form of active highlighting, using the standard Material Blue Grey 500 (light) isn't very distinctive. It's too easy to confuse with standard visual mode highlighting. It's also hard to distinguish [`'incsearch'`](https://vimhelp.org/options.txt.html#'incsearch') results from [`'hlsearch'`](https://vimhelp.org/options.txt.html#'hlsearch') results using only one color. You'd have to resort to formatting tricks, like bold vs normal font or inverting the foreground/background colors. But none of those tricks make the search as distinguishable as I'd like.

So instead, we give search a personality all its own using two of the chromatic shades: Material Deep Orange 500 (light) for the current incremental search and Material Amber A400 for the other results. Both types of result are also in bold. Applying these colors as backgrounds with the text inverted to grey10 gives the appearance of using a yellow highlighter, with a deeper orange for the active search. ✍️
