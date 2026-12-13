# Cream and Crimson

[Home](../../README.md) | English · [简体中文](README.zh-CN.md) · [日本語](README.ja.md)

[Color palettes](../README.md) · [meta.yaml](meta.yaml)

Put navy listings and a crimson ticket button on a cream program page. Use pale blue around the poster. In a long list of performances, fill only the booking button for the selected date.

## Example UI roles

![Cream and Crimson](swatch.svg)

| Background | Surface | Text | Muted text | Button | Button label | Border | Decoration |
| --- | --- | --- | --- | --- | --- | --- | --- |
| `#FDF0D5` | `#FFF9EC` | `#003049` | `#3B5E73` | `#C1121F` | `#FDF0D5` | `#96876C` | `#669BBC` |

## Contrast on solid fills

- Text / background — 12.25∶1 (on surface — 13.18∶1)
- Muted text / background — 6.13∶1 (on surface — 6.60∶1)
- Label / button — 5.51∶1
- Border / background — 3.11∶1 (on surface — 3.35∶1)

Use `decoration` for ornament only. Recheck contrast after changing colors or adding images.

## Source palette

![Cream and Crimson](palette.svg)

`#780000` · `#C1121F` · `#FDF0D5` · `#003049` · `#669BBC`

`source_palette` keeps the original five inspiration colors; `example` maps contrast-checked UI roles. In `example`, `surface`, `text_muted` and `border` are added or adjusted outside `source_palette`. `#780000` is not assigned to a default UI role and remains optional for brand accents or illustrations.
