# Hardware source and licensing notice / 硬件来源与许可

The independently editable SolidWorks assembly integrates four hardware parts derived from the published **Hacker Fab ALD tool** design (Carnegie Mellon University). The upstream project states its default hardware licensing is CERN-OHL-W; see https://docs.hackerfab.org/home#background-and-licensing and the fixed source revision below. The exact revision tree was checked for additional LICENSE, COPYING and NOTICE files and none were found.

Upstream: https://github.com/hacker-fab/ald/tree/8055a2eb787f31087be3f86e1566e099d71f5e0e/CAD

| Upstream covered CAD file | Git blob SHA-1 |
|---|---|
| Boron plate.SLDPRT | eeeb18d597ece38b0b9aa4de2593555dbeb48c53 |
| bottom heater disk.SLDPRT | 9cdf80db736cea463317a0639bd8213aa05bc293 |
| nichrome wire.SLDPRT | 5771481de27847489354bd8c40c5d0ddaa2f6682 |
| top heating disk.SLDPRT | 273795c789a7dc35b96ea3168b39f5109fe6094b |

These four component solids were converted/imported, placed in a teaching-model assembly, assigned appearances, and stored as editable virtual components (December 2026). Their original native feature history has not been recreated. The covered portions and any adaptations of those portions remain under CERN-OHL-W-2.0. Their included corresponding editable source is in ALD_Equipment_SW2022_Virtual_Assembly.SLDASM: expand the reaction-chamber/heating assembly and edit the virtual components. The original CAD source remains available at the fixed upstream address above. A copy of the applicable license is in CERN-OHL-W-2.0.txt.

The rest of the equipment is independently reconstructed from publicly documented exterior views, interfaces and schematic arrangement, not a manufacturer-certified CAD assembly. No claim of ownership over upstream hardware, product marks or third-party documentation is made. This notice does not impose the hardware license on the independently created animation, narration, subtitles, or Blender molecular assets; no blanket additional license is granted for them in this release.

中文：本仓库设备模型中的硼板、上下加热盘和镍铬丝四件实体依据 Hacker Fab 公布的 CAD 固定版本导入并虚拟化，保留原有适用的 CERN-OHL-W-2.0 许可及来源。其余设备为结合公开资料、接口和已知布置独立建模的科研教学模型。不得将整机视为官方制造图或未经确认的实物一比一复制。除明确标注的上游硬件许可范围外，不对本项目视频、配音及原创科研模型另行授予通用许可。