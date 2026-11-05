# Full-Custom Master-Slave D Flip-Flop (MS-DFF)

## Circuit Description
This memory cell serves as an individual bit register within the 4-bit synchronous counter array. Built from 8 cross-coupled NAND gates and a driving clock inverter, it acts as a negative pulse-triggered register that isolates state modifications from input glitch propagation.

## Circuit Operation
* **Clock = 1 (High Phase):** The master latch stage is enabled and transparently tracks the data input ($D$). Concurrently, the slave latch stage is locked, securely holding and displaying the stable state of the previous cycle at the output ($Q$).
* **Clock Transition ($1 \rightarrow 0$):** The master latch instantly isolates its internal states from further variations at the input ($D$). The slave stage becomes active, passing the master latch's isolated data forward to drive the primary output ($Q$).

## Truth Table

| Clock (CLK) | Input (D) | Output ($Q_{next}$) | State |
| :---: | :---: | :---: | :---: |
| 1 or 0 | X | $Q_{prev}$ | No Change (Hold) |
| $1 \rightarrow 0$ (Falling Edge) | 0 | 0 | Reset |
| $1 \rightarrow 0$ (Falling Edge) | 1 | 1 | Set |
