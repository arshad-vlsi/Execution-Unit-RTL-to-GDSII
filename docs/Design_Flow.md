# Design Flow

This document describes the RTL-to-GDSII flow used for the Execution Unit: the stages, the tools, the input and output of each stage, and where the files are stored.

## Flow Overview

```
RTL Design                  Verilog HDL
    |
Functional Verification     Cadence Xcelium, SimVision
    |
Timing Constraints          SDC (100 MHz, 1.8 ns I/O delay)
    |
Logic Synthesis             Cadence Genus, 90 nm standard-cell library
    |
Synthesis Analysis          Area, gates, timing, power reports, schematic
    |
Physical Design             Cadence Innovus (floorplan through post-route)
    |
Sign-off STA                Cadence Tempus (setup, hold, constraints)
    |
Final Power & Area          Cadence Innovus
    |
Physical Verification       DRC and connectivity checks (Cadence Innovus)
    |
Sign-off Exports            GDSII, SPEF parasitics, LVS netlist (Cadence Innovus)
```

## Stages

| Stage | Tool | Input | Output | Location | Status |
|-------|------|-------|--------|----------|--------|
| RTL design | Verilog HDL | Specification | RTL modules | `rtl/` | Complete |
| Functional verification | Cadence Xcelium, SimVision | `rtl/`, `tb/` | Transcript, waveforms | `tb/`, `images/simulation/` | Complete |
| Timing constraints | SDC | Clock target | `execution_unit.sdc` | `constraints/` | Complete |
| Logic synthesis | Cadence Genus | `rtl/`, SDC, technology library | Gate-level netlist, reports, schematic | `synthesis/` | Complete |
| Synthesis analysis | - | Synthesis reports | Area, gate-level, timing and power analysis | `docs/Results.md` | Complete |
| Physical design | Cadence Innovus | Gate-level netlist, SDC, libraries | Reports, screenshots, scripts | `physical_design/` | Complete |
| Sign-off STA | Cadence Tempus | Post-route netlist, SDC, libraries | Final setup, hold and constraint reports | `physical_design/reports/` | Complete |
| Physical verification | Cadence Innovus | Routed design | DRC and connectivity results | `physical_design/reports/` | Complete |
| Sign-off exports | Cadence Innovus | Post-route design | `execution_unit.gds`, `execution_unit.spef`, `execution_unit_lvs.v` | `physical_design/results/` | Complete |

## 1. RTL Design and Verification

The design is an Instruction Decoder, a 32×32 Register File and a 32-bit ALU, integrated in the `execution_unit` top module. See [Architecture.md](Architecture.md).

Verification runs in Cadence Xcelium and the waveforms are viewed in SimVision. Each module has a testbench. The Execution Unit testbench is self-checking and runs one instruction for each of the ten ALU operations. Results are in [Results.md](Results.md).

## 2. Timing Constraints

File: `constraints/execution_unit.sdc`

```tcl
create_clock -name clk -period 10 [get_ports clk]

set_input_delay 1.8 -clock clk \
    [remove_from_collection [all_inputs] [get_ports clk]]

set_output_delay 1.8 -clock clk \
    [all_outputs]
```

| Constraint | Value | Applied to |
|------------|-------|------------|
| Clock | `clk`, 10 ns period (100 MHz) | Port `clk` |
| Input delay | 1.8 ns relative to `clk` | All inputs except `clk` |
| Output delay | 1.8 ns relative to `clk` | All outputs |

A path from an input port directly to an output port has 10 ns - 1.8 ns - 1.8 ns = 6.4 ns. In this design `instruction` reaches `alu_result` and `zero` through the decoder, the asynchronous register read and the ALU. This is the worst setup path in every Innovus and Tempus timing report.

## 3. Logic Synthesis

| Item | Configuration |
|------|---------------|
| Tool | Cadence Genus |
| Top module | `execution_unit` |
| Technology library | 90 nm standard-cell library (`slow.lib`) |
| Operating corner | slow |
| Script | `synthesis/scripts/run_genus.tcl` |

Script steps, in the order the script runs them:

| Step | Command | Purpose |
|------|---------|---------|
| 1 | `read_lib` | Read the technology library |
| 2 | `read_hdl` | Read `defines.vh` and the four RTL modules |
| 3 | `elaborate execution_unit` | Elaborate the top module |
| 4 | `read_sdc` | Read the timing constraints |
| 5 | `check_design` | Check the design |
| 6 | `syn_gen` | Generic synthesis |
| 7 | `syn_map` | Technology mapping |
| 8 | `syn_opt` | Logic optimization |
| 9 | `report area / gates / timing / power` | Write the reports |
| 10 | `write_hdl` | Write the gate-level netlist |

Outputs:

| Output | Location |
|--------|----------|
| Area report | `synthesis/reports/area.rpt` |
| Gates report | `synthesis/reports/gates.rpt` |
| Timing report | `synthesis/reports/timing.rpt` |
| Power report | `synthesis/reports/power.rpt` |
| Gate-level netlist | `synthesis/netlist/execution_unit_syn.v` |
| Gate-level schematic | `synthesis/screenshots/genus_gate_level_schematic.png` |

The technology library belongs to the lab environment and is not stored in the repository. The script uses absolute paths from the lab workstation, so the paths need adjusting to run elsewhere.

## 4. Physical Design & Sign-off STA

The physical design flow runs in Cadence Innovus 20.14 from numbered Tcl scripts in `physical_design/scripts/`, executed in numeric order. Sign-off static timing analysis (setup, hold and constraint checks) is run in Cadence Tempus 22.11 on the post-route design.

| Script | Step | Purpose |
|--------|------|---------|
| `00_init_design.tcl` | Design initialization | Loads the design into Innovus |
| `01_floorplan.tcl` | Floorplan | Sets the chip size and shape |
| `02_io_pins.tcl` | IO pins | Places the input and output pins |
| `03_power_plan.tcl` | Power plan | Builds the power network |
| `04_placement.tcl` | Placement | Places the standard cells |
| `05_prects.tcl` | Pre-CTS | Optimizes and checks timing before the clock tree is built |
| `06_cts.tcl` | Clock tree synthesis | Builds the clock tree |
| `07_postcts.tcl` | Post-CTS | Optimizes and checks timing after the clock tree is built |
| `08_routing.tcl` | Routing | Routes the nets |
| `09_postroute.tcl` | Post-route | Optimizes and checks timing on the routed design |
| `setup.view` | View setup | Analysis view definition |

### Folder roles

| Folder | Contents |
|--------|----------|
| `physical_design/scripts/` | Innovus Tcl scripts and `setup.view` |
| `physical_design/reports/` | Reports written by each stage (Innovus and Tempus) |
| `physical_design/screenshots/` | Screenshots from the Innovus GUI, one for each stage. The README and `docs/Results.md` link to this folder |
| `physical_design/results/` | Final post-route sign-off outputs: `execution_unit.gds` (GDSII layout), `execution_unit.spef` (extracted RC parasitics), and `execution_unit_lvs.v` (post-route LVS netlist with PG pins) |

### Reports

All reports are in `physical_design/reports/`.

| Step | Tool | File | Contents |
|------|------|------|----------|
| Floorplan | Innovus | `floorplan_area.rpt` | Instance count and cell area |
| Floorplan | Innovus | `floorplan_gatecount.rpt` | Gate count |
| Floorplan | Innovus | `floorplan_density.rpt` | Cell density bins |
| Placement | Innovus | `place_area.rpt` | Instance count and cell area |
| Placement | Innovus | `place_timing.rpt` | Worst setup path |
| Placement | Innovus | `place_power.rpt` | Power estimate |
| Pre-CTS | Innovus | `preCTS_timing.rpt` | Worst setup path |
| Pre-CTS | Innovus | `preCTS_constraints.rpt` | Constraint violations |
| CTS | Innovus | `cts_clock_tree.rpt` | Clock tree structure |
| CTS | Innovus | `cts_timing.rpt` | Worst setup path |
| Post-CTS | Innovus | `postCTS_timing.rpt` | Worst setup path |
| Post-CTS | Innovus | `postCTS_constraints.rpt` | Constraint violations |
| Routing | Innovus | `route_timing.rpt` | Worst setup path |
| Post-route | Innovus | `postRoute_timing.rpt` | Worst setup path |
| Post-route | Innovus | `postRoute_constraints.rpt` | Constraint violations |
| Final | Innovus | `final_area.rpt` | Final instance count and cell area |
| Final | Innovus | `final_power.rpt` | Final power estimate |
| Final STA | Tempus | `final_setup.rpt` | 20 worst setup paths |
| Final STA | Tempus | `final_hold.rpt` | 20 worst hold paths |
| Final STA | Tempus | `final_constraints.rpt` | Sign-off constraint violations |

The results are summarized in [Results.md](Results.md).

## 5. Files That Are Not Committed

| Item | Reason |
|------|--------|
| Innovus database (`*.enc`, `*.enc.dat`) | Large, tool-specific and not readable without Innovus |
| Temporary tool logs (`*.log`, `*.cmd`, `*.logv`) | Regenerated at each run |
| Technology library files (`*.lib`, `*.lef`) | Proprietary and provided by the lab |
| Simulator work files (`xcelium.d/`, `*.shm`, `*.vcd`) | Regenerated at each run |

The root `.gitignore` excludes these. Report files (`*.rpt`) are committed.

## 6. Repository Layout

```
rtl/               RTL source
tb/                Testbenches
constraints/       SDC constraints
synthesis/         Genus script, reports, netlist, schematic screenshot
physical_design/   Innovus scripts, Innovus & Tempus reports, screenshots, results (GDSII, SPEF, LVS netlist)
images/            Architecture diagrams and simulation waveforms
docs/              Architecture, design flow, results
```

The full tree is in the main `README.md`.
