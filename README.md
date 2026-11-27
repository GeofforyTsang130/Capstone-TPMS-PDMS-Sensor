# Development of Porous PDMS Piezoresistive Pressure Sensor Fabricated by Sacrificial Moulding with TPMS Structure

A capstone research project investigating the design, fabrication, and electromechanical characterization of **porous polydimethylsiloxane (PDMS) piezoresistive pressure sensors** fabricated via **sacrificial moulding** using **Triply Periodic Minimal Surface (TPMS)** architectures.

---

## Project Overview

Flexible piezoresistive pressure sensors are widely used in wearable electronics, soft robotics, and human–machine interfaces. Introducing controlled **TPMS porous structures** into a PDMS elastomer matrix via sacrificial moulding enhances compressibility, lowers effective modulus, and improves sensitivity across a wide pressure range compared with solid elastomer films.

### Key Objectives
- **Structural Design**: Design TPMS-based porous geometries (e.g., Gyroid / Diamond / Primitive) to tune mechanical compliance and stress distribution.
- **Sacrificial Moulding Fabrication**: Fabricate 3D sacrificial moulds, infiltrate with PDMS elastomer, cure, and dissolve the sacrificial template to obtain interconnected porous PDMS sponges.
- **Conductive Functionalization & Assembly**: Coat/functionalize the porous PDMS scaffold with conductive layers and assemble electrodes for piezoresistive sensing.
- **Characterization**: Evaluate pore morphology via optical microscopy and measure piezoresistive response (resistance change vs. applied pressure, sensitivity, and repeatability).

---

## Fabrication & Characterization Workflow

```mermaid
flowchart LR
    A["TPMS CAD Design"] --> B["3D Printed Sacrificial Mould"]
    B --> C["PDMS Infiltration & Degassing"]
    C --> D["Thermal Curing"]
    D --> E["Sacrificial Mould Dissolution"]
    E --> F["Porous PDMS Scaffold"]
    F --> G["Conductive Coating & Electrode Assembly"]
    G --> H["Optical Microscopy & Piezoresistive Testing"]
```

---

## Microscopy Characterization

Representative optical microscopy images of the porous PDMS samples (full image set available in [`data/microscopy/`](data/microscopy/)):

| 5× Magnification | 10× Magnification |
| :---: | :---: |
| ![5x Microscopy](data/microscopy/j%205x%20hao-1.jpg) | ![10x Microscopy](data/microscopy/j%2010x%20hao-1.jpg) |
| ![Sample W 10x](data/microscopy/sample%20w%20-1-10x.jpg) | ![Sample 1](data/microscopy/sample1.jpg) |

---

## Repository Structure

```text
.
├── README.md
├── .gitignore
├── thesis/
│   └── Development_of_Porous_PDMS_Piezoresistive_Pressure_Sensor.pdf   # Final capstone thesis
├── data/
│   ├── Sample_6_Plots.xlsx                                             # Experimental plotting data
│   └── microscopy/                                                     # Optical microscopy images (5x, 10x, 20x)
├── logbook/
│   └── Logbook_Week_1_to_12.pdf                                        # Weekly research logbook (Weeks 1–12)
└── preliminary_work/
    ├── Thesis_Proposal.pdf                                             # Initial research proposal
    ├── Preliminary_Report.pdf                                          # Preliminary literature & feasibility report
    └── CapstoneA_Presentation.pdf                                      # Early-stage presentation slides
```

---

## Documents & Data Guide

- **Final Thesis** ([`thesis/Development_of_Porous_PDMS_Piezoresistive_Pressure_Sensor.pdf`](thesis/Development_of_Porous_PDMS_Piezoresistive_Pressure_Sensor.pdf)): Complete methodology, TPMS design rationale, fabrication protocol, experimental setup, and results analysis.
- **Experimental Data** ([`data/Sample_6_Plots.xlsx`](data/Sample_6_Plots.xlsx)): Raw and processed measurement data used for sensor performance plotting.
- **Research Logbook** ([`logbook/Logbook_Week_1_to_12.pdf`](logbook/Logbook_Week_1_to_12.pdf)): Chronological record of weekly experiments, troubleshooting, and iterations.
- **Preliminary Work** ([`preliminary_work/`](preliminary_work/)): Early-stage proposal, preliminary report, and presentation slides from the initial phase.
