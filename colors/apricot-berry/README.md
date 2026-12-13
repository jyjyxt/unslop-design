# Apricot and Berry

[Home](../../README.md) | English · [简体中文](README.zh-CN.md) · [日本語](README.ja.md)

[Color palettes](../README.md) · [meta.yaml](meta.yaml)

Pair an apricot recipe page with a berry-colored save button. Use rose for fruit illustrations. Keep ingredient quantities and cooking times in dark burgundy.

## Example UI roles

![Apricot and Berry](swatch.svg)

| Background | Surface | Text | Muted text | Button | Button label | Border | Decoration |
| --- | --- | --- | --- | --- | --- | --- | --- |
| `#F9DBBD` | `#FDF0E2` | `#450920` | `#73374B` | `#A53860` | `#FFFFFF` | `#9C7564` | `#DA627D` |

## Contrast on solid fills

- Text / background — 12.11∶1 (on surface — 14.27∶1)
- Muted text / background — 6.69∶1 (on surface — 7.88∶1)
- Label / button — 6.30∶1
- Border / background — 3.09∶1 (on surface — 3.64∶1)

Use `decoration` for ornament only. Recheck contrast after changing colors or adding images.

## Source palette

![Apricot and Berry](palette.svg)

`#F9DBBD` · `#FFA5AB` · `#DA627D` · `#A53860` · `#450920`

`source_palette` keeps the original five inspiration colors; `example` maps contrast-checked UI roles. In `example`, `surface`, `text_muted`, `on_action` and `border` are added or adjusted outside `source_palette`. `#FFA5AB` is not assigned to a default UI role and remains optional for brand accents or illustrations.
