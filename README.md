# Task 3 - Simulate Testbench (Digital Controller, simulated)

All data is **synthetic** (fictional practice case). No credentials or personal data.

## What this task does
`tb_controller.v` is a self-checking testbench for the Task 2 design `controller.v`. It applies each case, waits for the rising clock edge, and compares the **observed** output with the **expected** output, then prints PASS/FAIL per case and a summary.

Logic under test (from Task 1/2): `out <= (NOT reset) AND enable AND input_a AND input_b`

## Workflow (original -> output)
`practice-data.csv` (original, unchanged) -> converted to the 16 `run_case` lines in `tb_controller.v` (T01-T16, same order and values) -> simulation on `controller.v` -> `Simulation_log.txt` -> `validation.csv`

## Test cases
- **T01-T16**: all rows of `practice-data.csv`
- **X01_MISSING**: input_b unknown (`x`), expected output `x` (missing input is not silently replaced)
- **X02_ON / X02_ENDROP**: output goes high, then enable drops, output must return to 0
- **X03_ON / X03_RESET**: reset asserted while all inputs are 1, output must be 0
- **Negative control**: `controller_buggy.v` (reset ignored) is run through the same testbench. It must FAIL, which proves the testbench can detect a bug. See `Simulation_log_buggy.txt`.

## Assumptions
1. Reset is synchronous, active-high, highest priority.
2. Output is registered: it updates on the rising clock edge (10 ns clock period, inputs sampled 1 ns after the edge).
3. Inputs are single bits; `x` represents a missing input.
4. X01, X02, X03 are extra synthetic cases added by me; they are not part of `practice-data.csv`.

## Files (all in the repo root)
- `controller.v` - design under test (from Task 2)
- `tb_controller.v` - testbench (the Task 3 deliverable)
- `controller_buggy.v` - intentionally wrong design (negative control)
- `Simulation_log.txt` - log from the correct design
- `Simulation_log_buggy.txt` - log from the buggy design
- `validation.csv` - expected / observed / pass-fail / evidence
- `practice-data.csv`, `data-dictionary.csv`, `validation-template.csv` - original inputs, unchanged

## How to run
EDA Playground (Icarus Verilog 12.0, compile options `-Wall -g2012`): paste `tb_controller.v` in the testbench box and `controller.v` in the design box, click Run.
Locally: `iverilog -g2012 -o sim.out controller.v tb_controller.v && vvp sim.out`

## Results
See `Simulation_log.txt` and `validation.csv`.

## Limitations
- Functional simulation only; no synthesis or timing analysis.
- The testbench has the 16 CSV rows typed in as constants; it does not read the CSV file at run time.
- Only the supplied 16 combinations plus 4 extra scenarios were tested.
