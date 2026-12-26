# Sandeep Gorrepati

**Design Verification / Pre-Silicon Verification | SystemVerilog · UVM · SVA · Python**

2025 ECE graduate building digital hardware and self-checking verification environments.
My work focuses on protocol checking, reference-model scoreboards, CPU RTL debug,
scoped coverage and reproducible regressions.

Based in Rajahmundry, Andhra Pradesh, India · Open to relocation worldwide  
[LinkedIn](https://linkedin.com/in/sandeep-gorrepati-vlsi) · [Email](mailto:sandeep2gvn@gmail.com)

## Three verification results you can reproduce

| Question | Experiment | Evidence |
|---|---|---|
| Can a wrong register value disappear before the final check? | A second ADDI overwrote an incorrect x1 value. Comparing the PC and x1–x31 at each retirement caught it at step zero. | [46 programs · 2,336 instructions](https://github.com/SandeepGorrepati/rv32i-5stage-pipelined-core/actions/runs/51946241919) |
| What happens when a read samples the word being written? | The Icarus test checked this slave’s old-data behavior across all 16 byte masks and three channel arrival orders. A write-first mutation failed as expected. | [48 collisions · 48 independent reads under B stalls](https://github.com/SandeepGorrepati/axi4lite-uvm-verification/actions/runs/51945840814) |
| Can a CPU exercise a scheduled DRAM model across refresh? | A clock-stepped simulation adapter connected a five-stage core to two banks. The timing checker rejected an early column command. | [192 reference transfers · 4 CPU accesses · x10 = 85](https://github.com/SandeepGorrepati/ddr-controller-verification/actions/runs/51950097610) |

## Verification lab

![Expected memory signals through reset and distribution of 46 RV32I test programs](https://github.com/SandeepGorrepati/SandeepGorrepati/raw/main/lab/memory-rv32i.svg)

A read accepted at cycle 998 is cancelled by reset at 999. The trace shows the [Python model’s expected signals](https://github.com/SandeepGorrepati/ddr-controller-verification/blob/0dcb20295393930e8a231d9d1d6520e6d2c9bd47/scripts/gen_stress.py). The [CPU program mix](https://github.com/SandeepGorrepati/rv32i-5stage-pipelined-core/tree/668dabe16c2687bc44774d0ecde6c69c43109799) shows the scope of the register comparison.

[Download the interactive lab](https://raw.githubusercontent.com/SandeepGorrepati/SandeepGorrepati/main/lab/Verification-Lab.html) · [View source](https://github.com/SandeepGorrepati/SandeepGorrepati/blob/main/lab/Verification-Lab.html)

Save the HTML file and open it in a browser to replay 2,200 cycles. The trace is recorded. The dashboard checks public GitHub Actions runs every five minutes while open.

<details open>
<summary>Workflow status on main</summary>

Select a badge to inspect the run logs and available artifacts. GitHub may cache badge images.

| Project | Workflows |
|---|---|
| [AXI4-Lite UVM](https://github.com/SandeepGorrepati/axi4lite-uvm-verification) | [![AXI4-Lite UVM regression](https://github.com/SandeepGorrepati/axi4lite-uvm-verification/actions/workflows/regression.yml/badge.svg?branch=main)](https://github.com/SandeepGorrepati/axi4lite-uvm-verification/actions/workflows/regression.yml?query=branch%3Amain) [![AXI4-Lite UVM formal](https://github.com/SandeepGorrepati/axi4lite-uvm-verification/actions/workflows/formal.yml/badge.svg?branch=main)](https://github.com/SandeepGorrepati/axi4lite-uvm-verification/actions/workflows/formal.yml?query=branch%3Amain) [![AXI4-Lite UVM uvm](https://github.com/SandeepGorrepati/axi4lite-uvm-verification/actions/workflows/uvm.yml/badge.svg?branch=main)](https://github.com/SandeepGorrepati/axi4lite-uvm-verification/actions/workflows/uvm.yml?query=branch%3Amain) |
| [RV32I pipeline](https://github.com/SandeepGorrepati/rv32i-5stage-pipelined-core) | [![RV32I pipeline regression](https://github.com/SandeepGorrepati/rv32i-5stage-pipelined-core/actions/workflows/regression.yml/badge.svg?branch=main)](https://github.com/SandeepGorrepati/rv32i-5stage-pipelined-core/actions/workflows/regression.yml?query=branch%3Amain) [![RV32I pipeline lint](https://github.com/SandeepGorrepati/rv32i-5stage-pipelined-core/actions/workflows/lint.yml/badge.svg?branch=main)](https://github.com/SandeepGorrepati/rv32i-5stage-pipelined-core/actions/workflows/lint.yml?query=branch%3Amain) |
| [Memory controller](https://github.com/SandeepGorrepati/ddr-controller-verification) | [![Memory controller regression](https://github.com/SandeepGorrepati/ddr-controller-verification/actions/workflows/regression.yml/badge.svg?branch=main)](https://github.com/SandeepGorrepati/ddr-controller-verification/actions/workflows/regression.yml?query=branch%3Amain) [![Memory controller lint](https://github.com/SandeepGorrepati/ddr-controller-verification/actions/workflows/lint.yml/badge.svg?branch=main)](https://github.com/SandeepGorrepati/ddr-controller-verification/actions/workflows/lint.yml?query=branch%3Amain) |
| [Matrix MAC](https://github.com/SandeepGorrepati/ai-mac-array-verification) | [![Matrix MAC regression](https://github.com/SandeepGorrepati/ai-mac-array-verification/actions/workflows/regression.yml/badge.svg?branch=main)](https://github.com/SandeepGorrepati/ai-mac-array-verification/actions/workflows/regression.yml?query=branch%3Amain) [![Matrix MAC lint](https://github.com/SandeepGorrepati/ai-mac-array-verification/actions/workflows/lint.yml/badge.svg?branch=main)](https://github.com/SandeepGorrepati/ai-mac-array-verification/actions/workflows/lint.yml?query=branch%3Amain) |
| [AXI4-Lite bridge](https://github.com/SandeepGorrepati/axi4-lite-pcie-bridge) | [![AXI4-Lite bridge regression](https://github.com/SandeepGorrepati/axi4-lite-pcie-bridge/actions/workflows/regression.yml/badge.svg?branch=main)](https://github.com/SandeepGorrepati/axi4-lite-pcie-bridge/actions/workflows/regression.yml?query=branch%3Amain) |
| [ALU synthesis](https://github.com/SandeepGorrepati/rtl-to-gdsii-openroad-flow) | [![ALU synthesis verify](https://github.com/SandeepGorrepati/rtl-to-gdsii-openroad-flow/actions/workflows/verify.yml/badge.svg?branch=main)](https://github.com/SandeepGorrepati/rtl-to-gdsii-openroad-flow/actions/workflows/verify.yml?query=branch%3Amain) |
| [SPI master](https://github.com/SandeepGorrepati/spi-master-cocotb) | [![SPI master ci](https://github.com/SandeepGorrepati/spi-master-cocotb/actions/workflows/ci.yml/badge.svg?branch=main)](https://github.com/SandeepGorrepati/spi-master-cocotb/actions/workflows/ci.yml?query=branch%3Amain) |
| [APB register file](https://github.com/SandeepGorrepati/apb-regfile-cocotb) | [![APB register file ci](https://github.com/SandeepGorrepati/apb-regfile-cocotb/actions/workflows/ci.yml/badge.svg?branch=main)](https://github.com/SandeepGorrepati/apb-regfile-cocotb/actions/workflows/ci.yml?query=branch%3Amain) |

</details>

## Four main projects

| Project | Engineering work | Evidence |
|---|---|---|
| [AXI4-Lite UVM verification](https://github.com/SandeepGorrepati/axi4lite-uvm-verification) | Multi-seed UVM, scoreboard, RAL, coverage, mid-transaction reset recovery and response-order SVA | 12 UVM runs across three seeds, plus an isolated unsolicited RVALID assertion at 65 ns. Separate Icarus and actual-DUT 24-step bounded safety. |
| [Five-stage RISC-V CPU](https://github.com/SandeepGorrepati/rv32i-5stage-pipelined-core) | RV32I-subset RTL including LUI, AUIPC and JALR, forwarding, load-use interlocks, redirects and retirement tracking | 46 Python-oracle programs plus retirement, decode and hazard checks. Yosys SAT checked the interlock truth table. |
| [Memory-controller verification](https://github.com/SandeepGorrepati/ddr-controller-verification) | Request/response memory regression plus a scheduled, banked DRAM model and CPU simulation adapter | 2,200 request-oracle cycles with 1,329 read responses, plus 70 command checks for ACT/PRE/RD/WR, refresh, and timing boundaries. |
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
