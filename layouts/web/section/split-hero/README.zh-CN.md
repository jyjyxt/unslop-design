# 左右分栏首屏

[首页](../../../../README.zh-CN.md) | [English](README.md) · 简体中文 · [日本語](README.ja.md)

[布局](../../../README.zh-CN.md) · [meta.yaml](meta.yaml)

在宽视口里，页面的开头区块分成两栏。一栏提供主信息和操作入口，另一栏放插图、演示或其他辅助内容。

![左右分栏首屏的宽屏与窄屏布局](diagram.svg)

- **适用情形** — 适合访客需要对照示例理解主张的页面。只有一句说明和一个操作时，[居中首屏](../centered-hero/README.zh-CN.md)更紧凑。
- **窄屏调整** — 先放标题与主操作，再放辅助材料。若操作需要参考数据，相关数据应在操作前可见。
- **检查方法** — 在手机上从头往下读。如果演示排在按钮之后，读到按钮时能否判断点击会发生什么？

## 真实案例

| 案例 | 视觉风格 | 桌面首屏的辅助内容 | 窄屏截图（390 × 844） |
| --- | --- | --- | --- |
| [Vite](../../../../references/web/vite/README.zh-CN.md) | [技术感](../../../../visual-styles/technical/README.zh-CN.md) | 分层技术示意图补充产品介绍。 | 标题和操作按钮居中，截图中未见技术示意图。 |
| [Hono](../../../../references/web/hono/README.zh-CN.md) | [极简](../../../../visual-styles/minimal/README.zh-CN.md) | 简短代码示例与主标题并排展示。 | 产品介绍和安装命令居中，下方紧接功能卡片。 |
| [Bun](../../../../references/web/bun/README.zh-CN.md) | [俏皮](../../../../visual-styles/playful/README.zh-CN.md) | 吉祥物和大字标题为性能对比定调。 | 产品介绍、安装命令和主要操作排在性能对比之前。 |

## 标准与最佳实践

- [响应式布局](../../../../guidance/best-practices/responsive-layout/README.zh-CN.md)
