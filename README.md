<div align="center">

<img src="images/banner.png" alt="Introduction to VLSI" width="620">

# 🔬 Introduction to VLSI and Integrated Circuits
### Homework Projects: from a single transistor to an 8×8 SRAM array

**Analog and digital IC design in Cadence Virtuoso: schematics, simulation, full-custom layout, DRC / LVS / PEX**

![Cadence](https://img.shields.io/badge/Tool-Cadence%20Virtuoso-E31837?style=for-the-badge)
![Calibre](https://img.shields.io/badge/Verification-DRC%20%7C%20LVS%20%7C%20PEX-0071C5?style=for-the-badge)
![Tech](https://img.shields.io/badge/Supply-1.8V%20%2F%203.3V-27AE60?style=for-the-badge)
![Course](https://img.shields.io/badge/Course-361--1--3701-5B2C83?style=for-the-badge)

</div>

---

## 📑 Table of Contents

1. [Overview](#-overview)
2. [Common Design Flow](#-common-design-flow)
3. [HW1: Devices, Inverter and Buffer](#-hw1-devices-inverter-and-buffer)
4. [HW2: MUX and 8-bit Barrel Shifter](#-hw2-mux-and-8-bit-barrel-shifter)
5. [HW3: 6T SRAM Cell and 8×8 Array](#-hw3-6t-sram-cell-and-88-array) ⭐
6. [Repository Contents](#-repository-contents)

---

## 🎯 Overview

Three homework assignments from the **Introduction to VLSI and Integrated Circuits** course (Ben-Gurion University of the Negev, Department of Electrical and Computer Engineering). Each one builds on the previous: first the transistor, then standard logic cells, then memory.

| HW | Topic | What it covers |
|:---:|---|---|
| **1** | Devices, inverter, buffer | I-V curves, leakage, optimal inverter sizing, delay, standard-cell layout |
| **2** | MUX and barrel shifter | 2×1 MUX standard cell, 8-bit barrel shift register built only from MUXes |
| **3** ⭐ | **6T SRAM** | Cell sizing, static noise margin (SNM), Monte-Carlo, power, layout, 8×8 array |

Every assignment uses a **group number `G`** (and in HW3 the last digits of the student ID) to set unique design parameters, so each pair's design is different.

---

## 🛠️ Common Design Flow

Every block in this project follows the same flow:

```
Schematic → Symbol → Testbench → Simulation (ADE XL) → Layout → DRC → LVS → PEX → Post-layout simulation
```

| Step | Tool / Goal |
|---|---|
| **Schematic and simulation** | Cadence Virtuoso with ADE XL (DC sweep, transient, operating point, Monte-Carlo, optimization) |
| **Layout** | Full custom, with shared diffusions and wells for a minimal area |
| **DRC** | Design rule check (only density/coverage warnings allowed) |
| **LVS** | Layout versus schematic must match (green smiley) |
| **PEX** | Parasitic extraction, then re-simulate and compare **before vs. after** layout |

### Standard-cell rules used in HW1 and HW2

<div align="center">

<img src="images/std_cell_height_guideline.png" alt="Standard cell height guideline" width="380">

*Standard cell template: the cell height is exactly **100λ** including two **9λ** wide Metal-1 supply rails, with λ = 0.09 µm. Only Metal-1 is used inside the cell.*

</div>

---

## 1️⃣ HW1: Devices, Inverter and Buffer

**Part A: Know your devices.** Characterize the basic transistors of the PDK: `nmos_18`, `pmos_18`, `nmos_33`, `pmos_33` and `nmos_native`, at minimum length with width `W = 420 + 10·G` nm.

- DC sweeps of `V_DS` and `V_GS` to get the I-V curves of NMOS and PMOS devices
- Threshold voltage `V_T` of every device, calculated from the curves
- Leakage currents at the operating point, `I_off / I_on` ratio, subthreshold slope
- Observing **DIBL** (drain-induced barrier lowering)

**Part B: Build an inverter.**
- Size the inverter for `V_m = V_DD / 2` and find the resulting **β** (PMOS-to-NMOS ratio)
- Transient simulation at **1 MHz** with a **100 fF** load, then measure `T_pLH`, `T_pHL` and the propagation delay `T_pd`
- See how the load capacitance and the transistor widths change `T_pd`
- Draw the layout (**DRC, LVS, PEX**), then compare delay before and after parasitics

**Part C: Build a buffer** in two ways, once with transistors only and once with two of the inverters from Part B. Estimate `T_pd` by hand first, then measure it, then compare the two layout styles and their trade-offs.

---

## 2️⃣ HW2: MUX and 8-bit Barrel Shifter

**Part A: 2×1 MUX** in static CMOS, with optimal β (NMOS `W = 420 nm`, `L = 180 nm`). Verify it with a 1 MHz square wave and a 100 fF load, measure `T_pd` and the contamination delay `T_cd`, then lay it out as a standard cell and run DRC, LVS and PEX.

**Part B: 8-bit barrel shift register.** The block rotates an 8-bit input `d[7:0]` by the amount `s[2:0]` and outputs `q[7:0]`. It is built **only from 2×1 MUX cells** (2×1 → 4×1 → 8×1), then laid out as a rectangular, close-to-square array of standard cells.

| `s[2:0]` | Input `d[7:0]` | Output `q[7:0]` |
|:---:|:---:|:---:|
| 000 | 00001111 | 00001111 |
| 001 | 00001111 | 10000111 |
| 010 | 00001111 | 11000011 |
| 011 | 00001111 | 11100001 |
| 100 | 00001111 | 11110000 |
| 101 | 00001111 | 01111000 |
| 110 | 00001111 | 00111100 |
| 111 | 00001111 | 00011110 |

The testbench input is the binary of the group number, `T_pd` and `T_cd` are measured for select changes, and everything is repeated after PEX.

---

## 3️⃣ HW3: 6T SRAM Cell and 8×8 Array

> ⭐ **The main project.** A full memory design: from the 6-transistor cell, through noise-margin analysis and statistical simulation, to a laid-out 8×8 array.

### 🧠 How a 6T SRAM cell works

The cell is two cross-coupled inverters (`M1`/`M5` and `M2`/`M6`) holding the stored bit on nodes `q` and `q̄`, plus two access transistors (`M3`, `M4`) connected to the bit lines `b` and `b̄` and controlled by a single word line (WL).

<div align="center">

<img src="images/hw3_sram_6t_cell.png" alt="6T SRAM cell" width="340">

*Figure 1: Structure of the 6T SRAM cell.*

</div>

Since there is only one word line, **WL = 1 for both reading and writing**. The difference between the two operations is the state of the bit lines:

| Operation | Bit lines | What happens |
|---|---|---|
| **Read** | Both `b` and `b̄` precharged to `V_DD` | The cell itself pulls one of the lines down. The stored values are not changed. |
| **Write** | One line forced to GND, the other stays at `V_DD` | The low line overpowers the PMOS inside the cell and flips the stored bit. |

<div align="center">

<img src="images/hw3_sram_read_operation.png" alt="SRAM read operation" width="640">

*Figure 2: Read operation. Both bit lines start high and the cell pulls one of them down.*

</div>

<div align="center">

<img src="images/hw3_sram_write_operation.png" alt="SRAM write operation" width="540">

*Figure 3: Write operation. Writing a "1" is done by forcing `b̄` to GND and `b` to `V_DD`.*

</div>

### 📐 Transistor sizing

The sizes depend on `x` and `y`, the last digit of each student's ID:

| Device | Role | W | L |
|---|---|---|---|
| `M1 = M2` (NMOS) | Pull-down (PD) | `(540 + 5x)` nm | `(180 + 5y)` nm |
| `M3 = M4` (NMOS) | Access | `(360 + 5x)` nm | `(180 + 5y)` nm |
| `M5 = M6` (PMOS) | Pull-up (PU) | `(360 + 5x)` nm | `(270 + 5y)` nm |

The reasoning behind this sizing is the usual **cell ratio** (pull-down stronger than access, for a stable read) and **pull-up ratio** (access stronger than pull-up, so the cell can be written).

### 🧪 Part 1: Static noise margin (SNM)

1. Build the SRAM cell and two rotated copies to make the testbench for the butterfly curve
2. Sweep a source `u` and measure **Hold SNM**
3. Set `WL`, `BL`, `BLB` for **Read** and explain why they are right
4. Write **ADE XL expressions** for `SNM_left`, `SNM_right` and `SNM` (using `cross`, `clip`, `abs`, `ymax`, `ymin`, `min`)
5. Plot the **butterfly curves** and measure `SNM_read`
6. Decide which transistor width to increase (PD, PU or Access) to raise the read SNM
7. Run **optimization** to get a read SNM that is **150 mV** higher
8. Repeat for **`SNM_write`**, using the definition below
9. Run **Monte-Carlo with 200 samples** and show the histogram and probability density of `SNM_read` and `SNM_write`

<div align="center">

<img src="images/hw3_write_snm_definition.png" alt="Write SNM definition" width="380">

*Figure 4: Write SNM (WSNM). A stable point inside the box would mean the wrong data gets written.*

</div>

### ⚡ Part 2: Power and timing of the cell

- **Leakage current** and its main sources, and the static power of a **1 MB cache** (assuming all power comes from the cells)
- **Write time** for "0" and for "1" (from 10% to 90% of `V_DD` and back)
- **Dynamic power** of a write operation

### 🖋️ Part 3: Layout of a single cell

- Layout from the stick diagram, within **60λ × 60λ**, passing **DRC**
- Diffusions and metals are planned so they connect when the cell is tiled in an array
- Pass **LVS**, set the **place-and-route boundary** of the cell, and report the cell size
- **PEX**: report the parasitic resistors and capacitors
- Estimate the **BL and WL capacitance** of an 8×8 array
- Run **SNM for Hold, Read and Write** on the extracted (Calibre) view and compare with the schematic results of Part 1

<div align="center">

<img src="images/hw3_sram_stick_diagram.png" alt="SRAM stick diagram" width="360">

*Figure 5: Stick diagram of the 6T SRAM cell.*

</div>

### 🧱 Part 4: The 8×8 array

Build the memory **hierarchically**: define the required terminals (data in/out, word lines, bit lines) and use bus notation to avoid drawing 8 separate wires per group.

<div align="center">

<img src="images/hw3_array_hierarchy.png" alt="Memory array hierarchy" width="480">

*Figure 6: Hierarchical structure of the memory array.*

</div>

<div align="center">

<img src="images/hw3_array_wl_bl_configuration.png" alt="WL and BL configuration" width="640">

*Figure 7: Word line and bit line configuration of the array.*

</div>

- Simulate a **write to the cell in row 4, column 6**
- Draw a minimal-area **array layout** by mirroring the cells around the x-axis to share supply lines, wells and bulk, then pass **DRC and LVS**

---

## 📂 Repository Contents

| Item | Description |
|---|---|
| `HW1` | Devices, inverter and buffer: schematics, simulations and layouts |
| `HW2` | 2×1 MUX and 8-bit barrel shifter |
| `HW3` | 6T SRAM cell (SNM, power, layout) and the 8×8 array |
| `images/` | Figures used in this README |

---

<div align="center">

*Course assignments created by Eliran Abdu (BGU, March 2023).*

</div>
