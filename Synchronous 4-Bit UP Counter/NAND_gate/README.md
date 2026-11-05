# Full-Custom 2-Input CMOS NAND Gate

## Circuit Description
This cell implements a 2-Input static CMOS NAND gate, consisting of a pull-up network (PUN) with two PMOS transistors in parallel and a pull-down network (PDN) with two NMOS transistors in series. This layout forms the core structural gate used to build the NAND-based Master-Slave D Flip-Flops in the counter.

## Circuit Operation
* **Any Input = 0 (Low):** The series NMOS path to ground is broken while at least one parallel PMOS conducts, pulling the output immediately to $V_{DD}$ (Logic High).
* **Both Inputs = 1 (High):** Both parallel PMOS devices are driven into cutoff while both series NMOS devices conduct, driving the output to ground (Logic Low).

## Truth Table

| Input A | Input B | Output Y |
| :---: | :---: | :---: |
| 0 | 0 | 1 |
| 0 | 1 | 1 |
| 1 | 0 | 1 |
| 1 | 1 | 0 |
