<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:7F00FF,35:E100FF,70:FF6A00,100:00C9A7&height=200&section=header&text=Moram%20Raviteja%20Reddy&fontSize=42&fontColor=ffffff&fontAlignY=38&animation=twinkling" alt="Moram Raviteja Reddy" width="100%"/>

<img src="https://readme-typing-svg.demolab.com?font=Fira+Code&size=22&duration=2500&pause=800&color=E100FF&center=true&vCenter=true&width=600&lines=ASIC+Physical+Design+Engineer;RTL+to+GDSII+on+14nm+and+28nm;Floorplan+%7C+CTS+%7C+Routing+%7C+STA" alt="ASIC Physical Design Engineer, RTL to GDSII on 14nm and 28nm"/>

[![LinkedIn](https://img.shields.io/badge/LinkedIn-Connect-0A66C2?style=for-the-badge)](https://linkedin.com/in/ravitejamoram)
[![Email](https://img.shields.io/badge/Email-Contact-D14836?style=for-the-badge&logo=gmail&logoColor=white)](mailto:moramraviteja@gmail.com)
![Location](https://img.shields.io/badge/Bengaluru-India-00A896?style=for-the-badge)

</div>

<img src="https://capsule-render.vercel.app/api?type=rect&color=0:7F00FF,35:E100FF,70:FF6A00,100:00C9A7&height=4" alt="" width="100%"/>

## 👋 About Me

I am an **ASIC Physical Design Engineer** with hands-on training in block-level **RTL-to-GDSII** implementation on **14nm and 28nm** training designs using Synopsys tools.

- 🧩 Worked on single-clock and multi-clock blocks, including macro-intensive designs
- ⏱️ Focused on **STA, timing closure, MMMC, ECO** and **DRV/SI debugging**
- 🎯 Seeking opportunities in **Physical Design** and **STA**

<img src="https://capsule-render.vercel.app/api?type=rect&color=0:7F00FF,35:E100FF,70:FF6A00,100:00C9A7&height=4" alt="" width="100%"/>

## 🔄 Design Flow

```mermaid
flowchart LR
    A([RTL]) --> B[Synthesis] --> C[Floorplan] --> D[Power Plan]
    D --> E[Placement] --> F[CTS] --> G[Routing]
    G --> H[RC Extraction] --> I[STA and ECO] --> J([GDSII])
    style A fill:#7F00FF,stroke:#7F00FF,color:#fff
    style B fill:#A100F2,stroke:#A100F2,color:#fff
    style C fill:#C500E8,stroke:#C500E8,color:#fff
    style D fill:#E100FF,stroke:#E100FF,color:#fff
    style E fill:#FF2D95,stroke:#FF2D95,color:#fff
    style F fill:#FF4D6D,stroke:#FF4D6D,color:#fff
    style G fill:#E8590C,stroke:#E8590C,color:#fff
    style H fill:#C77700,stroke:#C77700,color:#fff
    style I fill:#008F7A,stroke:#008F7A,color:#fff
    style J fill:#0077FF,stroke:#0077FF,color:#fff
```

<img src="https://capsule-render.vercel.app/api?type=rect&color=0:7F00FF,35:E100FF,70:FF6A00,100:00C9A7&height=4" alt="" width="100%"/>

## 🛠️ Tech Stack

**EDA Tools**

![DC](https://img.shields.io/badge/Design_Compiler-7F00FF?style=flat-square)
![ICC2](https://img.shields.io/badge/IC_Compiler_II-E100FF?style=flat-square)
![PrimeTime](https://img.shields.io/badge/PrimeTime-FF4D6D?style=flat-square)
![StarRC](https://img.shields.io/badge/StarRC-FF8C00?style=flat-square)
![Formality](https://img.shields.io/badge/Formality-00A896?style=flat-square)
![QuestaSim](https://img.shields.io/badge/QuestaSim-0077FF?style=flat-square)
![Vivado](https://img.shields.io/badge/Xilinx_Vivado-E01F27?style=flat-square)

**Scripting, HDL and OS**

![TCL](https://img.shields.io/badge/TCL-F4A100?style=flat-square)
![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![Verilog](https://img.shields.io/badge/Verilog_HDL-2DB84D?style=flat-square)
![Linux](https://img.shields.io/badge/Linux-6C5CE7?style=flat-square&logo=linux&logoColor=white)
![GVim](https://img.shields.io/badge/GVim-019733?style=flat-square&logo=vim&logoColor=white)

| Area | Skills |
|:--|:--|
| 🟣 **Physical Design** | Floorplanning, Power Planning, Placement, CTS, Routing, Congestion Optimization, Physical-Only Cells, Physical Signoff |
| 🟠 **Timing** | STA, Setup/Hold, MMMC, OCV, CRPR, Timing Optimization, ECO |
| 🟢 **Verification and Integrity** | LEC, DRV, SI, Crosstalk |

<img src="https://capsule-render.vercel.app/api?type=rect&color=0:7F00FF,35:E100FF,70:FF6A00,100:00C9A7&height=4" alt="" width="100%"/>

## 🚀 Projects

### Overview

| Project | Node | Std. Cells | Macros | Clocking | Highlight |
|:--|:--:|--:|--:|:--|:--|
| **JBI (J-Bus Interface)** | 14nm | 45K | 86 | Dual, 1.1 / 0.9 GHz | Macro-intensive |
| **Falcon** | 28nm | 45K | 16 | 2 clocks, 500 MHz | Hierarchical |
| **ChipTop** | 14nm | 16K | 4 | Single, 500 MHz | LEC to signoff STA |
| **DTMF** | 28nm | 7K | 6 | 2 masters, 1 GHz | RAM, ROM, PLL |

<sub>All designs use 10 metal layers.</sub>

<details open>
<summary><b>🟣 JBI: 14nm Macro-Intensive, Dual-Clock Design</b></summary>
<br>

- Synthesized RTL in Design Compiler, then ran design import and sanity checks in ICC2
- Performed floorplanning, macro placement, power planning and placement optimization
- Implemented dual-clock CTS with global and detailed routing
- Analyzed congestion and fixed timing violations and DRVs using ECOs
- Extracted parasitics with StarRC and ran post-route STA in PrimeTime

</details>

<details>
<summary><b>🟠 Falcon: 28nm Hierarchical Design</b></summary>
<br>

- Performed synthesis, design import and sanity checks on a large hierarchical block
- Executed floorplanning through routing across two clock domains
- Ran signoff STA with StarRC parasitics and addressed physical-only cells

</details>

<details>
<summary><b>🟢 ChipTop: 14nm Single-Clock Design</b></summary>
<br>

- Synthesized RTL and verified logical equivalence with Formality
- Executed floorplanning, power planning, placement, CTS and routing
- Ran signoff STA in PrimeTime and placed physical-only cells

</details>

<details>
<summary><b>🔵 DTMF: 28nm Multi-Clock, Mixed-Macro Design</b></summary>
<br>

- Ran synthesis, LEC and design checks with 3 RAM, 2 ROM and 1 PLL analog macros
- Implemented multi-clock CTS and routing across two 1 GHz master clocks
- Performed signoff STA across both clock domains with StarRC parasitics

</details>

<img src="https://capsule-render.vercel.app/api?type=rect&color=0:7F00FF,35:E100FF,70:FF6A00,100:00C9A7&height=4" alt="" width="100%"/>

## 📜 Certifications

![Synopsys PD Tools-VLSI Workshop](https://img.shields.io/badge/Synopsys_PD_Tools-VLSI_Workshop-7F00FF?style=for-the-badge)
![RTL to GDS-NPTEL](https://img.shields.io/badge/RTL_to_GDS-NPTEL-FF6A00?style=for-the-badge)
![Digital Design Verilog-NPTEL](https://img.shields.io/badge/Digital_Design_Verilog-NPTEL-00A896?style=for-the-badge)
![VSD PD Flow-Udemy](https://img.shields.io/badge/VSD_PD_Flow-Udemy-E100FF?style=for-the-badge)

<img src="https://capsule-render.vercel.app/api?type=rect&color=0:7F00FF,35:E100FF,70:FF6A00,100:00C9A7&height=4" alt="" width="100%"/>

<div align="center">

### 🤝 Open to Physical Design and STA roles

**[Connect on LinkedIn](https://linkedin.com/in/ravitejamoram)** · **[Send an email](mailto:moramraviteja@gmail.com)**

</div>
