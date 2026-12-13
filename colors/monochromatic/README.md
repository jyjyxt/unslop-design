# Monochromatic

[Home](../../README.md) | English · [简体中文](README.zh-CN.md) · [日本語](README.ja.md)

[Color palettes](../README.md) · [meta.yaml](meta.yaml)

Vary the lightness and saturation of one hue across backgrounds, text and controls. Preview adjacent areas in grayscale. If an edge disappears, increase the lightness difference or add a divider.

## Example UI roles

![Monochromatic](swatch.svg)

| Background | Surface | Text | Muted text | Button | Button label | Border | Decoration |
| --- | --- | --- | --- | --- | --- | --- | --- |
| `#EEF4FF` | `#FFFFFF` | `#102654` | `#425B8C` | `#204EAB` | `#FFFFFF` | `#6F8CC2` | `#9DBDFF` |

## Contrast on solid fills

- Text / background — 13.33∶1 (on surface — 14.71∶1)
- Muted text / background — 6.12∶1 (on surface — 6.76∶1)
- Label / button — 7.67∶1
- Border / background — 3.06∶1 (on surface — 3.38∶1)

Use `decoration` for ornament only. Recheck contrast after changing colors or adding images.
