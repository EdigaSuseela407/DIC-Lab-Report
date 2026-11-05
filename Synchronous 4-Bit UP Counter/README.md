# Design and Implementation of a Synchronous 4-Bit UP Counter

## Project Description
This project covers the full-custom design, layout implementation, and simulation of a **Synchronous 4-Bit UP Counter** using a **45nm CMOS technology node**. The design focuses on implementing a glitch-free, reliable sequential circuit by utilizing a unified clocking strategy across all memory elements to minimize total propagation delays.

## Circuit Architecture & Design Features
The hardware architecture is constructed hierarchically from custom transistor-level cells:

* **Memory Elements:** Four negative pulse-triggered Master-Slave D Flip-Flops (MS-DFF). Each flip-flop is implemented using 8 NAND gates and 1 inverter. Data is latched on the rising edge and updated at the output on the falling edge of the clock to prevent race conditions or input glitch propagation.
* **Combinational Logic:** An optimized gating chain consisting of 3 AND gates and 4 XOR gates to handle the sequential up-counting sequence from `0000` to `1111`.
* **Control Inputs:** 
  * **Count Enable (CE):** Drives the count state. When `CE=1`, the counter increments on the clock transition. When `CE=0`, the counter holds its current state.
  * **Clear (clr):** Synchronous clear functionality. Asserting `clr=1` resets all counter outputs to `0000` on the next valid clock edge.

## Implementation Details
* **Technology Node:** 45nm CMOS Process
* **Total Transistor Count:** 210 Transistors
* **Design Tools:** Cadence Virtuoso (Schematic Editor, Layout Suite, and Analog Design Environment)

## Custom Design Schematics & Layouts

### 1. Transistor-Level Schematics

 * Full-custom schematic of the Synchronous 4-Bit Up Counter including the gate-level and flip-flop connections.*

### 2. Physical Layout Design

* Custom physical layout optimized for high density and reduced silicon area.*

### 3. Simulation & Transient Analysis
* Transient response waveforms verifying correct up-counting functionality along with clear and enable control transitions.*

