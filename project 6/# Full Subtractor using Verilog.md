# Full Subtractor using Verilog

## Overview

A Full Subtractor is a combinational logic circuit that performs subtraction of three binary bits:

- A (Minuend)
- B (Subtrahend)
- Bin (Borrow Input)

Outputs:

- Difference
- Borrow

## Boolean Equations

Difference = A ⊕ B ⊕ Bin

Borrow = (~A & B) | (~A & Bin) | (B & Bin)

## Truth Table

| A | B | Bin | Difference | Borrow |
|---|---|-----|------------|--------|
|0|0|0|0|0|
|0|0|1|1|1|
|0|1|0|1|1|
|0|1|1|0|1|
|1|0|0|1|0|
|1|0|1|0|0|
|1|1|0|0|0|
|1|1|1|1|1|

## Files

- full_subtractor.v
- full_subtractor_tb.v
- README.md

## Simulation

Compile:

```bash
iverilog full_subtractor.v full_subtractor_tb.v
```

Run:

```bash
vvp a.out
```

Generate waveform:

```verilog
$dumpfile("full_subtractor.vcd");
$dumpvars(0, full_subtractor_tb);
```

View waveform:

```bash
gtkwave full_subtractor.vcd
```

## Applications

- Digital arithmetic circuits
- ALUs
- Computer processors
- Binary subtraction