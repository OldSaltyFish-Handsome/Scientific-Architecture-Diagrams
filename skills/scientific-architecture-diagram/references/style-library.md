# 论文配图复刻版式参考库

这组图用于选择论文配图复刻参考的版式。按主图想表达的内容挑选类别，也可直接引用编号，例如 `W02`。

| 类别 | 适合表达 |
|---|---|
| [Pipeline](#pipeline) | 多阶段数据处理、工作流和推理路径。 |
| [Architecture](#architecture) | 网络子模块、特征走向和局部展开。 |
| [Framework](#framework) | 系统边界、模块分区和编排关系。 |
| [Fusion](#fusion) | 多模态对齐、交互和特征汇合。 |
| [Scene-based](#scene-based) | 场景布局、对象关系、三维或时序视图。 |
| [Training](#training) | 预训练、微调、监督和参数更新。 |

24 张图均按原发布文件保存。每张图的作者、论文、图号、DOI、原图地址和许可依据见 [逐图来源与署名清单](../assets/style/sources.csv)。CC BY 4.0 图件公开再分发时应保留相应署名、来源和许可链接，改绘时注明改动。 [CC BY 4.0 条款](https://creativecommons.org/licenses/by/4.0/)

## Pipeline

| 参考图 | 借鉴点 |
|---|---|
| [P05 影像 AI 的并列工作流](../assets/style/Pipeline/P05-s41467-024-51202-2-fig1.png) | 并列复用「数据、计算、结果」三种分区，用颜色和图标让读者快速比较两套流程。 |
| [P06 自动驾驶合成数据循环](../assets/style/Pipeline/P06-arxiv-2506.09042v3-fig1.png) | 左侧用环形箭头表达采集、生成和训练的循环，右侧用等宽图带分组展示不同类型的合成输出。 |
| [P07 实验室机器人的感知与操作流程](../assets/style/Pipeline/P07-s42004-025-01770-1-fig1.png) | 用设备示意图串起三块面板，定位、检查和推理用一致的图标编码，并在两端展示真实任务形态。 |
| [P08 世界模型的视频数据筛选流程](../assets/style/Pipeline/P08-arxiv-2511.00062v2-fig1.svg) | 把过滤规则收在一个纵向分区里，来源、预处理、标注和归档按固定阅读顺序排列。 |

## Architecture

| 参考图 | 借鉴点 |
|---|---|
| [A01 冻结骨干、适配器与局部分支](../assets/style/Architecture/A01-remotesensing-18-03658-fig2.png) | 用层叠矩形表现不同尺度的特征，把适配器内部的降维和升维放进右上局部图。 |
| [A04 全局与局部自适应卷积](../assets/style/Architecture/A04-remotesensing-18-00785-fig3.png) | 用虚线框分开局部特征、全局上下文和动态权重，示范三条并行分支如何汇合。 |
| [A06 GR00T N1 视觉语言与动作架构](../assets/style/Architecture/A06-arxiv-2503.14734-fig3.png) | 用颜色和堆叠 token 区分图像、文本、状态和动作，在主干标出冻结模块与重复的 DiT 块。 |
| [A07 多头 Mamba 的分层展开](../assets/style/Architecture/A07-drones-08-00671-fig2.png) | 总览中保持主数据流一眼可见，再分两级放大展示多头特征和四向扫描。 |

## Framework

| 参考图 | 借鉴点 |
|---|---|
| [W01 交通参与者轨迹预测系统](../assets/style/Framework/W01-s41467-026-75091-9-fig7.png) | 在首尾复用同一十字路口，用编号、粗箭头和两行布局串起注意、交互、预测与修正。 |
| [W02 交通场景初始化和诊断框架](../assets/style/Framework/W02-applsci-16-07622-fig2.png) | 以「信息约束、初始化、诊断与修正」分三栏，直观展示接口、输入边界和修复位置。 |
| [W04 车路协同数字孪生总览](../assets/style/Framework/W04-energies-14-05930-fig1.png) | 用道路、通信和云服务三层表达部署位置，帮助区分现场设备与后台模块。 |
| [W06 城市交通数字孪生的分层系统](../assets/style/Framework/W06-smartcities-09-00109-fig1.png) | 将用户反馈回路抬到上方，下方并列数据接入、事件仿真与结果展示，各层用浅色区块标识。 |

## Fusion

| 参考图 | 借鉴点 |
|---|---|
| [F01 激光雷达与相机的 BEV 交互](../assets/style/Fusion/F01-jimaging-11-00319-fig8.png) | 蓝色和橙色跟踪两种模态，用双向交叉注意力和交错体素展示融合发生的位置。 |
| [F02 置信度加权的跨模态融合](../assets/style/Fusion/F02-electronics-14-04186-fig3.png) | 将两路张量镜像排布，把查询、键和值的跨接和最终拼接显示在同一行。 |
| [F03 融合模型与单模态变体对照](../assets/style/Fusion/F03-remotesensing-15-01839-fig6.png) | 重复使用相同版式，通过淡化被关闭的支路解释两个模型变体的区别。 |
| [F04 引导式特征对齐与融合](../assets/style/Fusion/F04-applsci-15-10676-fig4.png) | 用小体块和算子节点标出投影对齐发生在注意力之前，以及三路输入如何变成一个输出。 |

## Scene-based

| 参考图 | 借鉴点 |
|---|---|
| [S01 路口车道图与预测轨迹](../assets/style/Scene-based/S01-sensors-26-04527-fig2.png) | 用左侧道路和车道图、右侧目标轨迹呼应场景输入输出，中间保留完整的数据流。 |
| [S02 道路几何与可行机动](../assets/style/Scene-based/S02-sensors-20-04703-fig1.png) | 在同一俯视道路内画出多车位置，以箭头颜色区分符合和违反道路约束的轨迹。 |
| [S06 用语义占据连接交通场景与生成分支](../assets/style/Scene-based/S06-arxiv-2412.05435v2-fig2.png) | 将路口 BEV、三维占据、视频帧与 LiDAR 点云画成不同介质，让空间表示的转换能顺着箭头读出来。 |
| [S07 SceneStreamer 的车辆状态与地图锚点](../assets/style/Scene-based/S07-arxiv-2506.23316-fig3.png) | 并排放置状态 token、路段的俯视示意和相对状态解码，突出离散地图索引如何落到真实几何位置。 |

## Training

| 参考图 | 借鉴点 |
|---|---|
| [T06 时序表征的预训练、对比学习与微调](../assets/style/Training/T06-sensors-24-07932-fig3.png) | 三块圆角区域容纳不同训练阶段，统一用立体特征块表示编码、重建和多通道特征。 |
| [T07 轻量视觉模型的蒸馏、剪枝与量化](../assets/style/Training/T07-s41467-025-59516-5-fig2.png) | 上排给出压缩步骤，下排按阶段展开模型的结构变化，保持高密度细节下的阅读顺序。 |
| [T08 机器人策略的仿真到实物学习](../assets/style/Training/T08-s41598-026-41735-5-fig1.png) | 用两块大面板区分表征学习和策略适配，以仿真、真实场景、轨迹和潜空间图示说明两域如何对应。 |
| [T09 孪生网络的对比预训练](../assets/style/Training/T09-sensors-26-04153-fig1.png) | 用三栏串起增强、双路编码和对比目标，中心对齐两路张量，单独标出停止梯度和反向更新。 |
