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
