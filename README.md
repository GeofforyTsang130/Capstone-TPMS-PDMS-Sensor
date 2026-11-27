# Development of Porous PDMS Piezoresistive Pressure Sensor Fabricated by Sacrificial Moulding with TPMS Structure
# 采用牺牲模塑法制备的具有 TPMS 结构的多孔 PDMS 压阻式压力传感器的开发

A capstone research project investigating the design, fabrication, and electromechanical characterization of **porous polydimethylsiloxane (PDMS) piezoresistive pressure sensors** fabricated via **sacrificial moulding** using **Triply Periodic Minimal Surface (TPMS)** architectures.

一项毕业研究项目，旨在研究采用三重周期最小曲面（TPMS）结构，通过牺牲模塑法制造的多孔聚二甲基硅氧烷（PDMS）压阻式压力传感器的设计、制造和机电特性。

---

## Project Overview 项目概述

Flexible piezoresistive pressure sensors are widely used in wearable electronics, soft robotics, and human–machine interfaces. Introducing controlled **TPMS porous structures** into a PDMS elastomer matrix via sacrificial moulding enhances compressibility, lowers effective modulus, and improves sensitivity across a wide pressure range compared with solid elastomer films.

柔性压阻式压力传感器广泛应用于可穿戴电子产品、软体机器人和人机交互界面。通过牺牲模塑工艺将可控的 TPMS 多孔结构引入 PDMS 弹性体基体中，与固体弹性体薄膜相比，可以提高其压缩性、降低有效模量，并在更宽的压力范围内提升灵敏度。

### Key Objectives 主要目标
- **Structural Design:** Design TPMS-based porous geometries (e.g., Gyroid / Diamond / Primitive) to tune mechanical compliance and stress distribution.  
  **结构设计：** 设计基于 TPMS 的多孔几何形状（例如，螺旋体/金刚石/原始形状），以调节机械柔顺性和应力分布。
- **Sacrificial Moulding Fabrication:** Fabricate 3D sacrificial moulds, infiltrate with PDMS elastomer, cure, and dissolve the sacrificial template to obtain interconnected porous PDMS sponges.  
  **牺牲模塑制造：** 制造 3D 牺牲模具，浸入 PDMS 弹性体，固化，然后溶解牺牲模板，得到互连的多孔 PDMS 海绵。
- **Conductive Functionalization & Assembly:** Coat/functionalize the porous PDMS scaffold with conductive layers and assemble electrodes for piezoresistive sensing.  
  **导电功能化和组装：** 在多孔 PDMS 支架上涂覆/功能化导电层，并组装电极用于压阻传感。
- **Characterization:** Evaluate pore morphology via optical microscopy and measure piezoresistive response (resistance change vs. applied pressure, sensitivity, and repeatability).  
  **性能表征：** 通过光学显微镜评估孔隙形貌，并测量压阻响应（电阻变化与施加压力的关系、灵敏度和重复性）。

---

## Fabrication & Characterization Workflow 制备与表征流程

```mermaid
flowchart LR
    A["TPMS CAD Design<br/>TPMS 结构设计"] --> B["3D Printed Sacrificial Mould<br/>3D 打印牺牲模具"]
    B --> C["PDMS Infiltration & Degassing<br/>PDMS 浸润与真空脱气"]
    C --> D["Thermal Curing<br/>热固化"]
    D --> E["Sacrificial Mould Dissolution<br/>牺牲模具溶解"]
    E --> F["Porous PDMS Scaffold<br/>多孔 PDMS 支架"]
    F --> G["Conductive Coating & Electrode Assembly<br/>导电涂层与电极组装"]
    G --> H["Optical Microscopy & Piezoresistive Testing<br/>显微表征与压阻测试"]
```

---

## Microscopy Characterization 显微表征

Representative optical microscopy images of the porous PDMS samples (full image set available in [`data/microscopy/`](data/microscopy/)).  
多孔 PDMS 样品的代表性光学显微镜图像（完整图像集可在 [`data/microscopy/`](data/microscopy/) 中找到）：

| 5× Magnification 5倍放大 | 10× Magnification 10倍放大 |
| :---: | :---: |
| ![5x Microscopy](data/microscopy/j%205x%20hao-1.jpg) | ![10x Microscopy](data/microscopy/j%2010x%20hao-1.jpg) |

---

## Repository Structure 仓库结构

```text
.
├── README.md
├── .gitignore
├── thesis/
│   └── Development_of_Porous_PDMS_Piezoresistive_Pressure_Sensor.pdf   # Final capstone thesis 最终论文
├── data/
│   ├── Sample_6_Plots.xlsx                                             # Experimental plotting data 实验数据
│   └── microscopy/                                                     # Optical microscopy images 显微图像
├── logbook/
│   └── Logbook_Week_1_to_12.pdf                                        # Weekly research logbook (Weeks 1–12) 周报日志
└── preliminary_work/
    ├── Thesis_Proposal.pdf                                             # Initial research proposal 开题报告
    ├── Preliminary_Report.pdf                                          # Preliminary report 前期报告
    └── CapstoneA_Presentation.pdf                                      # Early-stage presentation slides 前期答辩PPT
```

---

## Documents & Data Guide 文档与数据说明

- **Final Thesis 最终论文** ([`thesis/Development_of_Porous_PDMS_Piezoresistive_Pressure_Sensor.pdf`](thesis/Development_of_Porous_PDMS_Piezoresistive_Pressure_Sensor.pdf)): Complete methodology, TPMS design rationale, fabrication protocol, experimental setup, and results analysis.  
  完整的实验方法、TPMS 设计原理、制备工艺、实验装置与结果分析。
- **Experimental Data 实验数据** ([`data/Sample_6_Plots.xlsx`](data/Sample_6_Plots.xlsx)): Raw and processed measurement data used for sensor performance plotting.  
  用于传感器性能绘图的原始及处理后测量数据。
- **Research Logbook 实验日志** ([`logbook/Logbook_Week_1_to_12.pdf`](logbook/Logbook_Week_1_to_12.pdf)): Chronological record of weekly experiments, troubleshooting, and iterations.  
  按时间顺序记录的每周实验、问题排查与迭代过程。
- **Preliminary Work 前期工作** ([`preliminary_work/`](preliminary_work/)): Early-stage proposal, preliminary report, and presentation slides from the initial phase.  
  前期阶段的开题报告、前期研究报告与展示幻灯片。
