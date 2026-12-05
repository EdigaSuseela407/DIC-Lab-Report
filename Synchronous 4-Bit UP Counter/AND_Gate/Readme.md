# CMOS AND Gate

The AND gate is a basic combinational logic circuit that produces a HIGH output only when both input signals are HIGH.
The circuit is designed at the transistor level using CMOS technology and implemented using Cadence Virtuoso. The design includes transistor-level schematic creation, physical layout implementation, and transient simulation to verify its logical functionality.

## Logic Function

The Boolean expression for a 2-input AND gate is:

**Y = A · B**

Where:
- A and B are the input signals.
- Y is the output signal.

The output becomes logic HIGH (1) only when both inputs are logic HIGH (1).

## Truth Table

| Input A | Input B | Output Y |
|:---:|:---:|:---:|
| 0 | 0 | 0 |
| 0 | 1 | 0 |
| 1 | 0 | 0 |
| 1 | 1 | 1 |

## Working Principle

- When A = 0 and B = 0, the output is LOW.
- When A = 0 and B = 1, the output is LOW.
- When A = 1 and B = 0, the output is LOW.
- When A = 1 and B = 1, the output is HIGH.

The AND gate performs logical multiplication of the two input signals.

## Full-Custom CMOS Implementation

The AND gate is implemented using CMOS transistor-level design techniques.

A conventional static CMOS AND gate consists of:
- A 2-input NAND gate.
- A CMOS inverter connected at the NAND output.

The NAND gate generates the complemented AND function, and the inverter produces the final AND output.

