# Full-Custom 2-Input CMOS AND Gate

## Circuit Description
This gate computes the serial carry look-ahead conditions for the upper stages of the synchronous counter sequence. To match standard static CMOS rules, it is implemented hierarchically by cascading the custom 2-Input NAND gate with a static CMOS inverter.

## Circuit Operation
* **Any Input = 0 (Low):** The intermediate NAND stage outputs a Logic High ($V_{DD}$). The subsequent inverter flips this state, resulting in a clean Logic Low (`0`) output.
* **Both Inputs = 1 (High):** The intermediate NAND network switches to a Logic Low (`0`). The inverter buffers and drives this state to a stable Logic High ($V_{DD}$).
  ## Truth Table

| Input A | Input B | Output Y |
| :---: | :---: | :---: |
| 0 | 0 | 0 |
| 0 | 1 | 0 |
| 1 | 0 | 0 |
| 1 | 1 | 1 |
