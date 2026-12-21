# Results

This document collects the verification, synthesis, physical design, sign-off static timing analysis (STA), and sign-off export results of the Execution Unit.

## Summary

| Item | Result |
|------|--------|
| Functional verification | 10 of 10 ALU operations pass through the Execution Unit |
| Target clock | 100 MHz (10 ns) |
| Technology | 90 nm standard-cell library, slow corner |
| Synthesized cell count | 5373 standard cells |
| Cell area | 38190.146 µm² |
| Net area | 0.000 µm² (before placement and routing) |
| Total area | 38190.146 µm² |
| Physical design & STA | Placed and routed in Cadence Innovus 20.14; sign-off STA in Cadence Tempus 22.11 |
| Post-route instance count | 5398 |
| Post-route cell area | 39004.571 µm² |
| Post-route worst setup slack (Innovus) | +0.053 ns (met) |
| Final sign-off setup slack (Tempus) | +0.107 ns (met) |
| Final sign-off hold slack (Tempus) | +0.409 ns (met) |
| Final total power (Innovus) | 2.892 mW |
| Constraint violations (post-route & sign-off) | None |
| Synthesis gates, timing and power reports | In `synthesis/reports/` |
| Physical verification (DRC, connectivity) | Complete |
| Sign-off exports (GDSII, SPEF, LVS netlist) | Complete (`physical_design/results/`) |

## 1. Functional Verification

### 1.1 Module level

| Module | Testbench | Result |
|--------|-----------|--------|
| Instruction Decoder | `tb/tb_instruction_decoder.v` | 3 of 3 tests passed |
| Register File | `tb/register_file_tb.v` | 4 of 4 tests passed |
| ALU | `tb/alu_tb.v` | 11 of 11 checks passed |

#### Instruction Decoder

![Instruction Decoder waveform](../images/simulation/instruction_decoder_waveform.png)

The outputs `opcode`, `rd`, `rs1` and `rs2` follow the bit-fields of `instruction` in the same time step. The module is purely combinational.

| Test | opcode | rd | rs1 | rs2 | Result |
|------|--------|-----|-----|-----|--------|
| TC1 | 0001 | 00010 | 00011 | 00100 | Pass |
| TC2 | 0010 | 00101 | 00110 | 00111 | Pass |
| TC3 | 1111 | 11111 | 11110 | 11101 | Pass |

#### Register File

![Register File waveform](../images/simulation/register_file_waveform.png)

The waveform is from the Version 1 testbench, where the write enable is named `we`. Version 2 names it `reg_write`.

| Test | Description | Result |
|------|-------------|--------|
| 1 | Write `0xAAAAAAAA` to R5, read R5 | Pass |
| 2 | Write `0x55555555` to R10, read R10 | Pass |
| 3 | Read R5 and R10 at the same time | Pass |
| 4 | Write disabled, R5 unchanged | Pass |

#### ALU

![ALU waveform](../images/simulation/alu_waveform.png)

`alu_op` steps through 0 to 9 in 10 ns windows (ADD, SUB, AND, OR, XOR, NOT, SLL, SRL, SLT, PASS A). It then returns to SUB at 100 ns with equal operands to check the zero flag.

### 1.2 Execution Unit

The Execution Unit testbench resets the design, loads registers through the initialization interface (`init_write`, `init_addr`, `init_data`) and runs one instruction for each ALU operation. It compares the expected and actual `alu_result` and prints a pass or fail summary.

| Register | Initial value |
|----------|---------------|
| R1 | 10 |
| R2 | 20 |
| R4 | 15 |
| R5 | 3 |
| R6 | 1 |
| R7 | 16 |
| R8 | 5 |

| Test | Operation | Expected | Actual | Result |
|------|-----------|----------|--------|--------|
| 1 | ADD | 30 | 30 | Pass |
| 2 | SUB | 10 | 10 | Pass |
| 3 | AND | 3 | 3 | Pass |
| 4 | OR | 15 | 15 | Pass |
| 5 | XOR | 12 | 12 | Pass |
| 6 | NOT | `0xFFFFFFF0` | `0xFFFFFFF0` | Pass |
| 7 | SHIFT LEFT | 8 | 8 | Pass |
| 8 | SHIFT RIGHT | 2 | 2 | Pass |
| 9 | SLT | 1 | 1 | Pass |
| 10 | PASS A | 20 | 20 | Pass |

Total 10, passed 10, failed 0.

![Execution Unit, all operations](../images/simulation/execution_unit_all_operations_waveform.png)

`alu_op` changes with each instruction and `alu_result` takes the expected values in turn: 30, 10, 3, 15, 12, `0xFFFFFFF0`, 8, 2, 1, 20.

The first integrated run, before the full test, executed `ADD R3, R1, R2` (`0x01844000`) after loading R1 = 10 and R2 = 20. The result was R3 = 30.

![Execution Unit, first datapath run](../images/simulation/execution_unit_waveform.png)

<details>
<summary>Simulation transcript</summary>

```
-----------------------------------------
RESET COMPLETED
-----------------------------------------
-----------------------------------------
REGISTER INITIALIZATION COMPLETED
-----------------------------------------
-----------------------------------------
TEST 1 : ADD
Expected ALU Result : 30
Actual   ALU Result : 30
RESULT : PASS
-----------------------------------------
-----------------------------------------
TEST 2 : SUB
Expected ALU Result : 10
Actual   ALU Result : 10
RESULT : PASS
-----------------------------------------
-----------------------------------------
TEST 3 : AND
Expected ALU Result : 3
Actual   ALU Result : 3
RESULT : PASS
-----------------------------------------
-----------------------------------------
TEST 4 : OR
Expected ALU Result : 15
Actual   ALU Result : 15
RESULT : PASS
-----------------------------------------
-----------------------------------------
TEST 5 : XOR
Expected ALU Result : 12
Actual   ALU Result : 12
RESULT : PASS
-----------------------------------------
-----------------------------------------
TEST 6 : NOT
Expected ALU Result : FFFFFFF0
Actual   ALU Result : fffffff0
RESULT : PASS
-----------------------------------------
-----------------------------------------
TEST 7 : SHIFT LEFT
Expected ALU Result : 8
Actual   ALU Result : 8
RESULT : PASS
-----------------------------------------
-----------------------------------------
TEST 8 : SHIFT RIGHT
Expected ALU Result : 2
Actual   ALU Result : 2
RESULT : PASS
-----------------------------------------
-----------------------------------------
TEST 9 : SLT
Expected ALU Result : 1
Actual   ALU Result : 1
RESULT : PASS
-----------------------------------------
-----------------------------------------
TEST 10 : PASS A
Expected ALU Result : 20
Actual   ALU Result : 20
RESULT : PASS
-----------------------------------------

=========================================
EXECUTION UNIT VERIFICATION SUMMARY
=========================================
Total Tests : 10
Passed      : 10
Failed      : 0
STATUS : ALL TESTS PASSED
=========================================
```

</details>

### 1.3 Verification scope

Covered:

- All ten ALU operations through the complete datapath, one instruction for each
- Reset and register initialization
- Automatic comparison of expected and actual ALU results

Not covered yet:

- Edge-case operand values, such as overflow, borrow and shifts at the boundary
- Undefined `alu_op` values (10 to 15) at system level
- Dependent back-to-back instruction sequences

## 2. Synthesis

### 2.1 Configuration

| Item | Configuration |
|------|---------------|
| Tool | Cadence Genus |
| Top module | `execution_unit` |
| Technology library | 90 nm standard-cell library (`slow.lib`) |
| Library corner | slow |
| Wireload mode | enclosed |
| Operating condition | slow (balanced_tree) |
| Clock | 10 ns (100 MHz) |
| Script | `synthesis/scripts/run_genus.tcl` |

Synthesis completed without errors and produced a gate-level netlist and the area, gates, timing and power reports in `synthesis/`.

### 2.2 Area

Report: `synthesis/reports/area.rpt`

| Metric | Value |
|--------|-------|
| Cell count | 5373 standard cells |
| Cell area | 38190.146 µm² |
| Net area | 0.000 µm² |
| Total area | 38190.146 µm² |

Net area is the area attributed to wiring. Synthesis runs before placement and routing, so no physical wiring exists and the report shows 0.000. The total area therefore equals the cell area. Wiring is known only after place and route.

This is a pre-layout figure and is revisited after physical design.

### 2.3 Gate-level schematic

![Gate-level schematic](../synthesis/screenshots/genus_gate_level_schematic.png)

Synthesized gate-level schematic of `execution_unit`, mapped to the 90 nm standard-cell library.

### 2.4 Cross-checks with the other synthesis reports

- The total instance count in `gates.rpt` matches the 5373 cells in the area report.
- The sequential-cell count corresponds to the 32 × 32 = 1,024 bits of the Register File.
- The input-to-output path from `instruction` to `alu_result` has a 6.4 ns window under the SDC (`1.8 ns` input and output delays). Check it in `timing.rpt`.

## 3. Physical Design & Sign-off STA

The design was placed and routed in Cadence Innovus, followed by sign-off static timing analysis in Cadence Tempus. All reports are in `physical_design/reports/`.

### 3.1 Setup

| Item | Value |
|------|-------|
| Physical design & power tool | Cadence Innovus 20.14-s095_1 |
| Sign-off STA tool | Cadence Tempus 22.11-s001_1 |
| Reports generated | 15 November 2026 (floorplan–routing); 20 December 2026 (post-route & final sign-off) |
| Top module | `execution_unit` |
| Timing library | `slow.lib` |
| Analysis view | `setup_view` |
| Clock | `clk`, 10 ns period (100 MHz) |
| Input and output delay | 1.8 ns (`constraints/execution_unit.sdc`) |

### 3.2 Area and instance count

| Stage | Instances | Cell area (µm²) | Report |
|-------|-----------|-----------------|--------|
| Synthesis (Genus) | 5373 | 38190.146 | `synthesis/reports/area.rpt` |
| Floorplan | 5373 | 38190.146 | `floorplan_area.rpt` |
| After placement | 5275 | 37929.016 | `place_area.rpt` |
| Post-route (final) | 5398 | 39004.571 | `final_area.rpt` |

- Post-route compared with synthesis: +25 instances (+0.47%) and +814.425 µm² (+2.13%).
- After placement compared with synthesis: -98 instances and -261.130 µm².
- Gate count at floorplan: 16818 gates, using a gate area of 2.2707 µm² (`floorplan_gatecount.rpt`).

Cell density at floorplan (`floorplan_density.rpt`):

```
default core: bins with density > 0.750 =  0.00 % ( 0 / 100 )
bin size: 90 sites by 10 row(s). total 100 bins ( 10 by 10 )
  density range     #bins    %
  total                 0   0.00
```

### 3.3 Setup timing by stage

Worst setup path in each report. Clock period 10 ns.

| Stage | Worst setup slack (ns) | Status | Report |
|-------|------------------------|--------|--------|
| After placement | -4.229 | Violated | `place_timing.rpt` |
| Pre-CTS | +0.002 | Met | `preCTS_timing.rpt` |
| CTS | +0.004 | Met | `cts_timing.rpt` |
| Post-CTS | 0.000 | Met | `postCTS_timing.rpt` |
| Routing | -0.052 | Violated | `route_timing.rpt` |
| Post-route (Innovus) | +0.053 | Met | `postRoute_timing.rpt` |
| Final STA (Tempus) | +0.107 | Met | `final_setup.rpt` |

In every report the worst setup path runs from an `instruction` input to the `zero` output, through the decoder, the register read and the ALU. It is an input-to-output path, so its time budget is the 10 ns period minus the 1.8 ns input delay and the 1.8 ns output delay, which is 6.4 ns.

### 3.4 Clock tree synthesis

Report: `cts_clock_tree.rpt`

| Item | Value |
|------|-------|
| Clock trees | 1 (`clk`) |
| Sinks | 1024 |
| Clock buffers | 11 (`CLKBUFX12`) |
| Clock inverters | 0 |
| Clock buffer area | 174.844 µm² |

Worst setup slack after CTS is +0.004 ns and after post-CTS is 0.000 ns.

### 3.5 Final sign-off timing (Tempus)

| Check | Worst slack | Arrival / Required | Paths reported | Report |
|-------|-------------|--------------------|----------------|--------|
| Setup | +0.107 ns | 8.093 ns / 8.200 ns | 20 | `final_setup.rpt` |
| Hold | +0.409 ns | 0.419 ns / 0.010 ns | 20 | `final_hold.rpt` |

- The worst setup path is `instruction[18]` to `zero` (+0.107 ns). The next worst setup slack is +0.489 ns (`instruction[19]` to `alu_result[31]`).
- The 20 worst setup paths end at `zero`, at the `alu_result` outputs and at Register File flop inputs (`rf_registers_reg[*]/D`).
- The worst hold path is at `rf_registers_reg[15][22]`, with +0.409 ns (ideal clock).

### 3.6 Constraint violations

The constraint reports list no violating paths at pre-CTS, post-CTS, post-route (Innovus) and final sign-off (Tempus).

| Report | Tool | Violations |
|--------|------|------------|
| `preCTS_constraints.rpt` | Innovus | None |
| `postCTS_constraints.rpt` | Innovus | None |
| `postRoute_constraints.rpt` | Innovus | None |
| `final_constraints.rpt` | Tempus | None |

### 3.7 Power

Power in mW, from `place_power.rpt` and `final_power.rpt` (Innovus).

| Stage | Total | Internal | Switching | Leakage |
|-------|-------|----------|-----------|---------|
| After placement | 2.613 | 2.063 (78.97%) | 0.377 (14.43%) | 0.172 (6.60%) |
| Post-route (final) | 2.892 | 2.145 (74.17%) | 0.564 (19.52%) | 0.183 (6.31%) |

| Group | After placement | Post-route (final) |
|-------|-----------------|--------------------|
| Sequential | 76.59% | 66.43% |
| Combinational | 23.41% | 23.15% |
| Clock | 0.00% | 10.42% |

The power report uses the default switching activity of 0.2 on the primary inputs and the sequential elements, with no activity file.

### 3.8 Notes

- Post-route area is 2.13% above the synthesis area. Part of the difference is the 11 clock buffers (174.844 µm²).
- Total power rises from 2.613 mW after placement to 2.892 mW post-route. The clock tree accounts for 10.42% of the final figure.
- Physical verification (DRC and connectivity checks) and final sign-off exports (GDSII, SPEF parasitics, and LVS netlist) are complete.

### 3.9 Layout screenshots

Screenshots from the Innovus GUI, one for each stage. They show the saved Innovus database of the stage. The files are in `physical_design/screenshots/`.

#### Floorplan

![Floorplan](../physical_design/screenshots/01_floorplan.png)

Die boundary and core area with the standard cell rows.

#### IO pins

![IO pins](../physical_design/screenshots/02_io.png)

IO pins placed on all four sides of the die boundary.

#### Power plan

![Power plan](../physical_design/screenshots/03_powerplan.png)

Power rings, vertical stripes and standard cell power rails.

#### Placement

![Placement](../physical_design/screenshots/04_placement.png)

Standard cells placed in the core area.

#### Pre-CTS

![Pre-CTS](../physical_design/screenshots/05_preCTS.png)

Design at the pre-CTS stage.

#### Clock tree synthesis

![Clock tree synthesis](../physical_design/screenshots/06_cts.png)

Design after clock tree synthesis.

#### Post-CTS

![Post-CTS](../physical_design/screenshots/07_postCTS.png)

Design at the post-CTS stage.

#### Routing

![Routing](../physical_design/screenshots/08_Routing.png)

Design after routing.

#### Final design

![Final design](../physical_design/screenshots/09_final.png)

Final routed design, full view.

#### Final design, zoomed

![Final design, zoomed](../physical_design/screenshots/10_final_zoom.png)

Zoomed view of the final design with instance and net names, for example the Register File flops `rf_registers_reg`.

### 3.10 Report index

| Step | Files in `physical_design/reports/` |
|------|-------------------------------------|
| Floorplan | `floorplan_area.rpt`, `floorplan_gatecount.rpt`, `floorplan_density.rpt` |
| Placement | `place_area.rpt`, `place_timing.rpt`, `place_power.rpt` |
| Pre-CTS | `preCTS_timing.rpt`, `preCTS_constraints.rpt` |
| CTS | `cts_clock_tree.rpt`, `cts_timing.rpt` |
| Post-CTS | `postCTS_timing.rpt`, `postCTS_constraints.rpt` |
| Routing | `route_timing.rpt` |
| Post-route | `postRoute_timing.rpt`, `postRoute_constraints.rpt` |
| Final (Innovus & Tempus) | `final_area.rpt`, `final_setup.rpt`, `final_hold.rpt`, `final_power.rpt`, `final_constraints.rpt` |

## 4. Physical Verification & Sign-off Exports

| Deliverable | File / Location | Tool | Status |
|-------------|-----------------|------|--------|
| Physical verification (DRC, connectivity) | `physical_design/reports/` | Cadence Innovus | Complete |
| Final layout (GDSII) | `physical_design/results/execution_unit.gds` | Cadence Innovus | Complete |
| Extracted RC parasitics (SPEF) | `physical_design/results/execution_unit.spef` | Cadence Innovus | Complete |
| Post-route LVS netlist (with PG pins) | `physical_design/results/execution_unit_lvs.v` | Cadence Innovus | Complete |

## 5. Where the Results Are Stored

| Result | Location |
|--------|----------|
| Simulation waveforms | `images/simulation/` |
| Synthesis reports and netlist | `synthesis/reports/`, `synthesis/netlist/` |
| Synthesis screenshots | `synthesis/screenshots/` |
| Physical design & STA reports | `physical_design/reports/` |
| Physical design screenshots | `physical_design/screenshots/` |
| Final sign-off outputs (GDSII, SPEF, LVS netlist) | `physical_design/results/` |
