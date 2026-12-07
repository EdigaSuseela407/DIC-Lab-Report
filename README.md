# Design and Implementation of a Full-Custom Synchronous 4-Bit UP Counter

## 1. Project Description

This project presents the full-custom design, schematic implementation, physical layout design, and transient simulation of a **Synchronous 4-Bit UP Counter** using 45 nm CMOS technology.

The counter is designed at the transistor level using basic logic gates and Master-Slave D Flip-Flops. The complete circuit is implemented using Cadence Virtuoso.

A synchronous counter is a sequential digital circuit in which all flip-flops operate using a common clock signal. Unlike an asynchronous counter, all flip-flops receive the same clock, allowing the counter bits to update together at the active clock edge.

The counter generates a 4-bit binary counting sequence from `0000` to `1111` (0 to 15) and then repeats the sequence.

The design includes Count Enable (CE) and synchronous Clear (clr) control inputs.

## 2. Design Specifications

| Parameter | Description |
|---|---|
| Project | Synchronous 4-Bit UP Counter |
| Design Methodology | Full-Custom Design |
| Technology Node | 45 nm CMOS |
| Design Tool | Cadence Virtuoso |
| Circuit Type | Sequential Digital Circuit |
| Counter Size | 4-bit |
| Number of Flip-Flops | 4 |
| Flip-Flop Type | Master-Slave D Flip-Flop |
| Logic Gates | 3 AND gates and 4 XOR gates |
| Total Transistor Count | 210 |
| Count Sequence | 0000 to 1111 |
| Control Inputs | CE and clr |
| Clock | Common clock |
| Clear Type | Synchronous Clear |

## 3.Synchronous 4-Bit UP Counter

A synchronous 4-bit UP counter is a digital sequential circuit that counts upward in binary from 0 to 15.

It consists of four flip-flops connected to a common clock signal. Since all flip-flops receive the same clock, their outputs are updated simultaneously at the active clock edge.

The counter has four output bits:

- Q0 – Least Significant Bit (LSB)
- Q1 – Second bit
- Q2 – Third bit
- Q3 – Most Significant Bit (MSB)

The counter has a total of 16 possible states because:

Number of states = 2⁴ = 16.

After reaching the maximum count of `1111`, the counter returns to `0000` and starts counting again.

## 4. Circuit Architecture and Description

The complete synchronous 4-bit UP counter is constructed using custom-designed logic gates and Master-Slave D Flip-Flops.

### 4.1 Master-Slave D Flip-Flop

Four negative-edge-triggered Master-Slave D Flip-Flops are used as the memory elements.

Each Master-Slave D Flip-Flop is implemented using:

- 8 NAND gates
- 1 inverter

The master stage captures the input data during its active clock phase, while the slave stage transfers the stored data to the output during the opposite clock phase.

The resulting flip-flop updates its output on the falling edge of the clock.

### 4.2 AND Gates

Three AND gates are used to generate the carry conditions required for binary counting.

The carry conditions are:

- C1 = CE × Q0
- C2 = C1 × Q1
- C3 = C2 × Q2

These signals determine when the higher-order bits should toggle.

### 4.3 XOR Gates

Four XOR gates are used to generate the next-state data for the four flip-flops.

The XOR operation toggles a bit whenever its corresponding carry condition is HIGH.

### 4.4 Control Inputs

**Count Enable (CE):**

- CE = 1: Counter increments at each active clock edge.
- CE = 0: Counter holds its previous state.

**Clear (clr):**

- clr = 1: Counter outputs are synchronously reset to `0000` at the next active clock edge.
- clr = 0: Normal counting operation is enabled.

## 5. Counting Sequence and Truth Table

The following table represents the normal counting sequence when CE = 1 and clr = 0.

| Decimal | Q3 | Q2 | Q1 | Q0 |
|---:|---:|---:|---:|---:|
| 0 | 0 | 0 | 0 | 0 |
| 1 | 0 | 0 | 0 | 1 |
| 2 | 0 | 0 | 1 | 0 |
| 3 | 0 | 0 | 1 | 1 |
| 4 | 0 | 1 | 0 | 0 |
| 5 | 0 | 1 | 0 | 1 |
| 6 | 0 | 1 | 1 | 0 |
| 7 | 0 | 1 | 1 | 1 |
| 8 | 1 | 0 | 0 | 0 |
| 9 | 1 | 0 | 0 | 1 |
| 10 | 1 | 0 | 1 | 0 |
| 11 | 1 | 0 | 1 | 1 |
| 12 | 1 | 1 | 0 | 0 |
| 13 | 1 | 1 | 0 | 1 |
| 14 | 1 | 1 | 1 | 0 |
| 15 | 1 | 1 | 1 | 1 |
| 0 | 0 | 0 | 0 | 0 |

## 6. Functional Operation

The counter operates according to the following conditions:

1. When clr = 1, all four outputs are cleared to zero at the next active clock edge.
2. When clr = 0 and CE = 1, the counter increments by one.
3. When clr = 0 and CE = 0, the counter maintains its previous state.
4. After reaching `1111`, the counter returns to `0000`.

The common clock ensures synchronous operation of all four flip-flops.

## 7. Simulation Using Cadence Virtuoso

The complete circuit is designed and simulated using Cadence Virtuoso.

The simulation process includes:

1. Designing the individual logic gates at the transistor level.
2. Implementing the Master-Slave D Flip-Flop.
3. Creating the four-bit counter architecture.
4. Connecting the common clock, CE and clr signals.
5. Performing transient analysis.
6. Observing the output waveforms.
7. Evaluating propagation delay and power-related performance parameters.

### Simulation Parameters

| Parameter | Value |
|---|---:|
| Technology | 45 nm  |
| Supply Voltage | 1.0 V |
| Clock Frequency | 50 MHz |
| Analysis Type | Transient Analysis |
| Simulation Tool | Cadence Virtuoso  |

## 8. Simulation Waveform Analysis

The transient waveforms are used to verify the functionality of the synchronous 4-bit UP counter.

The important signals observed are:

- CLK – Common clock signal.
- CE – Count enable signal.
- clr – Synchronous clear signal.
- Q0, Q1, Q2, Q3 – Counter outputs.
- QB0, QB1, QB2, QB3 – Complementary outputs.

### Waveform Observations

**Clock Signal:**

The clock signal is applied commonly to all four flip-flops. The counter output changes on the falling edge of the clock.

**Count Enable:**

When CE is HIGH, the counter performs binary up-counting. When CE is LOW, the counter holds its previous state.

**Clear Signal:**

When clr is asserted, the counter is synchronously cleared to `0000` at the next active clock edge.

**Counter Outputs:**

- Q0 toggles at every enabled counting edge.
- Q1 toggles when Q0 is HIGH.
- Q2 toggles when Q1 and Q0 are HIGH.
- Q3 toggles when Q2, Q1 and Q0 are HIGH.

The output waveforms verify the binary counting operation and the control functionality.

## 9. Performance Analysis ##

The performance of the synchronous 4-bit UP counter is evaluated using propagation delay, dynamic power, static power, Power Delay Product (PDP), and Energy Delay Product (EDP) obtained from Cadence Virtuoso ADE L transient simulations at the 45 nm technology node.

## 9.1 Performance Results ##

**Parameter**           |           **Value**          |         **Unit**
|---|---|---|
Technology Node         |        45                     | nm
Supply Voltage (VDD)     |       1.0                    | V
Clock Frequency (f)       |      100                    | MHz
tPHL                       |     20                      | ps
tPLH                          |  22                      |ps
Average Propagation Delay (tPD)| 21                      |ps
Dynamic Power (Pdynamic)       |164.105 (0.1641)        |nW (µW)
Static Power (Pstatic)         | 684.456 (0.6845)        |nW (µW)
Total Power (Ptotal)           |848.561 (0.8486)        |nW (µW)
Power Delay Product (PDP)       |0.01782 (17.82 aJ)      |fJ
Energy Delay Product (EDP)      |0.0003742               |fJ·ns

## 9.2 Propagation Delay

Propagation delay represents the time taken for the output to respond to an active clock transition.

 tPHL: High-to-low output propagation delay = 20 ps

 tPLH: Low-to-high output propagation delay = 22 ps

Average propagation delay:
tPD = (tPHL + tPLH) / 2
tPD = (20 + 22) / 2 = 21 ps

## 9.3 Total Power

Total average power is measured across the complete 16-state counting cycle (0 to 160 ns) using 

** average((-1 * VT("/net3") * IT("/V2/PLUS"))):**

Ptotal = Pdynamic + Pstatic

Ptotal = 164.105 nW + 684.456 nW = 848.561 nW (0.8486 µW)

## 9.4 Static Power

Static power is the power consumed due to subthreshold and gate-oxide leakage currents when the circuit is in a steady (non-switching) state. 
In Cadence ADE L, it is measured over a non-switching window (2 ns to 8 ns) using average(clip((-1 * VT("/net3") * IT("/V2/PLUS")) 2e-09 8e-09)).

Pstatic = VDD × Ileakage

With VDD = 1.0 V and simulated average standby leakage current Ileakage = 684.456 nA:

Pstatic = 1.0 V × 684.456 nA = 684.456 nW (0.6845 µW)

## 9.5 Dynamic Power

Dynamic power is the power consumed during logic transitions and capacitive charging/discharging in the circuit. 

In ADE L, it is obtained by subtracting static standby power from total average power (P_total - p_static):

Pdynamic = Ptotal - Pstatic
Pdynamic = 848.561 nW - 684.456 nW = 164.105 nW (0.1641 µW)

## 9.6 Power Delay Product (PDP)

PDP represents the energy efficiency metric defined as the product of total average power consumption and average propagation delay:

PDP = Ptotal × tPD

PDP = (848.561 × 10^-9 W) × (21 × 10^-12 s)

PDP = 1.78198 × 10^-17 J = 0.01782 fJ (17.82 aJ)

## 9.7 Energy Delay Product (EDP)

EDP evaluates both energy efficiency and switching speed by multiplying PDP by the average propagation delay:

EDP = Ptotal × tPD^2 = PDP × tPD

EDP = (848.561 × 10^-9 W) × (21 × 10^-12 s)^2

EDP = 3.74215 × 10^-28 J·s = 0.0003742 fJ·ns

## 10. Design Outcomes

The following outcomes are obtained from the design and functional simulation:

- Successful full-custom implementation of a synchronous 4-bit UP counter.
- Integration of four Master-Slave D Flip-Flops.
- Implementation of combinational logic using AND and XOR gates.
- Verification of the binary counting sequence from `0000` to `1111`.
- Demonstration of Count Enable functionality.
- Demonstration of synchronous Clear functionality.
- Observation of counter output and complementary output waveforms.
- Preliminary evaluation of delay and power-related performance using 45 nm reference assumptions.

## 11. Applications

Synchronous 4-bit UP counters are used in various digital systems, including:

1. Digital clocks and timers.
2. Frequency division circuits.
3. Event counting systems.
4. Digital control circuits.
5. Sequence generators.
6. Address generation circuits.
7. Finite State Machines (FSMs).
8. Digital signal processing systems.
9. Embedded control applications.
10. Arithmetic and counting units.

## 12. Conclusion

The synchronous 4-bit UP counter is successfully designed using a full-custom CMOS design methodology in 45 nm technology.

The design integrates four Master-Slave D Flip-Flops with AND and XOR logic gates to achieve synchronous binary up-counting.

The transient simulation demonstrates the expected counting behavior, common-clock operation, and control functionality through Count Enable and synchronous Clear inputs.

This project demonstrates the design and implementation of a sequential digital circuit at the transistor level using Cadence Virtuoso.

## 13. Tools and Technologies

- Cadence Virtuoso Schematic Editor
- Cadence Virtuoso Layout Suite
- Cadence Virtuoso Analog Design Environment (ADE)
- 45 nm CMOS Technology


**Project Type:** Full-Custom VLSI Design

**Circuit:** Synchronous 4-Bit UP Counter

**Technology:** 45 nm CMOS

**Design Tool:** Cadence Virtuoso
 

