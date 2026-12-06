# Scientific Architecture Diagrams

一个用于科研模型架构图的 Codex Skill。**文献汇报图**用中文说明论文的方法和关键细节。**论文配图复刻参考**用精炼的英文标签组织图面，方便用 PowerPoint 重画。两条路线均调用当前 Codex 会话中的生图工具。

## 安装

需要能够使用技能的 Codex 会话。执行生图时，该会话还需要提供生图工具。

### macOS 或 Linux

```bash
git clone https://github.com/OldSaltyFish-Handsome/Scientific-Architecture-Diagrams.git
cd Scientific-Architecture-Diagrams
mkdir -p ~/.agents/skills
cp -Ri skills/scientific-architecture-diagram ~/.agents/skills/
```

### Windows PowerShell

```powershell
git clone https://github.com/OldSaltyFish-Handsome/Scientific-Architecture-Diagrams.git
Set-Location Scientific-Architecture-Diagrams
$skillDirectory = Join-Path $env:USERPROFILE ".agents/skills"
New-Item -ItemType Directory -Force $skillDirectory | Out-Null
Copy-Item -Recurse "./skills/scientific-architecture-diagram" $skillDirectory
```

如果只在某个项目使用，把完整的 `scientific-architecture-diagram` 文件夹复制到目标项目的 `.agents/skills/` 下。打开一个新的 Codex 会话，输入 `$scientific-architecture-diagram` 选择技能。

也可从 [GitHub Releases](https://github.com/OldSaltyFish-Handsome/Scientific-Architecture-Diagrams/releases) 下载 ZIP，解压后按上述目录放置技能文件夹。

## 调用示例

**文献汇报图**

> 用 $scientific-architecture-diagram 按 https://arxiv.org/abs/1512.03385 的图 2 和 §3.2 生成一张组会用的残差块讲解图。用中文标清主支路、恒等捷径和相加后的 ReLU，附讲解和出处。

**论文配图复刻参考**

> 用 $scientific-architecture-diagram 画一张论文配图参考，我要用 PPT 重画。RGB Frames 和 Trajectory 分别进入 Video Encoder 和 Motion Encoder，再汇入 Feature Fusion，输出 Future Frames。保留这些英文标签，附 PPT 重绘说明。

## 参考库与测试

- [文献汇报版式说明](skills/scientific-architecture-diagram/references/presentation-style-library.md) 提供 5 种布局。也可以在对话中上传你有权使用的参考图。
- [论文配图复刻参考库](skills/scientific-architecture-diagram/references/style-library.md) 包含 24 张 CC BY 4.0 图件，分为 Pipeline、Architecture、Framework、Fusion、Scene-based 和 Training 六类。[图件来源与署名清单](skills/scientific-architecture-diagram/assets/style/sources.csv)
- [配对生图测试](examples/residual-block/imagegen-check.md) 用同一个 ResNet 残差块生成两种图。[复测用例](evals/README.md)

参考图只用于借鉴样式和布局。新图的模型结构、文字、数值和示例素材依据当前任务重新设计。公开再分发参考图时，请保留对应署名、出处和许可。
