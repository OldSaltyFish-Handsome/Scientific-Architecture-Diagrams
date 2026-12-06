# 轨迹条件视频预测示意图

这是固定的合成测试样例。图中的视频和轨迹图标均为示意，结构采用六个节点。示例只指定条件输入如何流向输出，融合算子与输出头的内部实现留给实际方法定义。

![轨迹条件视频预测生图预览](diagram.png)

## 架构清单与 PPT 重绘

使用宽画布，按示例约 `2.15:1` 的比例。在 PPT 上用三个浅色分区框，左侧约四分之一画布放输入，中间约四分之一放编码器，右侧放融合与输出。两条输入分居上下两行，两个编码器与相应输入同高。融合与输出位于两行中间。先画背景分区，再画六个节点，最后添加箭头和英文标签。

| 起点标签 | 终点标签 | 连接方式 |
|---|---|---|
| RGB Frames | Video Encoder | 上排水平实线向右。 |
| Trajectory | Motion Encoder | 下排水平实线向右。 |
| Video Encoder | Feature Fusion | 自上向右下，进入融合框左侧上端。 |
| Motion Encoder | Feature Fusion | 自下向右上，进入融合框左侧下端。 |
| Feature Fusion | Future Frames | 水平实线向右。 |

三个分区标题依次为 `Inputs`、`Encoding`、`Prediction`。上排输入和输出可各用两张叠放的小画框做图标。轨迹可用一条曲线和三个点表示。编码器的叠层图标表达抽象特征处理，图注无需从中推断层数。

## 本次核对

内置生图工具返回了 `1838 × 856` 的 PNG。第一张图目视核对通过，6 个节点标签和 3 个分区标题拼写正确，5 条箭头的端点和方向与表格一致。这是一次操作验证。PPT 由组员复刻的用时及论文栏宽下的可读性留待测试。

## 实际生图提示词

```text
Create one publication-style architectural diagram for PowerPoint redraw. Wide horizontal canvas, warm white background, charcoal typography and thin dark strokes. Use three subtle panels with understated headers “Inputs”, “Encoding”, and “Prediction”. Six boxes total. Top left box “RGB Frames” with a small abstract two-frame pictogram, directly to its right box “Video Encoder”. Bottom left box “Trajectory” with a simple curve and three marked points, directly to its right box “Motion Encoder”. Both encoder boxes are within Encoding. On the right, place “Feature Fusion” and then “Future Frames” within Prediction, vertically centered between the two input rows. Put pictograms in separate space above their labels so they do not overlap text. Draw exactly these five clearly tipped directed arrows: RGB Frames → Video Encoder; Trajectory → Motion Encoder; Video Encoder → Feature Fusion; Motion Encoder → Feature Fusion; Feature Fusion → Future Frames. The encoder arrows terminate at two distinct points on the left edge of Feature Fusion. Do not connect the two rows at any other point. All text spelled exactly as quoted, no subtitle, no caption, no extra annotation, no gradient, no shadows. Use consistent softly colored fills and generous horizontal gutters for the five arrows. Aim for a simple scholarly method overview with no photorealistic imagery and no decorative embellishments.
```
