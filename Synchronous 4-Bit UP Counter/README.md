# Design and Implementation of a Synchronous 4-Bit UP Counter

## Project Overview
This mini-project presents the full-custom design, implementation, and analysis of a **Synchronous 4-Bit UP Counter** developed for the PhD Digital IC Lab coursework. While the reference baseline architecture utilizes a 180nm CMOS process node, this implementation scales the entire design down to a modern **45nm CMOS technology node** to analyze area reduction, propagation delay optimization, and power dissipation dynamics at deep sub-micron scales.

## Circuit Architecture & Implementation
The synchronous counter is engineered using an optimized hierarchical structure to guarantee glitch-free, reliable performance through simultaneous clock triggering across all states:

* **Memory Elements:** Four negative pulse-triggered Master-Slave D Flip-Flops (MS-DFF). Each MS-DFF consists of 8 NAND gates and an inverter, protecting outputs from input glitches. Data is sampled on the rising edge and propagated to the output on the falling edge of the clock cycle.
* **Combinational Logic:** Integrated chain consisting of 3 AND gates and 4 XOR gates to compute the sequential up-counting logic states (from `0000` through `1111`).
* **Control Features:** 
  * **Count Enable (CE):** Active-high input; when pulled low (`CE=0`), it forces the internal logic to freeze the current counter state.
  * **Clear (clr):** Synchronous override input; when asserted high (`clr=1`), it clears the counter sequence back to `0000`.

## Reference Architecture vs. 45nm Implementation Scales
The custom cell components are designed using a static CMOS logic style, scaled aggressively from the reference metrics:

| Attribute | Reference Baseline (180nm) | Scaled Implementation (45nm) |
| :--- | :--- | :--- |
| **Total Transistor Count** | 210 Transistors | 210 Transistors |
| **Technology Node** | 180nm CMOS | 45nm CMOS |
| **Core Cell Topology** | Master-Slave DFF (NAND-based) | Master-Slave DFF (NAND-based) |
| **Simulation Environment** | Cadence Virtuoso ADE | Cadence Virtuoso ADE |
| **Layout Strategy** | Sea of Gate Arrays Concept | High-Density Custom Layout |

## Full-Custom Design Layouts & Schematics
Below are the schematic capture files, physical layouts, and transient verification waveforms extracted from Cadence Virtuoso:

### 1. Transistor-Level Schematics
![Top Counter Schematic](./schematic_counter.png)
*Figure 1: Full schematic layout of the Synchronous 4-Bit Up Counter showcasing the MS-DFF block structures and logic gates.*

### 2. High-Density Physical Layout
![Top Counter Layout](./layout_counter.png)
*Figure 2: Physical layout design optimized for minimized silicon area consumption.*

### 3. Transient Analysis Verification Waveforms
![Transient Waveforms](./simulation_waveforms.png)
*Figure 3: Transient response waveforms verifying functionality under test conditions (Count Enable and Synchronous Clear cycles).*
