CSCE 3301 - Computer Architecture
Project 1: femtoRV32 RISC-V FPGA Implementation and Testing
Spring 2026

Team Members
------------
1. Omar Azmy
2. Saif Hashish

Project Overview
----------------
This project implements a femtoRV32-style RISC-V processor that supports the RV32I base integer instruction set and uses a pipelined datapath with hazard handling. The design uses one shared byte-addressable memory for both instructions and data, as required by the project specification.

The implementation includes:
- Pipelined RV32I datapath
- Single shared instruction/data memory
- Register file with 32 general-purpose registers
- Immediate generator for RISC-V instruction formats
- Main control unit and ALU control unit
- ALU with arithmetic, logical, comparison, shift, multiply, divide, and remainder operations
- Branch and jump handling
- Forwarding unit for data hazards
- Hazard detection unit for load-use hazards
- Halt behavior for ECALL, EBREAK, PAUSE, FENCE, and FENCE.TSO
- Bonus Feature 1: RV32M integer multiplication and division support
- Bonus Feature 2: Python test program generator for random valid instruction sequences

Directory Structure
-------------------
The submitted zip file should follow this structure:

Project1_Submission/
|
|-- readme.txt
|-- report.pdf
|-- Verilog/
|   |-- Top_module.v
|   |-- Datapath.v
|   |-- Control_Unit.v
|   |-- ALU_control.v
|   |-- N_Bit_ALU.v
|   |-- RegFile.v
|   |-- Data_Mem.v
|   |-- IMMGen.v
|   |-- Branch_Logic.v
|   |-- N_Bit_Register.v
|   |-- N_Bit_Mux.v
|   |-- N_Bit_mux_4x1.v
|   |-- mux2x1.v
|   |-- RCA.v
|   |-- FA.v
|   |-- shift.v
|   |-- N_Bit_Shift12.v
|   |-- DFlipFlop.v
|   |-- BCD.v
|   |-- Four_Digit_Seven_Segment_Driver_Opimized.v
|   |-- defines.v
|
|-- test/
|   |-- testcases.hex.txt
|   |-- datamemory.hex.txt
|   |-- rv32m_testcases.hex.txt
|   |-- rv32m_datamemory.hex.txt
|   |-- test_generator.py
|
|-- journal/
|   |-- Omar_Azmy_journal.txt
|   |-- Saif_Hashish_journal.txt
|
|-- figures/
|   |-- Datapath.png
|   |-- waveform screenshots

Main Verilog Files
------------------
Top_module.v
    It connects the processor datapath to the clock, reset, memory, and debug/display outputs.

Datapath.v
    Main pipelined processor datapath. It contains the PC logic, pipeline registers, ALU path, forwarding paths, branch logic, memory path, and write-back path.

Control_Unit.v
    Decodes the instruction opcode and generates the main control signals, including Branch, MemRead, MemWrite, MemtoReg, ALUOp, ALUSrc, RegWrite, PC selection, and AUIPC control.

ALU_control.v
    Uses ALUOp, funct3, funct7, and RV32M instruction bits to generate the ALU select signal.

N_Bit_ALU.v
    Performs arithmetic, logical, comparison, shift, multiplication, division, and remainder operations.

RegFile.v
    Implements the 32-register RISC-V register file. Register x0 is treated as zero.

IMMGen.v
    Generates sign-extended immediate values for I-type, S-type, B-type, U-type, and J-type instructions.

Data_Mem.v
    Implements the shared byte-addressable memory used for both instruction fetch and data load/store operations.

Branch_Logic.v
    Determines whether branch instructions are taken using ALU flags and branch control information.

Supported RV32I Instruction Groups
----------------------------------
The design supports the main RV32I instruction groups:
- R-type arithmetic and logical instructions
- I-type arithmetic and logical instructions
- Load instructions: LB, LH, LW, LBU, LHU
- Store instructions: SB, SH, SW
- Branch instructions: BEQ, BNE, BLT, BGE, BLTU, BGEU
- Jump instructions: JAL, JALR
- Upper immediate instructions: LUI, AUIPC

Bonus Feature 1: RV32M Support
------------------------------
The processor includes support for RV32M integer multiplication and division instructions:

- MUL
- MULH
- MULHSU
- MULHU
- DIV
- DIVU
- REM
- REMU

Implementation notes:
- The ALU select signal was expanded to support additional operations.
- ALU_control.v detects RV32M instructions using the R-type opcode and funct7 = 0000001.
- N_Bit_ALU.v implements the multiply, divide, and remainder operations.
- Division by zero and signed overflow cases are handled according to RISC-V behavior.

Bonus Feature 2: Python Test Program Generator
----------------------------------------------
A Python test program generator is included to create random but valid RISC-V instruction sequences. The generator can be used to produce additional test programs for simulation.

The generator is intended to:
- Randomly select valid instruction formats
- Generate legal register numbers and immediates
- Output instruction hex values that can be loaded into instruction memory
- Help test different instruction combinations and hazard scenarios

Pipeline and Hazard Handling
----------------------------
The processor uses pipeline registers between stages:
- IF/ID
- ID/EX
- EX/MEM
- MEM/WB

Hazard handling includes:
- Forwarding from EX/MEM and MEM/WB to the ALU input paths
- Load-use hazard detection
- Pipeline stalling when loaded data is not yet available
- Bubble insertion by clearing control signals
- Branch outcome logic for control flow instructions

The forwarding unit generates ForwardA and ForwardB signals to choose the correct ALU operand values. EX/MEM forwarding is suppressed for load instructions because load data is not available until the memory stage.

Memory Organization
-------------------
The design uses one single-ported, byte-addressable memory for both instructions and data. To avoid structural conflicts between instruction fetch and data memory access, the processor follows an every-other-cycle issue approach.

The memory is initialized using hex files:
- testcases.hex.txt for instruction memory
- datamemory.hex.txt for data memory
- rv32m_testcases.hex.txt for RV32M bonus tests
- rv32m_datamemory.hex.txt for RV32M test data

Testing
-------
Testing was performed using simulation waveform inspection and hex-based test programs.

The tests cover:
- Arithmetic and logical instructions
- Shift instructions
- Comparison instructions
- Load and store instructions
- Branch and jump instructions
- Forwarding cases
- Load-use stalls
- Store-data forwarding
- Halt behavior
- RV32M multiplication, division, and remainder operations

Expected RV32M Test Results
---------------------------
For the RV32M test program, the expected stored memory results are:

mem[12] = 00000015    MUL result: 7 * 3 = 21
mem[16] = FFFFFFFF    MULH signed high-word test
mem[20] = FFFFFFFF    MULHSU mixed signed/unsigned high-word test
mem[24] = 00000000    MULHU unsigned high-word test
mem[28] = FFFFFFFD    DIV result: -10 / 3 = -3
mem[32] = 00000002    DIVU result: 7 / 3 = 2
mem[36] = FFFFFFFF    REM result: -10 % 3 = -1
mem[40] = 00000001    REMU result: 7 % 3 = 1
mem[44] = FFFFFFFF    DIV by zero result
mem[48] = 00000007    REM by zero result

Known Issues and Assumptions
----------------------------
- The design uses a single shared memory, so instruction fetch and data memory access are separated to avoid structural hazards.
- RV32M multiplication and division are implemented using Verilog arithmetic operators. This is simple and functional, but it may increase ALU delay after synthesis.
- Branch prediction is not implemented.
- Final timing should be checked after synthesis and implementation on the Nexys A7 FPGA.
- Waveform screenshots should be included in the final PDF report.

How to Run / Test
-----------------
1. Open the project in Vivado or the required Verilog simulation environment.
2. Add all files in the Verilog folder to the project.
3. Load the instruction and data memory hex files.
4. Run behavioral simulation.
5. Inspect the PC, instruction, ALU result, register write-back, memory values, forwarding signals, stall signal, and branch outcome.
6. Verify the expected register and memory outputs.
7. Program the Nexys A7 board if FPGA testing is required.

Release Notes
-------------
What works:
- RV32I instruction execution
- Pipelined datapath operation
- Register file read/write
- Immediate generation
- ALU operations
- Load and store operations
- Branch and jump handling
- Forwarding for common data hazards
- Load-use stall handling
- Single shared memory operation
- RV32M multiplication/division bonus feature
- Python random test program generator bonus feature


Authors
-------
Omar Azmy
Saif Hashish
