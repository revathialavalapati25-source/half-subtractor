# Half Subtractor using Verilog

## Overview
A Half Subtractor is a combinational logic circuit that subtracts two single-bit binary numbers. It has two inputs:

- A (Minuend)
- B (Subtrahend)

and produces two outputs:

- Difference (D)
- Borrow (Borrow)

## Truth Table

| A | B | Difference | Borrow |
|---|---|------------|--------|
| 0 | 0 | 0 | 0 |
| 0 | 1 | 1 | 1 |
| 1 | 0 | 1 | 0 |
| 1 | 1 | 0 | 0 |

## Logic Equations

Difference = A XOR B

Borrow = (~A) AND B

## Files

- `half_subtractor.v` - Verilog design
- `half_subtractor_tb.v` - Testbench
- `simulation/` - Simulation results

## Tools Used

- Verilog HDL
- ModelSim / Vivado / Icarus Verilog
- GTKWave (optional)

## How to Run

Compile

```bash
iverilog -o half_subtractor half_subtractor.v half_subtractor_tb.v
```

Run

```bash
vvp half_subtractor
```

Generate Waveform

```bash
gtkwave half_subtractor.vcd
```

## Expected Output

```
A=0 B=0 Difference=0 Borrow=0
A=0 B=1 Difference=1 Borrow=1
A=1 B=0 Difference=1 Borrow=0
A=1 B=1 Difference=0 Borrow=0
```

## Author

Your Name
