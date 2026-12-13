# Ocean Blue and Red

[Home](../../README.md) | English · [简体中文](README.zh-CN.md) · [日本語](README.ja.md)

[Color palettes](../README.md) · [meta.yaml](meta.yaml)

Use navy for the itinerary and blue for the booking button. Keep red on small details such as the nose of an illustrated plane. Use a separate icon and text for cancellations.

## Example UI roles

![Ocean Blue and Red](swatch.svg)

| Background | Surface | Text | Muted text | Button | Button label | Border | Decoration |
| --- | --- | --- | --- | --- | --- | --- | --- |
| `#F1FAEE` | `#FFFFFF` | `#1D3557` | `#45617D` | `#457B9D` | `#FFFFFF` | `#6C93AB` | `#E63946` |

## Contrast on solid fills

- Text / background — 11.56∶1 (on surface — 12.36∶1)
- Muted text / background — 6.03∶1 (on surface — 6.44∶1)
- Label / button — 4.59∶1
- Border / background — 3.07∶1 (on surface — 3.28∶1)

Use `decoration` for ornament only. Recheck contrast after changing colors or adding images.

## Source palette

![Ocean Blue and Red](palette.svg)

`#E63946` · `#F1FAEE` · `#A8DADC` · `#457B9D` · `#1D3557`

`source_palette` keeps the original five inspiration colors; `example` maps contrast-checked UI roles. In `example`, `surface`, `text_muted`, `on_action` and `border` are added or adjusted outside `source_palette`. `#A8DADC` is not assigned to a default UI role and remains optional for brand accents or illustrations.
