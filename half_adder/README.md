Half Adder Using Verilog HDL

1. Objective:
To design and simulate a Half Adder using Verilog HDL through structural modeling.

2. Theory:
A Half Adder is a combinational circuit that adds two single-bit binary inputs (A and B) and produces two outputs: Sum and Carry.

3. Boolean Expressions:
- Sum = A ⊕ B
- Carry = A · B
  
4. Truth Table:

| A | B | Sum | Carry |
|---|---|-----|-------|
| 0 | 0 |  0  |   0   |
| 0 | 1 |  1  |   0   |
| 1 | 0 |  1  |   0   |
| 1 | 1 |  0  |   1   |

5. Verilog Modeling:
Structural modeling using XOR and AND gate primitives.

6. Simulation:
- Platform: EDA Playground
- Simulator: Icarus Verilog
- All four input combinations were verified.

7. Applications:
1. Binary arithmetic circuits.
2. Building blocks for Full Adders.

8. Limitations:
A Half Adder cannot add three binary inputs because it does not have a Carry-in input.

9. Conclusion:
The Half Adder was successfully implemented using structural Verilog and verified through simulation.
