
# SWYNEX Task 01: Specify Logic

This repository documents the logic specification, truth table design, and input validation performed for a simulated digital controller as part of the **SWYNEX VLSI Design Internship**.

## Repository Structure

### Provided Reference Files
* **`practice-data.csv`** — Original synthetic dataset containing 16 baseline binary input combinations (`T01`–`T16`).
* **`data-dictionary.csv`** — Field definitions and descriptions (`case_id`, `reset`, `enable`, `input_a`, `input_b`, `expected`).
* **`validation-template.csv`** — Base template outlining the three validation test scenarios (`T01`–`T03`).

### Completed Deliverables
* **`truthtable`** — Full working truth table documenting all 16 valid binary states, 2 synthetic edge cases (`T17_SYN`, `T18_SYN`), expected outputs, and functional remarks.
* **`VALIDATION_RESULT`** — Completed validation log recording expected vs. observed outcomes, pass/fail status, and evidence references.
* **`Screenshots/`** — Visual captures of the Excel sheets used for verification and evidence.

## Tools Used
* **Microsoft Excel** — Dataset inspection, truth table construction, and validation tracking.
* **GitHub** — Version control, documentation, and task submission.

## Logic Specification & Design Assumptions

The digital controller implements a **2-input AND gate** governed by an active-high **Reset** and an active-high **Enable** control signal.

### Key Rules & Assumptions
* **Binary Domain:** All valid inputs (`reset`, `enable`, `input_a`, `input_b`) and outputs are strictly binary (`0` or `1`).
* **Reset Priority:** `reset` is active-high; whenever `reset = 1`, the output is forced to `0` regardless of other inputs.
* **Enable Control:** When `reset = 0` and `enable = 0`, the controller is disabled and the output remains `0`.
* **AND Operation:** The output evaluates to `1` only when `reset = 0`, `enable = 1`, `input_a = 1`, and `input_b = 1` (case `T08`).
* **Invalid Input Handling:**
  * Blank or missing inputs are flagged as `MISSING_INPUT / INVALID` rather than silently defaulting to `0`.
  * Values outside the permitted binary range (`0` or `1`) are flagged as `CONSTRAINT_VIOLATION / INVALID`.

## Validation Summary

All validation checks were executed in Excel and cross-referenced against the provided dataset and the synthetic test cases added to the truth table.

| Test ID | Scenario | Expected Behavior | Observed Result | Status | Evidence |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **T01** | Normal input | Valid binary inputs should match logic; output is `1` only for `T08`. | All 16 baseline records (`T01`–`T16`) matched expected outputs. | **PASS** | Cross-checked `practice-data.csv` with `truthtable` |
| **T02** | Missing or empty input | Flag empty input as `MISSING_INPUT / INVALID` without assigning a default value. | `T17_SYN` (`input_a` left blank) was detected and marked `INVALID`. | **PASS** | Synthetic record `T17_SYN` in `truthtable` |
| **T03** | Constraint violation | Flag non-binary values outside `{0, 1}` as `CONSTRAINT_VIOLATION / INVALID`. | `T18_SYN` (`input_a = 1`, `input_b = 2`) was flagged as `INVALID`. | **PASS** | Synthetic record `T18_SYN` in `truthtable` |

## Limitations & Scope
* Validation is based solely on the provided synthetic practice dataset and two added edge-case records.
* Functional verification was conducted using spreadsheet-based truth table analysis in Microsoft Excel; no RTL/HDL simulation or synthesis was performed for this task.
* The specification covers only the single-cycle combinational behavior of the defined AND-gate controller.

## Conclusion
This task demonstrates structured digital logic specification, edge-case design, and input validation. All 16 standard test vectors (`T01`–`T16`) passed verification, and both synthetic fault scenarios (`T17_SYN` and `T18_SYN`) successfully triggered their respective invalid-input flags.
