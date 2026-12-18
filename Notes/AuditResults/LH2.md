# Module 2 Lab Handouts - Consistency and Quality Audit

**Date:** 2026-12-16  
**Baseline:** Repository commit `a880969`, with the existing working-tree documents.  
**Scope:** LH2-A through LH2-H and their shared preamble.  
**Companion report:** [Module 2 lesson-plan results](LP2.md)

## 1. Overall assessment

The handouts have a useful incremental structure and retain meaningful validation evidence. The Python reference still reproduces all three archived RTL memory dumps exactly.

However, a new learner following the current listings would encounter inconsistencies that are not explained by that historical success:

- The supposed simulation-only debug output lacks the synthesis exclusion used in the delivered RTL.
- The memory-reset listing contradicts the required two-BRAM result.
- Acquisition and regression sections disagree about what the captures contain and what timing they preserve.
- Some testbenches can report PASS without establishing the properties claimed for them.
- The embedded report parser fails on the repository's own archived reports.

**Recommendation:** Repair reproducibility and verification contracts before expanding the labs. Preserve intentional stage differences and historical failures, but label them so they cannot be confused with the final passing baseline.

### Scope and evidence

- Read all eight sources, their listings, the shared preamble, and the complete Module 2 lesson plan.
- Cross-checked selected RTL/testbenches, project metadata, Python utilities, capture files, report files, and publication tables.
- Built all nine Module 2 documents in isolated output with automatic package installation disabled.
- Used the existing Python 3.13.1 interpreter and standard library for focused reference, fixture, and parser checks. No packages were installed.
- Visually inspected lesson-plan PDF page 30 and LH2-F PDF page 2; this was not a full-page visual review.
- Did not run a new HDL simulation, synthesis, implementation, hardware session, or capture. Vivado/xsim/GHDL were not available on the command PATH.
- Did not alter teaching materials, existing PDFs, code, captures, or archived evidence.

**Priorities:** P1 = affects execution or validity of required verification; P2 = substantive consistency/clarity/presentation issue; P3 = optional polish. Source-derived findings are distinguished from executed offline checks.

## 2. Coverage and document-build results

Build environment: **MiKTeX-pdfTeX 4.19 / MiKTeX 24.4**. All nine documents completed through `latexmk` with `-pdf -cd -interaction=nonstopmode -halt-on-error -file-line-error`, isolated output, and `pdflatex -disable-installer %O %S`.

| Handout | Source review | Fresh PDF | Pages | Overfull boxes | Main review focus |
|---|---|---|---:|---:|---|
| [LH2-A](../../LessonPlans/Module%202/LabHandouts/LH2-A_Vivado_Project_Setup.tex) | Complete | Passed | 12 | 0 | Capture counts, timing, raw passthrough |
| [LH2-B](../../LessonPlans/Module%202/LabHandouts/LH2-B_UART_Receiver.tex) | Complete | Passed | 11 | 0 | UART behavior and regression assertions |
| [LH2-C](../../LessonPlans/Module%202/LabHandouts/LH2-C_Byte_FIFO.tex) | Complete | Passed | 8 | 1 | FIFO test coverage and delta-cycle checking |
| [LH2-D](../../LessonPlans/Module%202/LabHandouts/LH2-D_Packet_Parser_FSM.tex) | Complete | Passed | 13 | 3 | Stage-specific parser contract |
| [LH2-E](../../LessonPlans/Module%202/LabHandouts/LH2-E_CRC_Verification.tex) | Complete | Passed | 11 | 0 | Nested-CRC integration and negative cases |
| [LH2-F](../../LessonPlans/Module%202/LabHandouts/LH2-F_Feature_Extraction.tex) | Complete | Passed | 14 | 2 | Feature schema, synthesis boundary, memory |
| [LH2-G](../../LessonPlans/Module%202/LabHandouts/LH2-G_End_To_End_Simulation.tex) | Complete | Passed | 9 | 2 | Actual scenarios, logs, comparison scope |
| [LH2-H](../../LessonPlans/Module%202/LabHandouts/LH2-H_Resource_Timing_Analysis.tex) | Complete | Passed | 7 | Report parser and physical signoff |

The lesson plan passed as a 34-page PDF, but has a severely clipped verification table documented in [LP2.md](LP2.md). No final undefined-reference summary remained in the nine completed builds; hard-coded incorrect references are not detected by that check.

## 3. Reproduced evidence baseline

### 3.1 Captures, accepted frames, and archived event counts

The actual [reference implementation](../../Code/Tools/RefPipeline/ref_pipeline.py) was used to parse/process the archived inputs and generate new dumps outside the repository.

| Scenario | Bytes | `0x7E` bytes | Valid frames | ID 01 / DATA | ID 02 / ACK | PAUSE | Archived rejects |
|---|---:|---:|---:|---:|---:|---:|---:|
| [Clean](../../Code/ingest_top/data/capture_clean.bin) | 62,952 | 1,500 | 1,464 | 731 | 733 | 0 | 0 |
| [Mixed](../../Code/ingest_top/data/capture_mixed.bin) | 63,167 | 1,500 | 1,469 | 739 | 730 | 0 | 0 |
| [Corrupt](../../Code/ingest_top/data/capture_corrupt.bin) | 63,167 | 1,500 | 1,400 | 710 | 690 | 0 | 69 |

For all three scenarios:

- Regenerated output contained exactly **256 rows**, each with its expected address and 64 hexadecimal digits.
- Output bytes exactly matched both the saved Python reference and the archived RTL dump.
- Only rows `01` and `02` were occupied.
- Regenerating corruption with default seed `1` exactly matched the archived corrupt file: **69 changed bytes and 69 flipped bits**.

**Interpretation:** This reproduces the Python side of the historical comparison and verifies the archived files' internal agreement. It is not a new execution of the HDL and does not establish that the current project passes all historical tests together.

### 3.2 Input fingerprints

SHA-256:

- Clean: `b8e7386b25374cb5436260b42f1a79c39533e78926e873b4b925d08b72eed451`
- Mixed: `e3cc148e15e8325f61b31b43821f5f43e884e39a56ad97c882e90af6e651a1ab`
- Corrupt: `14f426bf6b68368dbd4236d1802dd73e393d915ff8561ccac41419416a6a86df`

### 3.3 Strengths to preserve

- LH2-A correctly explains that the host passthrough and internal FPGA parser are independent paths.
- The CRC-16 byte-order reconstruction is explicit and agrees across the implementation/reference.
- Synthetic PAUSE injection exists in the feature-extractor unit test; lack of PAUSE in the recordings does not mean every PAUSE-related field is wholly untested.
- Raw implementation reports and historical exceptions are retained instead of hiding the resource-inference failure.
- Module 2's figure macro already includes available images and falls back only when they are missing. It does **not** have Module 1's unconditional suppression behavior.

## 4. Prioritized findings

### LH2-01 - The "simulation-only" debug port is not excluded from synthesis in the handout

**Priority:** P1  
**Evidence:** Observed source mismatch; no new synthesis run.

[LH2-F's top-level listing](../../LessonPlans/Module%202/LabHandouts/LH2-F_Feature_Extraction.tex#L278) declares a real 256-bit output and drives it from the memory readback. It contains no synthesis-exclusion directive. [The explanation](../../LessonPlans/Module%202/LabHandouts/LH2-F_Feature_Extraction.tex#L390) incorrectly says an unconstrained output is a benign note and disappears because nothing drives it externally.

An output is driven internally; lack of an external driver does not make it unused. The [delivered top level](../../Code/ingest_top/ingest_top.srcs/sources_1/new/ingest_top.vhd#L19) instead excludes the port with synthesis directives and also excludes [its assignment](../../Code/ingest_top/ingest_top.srcs/sources_1/new/ingest_top.vhd#L139).

**Impact:** Copying the handout does not reproduce the synthesis boundary in the working source. Unconstrained physical I/O must not be presented as an automatically harmless simulation mechanism.

**Improvement:** Show the actual simulation/synthesis separation and explain it. Reconcile the preceding paragraph that still describes an external-name alias with the subsequent real-port approach.

**Closure check:** The testbench can read the complete row, while synthesized hardware has no 256-bit debug pin interface or unexplained I/O DRC violation.

### LH2-02 - The memory listing and two-BRAM acceptance criterion contradict the archived implementation

**Priority:** P1  
**Evidence:** Observed in the listing and historical reports.

[LH2-F](../../LessonPlans/Module%202/LabHandouts/LH2-F_Feature_Extraction.tex#L57) promises two BRAM tiles while explicitly [resetting all memory contents](../../LessonPlans/Module%202/LabHandouts/LH2-F_Feature_Extraction.tex#L86). Its [checklist and deliverable](../../LessonPlans/Module%202/LabHandouts/LH2-F_Feature_Extraction.tex#L548) require the two-tile screenshot.

The archived [signoff summary](../../Code/ingest_top/signoff_lh2h/signoff_summary.md#L42) records zero BRAM tiles and attributes the substantial LUT/register usage to that reset. The current [memory source](../../Code/ingest_top/ingest_top.srcs/sources_1/new/feature_bram.vhd#L28) retains the reset.

**Improvement:** Decide whether this lab teaches the historical inference failure or supplies a corrected memory implementation. Align acceptance criteria with that choice. Verify both reset semantics and actual primitive mapping before declaring a correction complete; removing a reset can change warm-reset behavior.

**Closure check:** A fresh implementation meets the stated memory/resource requirement, or the documented exercise explicitly assesses the known deviation and its consequences.

### LH2-03 - A delimiter count is being treated as a complete-frame count

**Priority:** P1  
**Evidence:** Reproduced capture inspection.

[The capture script](../../LessonPlans/Module%202/LabHandouts/LH2-A_Vivado_Project_Setup.tex#L250) counts every `0x7E` byte. The framing format does not escape that value in timestamps, metadata, payload, or CRC fields.

[Step 6.1](../../LessonPlans/Module%202/LabHandouts/LH2-A_Vivado_Project_Setup.tex#L289) nevertheless infers at least `1500 * 43 = 64,500` bytes from 1,500 markers. The actual clean fixture has 1,500 markers but **1,464 valid frames / 62,952 bytes**; the mixed fixture has **1,469 valid frames / 63,167 bytes**.

**Improvement:** Label the script's stop condition as a marker heuristic, then validate complete frame counts separately. Define acceptance using decoded frame counts, valid/rejected counts, and any partial head/tail data, not raw marker count.

**Closure check:** A valid frame containing extra `0x7E` bytes does not cause the acquisition summary to claim extra frames. Required capture sizes/counts agree with the chosen stopping rule.

### LH2-04 - The recorded byte files do not preserve the UART idle gaps claimed as a re-synchronization test

**Priority:** P1  
**Evidence:** Observed data path and replay code.

[LH2-A](../../LessonPlans/Module%202/LabHandouts/LH2-A_Vivado_Project_Setup.tex#L299) says button-hold gaps are retained and exercise parser re-synchronization. The recorder writes only the bytes read, without arrival-time records.

[LH2-G's replay](../../LessonPlans/Module%202/LabHandouts/LH2-G_End_To_End_Simulation.tex#L133) serializes successive bytes at a constant bit period. It does not reconstruct idle periods from embedded timestamps.

**Important distinction:** Receiver timestamps inside packets can preserve evidence of a reception interval, so computed inter-arrival features can reflect it. That is not the same as presenting a long idle period to the UART/parser during simulation. A gap between complete frames also does not by itself establish recovery from truncation or framing loss.

**Improvement:** Separate data-value replay from timing replay. Add explicitly timed gap/truncation/noise fixtures when those properties are required, or narrow the claim to the captured data actually exercised.

**Closure check:** A gap test visibly holds the serial input idle for a defined duration at a specified byte/frame boundary and asserts the intended recovery behavior.

### LH2-05 - LH2-G requires scenario contents that LH2-A does not produce

**Priority:** P1  
**Evidence:** Reproduced against the supplied captures.

[LH2-A's clean capture](../../LessonPlans/Module%202/LabHandouts/LH2-A_Vivado_Project_Setup.tex#L280) uses both targets. [LH2-G's scenario list](../../LessonPlans/Module%202/LabHandouts/LH2-G_End_To_End_Simulation.tex#L22) instead requires clean DATA-only traffic, and [its pass criteria](../../LessonPlans/Module%202/LabHandouts/LH2-G_End_To_End_Simulation.tex#L314) require all rows except `01` to be zero.

The same pass criteria require a mixed-capture `FF`/PAUSE row. [LH2-A correctly states](../../LessonPlans/Module%202/LabHandouts/LH2-A_Vivado_Project_Setup.tex#L304) that the interceptor does not receive its own PAUSE transmissions.

The inspected clean and mixed fixtures both contain IDs `01` and `02`, with no PAUSE row.

**Improvement:** Make the acquisition procedure, filenames, fixture manifest, and required row contents agree. Keep the existing recordings as documented two-station fixtures; provide separately labeled synthetic or independently captured cases for additional coverage.

**Closure check:** All advertised scenario predicates hold for the actual input file before the DUT is judged against them.

### LH2-06 - The UART capture regression can report PASS without receiving the complete file

**Priority:** P1  
**Evidence:** Observed assertion logic; no new HDL execution.

[The monitor](../../LessonPlans/Module%202/LabHandouts/LH2-B_UART_Receiver.tex#L302) compares only bytes that produce a strobe. [The final assertion](../../LessonPlans/Module%202/LabHandouts/LH2-B_UART_Receiver.tex#L337) checks `mismatch_cnt = 0`, not transmitted count versus received count.

If no strobes occur, the mismatch count remains zero and this regression's PASS path is still reachable. The separate one-byte test would detect a completely dead receiver, but it does not close capture-specific loss/duplication gaps. The handout's manual instruction to compare the printed count should be an assertion.

**Improvement:** Count transmitted bytes and require exact received-count equality; check ordering and disallow extra strobes. Include a bounded completion/watchdog condition and enforce a nonempty intended fixture.

**Closure check:** Dropping or duplicating one received byte makes the regression fail, even when every observed byte individually equals the current expected value.

### LH2-07 - The FIFO test misses a last-read mismatch and overstates its coverage

**Priority:** P1  
**Evidence:** Observed VHDL scheduling/assertion logic.

[The unit test](../../LessonPlans/Module%202/LabHandouts/LH2-C_Byte_FIFO.tex#L167) updates the signal `mismatch_cnt` and then [asserts its value](../../LessonPlans/Module%202/LabHandouts/LH2-C_Byte_FIFO.tex#L171) immediately after the final loop iteration. Signal assignments take effect after the process suspends; a mismatch only on the last read is not yet reflected in that assertion.

Additionally:

- The [caption claims pointer-wrap verification](../../LessonPlans/Module%202/LabHandouts/LH2-C_Byte_FIFO.tex#L109), but the test writes/reads 16 entries of a depth-64 FIFO.
- The overflow test fills the FIFO and resets it, but does not read retained data back before reset to prove the rejected write did not corrupt it.
- The stated combined UART/FIFO recorded-stream objective is not the DUT instantiated by either supplied FIFO test.

**Improvement:** Assert data equality at each observation or use a correctly sampled checker accumulator. Exercise wraparound and retained data after overflow, and map each claim to the test that actually establishes it.

**Closure check:** A deliberately wrong last byte, corrupted retained entry, or wraparound defect fails a specific test.

### LH2-08 - The CRC upgrade lacks a complete final-parser regression path

**Priority:** P1  
**Evidence:** Observed and reproduced reference checks.

[LH2-D's test vectors](../../LessonPlans/Module%202/LabHandouts/LH2-D_Packet_Parser_FSM.tex#L323) deliberately use placeholder CRCs. That is valid for the length-only stage, but those vectors are not valid after LH2-E adds CRC gating.

For the listed ID `01` frame, the reference requires CRC-8 `0x17` and CRC-16 `0x0ED1`, not `0xAA` and `0x0000`. The ID `02` frame requires `0x47` and `0x636D`. Both are rejected by the final reference parser.

[LH2-E troubleshooting](../../LessonPlans/Module%202/LabHandouts/LH2-E_CRC_Verification.tex#L405) refers to `tb_pkt_parser_crc`, but the handout supplies no creation/listing for that test and the delivered simulation-source set does not include it.

There is also no inner-only failure in the recorded scenarios: CRC-8-only acceptance and dual-CRC acceptance both produce **1,464 / 1,469 / 1,400** accepted frames. Thus the archived replay cannot distinguish the intended parser from one whose CRC-16 gate was omitted.

**Improvement:** Preserve the length-only test as a stage-specific test or update it for the final interface. Add an integration case with valid outer CRC-8 and invalid inner CRC-16, alongside valid, outer-only-failure, and recovery cases. Standalone `"123456789"` engine checks are useful but do not prove parser wiring.

**Closure check:** The final parser suite passes on its declared revision and fails when either CRC gate is independently disabled.

### LH2-09 - Final-row agreement is described as checking every exported feature vector

**Priority:** P2  
**Evidence:** Observed harness behavior.

[LH2-G's objective](../../LessonPlans/Module%202/LabHandouts/LH2-G_End_To_End_Simulation.tex#L10) promises comparison of every exported feature vector. [The harness](../../LessonPlans/Module%202/LabHandouts/LH2-G_End_To_End_Simulation.tex#L144) instead dumps each station's final row after the complete capture.

That comparison does check final counts and last-state fields; it does not directly observe every intermediate RSSI delta, inter-arrival value, priority result, or transient row update. [LH2-F's unit assertions](../../LessonPlans/Module%202/LabHandouts/LH2-F_Feature_Extraction.tex#L507) check counts/types/PAUSE fields but not the injected timestamps, RSSI/SNR values, deltas, or priority values.

**Improvement:** Describe final-state coverage accurately and add a small set of intermediate expected-value checks for the derived features. Keep the existing final-row comparison as a valuable complementary regression.

**Closure check:** A feature error that is later overwritten cannot evade all of the tests claiming that feature is verified.

### LH2-10 - The event-log timestamp overflows during the prescribed replay

**Priority:** P1  
**Evidence:** Reproduced inspection of archived logs and numeric limit.

[The testbench](../../LessonPlans/Module%202/LabHandouts/LH2-G_End_To_End_Simulation.tex#L94) converts `now / 1 ns` into an `integer`. A 32-bit signed integer reaches its nanosecond limit at **2.147483647 seconds**, well below the approximately 5.5-second replay.

Each archived event log contains **575 negative timestamps**. For example, [clean log line 576](../../Code/ingest_top/data/events_clean.txt#L576) reads:

```text
VALID @ -2145108231
```

**Improvement:** Use a representation/scale that covers the complete run, record the unit explicitly, and test monotonicity. Do not interpret the existing wrapped values as ordinary elapsed nanoseconds.

**Closure check:** The full capture produces nonnegative monotonic event times, including events past both the two-second and four-second boundaries.

### LH2-11 - Per-scenario event logs and corruption counts are not preserved by the stated procedure

**Priority:** P2  
**Evidence:** Observed.

[The harness has three filename constants](../../LessonPlans/Module%202/LabHandouts/LH2-G_End_To_End_Simulation.tex#L48), but [the scenario-running instructions](../../LessonPlans/Module%202/LabHandouts/LH2-G_End_To_End_Simulation.tex#L302) change only capture and dump names. The event output remains `events_mixed.txt`, opened in write mode, so successive runs overwrite/relabel that evidence.

The corrupt-run acceptance also asks for a bit-flipped-frame count that the shown helper does not report. The count was independently reconstructed as 69 in this audit.

**Improvement:** Configure capture, dump, and event paths together. Record seed, input hash, mutation count, accepted/rejected totals, and comparison status in a scenario result. Supply an exact Windows comparison command that compares contents and fails on differences, rather than relying on a filename-only use of `Compare-Object`.

**Closure check:** All three results can be reopened and unambiguously tied to their inputs; no run overwrites another scenario's evidence.

### LH2-12 - LH2-H's embedded report parser fails on the supplied reports

**Priority:** P1  
**Evidence:** Reproduced using the exact function definitions from the handout.

Running [the utilization function](../../LessonPlans/Module%202/LabHandouts/LH2-H_Resource_Timing_Analysis.tex#L85) on [the archived report](../../Code/ingest_top/signoff_lh2h/util.rpt#L34) returned:

```json
{"lut": null, "ff": 53032, "bram": 0, "dsp": 0}
```

Its regex does not match the report's `Slice LUTs*` label. Running [the timing function](../../LessonPlans/Module%202/LabHandouts/LH2-H_Resource_Timing_Analysis.tex#L98) on the archived timing report raised:

```text
ValueError: could not convert string to float: '-------'
```

The separator line is being matched as a numeric data row. The [maintained utility](../../Code/Tools/VivadoReports/parse_vivado_reports.py#L31) contains newer parsing logic and correctly extracted LUT `19161`, FF `53032`, WNS `1.191`, and WHS `0.030` from those same files.

**Improvement:** Stop maintaining an obsolete duplicate parser in the handout. Point to or reproduce the maintained helper, document its actual paths and report stage, and require populated/valid fields before generating an authoritative signoff result. Include the hold/power fields required by the signoff checklist.

**Closure check:** The documented command parses the bundled reports without exceptions or missing mandatory metrics and rejects incomplete/malformed input explicitly.

### LH2-13 - The declared VHDL portability does not match the saved project configuration

**Priority:** P2  
**Evidence:** Observed configuration mismatch; no new elaboration test.

[LH2-G says no standard upgrade is required](../../LessonPlans/Module%202/LabHandouts/LH2-G_End_To_End_Simulation.tex#L33). Its listings use `hwrite` and `std.env.finish`, while the delivered [project marks the end-to-end testbench as VHDL2008](../../Code/ingest_top/ingest_top.xpr#L212).

Other portability notes discuss default VHDL-93 and hex-format helpers, but do not give one consistent file-standard/library configuration for the whole suite.

**Improvement:** State the tested language standard, required packages, simulator version, and per-file setting. Treat external-name support separately from the language version used by ordinary testbench facilities.

**Closure check:** A newly created project compiles/elaborates the listed files using only the documented settings. The current audit does not claim that every supported simulator fails in the same way.

### LH2-14 - Several hardware checkpoints omit the steps that produce a new bitstream

**Priority:** P1  
**Evidence:** Observed procedure gap.

[LH2-C](../../LessonPlans/Module%202/LabHandouts/LH2-C_Byte_FIFO.tex#L96), [LH2-D](../../LessonPlans/Module%202/LabHandouts/LH2-D_Packet_Parser_FSM.tex#L278), and [LH2-E](../../LessonPlans/Module%202/LabHandouts/LH2-E_CRC_Verification.tex#L400) instruct the learner to run synthesis and then reprogram the board. Synthesis alone does not update the routed bitstream.

**Impact:** A learner can validate a previous working image and incorrectly attribute that result to the newly edited RTL.

**Improvement:** Use one explicit rebuild/program checklist: active design top, synthesis, implementation, timing/DRC review, bitstream generation, selected image identity, and programming. Identify optional hardware checkpoints rather than implying synthesis is sufficient.

**Closure check:** Every hardware observation records the newly generated bitstream/configuration, not an older file left in the project.

### LH2-15 - Timing-repair guidance confuses setup, hold, and functional latency

**Priority:** P1  
**Evidence:** Observed technical guidance.

[LH2-H Step 2](../../LessonPlans/Module%202/LabHandouts/LH2-H_Resource_Timing_Analysis.tex#L33) calls WNS the criterion for both setup and hold; the checklist later correctly names WNS and WHS separately.

[The troubleshooting advice](../../LessonPlans/Module%202/LabHandouts/LH2-H_Resource_Timing_Analysis.tex#L149) says negative hold slack is almost always a missing register and recommends adding a flip-flop. A hold violation concerns minimum path timing relative to clock arrival; adding pipeline state is not a general hold-fix rule and can change the protocol.

**Improvement:** Distinguish setup/max-delay from hold/min-delay analysis. Review clocks, constraints, skew, and implementation hold repair before altering logic. If pipeline registers are added, update the cycle contract and rerun functional regression rather than judging success only by slack.

**Closure check:** The worksheet names the correct metric and the fix addresses the identified path without invalidating parser/CRC/feature timing assumptions.

### LH2-16 - CDC acceptance refers to a crossing/component that the supplied design/report does not expose

**Priority:** P2  
**Evidence:** Observed.

[LH2-H](../../LessonPlans/Module%202/LabHandouts/LH2-H_Resource_Timing_Analysis.tex#L41) requires a `uart_rxd -> sysclk` crossing through `sync_2ff`. The actual synchronizer consists of two registers inside `uart_rx`; [the archived CDC report](../../Code/ingest_top/signoff_lh2h/cdc.rpt) contains no crossing entries.

The lesson-plan `ASYNC_REG` recommendation is also absent from the copied receiver listing.

**Improvement:** Define evidence that matches the actual implementation: identify synchronizer registers, attributes, relevant constraints, and the report's analysis scope. Do not use a dark LED or an empty CDC report as a substitute for those checks.

**Closure check:** A reviewer can locate the described cells and explain why the report contains the observed entries or omissions.

### LH2-17 - The signoff bundle needs explicit build-stage and debug-configuration provenance

**Priority:** P1  
**Evidence:** Observed in the archive and procedure.

[LH2-H](../../LessonPlans/Module%202/LabHandouts/LH2-H_Resource_Timing_Analysis.tex#L56) adds ILA observation after the bitstream-generation step, without explicitly requiring a new debug build or separating its resource/timing numbers from the production build.

The archived bundle also mixes stages:

- [The raw utilization report](../../Code/ingest_top/signoff_lh2h/util.rpt#L10) is **Synthesized**, with **19,161 LUTs / 53,032 registers**.
- [The summary JSON](../../Code/ingest_top/signoff_lh2h/impl_summary.json) identifies utilization as **impl**, with **19,151 LUTs / 53,034 registers**.
- The summary correctly acknowledges the resource exception, while [the handout's required signoff statement](../../LessonPlans/Module%202/LabHandouts/LH2-H_Resource_Timing_Analysis.tex#L134) asks for all fields within the expected envelope.

Different synthesis/implementation values are not inherently wrong. The gap is that the bundled raw utilization report cannot reproduce the summary's implementation-stage counts.

**Improvement:** Archive matching stage-specific reports and explicitly name source revision, configuration, debug IP, constraints, bitstream hash, and accepted exceptions. Separate later Module 3 debug additions from the historical Module 2 configuration.

**Closure check:** Every headline number can be regenerated from a named report belonging to the exact bitstream/configuration being signed off.

### LH2-18 - Raw one-cycle status LEDs are still used as reliable visible evidence

**Priority:** P2  
**Evidence:** Observed RTL/acceptance mismatch; pulse-width arithmetic checked.

[LH2-H's hardware check](../../LessonPlans/Module%202/LabHandouts/LH2-H_Resource_Timing_Analysis.tex#L55), and similar D/E checks, require visible flicker or darkness on raw valid/reject strobes. A one-cycle pulse at 100 MHz lasts **10 ns**. Darkness does not reliably establish zero rejection, nor does the absence of a visible blink establish no traffic.

This issue also appears in the [Module 1 audit](LH1.md); it remains relevant because Module 2 repeats the same acceptance method.

**Improvement:** Use ILA/event counters or intentionally human-visible status logic for these checks. Keep the switch/LED feature-byte readback as the existing stable hardware observation.

**Closure check:** The stated equipment can observe the required property, including rare rejection events, without relying on eye-visible nanosecond pulses.

### LH2-19 - Eight referenced figures are missing, although the shared macro now handles available images correctly

**Priority:** P2  
**Evidence:** Reproduced inventory.

| Handout | References | Present | Missing |
|---|---:|---:|---:|
| LH2-A | 1 | 0 | 1 |
| LH2-B | 1 | 0 | 1 |
| LH2-C | 1 | 0 | 1 |
| LH2-D | 2 | 0 | 2 |
| LH2-E | 1 | 0 | 1 |
| LH2-F | 1 | 0 | 1 |
| LH2-G | 1 | 0 | 1 |
| LH2-H | 2 | 2 | 0 |
| **Total** | **10** | **2** | **8** |

The two available assets are the [timing summary](../../LessonPlans/Module%202/Images/LH2H_timing_summary.png) and [ILA capture](../../LessonPlans/Module%202/Images/LH2H_ila_capture.png). The [macro](../../LessonPlans/Module%202/LabHandouts/LabHandout_Preamble.tex#L105) includes available images; the remaining placeholders are missing referenced assets, not unconditional suppression.

The handout builds also emitted nine overfull boxes in total. These need targeted page review, not a claim that the whole set is visually approved.

**Improvement:** Prioritize the parser FSM, CRC coverage, feature datapath, and annotated waveform figures that explain behavior rather than merely decorate a step. Reuse reviewed assets where possible and label intentional deferrals.

**Closure check:** Required instructional figures render and match the current implementation; remaining placeholders have an explicit disposition.

## 5. Smaller consistency corrections and opportunities

| Area | Evidence / opportunity | Improvement |
|---|---|---|
| Feature contract | [LH2-F claims its layout matches the lesson plan](../../LessonPlans/Module%202/LabHandouts/LH2-F_Feature_Extraction.tex#L18) | Resolve LP2-01 before changing downstream consumers; the handout/RTL/reference/paper agree with each other, not with the current lesson-plan table |
| SNR scale | [LH2-F widens the metadata SNR](../../LessonPlans/Module%202/LabHandouts/LH2-F_Feature_Extraction.tex#L202) without dividing it | Label the stored value as signed quarter-dB units and define score coefficients against that scale |
| Beacon slice | [LH2-D's caption](../../LessonPlans/Module%202/LabHandouts/LH2-D_Packet_Parser_FSM.tex#L184) says bits 15:8, but [the assignment](../../LessonPlans/Module%202/LabHandouts/LH2-D_Packet_Parser_FSM.tex#L248) correctly uses 23:16 | Correct the caption/comment without changing the correct assignment |
| CRC interpretation | [LH2-E](../../LessonPlans/Module%202/LabHandouts/LH2-E_CRC_Verification.tex#L24) treats CRC outcomes as definitive fault localization | Explain them as evidence, not proof of a unique physical cause; sender construction errors, decode errors, and transport changes can also affect the checks |
| CRC naming | The implementation specifies polynomial, init, reflection, and XOR behavior | Keep that complete tuple authoritative and verify named aliases against any external generator before using it |
| Memory checklist | [LH2-F permits retaining the old display file](../../LessonPlans/Module%202/LabHandouts/LH2-F_Feature_Extraction.tex#L50), then [requires deletion](../../LessonPlans/Module%202/LabHandouts/LH2-F_Feature_Extraction.tex#L546) | Require removal from the active hierarchy, consistent with the accepted archival option |
| Update latency | [The feature caption](../../LessonPlans/Module%202/LabHandouts/LH2-F_Feature_Extraction.tex#L111) says write-back on cycle 2, while the registered write enable is consumed on the following edge | Define latency from accepted input edge to memory commit and distinguish issuing a write from committing it |
| FIFO rationale | [LH2-C](../../LessonPlans/Module%202/LabHandouts/LH2-C_Byte_FIFO.tex#L23) guarantees no loss over a frame-length stall without specifying starting occupancy | State the occupancy/stall bound; an initially empty 64-byte buffer provides about 5.556 ms at the nominal wire rate |
| Reference preservation | B/C save old source copies, while D recommends deleting the old parser from disk | Use stage snapshots/version control consistently so learners can reproduce earlier results |
| Future interfaces | [LH2-F promises an AXI-Lite soft-core route in Module 3](../../LessonPlans/Module%202/LabHandouts/LH2-F_Feature_Extraction.tex#L390) | Reconcile that promise with the delivered raw-stream host path; do not silently imply the future interface is already implemented |
| Resource advice | [LH2-H provides a Verilog-style RAM attribute](../../LessonPlans/Module%202/LabHandouts/LH2-H_Resource_Timing_Analysis.tex#L151) in a VHDL curriculum | Use the correct language syntax and diagnose the actual inference failure before forcing a storage style |
| Report export | [The Tcl commands](../../LessonPlans/Module%202/LabHandouts/LH2-H_Resource_Timing_Analysis.tex#L65) assume an `impl` output directory | Create/name the output location explicitly and distinguish text reports from CSV |
| Cross-references | Module 1 table numbers, lesson-plan section numbers, and final-report table numbers are typed into prose | Use stable named contracts and verify incoming references whenever sections move |
| Build guidance | [The preamble](../../LessonPlans/Module%202/LabHandouts/LabHandout_Preamble.tex#L3) says one pass while its glossary comments describe multiple passes | Publish one tested build command and inspect rendered output, not just exit status |

## 6. Recommended minimum verification improvements

Keep the existing tests, but make their claims precise and add only focused checks for the gaps:

1. **UART:** received-count equality, one deliberately missing/extra byte condition, stated baud deviation, and the chosen stop-bit/error policy.
2. **FIFO:** last-read mismatch detection, pointer wrap, retained contents after overflow, and simultaneous read/write boundaries.
3. **Parser:** valid CRCs, bad length, CRC-8-only failure, CRC-16-only failure with recomputed outer CRC, noise/truncation recovery, and a final-revision test manifest.
4. **Feature extraction:** expected RSSI/SNR, inter-arrival, delta, count, and score values for first/subsequent observations and independent IDs; verify PAUSE-only fields are cleared on non-PAUSE records.
5. **Replay:** complete fixture metadata, scenario-specific outputs, safe event timestamps, positive input/output counts, and clear final-state versus per-event coverage.
6. **Signoff:** successful parsing of required metrics, matched source/configuration/report/bitstream identity, justified resource exceptions, and constraint/CDC scope.

For a real timing-gap test, add timing to the stimulus deliberately. Do not use a button-hold label on a binary file as a substitute.

## 7. Validation record and correction order

### Checks actually executed

- Fresh LaTeX builds: **9/9 completed**.
- Figure inventory: **10 references, 2 present, 8 missing**.
- Regenerated reference output: **3/3 exact byte matches**, including 256-row/address/hex-width checks.
- Corruption reproduction: **exact file match; 69 one-bit changes**.
- Recorded independent inner-CRC failure coverage: **zero cases**.
- LH2-D placeholder vectors: **both rejected by the final reference parser**.
- Event-log inspection: **575 negative timestamps in each archived log**.
- Handout report-parser functions: **missing LUT value and timing `ValueError` reproduced**.
- Maintained parser functions: **archived raw-report values extracted successfully**.
- Targeted visual review: lesson-plan table clipping confirmed; LH2-F page 2 inspected.

All generated outputs were isolated from the repository. The audit used parsing/reference functions directly rather than running the report utility's output-writing entry point against the working project. Existing reports, fixtures, and PDFs were preserved.

### Recommended correction sequence

1. Reconcile the feature contract with the lesson plan.
2. Correct simulation-only port handling and the memory/resource teaching baseline.
3. Repair false-positive/missing regression assertions and the final-parser CRC test path.
4. Align capture contents, timing semantics, filenames, and scenario predicates.
5. Fix event timestamp range and the obsolete report parser.
6. Make rebuild/programming and signoff provenance explicit.
7. Complete the figures and cross-reference/layout pass.
8. Re-run a fresh-project HDL and hardware walkthrough using the corrected instructions.

**Audit disposition:** This first Module 2 consistency/quality pass is complete. Findings are open; no fixes were applied, and no new hardware or HDL signoff is claimed.
