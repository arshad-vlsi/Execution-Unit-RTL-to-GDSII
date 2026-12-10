# Results

This document collects the verification and synthesis results of the Execution Unit. Timing, power and physical design results are added as those steps are completed.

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
| Gate-level, timing and power analysis | Pending |
| Physical design | Scripts added, results pending |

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

The same transcript is saved in `reports/simulation/execution_unit_simulation_transcript.txt`.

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

![Genus area report](../images/synthesis/genus_area_report.png)

### 2.3 Gate-level schematic

![Gate-level schematic](../images/synthesis/genus_gate_level_schematic.png)

Synthesized gate-level schematic of `execution_unit`, mapped to the 90 nm standard-cell library.

### 2.4 Items to check in the remaining analysis

- The total instance count in `gates.rpt` should match the 5373 cells in the area report.
- The sequential-cell count can be compared with the 32 × 32 = 1,024 bits of the Register File.
- The input-to-output path from `instruction` to `alu_result` has a 6 ns window under the SDC. Check it in `timing.rpt`.

## 3. Pending Results

| Result | Source | Status |
|--------|--------|--------|
| Gate-level analysis | `synthesis/reports/gates.rpt` | Pending |
| Timing analysis | `synthesis/reports/timing.rpt` | Pending |
| Power analysis | `synthesis/reports/power.rpt` | Pending |
| Floorplan | `physical_design/reports/` | Pending |
| Placement | `physical_design/reports/` | Pending |
| Clock tree synthesis | `physical_design/reports/` | Pending |
| Routing | `physical_design/reports/` | Pending |
| Post-route timing, power and area | `physical_design/reports/` | Pending |
| Final layout (GDSII) | `physical_design/final/` | Pending |

## 4. Where the Results Are Stored

| Result | Location |
|--------|----------|
| Simulation transcript | `reports/simulation/` |
| Simulation waveforms | `images/simulation/` |
| Synthesis reports and netlist | `synthesis/reports/`, `synthesis/netlist/` |
| Synthesis screenshots | `images/synthesis/` |
| Physical design reports | `physical_design/reports/` |
| Physical design screenshots | `physical_design/screenshots/`, `images/physical_design/` |
| Final design files | `physical_design/final/` |
