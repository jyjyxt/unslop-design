# 瀑布流

[首页](../../../../README.zh-CN.md) | [English](README.md) · 简体中文 · [日本語](README.ja.md)

[布局](../../../README.zh-CN.md) · [meta.yaml](meta.yaml)

列宽相同，每张图紧接本列上一张图，相邻列的图片无须横向对齐。

![瀑布流的宽屏与窄屏布局](diagram.svg)

- **适用情形** — 适合没有严格先后顺序的图库。若图片有排名，改用[卡片网格](../card-grid/README.zh-CN.md)并标出名次。
- **窄屏调整** — 减少列数，按图片比例预留高度。减到一列时，沿用文档中的图片顺序。
- **检查方法** — 让一张竖图延迟加载，用 Tab 键逐张浏览。检查图片出现时内容是否跳动，焦点是否移出视口。

## 标准与最佳实践

- [响应式布局](../../../../guidance/best-practices/responsive-layout/README.zh-CN.md)
