RIV32-FIVE-COMPACT-BLEND-OF-RISC-V-FIVE-STAGE-RV32I-INDENTITY is a compact five-stage pipelined RV32I processor core implemented in Verilog HDL, designed for the Cmod S7-25 FPGA board. It includes RTL design, simulation testbenches, FreeRTOS integration, and peripheral drivers, forming a functional System-on-Chip (SoC) for embedded applications.
Features


Fully functional RV32I pipeline (IF, ID, EX, MEM, WB)

Hazard detection and data forwarding logic

Support for CSR operations and interrupts

On-chip peripheral interfaces: UART, GPIO, LCD, I²C, RTC, Timer, Ultrasonic, Hygro sensor

FreeRTOS support for multitasking and scheduling

Synthesizable and testable on Xilinx Vivado using the Cmod-S7-25 FPGA


 Project Structure
├── Vivado Files/
│   ├── Cmod-S7-25-Master.xdc     # Constraints file for FPGA pin mapping
│   ├── run_vivado.tcl            # TCL script to automate build
│   └── rv32i_soc.mcs             # FPGA bitstream/output
│
├── rtl/                          # Core RTL implementation
│   ├── rv32i_core.v
│   ├── rv32i_alu.v
│   ├── rv32i_decoder.v
│   ├── rv32i_memoryaccess.v
│   ├── rv32i_writeback.v
│   └── ... (other pipeline modules)
│
├── test/                         # Simulation and testing
│   ├── rv32i_soc.v, rv32i_soc_TB.v
│   ├── rv32i_core.sby            # SymbiYosys verification
│   ├── wave.do, wave.gtkw        # Waveform configuration files
│   ├── entry.s, rv32i_linkerscript.ld
│   ├── test.sh                   # Test script
│   ├── extra/                    # Assembly & C test programs
│   ├── freertos/                 # FreeRTOS source and config
│   └── lib/                      # Peripheral driver library
│
└── Images/                       # Documentation and diagrams
    ├── 5 stage pipeline.png
    ├── SoC.png
    ├── synthesis.png
    └── top level soc.png



Tools & Requirements

Xilinx Vivado 2020.2+ (preferred 2025.1 verified)

SymbiYosys / GTKWave (for simulation and verification)

RISC-V GCC Toolchain

Optional: Cmod S7-25 FPGA board for hardware testing



Documentation

Refer to images in the /Images directory:

5 stage pipeline.png – Core datapath visualization

SoC.png / top level soc.png – Complete SoC architecture

synthesis.png – Vivado synthesis report screenshot
