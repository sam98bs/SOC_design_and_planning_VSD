# SOC_design_and_planning_VSD

RTL-to-GDSII Physical Design Flow using OpenLANE & Sky130 PDK

---

# About

This repository contains my notes, labs, screenshots, commands and learnings from the VSD SoC Design workshop.

---

# Day 1 — Inception of Open-Source EDA, OpenLANE & Sky130 PDK

## Introduction to Chip, Package and Pads

When we look at a chip on a PCB board, we are actually looking at the package. The actual silicon die is present inside the package and communicates with the outside world through pads and wire bonding.

### Key Points
- Chip is inside the package
- Pads connect internal circuitry to external pins
- Core contains the actual digital logic
- Package protects the silicon die

---

# Shift Towards Open Source Silicon

Earlier ASIC design required:
- Expensive EDA tools
- Proprietary PDKs
- NDA agreements

Google and SkyWater introduced Sky130, the first open-source PDK which made chip design accessible to everyone.

---

# Complete ASIC Flow

| Stage | Tools |
|---|---|
| Synthesis | Yosys, ABC |
| Floorplanning | OpenROAD |
| Placement | OpenROAD |
| CTS | TritonCTS |
| Routing | FastRoute |
| STA | OpenSTA |
| DRC & LVS | Magic, Netgen |

---

# LAB — Running OpenLANE

## Commands Used

```bash
cd ~/Desktop/work/tools/openlane_working_dir/openlane
docker
./flow.tcl -interactive
package require openlane 0.9
prep -design picorv32a
run_synthesis
```

---
1st Day Task is To Calculate the  the flop ratio.


# Screenshots

## Synthesis Output
<img width="1262" height="737" alt="image" src="https://github.com/user-attachments/assets/c2df25ab-f1b1-42b3-b3b8-ca2bafdb3324" />




---

# Flip Flop Ratio Calculation
Total Cells = 18508
DFF (sky130_fd_sc_hd__dfxtp_2) = 1613
Flop Ratio = DFF Count / Total Cells
           = 1613 / 18508
           = 0.08715

Percentage = 0.08715 × 100
           = 8.71%
           Value Total Cells 18508 
           D Flip Flops1613
           Flop Ratio0.0871
           Percentage8.71%


---

# Learnings from Day 1

- Understood RTL to GDSII flow
- Learned importance of PDK
- Executed synthesis using OpenLANE
- Learned ASIC design stages



# 🚀 VLSI Physical Design using OpenLane & Sky130

<div align="center">

![OpenLane](https://img.shields.io/badge/OpenLane-ASIC%20Flow-blue?style=for-the-badge)
![Sky130](https://img.shields.io/badge/SKY130-Google%20PDK-red?style=for-the-badge)
![Platform](https://img.shields.io/badge/Platform-Linux-green?style=for-the-badge)
![Status](https://img.shields.io/badge/Status-Learning-orange?style=for-the-badge)

</div>

---


This repository contains my complete journey of learning **VLSI Physical Design** using:

- OpenLane
- Sky130 PDK
- Magic VLSI
- picorv32a Design

The goal of this repository is to document every stage from:

> RTL ➜ Synthesis ➜ Floorplanning ➜ Placement ➜ CTS ➜ Routing ➜ GDSII

with detailed explanations, screenshots, commands, outputs, and beginner-friendly notes.

---

# 🎯 What we Will Learn

✅ RTL to GDSII Flow  
✅ OpenLane Commands  
✅ Floorplanning Concepts  
✅ Placement & Routing  
✅ Clock Tree Synthesis  
✅ DRC & LVS Checks  
✅ Magic Tool Visualization  
✅ ASIC Physical Design Basics

---

# 🛠️ Tools Used

| Tool | Purpose |
|------|----------|
| OpenLane | ASIC Flow |
| Sky130 | PDK |
| Magic | Layout Visualization |
| Docker | Environment Setup |
| Ubuntu/Linux | Development Platform |

---



# 🧠 ASIC Design Flow

```mermaid
graph LR
A[RTL Design] --> B[Synthesis]
B --> C[Floorplanning]
C --> D[Placement]
D --> E[CTS]
E --> F[Routing]
F --> G[Signoff]
G --> H[GDSII]
```

---

# 📂 Repository Structure

```bash
VLSI-Physical-Design/
│
├── assets/
│   ├── images/
│   ├── gifs/
│   └── diagrams/
│
├── day1/
├── day2/
├── day3/
├── day4/
│
└── README.md
```

---

# 📘 Day 2 — Floorplanning and Library Cells

## 📌 What is Floorplanning?

Floorplanning is the process of arranging different blocks inside the chip.

### Important Parameters

### 🔹 Utilization Factor

```math
Utilization\ Factor = \frac{Area\ of\ Netlist}{Total\ Core\ Area}
```

Typical value:
- 0.5 to 0.6

This leaves space for:
- Routing
- Buffers
- Clock Network

---

### 🔹 Aspect Ratio

```math
Aspect\ Ratio = \frac{Height}{Width}
```

- Ratio = 1 ➜ Square Core
- Otherwise ➜ Rectangle

---

# 🔋 Power Planning

Power planning is used to distribute power efficiently across the chip.

It includes:
- Power Rings
- Power Mesh
- VDD Rails
- VSS Rails

This helps reduce:
- IR Drop
- Electromigration

---

# 📍 Pin Placement

Pins are placed on the boundaries of the core.

Important Notes:
- CLK pins are usually wider
- Helps reduce resistance
- Improves clock distribution

---

# 🧪 LAB — Running Floorplan

## Step 1 — Open OpenLane

```bash
cd ~/Desktop/work/tools/openlane_working_dir/openlane
docker
flow.tcl -interactive
package require openlane 0.9
```

---

## Step 2 — Prepare Design

```bash
prep -design picorv32a
```

---

## Step 3 — Run Synthesis

```bash
run_synthesis
```

---

## Step 4 — Run Floorplan

```bash
run_floorplan
```

---

# 🖼️ Floorplan Output

Add your screenshot here:

```md
![Floorplan](assets/images/floorplan.png)
```

---

# 🚀 Run Placement

```bash
run_placement
```

---

# 🖼️ Placement Output

```md
![Placement](assets/images/placement.png)
```

---

# 💡 Key Learnings

✅ Understood Floorplanning  
✅ Learned Utilization Factor  
✅ Learned Aspect Ratio  
✅ Executed OpenLane Commands  
✅ Visualized Layout using Magic Tool





