# 👋 Hi, I'm Moram Raviteja Reddy

<div align="center">
  
  ![Typing SVG](https://readme-typing-svg.herokuapp.com?font=Fira+Code&weight=600&size=28&pause=1000&color=00D9FF&center=true&vCenter=true&width=600&lines=VLSI+Design+%26+Verification+Engineer;RTL+Design+Specialist;SystemVerilog+Enthusiast;ASIC+Design+Flow+Expert)

  [![LinkedIn](https://img.shields.io/badge/LinkedIn-0077B5?style=for-the-badge&logo=linkedin&logoColor=white)](https://linkedin.com/in/ravitejamoram)
  [![Email](https://img.shields.io/badge/Email-D14836?style=for-the-badge&logo=gmail&logoColor=white)](mailto:moramraviteja@gmail.com)
  [![GitHub](https://img.shields.io/badge/GitHub-100000?style=for-the-badge&logo=github&logoColor=white)](https://github.com/TEJAR-EDDY)
  
  ![Profile Views](https://komarev.com/ghpvc/?username=TEJAR-EDDY&color=00D9FF&style=for-the-badge)

</div>

---

## 🎯 About Me

```verilog
module VLSI_Engineer (
    input  wire clk,
    input  wire rst_n,
    output reg  innovation,
    output reg  problem_solving
);

parameter EDUCATION = "M.Tech VLSI System Design @ JNTUA (CGPA: 8.83)";
parameter PASSION = "RTL Design & Functional Verification";
parameter GOAL = "Contributing to Next-Gen Semiconductor Innovation";

always @(posedge clk or negedge rst_n) begin
    if (!rst_n) begin
        innovation <= 1'b0;
        problem_solving <= 1'b0;
    end else begin
        innovation <= 1'b1;
        problem_solving <= 1'b1;
    end
end

endmodule
```

🔹 **M.Tech** in VLSI System Design | JNTUA (2023-2025) | **CGPA: 8.83/10.0**  
🔹 **B.Tech** in ECE | AITS Rajampet (2019-2023) | **CGPA: 8.86/10.0**  
🔹 IEEE Paper Accepted on Custom RISC-V ISA Design  
🔹 Passionate about RTL Design, Verification, and Advanced ASIC Methodologies

---

## 💻 Tech Stack & Skills

<div align="center">

### 🔧 VLSI Design & Verification

![Verilog](https://img.shields.io/badge/Verilog-FF6B6B?style=for-the-badge&logo=v&logoColor=white)
![SystemVerilog](https://img.shields.io/badge/SystemVerilog-4CAF50?style=for-the-badge&logo=v&logoColor=white)
![UVM](https://img.shields.io/badge/UVM-00BCD4?style=for-the-badge&logo=v&logoColor=white)
![RTL Design](https://img.shields.io/badge/RTL_Design-9C27B0?style=for-the-badge&logo=xilinx&logoColor=white)
![ASIC](https://img.shields.io/badge/ASIC_Flow-FF9800?style=for-the-badge&logo=intel&logoColor=white)

### 🛠️ EDA Tools

![QuestaSim](https://img.shields.io/badge/QuestaSim-0078D4?style=for-the-badge&logo=mentor-graphics&logoColor=white)
![VCS](https://img.shields.io/badge/Synopsys_VCS-8B0000?style=for-the-badge&logo=synopsys&logoColor=white)
![Vivado](https://img.shields.io/badge/Xilinx_Vivado-E01F27?style=for-the-badge&logo=xilinx&logoColor=white)
![Xcelium](https://img.shields.io/badge/Cadence_Xcelium-D32F2F?style=for-the-badge&logo=cadence&logoColor=white)

### 🎛️ Protocols & Architecture

![AXI](https://img.shields.io/badge/AXI4-2196F3?style=for-the-badge)
![AHB](https://img.shields.io/badge/AHB-03A9F4?style=for-the-badge)
![APB](https://img.shields.io/badge/APB-00BCD4?style=for-the-badge)
![I2C](https://img.shields.io/badge/I2C-009688?style=for-the-badge)
![SPI](https://img.shields.io/badge/SPI-4CAF50?style=for-the-badge)
![UART](https://img.shields.io/badge/UART-8BC34A?style=for-the-badge)
![RISC-V](https://img.shields.io/badge/RISC--V-283272?style=for-the-badge&logo=riscv&logoColor=white)

### 💾 Programming & Scripting

![C](https://img.shields.io/badge/C-00599C?style=for-the-badge&logo=c&logoColor=white)
![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![Perl](https://img.shields.io/badge/Perl-39457E?style=for-the-badge&logo=perl&logoColor=white)
![Linux](https://img.shields.io/badge/Linux-FCC624?style=for-the-badge&logo=linux&logoColor=black)

</div>

---

## 🚀 Featured Projects

<div align="center">

### 🏆 Flagship Projects

</div>

<table>
<tr>
<td width="50%">

### 🔷 [Custom RISC-V Processor](https://github.com/TEJAR-EDDY/RISC_V_RV32ISC_PROJECT)

**IEEE Paper Accepted** 🎓

- ⚡ 5-stage pipelined architecture @ **500MHz**
- 🎯 **95.88% functional coverage**
- 🧠 Custom ISA extensions (RV32ISC) for AI/ML
- 💾 8KB I-cache & D-cache implementation
- 🔬 Matrix operations & MAC for medical imaging

**Tech:** `Verilog` `RTL Design` `Pipeline Architecture`

</td>
<td width="50%">

### 🔶 [AXI4 Protocol Implementation](https://github.com/TEJAREDDY/VLSI_MAJOR_PROJECTS/tree/main/ONCHIP_AMBA_PROTOCOLS/AXI)

- 📡 Full AXI4 master-slave architecture
- 🔄 Burst transactions & outstanding requests
- ✅ Protocol compliance verification
- 🧪 Edge case testing: back-pressure, simultaneous R/W
- 📊 **90%+ functional coverage**

**Tech:** `Verilog` `AXI4` `Verification`

</td>
</tr>

<tr>
<td width="50%">

### 🔷 [AHB-to-APB Bridge](https://github.com/TEJAREDDY/VLSI_MAJOR_PROJECTS/tree/main/ONCHIP_AMBA_PROTOCOLS/AHB_APB_BRIDGE)

- 🌉 System-level bridge design
- ⚙️ Protocol conversion & address mapping
- 🎛️ Configurable address ranges
- ⏱️ Wait state generation for APB timing
- 🔍 Error handling & bus arbitration

**Tech:** `Verilog` `AMBA Protocols` `ModelSim`

</td>
<td width="50%">

### 🔶 [I2C Master-Slave Controller](https://github.com/TEJAREDDY/VLSI_MAJOR_PROJECTS/tree/main/PERIPHERAL_PROTOCOLS/I2C)

- 🔌 Multi-master arbitration support
- ⏰ Clock stretching & configurable baud rate
- 📮 7-bit/10-bit addressing
- 🛡️ Robust ACK/NACK & collision detection
- ✔️ START/STOP & repeated START validation

**Tech:** `Verilog` `I2C Protocol` `Verification`

</td>
</tr>

<tr>
<td colspan="2">

### 🔷 [Asynchronous FIFO with CDC](https://github.com/TEJAREDDY/VLSI_MINI_PROJECTS_FE/tree/main/synchronous_asynchronous_fifo)

- ⚡ Dual-clock domain crossing using **Gray code counters**
- 🔒 Multi-stage synchronizers for metastability prevention
- 🏗️ Parameterized depth & data width
- 🚦 Full/empty flag generation with proper sync
- 🧪 Corner case verification: rapid R/W, clock frequency variations

**Tech:** `Verilog` `Clock Domain Crossing` `Synchronization`

</td>
</tr>
</table>

---

## 📊 GitHub Statistics

<div align="center">
  
  <img height="180em" src="https://github-readme-stats.vercel.app/api?username=TEJAR-EDDY&show_icons=true&theme=tokyonight&include_all_commits=true&count_private=true&border_color=00D9FF&title_color=00D9FF&icon_color=00D9FF"/>
  
  <img height="180em" src="https://github-readme-stats.vercel.app/api/top-langs/?username=TEJAR-EDDY&layout=compact&langs_count=8&theme=tokyonight&border_color=00D9FF&title_color=00D9FF"/>

</div>

<div align="center">
  
  ![GitHub Streak](https://github-readme-streak-stats.herokuapp.com/?user=TEJAR-EDDY&theme=tokyonight&border=00D9FF&stroke=00D9FF&ring=00D9FF&fire=FF6B6B&currStreakLabel=00D9FF)

</div>

---

## 🎓 Certifications & Learning

```systemverilog
class Continuous_Learner;
    string certifications[$] = {
        "Languages and Methodologies for Future ASIC Verification (Oct 2024)",
        "Emerging Trends in Next-Gen Semiconductor Technologies (Aug 2024)",
        "Cutting Edge World of Chip Design - AICTE ATAL Academy",
        "Open Power ISA RISC-Based Architecture Design",
        "VLSI Design Flow: RTL to GDS - NPTEL",
        "Digital Design with Verilog - NPTEL"
    };
    
    function void display_achievements();
        foreach(certifications[i])
            $display("✅ %s", certifications[i]);
    endfunction
endclass
```

---

## 🎯 Current Focus

```verilog
always @(*) begin
    current_learning = "Advanced UVM Methodology";
    working_on = "Enhancing verification coverage strategies";
    exploring = "Low-power design techniques & DFT";
    goal = "Contributing to cutting-edge semiconductor innovation";
end
```

🔹 Mastering **UVM methodology** for advanced verification  
🔹 Exploring **low-power design** and **DFT techniques**  
🔹 Building expertise in **formal verification**  
🔹 Open to **Full-Time VLSI roles** and **collaborative projects**

---

## 📫 Let's Connect!

<div align="center">

**Looking for opportunities in VLSI Design & Verification**

[![LinkedIn](https://img.shields.io/badge/LinkedIn-Connect-0077B5?style=for-the-badge&logo=linkedin)](https://linkedin.com/in/ravitejamoram)
[![Email](https://img.shields.io/badge/Email-Contact-D14836?style=for-the-badge&logo=gmail)](mailto:moramraviteja@gmail.com)
[![Phone](https://img.shields.io/badge/Phone-+91_9390387994-25D366?style=for-the-badge&logo=whatsapp)](tel:+919390387994)

---

### 💡 *"Design is not just what it looks like and feels like. Design is how it works."*

<img src="https://capsule-render.vercel.app/api?type=waving&color=gradient&customColorList=6,11,20&height=100&section=footer&text=Thanks%20for%20Visiting!&fontSize=30&fontColor=fff&animation=twinkling"/>

</div>

---

⭐️ **If you find my projects interesting, consider starring the repositories!**
