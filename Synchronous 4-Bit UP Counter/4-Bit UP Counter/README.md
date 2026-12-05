# Full-Custom Design and Implementation of a Synchronous 4-Bit UP Counter

## Project Description

This project focuses on the full-custom design and implementation of a Synchronous 4-Bit UP Counter using 45nm CMOS technology. The entire circuit is designed at the transistor level, starting from the basic logic gates and memory elements to the complete counter architecture.

The design is developed using Cadence Virtuoso, including transistor-level schematic design, physical layout implementation, and transient simulation. The counter is designed to perform synchronized binary up-counting from 0000 to 1111 using a common clock signal for all four flip-flops.

## Design Architecture

The complete counter is constructed using custom-designed CMOS building blocks:

- **Master-Slave D Flip-Flop:** Four negative pulse-triggered master-slave D flip-flops are used as memory elements. Each flip-flop is implemented using 8 NAND gates and 1 inverter.
- **NAND Gates:** Custom transistor-level NAND gate design.
- **Inverter:** Custom CMOS inverter design.
- **AND Gates:** Three AND gates are used in the combinational logic network.
- **XOR Gates:** Four XOR gates are used to generate the required counting logic.

## Functional Description

The counter performs 4-bit binary up-counting operation.

- **Clock:** A common clock signal synchronizes all four flip-flops.
- **Count Enable (CE):** Enables counting when CE = 1 and holds the current count when CE = 0.
- **Clear (clr):** Synchronous clear resets the counter output to 0000 on the next active clock edge.

The counter follows a modulo-16 counting sequence:

0000 → 0001 → 0010 → 0011 → 0100 → ... → 1110 → 1111 → 0000

## Full-Custom Implementation

The complete design is implemented using full-custom CMOS design methodology.

The implementation includes:

1. Transistor-level design of individual logic gates.
2. Custom design of master-slave D flip-flops.
3. Integration of flip-flops and combinational logic.
4. Complete transistor-level counter schematic.
5. Physical layout design and implementation.
6. Transient simulation and functional verification.

## Technology and Design Tools

- **Technology Node:** 45nm CMOS
- **Design Methodology:** Full-Custom CMOS Design
- **EDA Tool:** Cadence Virtuoso
- **Design Environment:** Schematic Editor, Layout Suite, and Analog Design Environment (ADE)
- **Total Transistor Count:** 210 (as per the design implementation)

## Simulation and Verification

Transient simulations are performed using Cadence Virtuoso to verify the functionality of the complete counter.

The simulation results demonstrate:

- Correct 4-bit binary up-counting sequence.
- Synchronous operation of all flip-flops.
- Count enable functionality.
- Synchronous clear operation.
- Correct output transitions with respect to the clock signal.

## Project Outcomes

The project demonstrates the complete full-custom CMOS design flow, from individual transistor-level building blocks to the integrated sequential circuit, including schematic design, physical layout, and simulation-based verification.
