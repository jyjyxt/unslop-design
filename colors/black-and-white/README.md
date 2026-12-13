# Black and White

[Home](../../README.md) | English · [简体中文](README.zh-CN.md) · [日本語](README.ja.md)

[Color palettes](../README.md) · [meta.yaml](meta.yaml)

Use lightness for hierarchy. Fill the main button with black and outline secondary buttons. Give selections a check mark so a gray fill is not the only cue.

## Example UI roles

![Black and White](swatch.svg)

| Background | Surface | Text | Muted text | Button | Button label | Border | Decoration |
| --- | --- | --- | --- | --- | --- | --- | --- |
| `#FFFFFF` | `#F4F4F4` | `#121212` | `#595959` | `#161616` | `#FFFFFF` | `#8C8C8C` | `#D5D5D5` |

## Contrast on solid fills

- Text / background — 18.73∶1 (on surface — 17.03∶1)
- Muted text / background — 7.00∶1 (on surface — 6.37∶1)
- Label / button — 18.10∶1
- Border / background — 3.36∶1 (on surface — 3.06∶1)

Use `decoration` for ornament only. Recheck contrast after changing colors or adding images.
