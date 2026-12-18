# Module 2 Lesson Plan - Consistency and Quality Audit

**Date:** 2026-12-16  
**Baseline:** Repository commit `a880969`, with the existing working-tree documents.  
**Primary source:** [Module2.tex](../../LessonPlans/Module%202/Module2.tex)  
**Companion report:** [Module 2 lab-handout results](LH2.md)

## 1. Overall assessment

Module 2 has a valuable progression from asynchronous input handling to parsing, integrity checks, stateful feature extraction, and physical implementation analysis. Its strongest existing evidence is the agreement between an independent Python implementation and the archived RTL memory dumps.

The principal problem is **inconsistent definitions of the delivered system and its verification obligations**:

- The lesson plan's feature-vector table does not describe the layout implemented in the handout, RTL, Python reference, or paper.
- Several required signals, error checks, and scenarios are absent from the prescribed implementation/test path.
- The recorded captures do not contain the PAUSE traffic or single-station scenario assumed by parts of the plan.
- The resource expectations omit an explicitly documented historical BRAM-inference failure.
- The required verification-scenario table is visibly unusable in the freshly rebuilt PDF.

**Recommendation:** Reconcile the technical contracts and evidence claims before polishing the module for independent classroom use. Preserve the historical failure as a teaching example, but distinguish that history from the mandatory passing reference implementation.

### Scope and method

- Read the complete lesson-plan source, all eight Module 2 handouts, and their shared preamble.
- Cross-checked selected RTL/testbenches, the Vivado project configuration, capture fixtures, Python tools, archived implementation reports, and the paper's feature table.
- Built all nine Module 2 documents in an isolated output directory with package installation disabled.
- Regenerated the three Python reference dumps and compared their exact bytes with both the saved references and archived RTL dumps.
- Reproduced the default-seed corruption and exercised the handout's report-parsing functions against the archived reports.
- Checked figure availability, selected numerical claims, and two rendered pages.
- Did **not** run a new HDL simulation, synthesis, implementation, hardware test, or RF capture. Vivado/xsim/GHDL were not exposed on the command PATH.
- Did not modify teaching sources, implementation files, fixtures, existing PDFs, or historical reports.

**Evidence labels:** "Observed" means established from source/artifact comparison. "Reproduced" identifies an executed offline check. Archived hardware results remain historical evidence, not newly reproduced hardware results.

**Priorities:** P1 = affects required behavior, reproducibility, or assessment validity; P2 = substantive clarity/presentation issue; P3 = optional polish.

## 2. Strengths and independently checked evidence

- The four assessment weights total **100%**.
- Incremental development makes it possible to connect an interface change to its downstream effects.
- The forwarding-frame offsets and CRC byte ranges are explained in useful detail, including embedded CRC-16 byte order.
- [The first-observation note](../../LessonPlans/Module%202/Module2.tex#L773) correctly documents zero-initialized prior state rather than leaving initial inter-arrival/RSSI-delta behavior implicit.
- [The readback section](../../LessonPlans/Module%202/Module2.tex#L844) correctly distinguishes switch/LED inspection from simulation readback. That precision should be carried through the rest of the narrative.
- All nine documents completed their fresh LaTeX builds. The lesson plan produced **34 pages**.
- All three regenerated Python dumps matched the saved reference and RTL dump files **byte-for-byte**, with exactly **256 addressed 32-byte rows** per dump.
- Seed `1` reproduced the archived corrupted capture exactly: **69 bytes changed, one bit in each**.

These are meaningful positive results, but they do not prove every stated scenario, every intermediate feature vector, or current-source hardware signoff.

## 3. Prioritized findings

### LP2-01 - The feature-vector contract disagrees with the implementation

**Priority:** P1  
**Evidence:** Observed; the implemented layout's reference dumps were reproduced.

[The lesson-plan table](../../LessonPlans/Module%202/Module2.tex#L718) and [LH2-F](../../LessonPlans/Module%202/LabHandouts/LH2-F_Feature_Extraction.tex#L18) both claim to describe the same canonical 32-byte record, but most fields after byte 3 differ:

| Field | Lesson-plan definition | LH2-F / RTL / Python / paper definition |
|---|---|---|
| TX power | Byte 4, 1 byte | Not stored in this feature row |
| RSSI | Byte 5, 1 byte | Bytes 4-5, signed 16-bit |
| SNR | Byte 6, 1 byte | Bytes 6-7, signed 16-bit |
| Frequency error | Bytes 7-8 | Not stored in this feature row |
| RX timestamp | Bytes 9-12 | Bytes 12-15 |
| Sender timestamp / sequence / CRC status | Bytes 13-19 | Not stored as those fields |
| Inter-arrival time | Bytes 20-23 | Bytes 16-19 |
| RSSI delta | Bytes 24-25, 16-bit | Bytes 20-23, 32-bit |
| Observation/frame count | Bytes 26-27, 16-bit | Bytes 8-11, 32-bit |
| Priority score | No field in the table | Bytes 24-27 |

The [paper's table](../../ResearchPaper/FinalReport/Eschete_RF_AI_FPGA_Curriculum.tex#L112) agrees with LH2-F, not the lesson plan. The [seven-byte prior-state description](../../LessonPlans/Module%202/Module2.tex#L785) also retains the older field widths.

**Impact:** A learner can correctly implement either published table and produce incompatible decoders, tests, and handoff documentation. This undermines the central teaching claim that the module boundary is fixed.

**Improvement:** Choose and version the current baseline layout, then align every table, diagram, readback example, and consumer. Specify byte order, signedness, scale, and first-observation behavior. In particular, widening the SNR integer does not convert its quarter-dB raw units to dB.

Clarify [the modulation-kind wording](../../LessonPlans/Module%202/Module2.tex#L726): right-shifting the source code by two produces the canonical kind; clearing the low bits of that already-shifted value would change it.

**Closure check:** One golden feature row decodes identically using the lesson plan, handout, reference implementation, and publication table.

### LP2-02 - Required interfaces and UART checks are not present in the supplied baseline

**Priority:** P1  
**Evidence:** Observed.

| Required or described behavior | Supplied implementation |
|---|---|
| [Verify the UART stop bit and expose `rx_error`](../../LessonPlans/Module%202/Module2.tex#L433) | [LH2-B's STOP state](../../LessonPlans/Module%202/LabHandouts/LH2-B_UART_Receiver.tex#L135) emits a byte without checking the stop-bit level; its entity has no error output |
| [Demonstrate reception at +/-2% baud deviation](../../LessonPlans/Module%202/Module2.tex#L432) | LH2-B provides one nominal-rate byte test and a nominal-rate capture replay |
| [Expose FIFO occupancy as `count[5:0]`](../../LessonPlans/Module%202/Module2.tex#L390) | [LH2-C's entity](../../LessonPlans/Module%202/LabHandouts/LH2-C_Byte_FIFO.tex#L46) exposes only empty/full flags; six bits would not represent occupancy 64 |
| [Observe `packet_crc_ok`](../../LessonPlans/Module%202/Module2.tex#L674) | [The parser interface](../../LessonPlans/Module%202/Module2.tex#L556) exposes combined valid/reject results, not this status |
| [Copy PAUSE fields from separate parser outputs](../../LessonPlans/Module%202/Module2.tex#L834) | The actual parser exports packed payload; extraction selects payload bytes 13 and 14 |

**Impact:** Students cannot perform several mandatory observations through the documented ports. Nominal-rate success is being used as a substitute for error/tolerance coverage.

**Improvement:** Distinguish the mandatory baseline from optional extensions. Either supply the required behaviors and tests or change the objectives and rubric to the actual baseline. Use the real signal names consistently.

**Closure check:** Every required observation has a defined signal or measurement and a test that can fail when that property is broken.

### LP2-03 - The prerequisite captures and replay model are described inconsistently

**Priority:** P1  
**Evidence:** Observed and reproduced capture inspection.

[The prerequisites](../../LessonPlans/Module%202/Module2.tex#L174) require recorded intermixed DATA/ACK/PAUSE traffic from Module 1. [LH2-A](../../LessonPlans/Module%202/LabHandouts/LH2-A_Vivado_Project_Setup.tex#L304) correctly explains that the interceptor cannot capture its own transmissions and creates the captures in Module 2 instead.

The actual files contain:

| Capture | Valid DATA | Valid ACK | Valid PAUSE |
|---|---:|---:|---:|
| Clean | 731 | 733 | 0 |
| Mixed | 739 | 730 | 0 |
| Corrupt | 710 | 690 | 0 |

The lesson plan also prescribes [hex text stimulus](../../LessonPlans/Module%202/Module2.tex#L967), whereas the handouts use binary files. The [30-second exercise](../../LessonPlans/Module%202/Module2.tex#L919) assumes real-time traffic spacing and additional PAUSE observations that the supplied replay does not generate.

**Improvement:** Name the actual fixture source and format. Keep recorded DATA/ACK replay separate from deliberately constructed PAUSE cases. If idle-gap or real-time scheduling behavior is assessed, preserve or explicitly synthesize that timing; a raw byte file alone does not encode UART idle durations.

**Closure check:** Each fixture has a manifest stating its packet types, valid/rejected counts, timing model, provenance, and required equipment. No required observation depends on traffic absent from that fixture.

### LP2-04 - The eight required scenarios are not mapped to evidence that establishes them

**Priority:** P1  
**Evidence:** Observed; selected coverage gaps verified against the actual captures.

[The required scenario matrix](../../LessonPlans/Module%202/Module2.tex#L982) and [Session 8 deliverable](../../LessonPlans/Module%202/Module2.tex#L1072) require eight scenarios. The delivered verification chain is a different inventory: eight testbench source files, producing ten historical cases when the end-to-end harness is counted three times.

Important gaps:

- No supplied recorded case contains an outer-CRC-valid, inner-CRC-invalid frame. Accepting on CRC-8 alone gives the same accepted-frame counts as requiring both CRCs for all three files.
- The LH2-D parser test uses placeholder CRC bytes and is stage-specific; it is not a valid unchanged regression for the final CRC-checking parser.
- The feature test injects a synthetic PAUSE directly into the extractor. That is useful, but it does not prove end-to-end PAUSE parsing.
- The standard end-to-end comparison checks final per-ID memory contents, not every intermediate observation.
- Baud deviation, framing error, and several named state-transition/edge cases lack a matching assertion in the prescribed test sequence.

**Improvement:** Create a requirement-to-test matrix identifying fixture, DUT revision, assertion, and result. Keep historical stage tests separate from the final-design regression suite. Add focused negative cases rather than inflating the test count.

**Closure check:** Every mandatory scenario has a reproducible test and an assertion tied to its claimed outcome. Removing the inner CRC gate must fail at least one test.

### LP2-05 - Resource expectations ignore the documented reference implementation's BRAM-inference failure

**Priority:** P1  
**Evidence:** Observed in source and archived reports; no new synthesis performed.

[The storage/resource sections](../../LessonPlans/Module%202/Module2.tex#L805) predict two BRAM tiles and [the budget narrative](../../LessonPlans/Module%202/Module2.tex#L1040) describes the pipeline as consuming less than 1% of the device.

The archived [signoff summary](../../Code/ingest_top/signoff_lh2h/signoff_summary.md#L42) instead records approximately 30% LUT utilization, 42% register utilization, and **zero BRAM tiles**. It attributes this to resetting the whole memory array. [LH2-F still prescribes that reset](../../LessonPlans/Module%202/LabHandouts/LH2-F_Feature_Extraction.tex#L86) while requiring a two-tile result.

**Impact:** The handout's passing implementation and expected screenshot are mutually inconsistent with the supplied reference evidence.

**Improvement:** Separate three things:

1. The intended memory architecture.
2. The historical mis-inferred implementation and its accepted deviation.
3. A corrected implementation, only after it has actually been synthesized and tested.

Do not promise an exact primitive count merely because the total logical bit count fits two tiles. Width, ports, inference rules, and reset semantics also matter. Preserve the intended reset behavior when changing the storage implementation.

**Closure check:** The required baseline has a reproducible physical mapping, or the curriculum explicitly grades analysis of the known deviation rather than demanding contradictory results.

### LP2-06 - The Module 3 handoff confuses feature readback with the actual host capture path

**Priority:** P1  
**Evidence:** Observed at the module boundary.

[The readback section](../../LessonPlans/Module%202/Module2.tex#L844) accurately limits Module 2 to switch/LED inspection and a simulation debug output. However, [the transition](../../LessonPlans/Module%202/Module2.tex#L1208) says this feature memory/export interface becomes the dataset source.

[The top-level implementation](../../Code/ingest_top/ingest_top.srcs/sources_1/new/ingest_top.vhd#L136) forwards the raw UART signal directly to the host. [The collector](../../Code/Tools/CampaignCollect/collect.py#L1) decodes 43-byte forwarding frames, not 32-byte FPGA feature rows.

There is a second distinction: the memory is a **latest-state slot per Beacon ID**, not a queue preserving every per-packet feature vector. [The feature-vector description](../../LessonPlans/Module%202/Module2.tex#L708) should not imply that storing a row automatically exports an observation history.

**Improvement:** Draw the two paths separately: validated FPGA feature computation/readback, and raw-stream passthrough/host decoding. State exactly what Module 2 delivers and which export capability is proposed rather than demonstrated.

**Closure check:** A reader can identify the source, format, validation boundary, and history-retention behavior of each dataset/input path without assuming the FPGA's internal features were exported.

### LP2-07 - Synchronization guidance and the CDC acceptance claim are not aligned

**Priority:** P2  
**Evidence:** Observed.

[The lesson plan requires `ASYNC_REG`](../../LessonPlans/Module%202/Module2.tex#L270), but the [UART implementation](../../Code/ingest_top/ingest_top.srcs/sources_1/new/uart_rx.vhd) has the two registers without those declarations.

[LH2-H](../../LessonPlans/Module%202/LabHandouts/LH2-H_Resource_Timing_Analysis.tex#L41) expects one crossing through a named `sync_2ff` component. The synchronizer is actually inside the receiver, and [the archived CDC report](../../Code/ingest_top/signoff_lh2h/cdc.rpt) has no reported crossing entries.

The [MTBF discussion](../../LessonPlans/Module%202/Module2.tex#L237) also presents a numerical guarantee without a complete parameter set or implementation-specific timing basis.

**Improvement:** Teach the distinction between an asynchronous input and a path recognized by a particular CDC report. Verify the synchronizer cells, attributes, clock/reset assumptions, and physical constraints explicitly. Treat illustrative MTBF arithmetic as an example with stated assumptions, not as proof that an empty report establishes zero risk.

**Closure check:** The documented cell names and report expectations match the design, and the signoff record states what the CDC analysis did and did not cover.

### LP2-08 - Positive slack is being treated as more comprehensive signoff than the evidence supports

**Priority:** P2  
**Evidence:** Observed in the archived reports.

[The timing analysis](../../LessonPlans/Module%202/Module2.tex#L1044) focuses on positive WNS/WHS and suggests more than 3 ns setup slack. The actual recorded result is **WNS 1.191 ns, WHS 0.030 ns**, which meets the nonnegative criterion but not that illustrative expectation.

[The archived timing report](../../Code/ingest_top/signoff_lh2h/timing.rpt#L47) also reports missing I/O-delay coverage: ten input ports and fourteen output ports, plus a methodology warning. Those can include deliberately asynchronous or human-interface signals; their existence is not automatically a functional failure. They do require explicit classification rather than an unqualified whole-system timing claim.

Similarly, the [power report](../../Code/ingest_top/signoff_lh2h/power.rpt#L97) identifies low input-activity confidence. The recorded 0.139 W dynamic value is a tool estimate under specified assumptions, not a bench power measurement.

**Improvement:** Separate required limits from expected/example values. Include constraint coverage, justified exceptions, report stage/configuration, and power-activity assumptions in the signoff worksheet. Require functional regression after any proposed CRC pipelining changes.

**Closure check:** Every pass statement identifies its scope, constraints, and configuration, and waived/unconstrained paths have a documented rationale.

### LP2-09 - Station prioritization changes from a required implementation to an optional idea

**Priority:** P2  
**Evidence:** Observed.

[The schedule](../../LessonPlans/Module%202/Module2.tex#L198) and [Session 7 objectives](../../LessonPlans/Module%202/Module2.tex#L702) require station prioritization. [The detailed section](../../LessonPlans/Module%202/Module2.tex#L848) calls it a stretch goal. The supplied extractor computes a scalar score, but does not implement a station-ranking/selection interface.

**Improvement:** Define scalar-score calculation as part of the baseline if that is the intended scope. Treat ranking, selection, freshness policy, and their additional tests as an explicitly optional extension. Specify the raw SNR scale used by the score so its coefficients have one interpretation.

**Closure check:** Objectives, procedures, deliverables, and grading agree on whether a score, a ranking, or an active selection policy is required.

### LP2-10 - The required verification table is unreadable in the rebuilt PDF

**Priority:** P1  
**Evidence:** Reproduced build warning and visual inspection.

[Table 11's source](../../LessonPlans/Module%202/Module2.tex#L991) uses an unbounded `l` column for very long scenario descriptions, leaving the flexible criteria column too narrow.

The clean build reported:

```text
Package tabularx Warning: X Columns too narrow (table too wide)
LaTeX Warning: Float too large for page by 1081.29074pt
```

On **PDF page 30, printed page 26**, the criteria run down a very narrow column at the page edge and the table extends below the page. A successful LaTeX exit did not produce a usable assessment matrix.

The lesson plan emitted **121 overfull-box warnings**; many arise from this single table and should not be counted as 121 independent defects.

**Improvement:** Use bounded/wrapping columns and a structure that can span pages, or replace the table with numbered scenarios and compact acceptance bullets. Review the rendered result rather than merely removing the warning.

**Closure check:** All eight scenarios and their complete criteria are legible, contained within the intended page area, and available without clipping.

## 4. Additional consistency and instructional improvements

| Area | Evidence / opportunity | Improvement |
|---|---|---|
| Upstream references | [Module 1 table references](../../LessonPlans/Module%202/Module2.tex#L161) still say Tables 4 and 6 | Use stable section/contract names; the rebuilt Module 1 tables are 5 and 7 |
| Reset connector | [The pin table](../../LessonPlans/Module%202/Module2.tex#L1123) identifies C12 as BTNC | The [master XDC](../../Code/NeededFiles/Nexys-A7-100T-Master.xdc#L75) separates CPU_RESETN/C12 from BTNC/N17; distinguish physical button and package pin |
| Pin vocabulary | [JA[1] appears under FPGA Pin](../../LessonPlans/Module%202/Module2.tex#L1120) | Separate PMOD connector position, port name, and package pin C17 |
| FIFO sizing | [The FIFO section](../../LessonPlans/Module%202/Module2.tex#L376) says the parser consumes one whole frame in a burst | The parser drains bytes incrementally; derive buffering from arrival rate, current occupancy, and bounded downstream stalls |
| Storage capacity | [The transition](../../LessonPlans/Module%202/Module2.tex#L1200) equates address capacity with simultaneous stations | State addressable IDs separately from measured traffic/load capacity |
| Simulation versus hardware | [The overview](../../LessonPlans/Module%202/Module2.tex#L163) says students work entirely in the FPGA design domain | LH2-A requires live collection and several handouts reprogram hardware; identify offline and hardware-dependent routes explicitly |
| Equipment baseline | [The resource table](../../LessonPlans/Module%202/Module2.tex#L1096) lists at least one radio node | The prescribed live capture uses two targets and an interceptor; distinguish supplied-fixture mode from three-node collection mode |
| Python baseline | [The plan says Python 3.10+](../../LessonPlans/Module%202/Module2.tex#L1101), while LH2-A says 3.9+ | Publish one tested version range for the complete tool sequence |
| Build instructions | [The source comments](../../LessonPlans/Module%202/Module2.tex#L3) prescribe `makeglossaries`; the document uses no-index glossaries | Document the actual build route and allow the runner to settle all references |
| Learning/assessment | Large copied listings dominate the execution path | Add short predictions and explanations: byte-slice calculations, latency timelines, negative-test expectations, and resource-inference reasoning |
| Historical comparison | Old stage tests and a later top-level design coexist | Identify stage snapshots and configuration IDs instead of treating every file as the same signoff revision |

## 5. Suggested requirement-to-evidence map

This is a recommended revision structure, not an implemented test suite.

| Learning checkpoint | Minimum evidence |
|---|---|
| UART and synchronization | Nominal bytes; received-count equality; supported baud deviation; explicit framing-error behavior; synchronizer implementation/constraints |
| FIFO | Ordered data, wraparound, simultaneous operations, overflow retention, reset, and meaningful occupancy assumptions |
| Parser and nested CRCs | Valid, bad length, outer-only failure, inner-only failure with recomputed outer CRC, garbage/recovery, and back-to-back frames |
| Features | Canonical byte layout; signed/scaled values; first and subsequent observations; independent IDs; synthetic PAUSE fields; timestamp rollover |
| End-to-end replay | Identified captures and timing model; exact event counts; complete final-row comparison; selected intermediate observations |
| Physical signoff | One named configuration, matching reports/bitstream, constraint/CDC coverage, resource disposition, and stated power-estimate assumptions |

The table should identify which checks already exist, which are historical stage tests, and which remain required work. Do not equate "ten cases passed" with all eight scenario categories being covered.

## 6. Validation record and next actions

| Check | Result |
|---|---|
| Complete source review | Lesson plan, eight handouts, shared preamble |
| Fresh document builds | 9/9 completed; lesson plan 34 pages |
| Lesson-plan overfull boxes | 121; required scenario table visibly clipped |
| Handout figures | 10 references; 2 files present, 8 missing |
| Regenerated reference dumps | 3/3 exact byte matches to saved references and archived RTL dumps |
| Default-seed corrupted capture | Exact match; 69 single-bit changes |
| Independent inner-CRC negative case in recorded captures | None |
| Hardware/HDL execution | Not performed |
| Corrections applied | None |

Builds used **MiKTeX-pdfTeX 4.19 / MiKTeX 24.4** and `latexmk`; standard-library runtime checks used the existing **Python 3.13.1** interpreter. No dependency packages were installed. Reproduction details, input hashes, capture counts, and report-parser results are recorded in the companion report.

**Recommended correction order**

1. Agree on the canonical feature record and actual module-boundary data paths.
2. Repair the handout's synthesis-facing and report-generation instructions.
3. Reconcile capture definitions, timing semantics, and required test coverage.
4. Establish a final-design regression suite with meaningful negative assertions.
5. Update resource/timing signoff criteria and configuration provenance.
6. Repair the verification table, complete the figure set, and perform a fresh-learner walkthrough.

**Audit disposition:** This first consistency/quality pass is complete. Findings remain open; current hardware correctness and a full-document visual signoff were not newly established.
