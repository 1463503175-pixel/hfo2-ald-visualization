# 氧化铪深沟道 ALD 三维科研动画
## HfO₂ Atomic Layer Deposition in Deep Trenches

本项目以真实实验型 ALD 装置的公开结构资料为参考，使用三维原子/分子模型可视化展示氧化铪沉积过程。从晶圆准备和装载至 TDMAH 脉冲、第一次氮气吹扫、水半反应、第二次氮气吹扫，再到多循环共形膜层生长与晶圆取出。

A Chinese-language scientific visualization of HfO₂ atomic layer deposition, from an experimentally inspired equipment layout to atom-level surface reactions and conformal film growth.

## 下载 / Downloads

**[下载全部独立文件（Release v1.0.0）](https://github.com/1463503175-pixel/hfo2-ald-visualization/releases/tag/v1.0.0)**

| 类别 | 文件 | 内容 |
|---|---|---|
| 最终成片 | [HfO2_ALD_Final_1080p30.mp4](https://github.com/1463503175-pixel/hfo2-ald-visualization/releases/download/v1.0.0/HfO2_ALD_Final_1080p30.mp4) | 1920×1080，30 FPS，173.133 秒，5194 帧 |
| 设备 SW 模型 | [ALD_Equipment_SW2022_Virtual_Assembly.SLDASM](https://github.com/1463503175-pixel/hfo2-ald-visualization/releases/download/v1.0.0/ALD_Equipment_SW2022_Virtual_Assembly.SLDASM) | SolidWorks 2022 全虚拟可编辑三系统总装，380 个组件 |
| 羟基化基底 | [01_Hydroxylated_Trench.blend](https://github.com/1463503175-pixel/hfo2-ald-visualization/releases/download/v1.0.0/01_Hydroxylated_Trench.blend) | 沟道槽底、Si/O 基底和羟基化表面 |
| 铪源半反应 | [02_TDMAH_Anchoring_and_First_Purge.blend](https://github.com/1463503175-pixel/hfo2-ald-visualization/releases/download/v1.0.0/02_TDMAH_Anchoring_and_First_Purge.blend) | TDMAH 锚定和第一次氮气吹扫 |
| 完整单点 ALD 循环 | [03_Complete_Single_Site_ALD_Cycle.blend](https://github.com/1463503175-pixel/hfo2-ald-visualization/releases/download/v1.0.0/03_Complete_Single_Site_ALD_Cycle.blend) | 同一 Hf 位点的两个半反应及吹扫 |
| 氧桥与薄膜 | [04_Oxygen_Bridge_and_Conformal_Film.blend](https://github.com/1463503175-pixel/hfo2-ald-visualization/releases/download/v1.0.0/04_Oxygen_Bridge_and_Conformal_Film.blend) | Hf–O–Hf 连接与共形薄膜 |
| 原生连续反应 | [05_Native_Continuous_Reaction_and_Film.blend](https://github.com/1463503175-pixel/hfo2-ald-visualization/releases/download/v1.0.0/05_Native_Continuous_Reaction_and_Film.blend) | 三维可编辑连续反应、分子运动与成膜工程 |
| 配音 | [Mandarin_Narration.wav](https://github.com/1463503175-pixel/hfo2-ald-visualization/releases/download/v1.0.0/Mandarin_Narration.wav) | 最终普通话人声 |
| 字幕 | [Mandarin_Subtitles.srt](https://github.com/1463503175-pixel/hfo2-ald-visualization/releases/download/v1.0.0/Mandarin_Subtitles.srt) | 最终同步字幕 |

五份 Blender 文件可独立打开，均保留原生几何、可编辑原子及相关化学键和动画（Blender 4.5 系列）；不依赖外部库、外部纹理目录或配套本机路径。SolidWorks 装配体的零组件虚拟保存于单一装配文件。没有另行发布第三方原始 CAD、渲染缓存、历史过程文件或私有路径。

## 科学说明 / Scientific scope

- 化学机理可视化：TDMAH、H₂O、N₂、配体交换、二甲胺脱离、羟基再生、Hf–O–Hf 局部连接及连续 HfO₂ 薄膜。
- 原子颜色与动画尺度为教学编码；膜厚放大、成核形貌、代表位点、分子输运轨迹与演示时序是机理示意，并非经定量验证的 CFD、分子动力学或真实原子尺度计算结果。
- 设备模型参考公开实验设备设计与外部接口资料，是可编辑科研教学装配，不是供应商制造级认证图。相关公开硬件 CAD 的来源与适用许可见 [硬件说明](NOTICE_HARDWARE.md)。
- 所有公开附件均可单独下载，无需压缩包。可用 [SHA256SUMS.txt](SHA256SUMS.txt) 逐文件校验原始字节完整性。

## 来源及权利 / Attribution and rights

Hardware source: [Hacker Fab ALD](https://github.com/hacker-fab/ald/tree/8055a2eb787f31087be3f86e1566e099d71f5e0e/CAD), [Hacker Fab licensing](https://docs.hackerfab.org/home#background-and-licensing). See [NOTICE_HARDWARE.md](NOTICE_HARDWARE.md) and [CERN-OHL-W-2.0](CERN-OHL-W-2.0.txt) for the applicable upstream hardware scope. Public access is not a blanket license grant for all independently created assets.