# Sandeep Gorrepati

**Design Verification / Pre-Silicon Verification | SystemVerilog · UVM · SVA · Python**

2025 ECE graduate building digital hardware and self-checking verification environments.
My work focuses on protocol checking, reference-model scoreboards, CPU RTL debug,
scoped coverage and reproducible regressions.

Based in Rajahmundry, India · Bengaluru preferred · open to relocation  
[LinkedIn](https://linkedin.com/in/sandeep-gorrepati-vlsi) · [Email](mailto:sandeep2gvn@gmail.com)

## Start here: four main projects

| Project | Engineering work | Evidence |
|---|---|---|
| [AXI4-Lite UVM verification](https://github.com/SandeepGorrepati/axi4lite-uvm-verification) | Multi-seed UVM, scoreboard, RAL, coverage, mid-transaction reset recovery and response-order SVA | 12 UVM runs across three seeds, plus an isolated unsolicited RVALID assertion at 65 ns. Separate Icarus and actual-DUT 24-step bounded safety. |
| [Five-stage RISC-V CPU](https://github.com/SandeepGorrepati/rv32i-5stage-pipelined-core) | RV32I-subset RTL including LUI, AUIPC and JALR, forwarding, load-use interlocks, redirects and retirement tracking | 46 Python-oracle programs plus retirement, decode and hazard checks. Yosys SAT checked the interlock truth table. |
| [Memory-controller verification](https://github.com/SandeepGorrepati/ddr-controller-verification) | Request/response memory regression plus a standalone banked DRAM command/timing model | 2,200 request-oracle cycles with 1,329 read responses, plus 70 command checks for ACT/PRE/RD/WR, refresh, and timing boundaries. |
| [Signed matrix MAC verification](https://github.com/SandeepGorrepati/ai-mac-array-verification) | Independent Python model for signed arithmetic, saturation, streaming latency and reset | 2,022 matrix comparisons across six configurations; all 11 defined manual coverage bins hit. |

Each repository documents its tests, commands, results and limitations.
The CPU implements a subset of RV32I; the memory project is not a DDR4 controller;
the MAC is a matrix compute block rather than a complete AI accelerator.
Coverage results apply to the explicitly defined bins and runs.

## Supporting work

These are separate protocol and tooling exercises, rather than additional flagship projects.

| Area | Repository | Distinct purpose |
|---|---|---|
| Clock-domain crossing | [Asynchronous FIFO](https://github.com/SandeepGorrepati/async-fifo) | Gray-coded pointers, two-stage synchronizers and reset recovery. Nine randomized runs and a 64-step bounded formal check. |
| Protocol translation | [AXI4-Lite packet bridge](https://github.com/SandeepGorrepati/axi4-lite-pcie-bridge) | Independent AW/W capture, packet backpressure and completion/error routing; 1,075 oracle write/read pairs. Educational packet format, not PCIe-compliant hardware. |
| Serial protocol DV | [SPI master with cocotb](https://github.com/SandeepGorrepati/spi-master-cocotb) | Slave BFM and bidirectional scoreboard over 48 transfers across four CPOL/CPHA modes. |
| Register-interface DV | [APB register file with cocotb](https://github.com/SandeepGorrepati/apb-regfile-cocotb) | SETUP/ACCESS sequencing, six passing tests and three detected mutations. |
| Physical implementation | [Sky130 HD ALU](https://github.com/SandeepGorrepati/rtl-to-gdsii-openroad-flow/tree/main/physical) | Routed 32-bit combinational ALU with OpenROAD, SPEF extraction and GDSII readback. Local KLayout checks recorded zero markers in the supplied DRC deck and 101 terminal matches with an adapted LVS deck. Educational flow without foundry signoff. |

### Additional learning exercises

- [Scan-chain and stuck-at ATPG](https://github.com/SandeepGorrepati/dft-scan-atpg): 64 functional captures, eight scan patterns and nine ATPG vectors covering 80 modeled stuck-at faults.
- [Registered-ALU synthesis / timing lab](https://github.com/SandeepGorrepati/synth-sta): 8-bit registered ALU mapped with Sky130 HD. Pre-layout OpenSTA reported −0.59 ns setup WNS at a 2 ns target. Timing remains open.
- [Earlier standalone AXI assertion demo](https://github.com/SandeepGorrepati/axi-lite-sva-covergroup-proof): historical example. The main AXI repository above is the maintained portfolio reference.

December validation included AI-assisted testbench changes, tool setup, regression runs and documentation. Results describe the linked implementations and their stated test scope.

## Technical focus

- **Verification:** SystemVerilog, UVM/RAL, scoreboards, constrained stimulus, SVA, functional coverage and protocol debug.
- **RTL:** Verilog/SystemVerilog, FSMs, pipelines, hazards/forwarding and AXI4-Lite interfaces.
- **Automation:** Python, cocotb, Make, GitHub Actions, Git and Linux.
- **Executed main-project flows:** Icarus Verilog, Verilator/UVM and Yosys simulation/formal/synthesis workflows.

Seeking entry-level **Design Verification / Pre-Silicon Verification**, followed by
**RTL / Digital Design** and **hardware-focused Validation / Emulation** opportunities.
