The proposed synchronous 4-bit up counter has 3 AND gates, 4 XOR gates and 4 master-slave D flip-flops. Same clock pulse is given to each flip-flop. So with every clock pulse the counter counts one step up. It is an up counter and 
starts from 0000. Then with clock pulse counts like 0001, 0010, 0011, 0100 up to 1111. Then it starts from 0000 again. 
Q0 is the LSB and Q3 is the MSB. 
The master-slave D flip-flop actually works at the falling edge of the clock. But because it is a master slave configuration, it actually stores the input at rising edge and it is given to the output at the falling edge of the clock. 
So change in counter output is observed in the falling edge of the clock. 
There are 2 additional inputs in the counter, count enable 
(CE) and clear (clr). 
1. Count Enable (CE) input: If CE=0, then counter stops counting. IF CE=1, each clock pulse results in a counting action.                                                                      
2. Clear (clr) input: If clr=1, then the counter output clears to 0000. If clr=0, each clock pulse results in a counting action. 
The control logic of the counter is as follows: The XOR gate complements each bit. The AND chain causes complement of a bit if all the bits toward LSB from it equal 1.The Count 
Enable forces all outputs of AND chain to 0 to “hold” the state. 

## Functional Truth Table

| Clock (CLK) | Clear (clr) | Count Enable (CE) | Next State (Q₃ Q₂ Q₁ Q₀) | Mode of Operation |
| :---: | :---: | :---: | :---: | :--- |
| \(\uparrow\) or \(\downarrow\) | 0 | 0 | Q₃ Q₂ Q₁ Q₀ (Unchanged) | **Hold State:** Counter disabled. |
| 1 → 0 (Falling) | 1 | X | `0 0 0 0` | **Synchronous Reset:** Clears array. |
| 1 → 0 (Falling) | 0 | 1 | `0 0 0 0` → `0 0 0 1` | **Count 0 → 1** |
| 1 → 0 (Falling) | 0 | 1 | `0 0 0 1` → `0 0 1 0` | **Count 1 → 2** |
| 1 → 0 (Falling) | 0 | 1 | `0 0 1 0` → `0 0 1 1` | **Count 2 → 3** |
| 1 → 0 (Falling) | 0 | 1 | `0 0 1 1` → `0 1 0 0` | **Count 3 → 4** |
| 1 → 0 (Falling) | 0 | 1 | `0 1 0 0` → `0 1 0 1` | **Count 4 → 5** |
| 1 → 0 (Falling) | 0 | 1 | `0 1 0 1` → `0 1 1 0` | **Count 5 → 6** |
| 1 → 0 (Falling) | 0 | 1 | `0 1 1 0` → `0 1 1 1` | **Count 6 → 7** |
| 1 → 0 (Falling) | 0 | 1 | `0 1 1 1` → `1 0 0 0` | **Count 7 → 8** |
| 1 → 0 (Falling) | 0 | 1 | `1 0 0 0` → `1 0 0 1` | **Count 8 → 9** |
| 1 → 0 (Falling) | 0 | 1 | `1 0 0 1` → `1 1 0 0` | **Count 9 → 10** |
| 1 → 0 (Falling) | 0 | 1 | `1 0 1 0` → `1 0 1 1` | **Count 10 → 11** |
| 1 → 0 (Falling) | 0 | 1 | `1 0 1 1` → `1 1 0 0` | **Count 11 → 12** |
| 1 → 0 (Falling) | 0 | 1 | `1 1 0 0` → `1 1 0 1` | **Count 12 → 13** |
| 1 → 0 (Falling) | 0 | 1 | `1 1 0 1` → `1 1 1 0` | **Count 13 → 14** |
| 1 → 0 (Falling) | 0 | 1 | `1 1 1 0` → `1 1 1 1` | **Count 14 → 15** |
| 1 → 0 (Falling) | 0 | 1 | `1 1 1 1` → `0 0 0 0` | **Overflow:** Rolls over back to zero. |

--------
