# 1-Bit Master-Slave D Flip-Flop

## Circuit Description

This project focuses on the full-custom design and implementation of a 1-Bit Master-Slave D Flip-Flop using 45nm CMOS technology.

A Master-Slave D Flip-Flop is a sequential storage element consisting of two cascaded latches: a Master latch and a Slave latch. It stores one bit of binary data and transfers the stored data to the output based on the clock signal.

The design is implemented at the transistor level using CMOS NAND gates and an inverter. The complete circuit is designed, simulated, and verified using Cadence Virtuoso.

## Circuit Architecture

The Master-Slave D Flip-Flop consists of the following components:

- **Master Latch:** Captures and stores the input data during its active clock phase.
- **Slave Latch:** Transfers the stored master data to the output during the opposite clock phase.
- **NAND Gates:** Eight NAND gates are used to construct the master and slave latch sections.
- **Inverter:** One inverter generates the complementary clock signal required for latch operation.

**Total Logic Components:**
- 8 NAND Gates
- 1 CMOS Inverter

## Working Principle

The Master-Slave D Flip-Flop operates using two cascaded latches controlled by complementary clock signals.

1. During the HIGH clock phase, the Master latch captures the input data (D), while the Slave latch holds its previous output.
2. During the LOW clock phase, the Master latch holds the captured data, while the Slave latch transfers the stored data to the output (Q).
3. Therefore, the output updates on the falling edge of the clock.

This configuration provides negative-edge-triggered operation and prevents direct input changes from propagating to the output during the same clock phase.

## Truth Table

| Clock | D | Q (Next State) |
|:---:|:---:|:---:|
| Falling edge (↓) | 0 | 0 |
| Falling edge (↓) | 1 | 1 |
| No active edge | X | Previous Q |

**Characteristic Equation:**

Q(next) = D at the falling edge of the clock.

## Full-Custom CMOS Implementation

The complete flip-flop is implemented using full-custom CMOS design methodology.

The implementation includes:

1. Transistor-level design of CMOS NAND gates.
2. Transistor-level CMOS inverter design.
3. Master latch implementation.
4. Slave latch implementation.
5. Integration of master and slave sections.
6. Complete flip-flop schematic design.
7. Physical layout implementation.

## Simulation and Verification

Transient simulation is performed using Cadence Virtuoso to verify the functionality of the Master-Slave D Flip-Flop.

The simulation verifies:

- Correct data storage in the Master latch.
- Proper data transfer through the Slave latch.
- Negative-edge-triggered output operation.
- Correct output response for different input data conditions.
- Proper operation of complementary clock signals.
