# Full-Custom 2-Input CMOS XOR Gate

## Circuit Description
This gate computes the next-state toggle logic conditions ($Q \oplus \text{Condition}$) for each flip-flop bit in the sequential line. Optimized with a balanced layout topology at 45nm, it prevents state glitches during synchronized clock edges.

## Circuit Operation
* **Inputs Match (00 or 11):** The internal networks successfully shut off paths to the supply rail while providing strong conduction pathways down to ground, asserting a Logic Low (`0`).
* **Inputs Differ (01 or 10):** The cross-coupled cell structures isolate the low-side path and open charging paths to the high-side rail, outputting a Logic High (`1`).

## Truth Table

| Input A | Input B | Output Y |
| :---: | :---: | :---: |
| 0 | 0 | 0 |
| 0 | 1 | 1 |
| 1 | 0 | 1 |
| 1 | 1 | 0 |
