# Cocoa and Caramel

[Home](../../README.md) | English · [简体中文](README.zh-CN.md) · [日本語](README.ja.md)

[Color palettes](../README.md) · [meta.yaml](meta.yaml)

Set a café menu in cocoa brown on cream, with a caramel order button. Use gold for ornaments around the menu. Align prices in dark text so they are easy to compare.

## Example UI roles

![Cocoa and Caramel](swatch.svg)

| Background | Surface | Text | Muted text | Button | Button label | Border | Decoration |
| --- | --- | --- | --- | --- | --- | --- | --- |
| `#FFE6A7` | `#FFF5D6` | `#432818` | `#6E4932` | `#99582A` | `#FFFFFF` | `#9E7A45` | `#BB9457` |

## Contrast on solid fills

- Text / background — 11.01∶1 (on surface — 12.40∶1)
- Muted text / background — 6.43∶1 (on surface — 7.24∶1)
- Label / button — 5.55∶1
- Border / background — 3.22∶1 (on surface — 3.62∶1)

Use `decoration` for ornament only. Recheck contrast after changing colors or adding images.

## Source palette

![Cocoa and Caramel](palette.svg)

`#6F1D1B` · `#BB9457` · `#432818` · `#99582A` · `#FFE6A7`

`source_palette` keeps the original five inspiration colors; `example` maps contrast-checked UI roles. In `example`, `surface`, `text_muted`, `on_action` and `border` are added or adjusted outside `source_palette`. `#6F1D1B` is not assigned to a default UI role and remains optional for brand accents or illustrations.
