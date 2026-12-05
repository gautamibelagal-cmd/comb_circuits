Full Adder Using Verilog HDL

1. Objective:
To design and simulate a Full Adder using Verilog HDL through structural modeling.

2. Theory:
A Full Adder is a combinational circuit that adds three single-bit binary inputs (A, B and Cin) and produces two outputs: Sum and Carry-out (Cout).

3. Boolean Expressions:
- Sum = A ⊕ B ⊕ Cin
- Cout = AB + BCin + ACin

4. Truth Table:

| A | B | Cin | Sum | Cout |
|---|---|-----|-----|------|
| 0 | 0 |  0  |  0  |  0   |
| 0 | 0 |  1  |  1  |  0   |
| 0 | 1 |  0  |  1  |  0   |
| 0 | 1 |  1  |  0  |  1   |
| 1 | 0 |  0  |  1  |  0   |
| 1 | 0 |  1  |  0  |  1   |
| 1 | 1 |  0  |  0  |  1   |
| 1 | 1 |  1  |  1  |  1   |

5. Verilog Modeling:
Structural modeling using two Half Adder modules and one OR gate.

6. Simulation:
- Platform: EDA Playground
- Simulator: Icarus Verilog
- All eight input combinations are tested using a testbench.

7. Applications:
- Multi-bit binary addition circuits.
- Ripple Carry Adders.

8. Limitations:
A single Full Adder cannot perform multi-bit binary addition independently. Multiple Full Adders must be connected in cascade to perform multi-bit addition.

9. Conclusion:
The Full Adder is designed using structural Verilog modeling and verified through simulation against its truth table.
