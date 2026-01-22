# 3-Stage Pipelined RISC-V Processor (SystemVerilog)

This repository contains a compact and educational RTL implementation of a 3-stage pipelined RISC-V processor written in SystemVerilog.
The processor is designed for learning, simulation, and basic verification purposes.
# Key Features

Modular and lightweight SystemVerilog RTL design

Three pipeline stages: Instruction Fetch, Execute, and Write Back

Basic control logic and pipeline hazard handling

Includes a testbench for functional verification through simulation
# Important Files

processor.sv – Top-level processor module

tb_processor.sv – Testbench for simulation

reg_file.sv – Register file module

alu.sv, controller.sv, hazard_unit.sv, pc.sv, imm_gen.sv – Core processor components

inst_mem.sv, data_mem.sv – Instruction and data memory modules
# Simulation Instructions (ModelSim / Questa)
1. Compile the design
vlib work
vlog -sv *.sv
2. Run the testbench
vsim -c work.tb_processor -do "run -all; quit"
3. View simulation waveforms
gtkwave processor.vcd
# Author

Eman Liaqat
Computer Architecture Project

