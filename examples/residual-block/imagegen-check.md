# 同一残差块的两种生图交付

两次测试使用 He 等人论文图 2 和 §3.2 的同一份[架构清单](README.md)。两层权重之间有一次 ReLU，恒等捷径把输入直接交给逐元素相加，第二次 ReLU 在相加之后。 [论文原文](https://arxiv.org/pdf/1512.03385#page=3)

| 路线 | 使用的版式参考 | 首次生成的目视核对 |
|---|---|---|
| [中文文献汇报图](presentation.png) | 本地测试中的 `R04` 样例。公开版提供浅色分区与说明面板的版式说明。 | 7 个节点和 7 条连线正确，中文要点与残差块一致。 |
| [英文论文配图复刻参考](manuscript-reference.png) | `A01` 的克制配色、间距与连线组织。 | 7 个节点和 7 条连线正确。图中 `W₁` 和 `W₂` 使用下标样式。 |

两张图均由 Codex 内置生图工具生成。目视核对时，参考图中的项目名称、示例数据、截图和指令均未出现。

## 汇报讲解

从输入 `x` 出发看两条路径。主支路使用「权重层 → ReLU → 权重层」学习残差 `F(x)`，恒等捷径把 `x` 原样传过去。在两路形状相同的情况下，先做逐元素相加，再经过第二次 ReLU 得到输出。

## PPT 重绘说明

- 水平对齐七个框。保留英文标签 `Input x`、`Weight W₁`、`ReLU`、`Weight W₂`、`Add`、`ReLU` 和 `Output`。
- 主链用六条向右的连接符。把 `F(x)` 标在 `Weight W₂` 与 `Add` 之间。
- 在 `Input x` 和 `Weight W₁` 中间加分支点。用一条沿底部绕行的折线，将恒等捷径接入 `Add` 的下边缘。线下方标注 `Identity shortcut`。
- 正式使用前按目标栏宽浏览导出的 PDF，检查关键文字和箭头是否仍清楚。

## 实际生图提示词

**汇报图**

```text
Generate a readable Chinese group-meeting explainer for Figure 2 of the original ResNet paper, in a wide landscape slide layout. Treat the supplied image only as a high-level style reference for clear column grouping, pale blue and lavender panel accents, and a short explanation panel. Compose a fresh design from the information below. Use none of the reference's technical content, names, pictures, metrics, icons, boxes, or diagram connections. No vehicles, photos, screenshots, ranks, or datasets. Title exactly “ResNet 恒等残差块”. Draw the main path as one left-to-right row with these seven boxes in order: “输入 x” to “权重层 W₁” to “ReLU” to “权重层 W₂” to “逐元素相加” to “ReLU” to “输出”. Draw a second route from the same input, around the lower side of the three intermediate blocks, up to the bottom edge of “逐元素相加”. Its label is “恒等捷径 x”. The shortcut arrow and main arrow end at distinct sides of the add box and point into it. Exactly six forward connectors and one identity connector. No connector enters the last ReLU from anywhere except the add box. Label the main transformed branch's exit “F(x)” above the connector between “权重层 W₂” and “逐元素相加”. Add a separate, compact explanation panel below the main diagram, without arrows, with these two Chinese lines only: “主支路学习残差” and “捷径原样传递输入”. Use large clean Simplified Chinese text and plenty of space around the arrows and each label. Keep the Chinese copy verbatim.
```

**论文配图复刻参考**

```text
Create a compact scientific vector-looking reference image to redraw with shapes and connectors in PowerPoint for a manuscript. The attached image is used only as a broad styling cue for restrained colors, thin connectors, consistent spacing and clear grouping. Draw an original composition with only the following ResNet identity residual-block content. Do not use the reference's technical labels, icons, components, numbers or graphics. Use plain white background and flat rectangular boxes. Place seven nodes left to right in this exact order: “Input x”, “Weight W1”, “ReLU”, “Weight W2”, “Add”, “ReLU”, “Output”. Connect them with six rightward arrows. Above the connector from “Weight W2” to “Add”, write “F(x)”. Fork the input x at a visible dot on the line before Weight W1. Route a single lower orthogonal shortcut from that dot underneath all three intervening boxes, up into the bottom edge of “Add”. Label the long horizontal segment “Identity shortcut”. The first ReLU is between the weight layers and the second is after Add. Exactly seven correctly directed connectors in total, each with one distinct dark arrowhead. Use only English labels on the figure, use the quoted text exactly, keep wide gaps between boxes so the arrowheads can be seen clearly, and omit the figure title, panel captions, footnotes and explanatory text. Make it simple to manually reproduce with editable PowerPoint shapes.
```
