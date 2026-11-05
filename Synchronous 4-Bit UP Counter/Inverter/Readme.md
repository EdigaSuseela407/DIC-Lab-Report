
# Full-Custom CMOS Inverter Design

## Circuit Description
This cell implements a standard static CMOS inverter using one PMOS and one NMOS transistor. It serves as the foundational cell for complementation across control signals and state bits, optimized at the 45nm process node for symmetrical rise/fall times and minimal propagation delay.

## Circuit Operation
* **Input = 0 (Low):** The NMOS is cut off ($V_{GSn} < V_{Tn}$), and the PMOS is turned on ($V_{GSp} < V_{Tp}$), pulling the output node directly up to $V_{DD}$ (Logic High).
* **Input = 1 (High):** The PMOS is cut off, and the NMOS turns on, creating a direct low-resistance path to GND, discharging the output node to Logic Low.
   ## Truth Table

   | Input (In) | Output (Out) |
   | :---: | :---: |
   | 0 | 1 |
   | 1 | 0 |
