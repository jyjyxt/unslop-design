# Mint and Watermelon

[Home](../../README.md) | English · [简体中文](README.zh-CN.md) · [日本語](README.ja.md)

[Color palettes](../README.md) · [meta.yaml](meta.yaml)

Give a festival poster a mint ticket button and watermelon-pink accents. Set the date in yellow on the dark background. Keep pink graphics away from the button label.

## Example UI roles

![Mint and Watermelon](swatch.svg)

| Background | Surface | Text | Muted text | Button | Button label | Border | Decoration |
| --- | --- | --- | --- | --- | --- | --- | --- |
| `#073B4C` | `#0E4E63` | `#FFD166` | `#9BC5CE` | `#06D6A0` | `#073B4C` | `#4EA5BF` | `#EF476F` |

## Contrast on solid fills

- Text / background — 8.38∶1 (on surface — 6.36∶1)
- Muted text / background — 6.48∶1 (on surface — 4.93∶1)
- Label / button — 6.40∶1
- Border / background — 4.29∶1 (on surface — 3.26∶1)

Use `decoration` for ornament only. Recheck contrast after changing colors or adding images.

## Source palette

![Mint and Watermelon](palette.svg)

`#EF476F` · `#FFD166` · `#06D6A0` · `#118AB2` · `#073B4C`

`source_palette` keeps the original five inspiration colors; `example` maps contrast-checked UI roles. In `example`, `surface`, `text_muted` and `border` are added or adjusted outside `source_palette`. `#118AB2` is not assigned to a default UI role and remains optional for brand accents or illustrations.
