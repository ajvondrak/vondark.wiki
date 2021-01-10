This page gives a visually guided tour through the highlighting features of the vondark color scheme. It goes over the specific choices made given the [[Design]]. All the screenshots show [MacVim](https://macvim-dev.github.io/macvim/) GUI windows. The font is [Menlo](https://en.wikipedia.org/wiki/Menlo_%28typeface%29) normal 11pt.

## Intro

![Screenshot showing the standard Vim intro message.](https://raw.githubusercontent.com/ajvondrak/vondark/images/intro.png)

As soon as you start Vim, you can see the core highlight groups at work in the standard intro message.

* Normal text is light on a dark background (grey80 on grey10).
* The default cursor blinks, alternating the same foreground & background colors.
* The special keys `<Enter>` and `<F1>` are highlighted as *active text* in Material Blue Grey 500 (light).
* The end of buffer `~` markers are highlighted as *inactive text* in a medium grey (grey40). [`EndOfBuffer`](https://vimhelp.org/syntax.txt.html#hl-EndOfBuffer) is normally linked to [`NonText`](https://vimhelp.org/syntax.txt.html#hl-NonText), but the latter is treated as special text, whereas we want the EOB markers to command less attention.
