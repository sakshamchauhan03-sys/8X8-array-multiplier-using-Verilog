# 8x8 Hardware Multiplier in Verilog

## Overview
This repository contains the Register Transfer Level (RTL) design of an 8x8-bit digital multiplier written in Verilog. 

**Key Features:**
* 8-bit multiplicand and 8-bit multiplier inputs.
* 16-bit product output.
* Design Architecture: [e.g., Combinational Array Multiplier / Wallace Tree / Booth's Algorithm]
* Hardware Target: [e.g., Xilinx Basys 3 / Artix-7, or "Platform Independent RTL"]

## Tools Used
* **HDL:** Verilog (IEEE 1364-2001)
* **Synthesis & Implementation:** Xilinx Vivado [Insert Version, e.g., 2023.1]
* **Simulation:** [e.g., Vivado Simulator (XSim) / ModelSim / Icarus Verilog]

## Repository Structure
```text
├── src/ 
│   └── multiplier8x8.v      # Main RTL source code
├── tb/
│   └── multiplier8x8_tb.v   # Testbench for behavioral simulation
├── constraints/
│   └── [board_name].xdc     # FPGA physical pin constraints (if applicable)
├── .gitignore               # Ignores Vivado build files and binaries
└── README.md
