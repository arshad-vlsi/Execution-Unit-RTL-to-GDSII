# Execution-Unit-RTL-to-GDSII

![Verilog](https://img.shields.io/badge/Verilog%20HDL-0075ca?style=flat-square)
![Cadence Xcelium](https://img.shields.io/badge/Cadence%20Xcelium-e36209?style=flat-square)
![Cadence Genus](https://img.shields.io/badge/Cadence%20Genus-e36209?style=flat-square)
![Cadence Innovus](https://img.shields.io/badge/Cadence%20Innovus-e36209?style=flat-square)
![Cadence Tempus](https://img.shields.io/badge/Cadence%20Tempus-e36209?style=flat-square)
![Technology](https://img.shields.io/badge/Technology-90%20nm-0075ca?style=flat-square)
![Clock](https://img.shields.io/badge/Target%20Clock-100%20MHz-0075ca?style=flat-square)

![Verification](https://img.shields.io/badge/Functional%20Verification-10%2F10%20Passed-2ea44f?style=flat-square)
![Synthesis](https://img.shields.io/badge/RTL%20Synthesis-Complete-2ea44f?style=flat-square)
![Physical Design](https://img.shields.io/badge/Physical%20Design-RTL--to--GDSII%20Complete-2ea44f?style=flat-square)

RTL-to-GDSII implementation of a 32-bit processor execution unit (Instruction Decoder, Register File and ALU) with Verilog HDL, Cadence Xcelium, Cadence Genus, Cadence Innovus and Cadence Tempus.

**[Overview](#overview)** · **[Key Results](#key-results)** · **[Architecture](#architecture)** · **[Design Flow](#design-flow)** · **[Verification](#verification)** · **[Synthesis](#synthesis)** · **[Physical Design](#physical-design)** · **[Repository Structure](#repository-structure)** · **[Project Status](#project-status)**

---

## Overview

The design is a 32-bit processor execution unit. A 32-bit instruction is decoded, the operands are read from a 32×32 Register File, the ALU performs the operation and the result is written back to the destination register. The three blocks are integrated in the `execution_unit` top module.

The project takes the design from RTL through functional verification and logic synthesis (Cadence Genus, 90 nm standard-cell library) to physical design in Cadence Innovus, sign-off static timing analysis in Cadence Tempus, physical verification, and final GDSII/SPEF/LVS netlist export.

---

## Key Results

| Item | Result |
|------|--------|
| Functional verification | 10 of 10 ALU operations pass through the Execution Unit |
| Target clock | 100 MHz (10 ns) |
| Technology | 90 nm standard-cell library, slow corner |
| Synthesized cell count | 5373 standard cells |
| Cell area | 38190.146 µm² |
| Net area | 0.000 µm² (before placement and routing) |
| Post-route instance count | 5398 |
| Post-route cell area | 39004.571 µm² |
| Post-route worst setup slack (Innovus) | +0.053 ns (met) |
| Final sign-off setup slack (Tempus) | +0.107 ns (met) |
| Final sign-off hold slack (Tempus) | +0.409 ns (met) |
| Final total power (Innovus) | 2.892 mW |
| Constraint violations (post-route & sign-off) | None |
| Physical verification (DRC, connectivity) | Complete |
| Sign-off exports (GDSII, SPEF, LVS netlist) | Complete (`physical_design/results/`) |

Details are in [docs/Results.md](docs/Results.md).

---

## Architecture

![Architecture diagram](images/architecture/architecture.svg)

| Block | File | Description |
|-------|------|-------------|
| Instruction Decoder | `rtl/instruction_decoder.v` | Splits the 32-bit instruction into `opcode`, `rd`, `rs1` and `rs2`. Combinational |
| Register File | `rtl/register_file.v` | 32 registers of 32 bits. Two asynchronous read ports, one synchronous write port, synchronous reset |
| ALU | `rtl/alu.v` | 10 operations and a zero flag. Combinational |
| Execution Unit | `rtl/execution_unit.v` | Top module. Connects the blocks and adds a write-back select with a register-initialization path |

`rtl/defines.vh` holds the macro definitions for the instruction fields and the ALU opcodes.

Data flow:

```
Instruction -> Instruction Decoder -> Register File (read) -> ALU -> Write-back -> Destination Register
```

| Port | Direction | Width | Description |
|------|-----------|-------|-------------|
| `clk` | Input | 1 | System clock |
| `rst` | Input | 1 | Reset, applied to the Register File |
| `reg_write` | Input | 1 | Write-back enable |
| `init_write` | Input | 1 | Register-initialization enable (simulation and verification) |
| `init_addr` | Input | 5 | Register to initialize |
| `init_data` | Input | 32 | Initialization value |
| `instruction` | Input | 32 | Instruction word |
| `alu_result` | Output | 32 | ALU result |
| `zero` | Output | 1 | ALU zero flag |

The instruction format and the opcode table are in [docs/Architecture.md](docs/Architecture.md).

---

## Design Flow

```
RTL design                      complete
Functional verification         complete, 10/10 passed
Timing constraints (SDC)        complete (100 MHz, 1.8 ns I/O delay)
Logic synthesis (Genus)         complete
Area analysis                   complete
Gate-level, timing, power       complete (synthesis reports)
Physical design (Innovus)       complete (floorplan through post-route)
Sign-off STA (Tempus)           complete (setup, hold, constraints)
Final power & area analysis     complete (Innovus)
Physical verification           complete (DRC, connectivity)
Sign-off exports                complete (GDSII, SPEF, LVS netlist)
```

The stages, tools, inputs and outputs are described in [docs/Design_Flow.md](docs/Design_Flow.md).

---

## Verification

The tools are Cadence Xcelium and SimVision.

| Level | Testbench | Result |
|-------|-----------|--------|
| Instruction Decoder | `tb/tb_instruction_decoder.v` | 3 of 3 tests passed |
| Register File | `tb/register_file_tb.v` | 4 of 4 tests passed |
| ALU | `tb/alu_tb.v` | 11 of 11 checks passed |
| Execution Unit | `tb/execution_unit_tb.v` | 10 of 10 operations passed |

The Execution Unit testbench loads R1 = 10, R2 = 20, R4 = 15, R5 = 3, R6 = 1, R7 = 16 and R8 = 5 through the initialization interface and runs one instruction for each ALU operation.

| Operation | Expected | Result |
|-----------|----------|--------|
| ADD | 30 | Pass |
| SUB | 10 | Pass |
| AND | 3 | Pass |
| OR | 15 | Pass |
| XOR | 12 | Pass |
| NOT | `0xFFFFFFF0` | Pass |
| SHIFT LEFT | 8 | Pass |
| SHIFT RIGHT | 2 | Pass |
| SLT | 1 | Pass |
| PASS A | 20 | Pass |

![Execution Unit, all operations](images/simulation/execution_unit_all_operations_waveform.png)

The full results, module waveforms, and simulation transcript are in [docs/Results.md](docs/Results.md).

---

## Synthesis

| Item | Configuration |
|------|---------------|
| Tool | Cadence Genus |
| Top module | `execution_unit` |
| Technology library | 90 nm standard-cell library (`slow.lib`), slow corner |
| Constraints | `constraints/execution_unit.sdc`: 10 ns clock, 1.8 ns input delay, 1.8 ns output delay |
| Script | `synthesis/scripts/run_genus.tcl` |
| Netlist | `synthesis/netlist/execution_unit_syn.v` |

| Area metric | Value |
|-------------|-------|
| Cell count | 5373 |
| Cell area | 38190.146 µm² |
| Net area | 0.000 µm² |
| Total area | 38190.146 µm² |

Net area is zero because no placement or routing exists yet. The area report is analyzed in [docs/Results.md](docs/Results.md). The gates, timing and power reports are in `synthesis/reports/`.

![Gate-level schematic](synthesis/screenshots/genus_gate_level_schematic.png)

---

## Physical Design

The Innovus flow runs from numbered Tcl scripts in `physical_design/scripts/`, in numeric order.

| Script | Step |
|--------|------|
| `00_init_design.tcl` | Design initialization |
| `01_floorplan.tcl` | Floorplan |
| `02_io_pins.tcl` | IO pins |
| `03_power_plan.tcl` | Power plan |
| `04_placement.tcl` | Placement |
| `05_prects.tcl` | Pre-CTS |
| `06_cts.tcl` | Clock tree synthesis |
| `07_postcts.tcl` | Post-CTS |
| `08_routing.tcl` | Routing |
| `09_postroute.tcl` | Post-route |
| `setup.view` | View setup |

| Folder | Contents |
|--------|----------|
| `physical_design/scripts/` | Innovus scripts and `setup.view` |
| `physical_design/reports/` | Reports from each step (Innovus and Tempus) |
| `physical_design/screenshots/` | Innovus GUI screenshots |
| `physical_design/results/` | Final sign-off outputs (`execution_unit.gds`, `execution_unit.spef`, `execution_unit_lvs.v`) |

The Innovus database (`*.enc`, `*.enc.dat`) and temporary tool logs are not committed. The root `.gitignore` excludes them.

### Results

Reports are in `physical_design/reports/`. Cadence Innovus 20.14 and Cadence Tempus 22.11, slow corner, 10 ns clock.

| Stage | Instances | Cell area (µm²) | Worst setup slack (ns) |
|-------|-----------|-----------------|------------------------|
| Synthesis | 5373 | 38190.146 | - |
| Floorplan | 5373 | 38190.146 | - |
| Placement | 5275 | 37929.016 | -4.229 |
| Pre-CTS | - | - | +0.002 |
| CTS | - | - | +0.004 |
| Post-CTS | - | - | 0.000 |
| Routing | - | - | -0.052 |
| Post-route (Innovus) | 5398 | 39004.571 | +0.053 |
| Final STA (Tempus) | 5398 | 39004.571 | +0.107 |

| Final sign-off item | Result |
|---------------------|--------|
| Worst setup slack (Tempus) | +0.107 ns (Arrival 8.093 ns / Required 8.200 ns) |
| Worst hold slack (Tempus) | +0.409 ns (Arrival 0.419 ns / Required 0.010 ns) |
| Total power (Innovus) | 2.892 mW (internal 74.17%, switching 19.52%, leakage 6.31%) |
| Clock tree | 1 clock, 1024 sinks, 11 clock buffers (174.844 µm²) |
| Constraint violations | None |
| Physical verification | Complete (DRC, connectivity) |
| Sign-off exports | `execution_unit.gds`, `execution_unit.spef`, `execution_unit_lvs.v` |

The worst setup path in every report is an input-to-output path from `instruction` to `zero` (6.4 ns budget with 1.8 ns input and output delays). The full results are in [docs/Results.md](docs/Results.md).

### Screenshots

Innovus GUI screenshots. All ten stages are in [docs/Results.md](docs/Results.md).

**Floorplan**

![Floorplan](physical_design/screenshots/01_floorplan.png)

**Power plan**

![Power plan](physical_design/screenshots/03_powerplan.png)

**Clock tree synthesis**

![Clock tree synthesis](physical_design/screenshots/06_cts.png)

**Final design**

![Final design](physical_design/screenshots/09_final.png)

---

## Repository Structure

```
Execution-Unit-RTL-to-GDSII/
├── rtl/
│   ├── defines.vh
│   ├── instruction_decoder.v
│   ├── register_file.v
│   ├── alu.v
│   └── execution_unit.v
├── tb/
│   ├── tb_instruction_decoder.v
│   ├── register_file_tb.v
│   ├── alu_tb.v
│   └── execution_unit_tb.v
├── constraints/
│   └── execution_unit.sdc
├── synthesis/
│   ├── scripts/
│   │   └── run_genus.tcl
│   ├── reports/                  area, gates, timing, power
│   ├── netlist/
│   │   └── execution_unit_syn.v
│   └── screenshots/
│       └── genus_gate_level_schematic.png
├── physical_design/
│   ├── scripts/                  00_init_design.tcl ... 09_postroute.tcl, setup.view
│   ├── reports/                  Innovus & Tempus reports, floorplan to final
│   ├── screenshots/              10 Innovus layout screenshots
│   └── results/
│       ├── execution_unit.gds
│       ├── execution_unit.spef
│       └── execution_unit_lvs.v
├── images/
│   ├── architecture/
│   │   └── architecture.svg
│   └── simulation/               waveforms
├── docs/
│   ├── Architecture.md
│   ├── Design_Flow.md
│   └── Results.md
├── README.md
├── LICENSE
└── .gitignore
```

---

## Project Status

- [x] Project setup
- [x] RTL development: Instruction Decoder, Register File, ALU, Execution Unit
- [x] Functional verification
- [x] Synthesis environment setup
- [x] RTL synthesis
- [x] Area analysis
- [x] Gate-level analysis
- [x] Timing analysis
- [x] Power analysis
- [x] Innovus setup
- [x] Floorplan
- [x] Placement
- [x] Clock tree synthesis
- [x] Routing
- [x] Post-route timing, power and area
- [x] Sign-off STA (Cadence Tempus)
- [x] Physical verification (DRC, connectivity)
- [x] Sign-off exports (GDSII, SPEF parasitics, LVS netlist)

---

## Documentation

| Document | Contents |
|----------|----------|
| [Architecture](docs/Architecture.md) | Block diagram, modules, interfaces, instruction format |
| [Design Flow](docs/Design_Flow.md) | Flow stages, tools, constraints, scripts and file locations |
| [Results](docs/Results.md) | Verification, synthesis, physical design and sign-off STA results |

---

## Toolchain

| Tool | Purpose |
|------|---------|
| Verilog HDL | RTL design |
| Cadence Xcelium, SimVision | Simulation and waveforms |
| Synopsys Design Constraints (SDC) | Timing constraints |
| Cadence Genus | Logic synthesis |
| Cadence Innovus | Physical design, power analysis, physical verification, and GDSII/SPEF/LVS export |
| Cadence Tempus | Sign-off static timing analysis (STA) |
| 90 nm standard-cell library (`slow.lib`) | Target technology, provided by the lab |

---

## License

MIT License. See [LICENSE](LICENSE).

---

## Author

**Arshad Ansari**, M.Tech ECE (VLSI Design), NIT Hamirpur

[![LinkedIn](https://img.shields.io/badge/LinkedIn-arshadansari04-0077B5?style=flat-square&logo=linkedin)](https://www.linkedin.com/in/arshadansari04/)
[![GitHub](https://img.shields.io/badge/GitHub-arshad--vlsi-181717?style=flat-square&logo=github)](https://github.com/arshad-vlsi)
