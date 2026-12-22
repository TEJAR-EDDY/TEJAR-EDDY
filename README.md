<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:0A1A24,100:2c5364&height=200&section=header&text=Moram%20Raviteja%20Reddy&fontSize=42&fontColor=ffffff&fontAlignY=38&animation=twinkling" alt="Moram Raviteja Reddy" width="100%"/>

<img src="https://readme-typing-svg.demolab.com?font=Fira+Code&size=22&duration=2500&pause=800&color=2AA198&center=true&vCenter=true&width=600&lines=ASIC+Physical+Design+Engineer;RTL+to+GDSII+on+14nm+and+28nm;Floorplan+%7C+CTS+%7C+Routing+%7C+STA" alt="ASIC Physical Design Engineer, RTL to GDSII on 14nm and 28nm"/>

[![LinkedIn](https://img.shields.io/badge/LinkedIn-Connect-0A66C2?style=for-the-badge)](https://linkedin.com/in/ravitejamoram)
[![Email](https://img.shields.io/badge/Email-Contact-D14836?style=for-the-badge&logo=gmail&logoColor=white)](mailto:moramraviteja@gmail.com)
![Location](https://img.shields.io/badge/Bengaluru-India-2c5364?style=for-the-badge)

</div>

---

## 👋 About Me

I am an **ASIC Physical Design Engineer** with hands-on training in block-level **RTL-to-GDSII** implementation on **14nm and 28nm** training designs using Synopsys tools.

- 🧩 Worked on single-clock and multi-clock blocks, including macro-intensive designs
- ⏱️ Focused on **STA, timing closure, MMMC, ECO** and **DRV/SI debugging**
- 🎯 Seeking opportunities in **Physical Design** and **STA**

---

## 🔄 Design Flow

```mermaid
flowchart LR
    A([RTL]) --> B[Synthesis] --> C[Floorplan] --> D[Power Plan]
    D --> E[Placement] --> F[CTS] --> G[Routing]
    G --> H[RC Extraction] --> I[STA and ECO] --> J([GDSII])
    classDef n fill:#1D3D50,stroke:#E8A15A,color:#fff
    class A,B,C,D,E,F,G,H,I,J n
```

---

## 🛠️ Tech Stack

**EDA Tools**

![DC](https://img.shields.io/badge/Design_Compiler-5A2D82?style=flat-square)
![ICC2](https://img.shields.io/badge/IC_Compiler_II-5A2D82?style=flat-square)
![PrimeTime](https://img.shields.io/badge/PrimeTime-5A2D82?style=flat-square)
![StarRC](https://img.shields.io/badge/StarRC-5A2D82?style=flat-square)
![Formality](https://img.shields.io/badge/Formality-5A2D82?style=flat-square)
![QuestaSim](https://img.shields.io/badge/QuestaSim-00599C?style=flat-square)
![Vivado](https://img.shields.io/badge/Xilinx_Vivado-E01F27?style=flat-square)

**Scripting, HDL and OS**

![TCL](https://img.shields.io/badge/TCL-E4A11B?style=flat-square)
![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![Verilog](https://img.shields.io/badge/Verilog_HDL-1F6F50?style=flat-square)
![Linux](https://img.shields.io/badge/Linux-222222?style=flat-square&logo=linux&logoColor=white)
![GVim](https://img.shields.io/badge/GVim-019733?style=flat-square&logo=vim&logoColor=white)

| Area | Skills |
|:--|:--|
| **Physical Design** | Floorplanning, Power Planning, Placement, CTS, Routing, Congestion Optimization, Physical-Only Cells, Physical Signoff |
| **Timing** | STA, Setup/Hold, MMMC, OCV, CRPR, Timing Optimization, ECO |
| **Verification and Integrity** | LEC, DRV, SI, Crosstalk |

---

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
<summary><b>🔷 JBI: 14nm Macro-Intensive, Dual-Clock Design</b></summary>
<br>

- Synthesized RTL in Design Compiler, then ran design import and sanity checks in ICC2
- Performed floorplanning, macro placement, power planning and placement optimization
- Implemented dual-clock CTS with global and detailed routing
- Analyzed congestion and fixed timing violations and DRVs using ECOs
- Extracted parasitics with StarRC and ran post-route STA in PrimeTime

</details>

<details>
<summary><b>🔷 Falcon: 28nm Hierarchical Design</b></summary>
<br>

- Performed synthesis, design import and sanity checks on a large hierarchical block
- Executed floorplanning through routing across two clock domains
- Ran signoff STA with StarRC parasitics and addressed physical-only cells

</details>

<details>
<summary><b>🔷 ChipTop: 14nm Single-Clock Design</b></summary>
<br>

- Synthesized RTL and verified logical equivalence with Formality
- Executed floorplanning, power planning, placement, CTS and routing
- Ran signoff STA in PrimeTime and placed physical-only cells

</details>

<details>
<summary><b>🔷 DTMF: 28nm Multi-Clock, Mixed-Macro Design</b></summary>
<br>

- Ran synthesis, LEC and design checks with 3 RAM, 2 ROM and 1 PLL analog macros
- Implemented multi-clock CTS and routing across two 1 GHz master clocks
- Performed signoff STA across both clock domains with StarRC parasitics

</details>

---

## 💼 Training

**Physical Design Trainee**, ChipEdge Technologies, Bengaluru <br>
<sub>May 2026 to October 2026</sub>

- Implemented block-level RTL-to-GDSII flows in ICC2 for 14nm/28nm training designs
- Performed STA and timing closure with MMMC, ECO fixes and DRV/SI debugging
- Analyzed reports and applied placement, buffering and optimization techniques

---

## 📜 Certifications

- VLSI Physical Design Using Synopsys Tools, VLSI Workshop
- VLSI Design Flow: RTL to GDS, NPTEL
- Digital Design with Verilog, NPTEL
- VSD Physical Design Flow, Udemy

---

<div align="center">

### 🤝 Open to Physical Design and STA roles

**[Connect on LinkedIn](https://linkedin.com/in/ravitejamoram)** · **[Send an email](mailto:moramraviteja@gmail.com)**

</div>
