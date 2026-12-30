# bloodpastel

A tiny [`pastel`](https://github.com/sharkdp/pastel) clone written in
[Blood](https://blood-lang.org/), the pre-alpha systems language from Anomaly
(the OpenCode team). Built on 2026-12-30 against **Blood 0.0.28**. Blood is
early pre-alpha with no backward compatibility, so expect this code to need
changes as the language moves.

## Usage

```
bloodpastel COLOR...              show swatch + hex/rgb/hsl
bloodpastel lighten COLOR AMOUNT  mix toward white (0..1 or %)
bloodpastel darken COLOR AMOUNT   mix toward black
bloodpastel mix A B [RATIO]       blend two colors (default 0.5)
bloodpastel gradient A B N        N steps from A to B
--help / --version
```

COLOR is `#rgb`, `#rrggbb`, `rgb(r,g,b)`, `hsl(h,s%,l%)`, or one of ~35 basic
CSS color names (red, teal, gold, skyblue, ...). Every result prints an ANSI
truecolor swatch followed by hex, rgb and hsl forms, so conversion is just
showing a color in another notation.

```sh
bloodpastel '#ff8000' teal 'hsl(120,100%,25%)'
bloodpastel lighten '#336699' 20%
bloodpastel gradient red blue 8
```

## Limits, honestly

- No alpha channel, no Lab/LCh/HSV, no color-vision simulation, no picking
  colors from the screen — all things the original pastel does.
- Lighten/darken mix toward white/black in RGB space; the original adjusts
  HSL lightness, so results differ slightly.
- Named colors are a small hand-written table, not the full CSS list.

## Build

```sh
blood check
blood test
blood build -o ./bloodpastel   # 203 KB on Linux x86-64
```

## License

MIT
