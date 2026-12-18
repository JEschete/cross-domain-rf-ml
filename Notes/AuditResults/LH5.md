# Module 5 Lab Handouts - Consistency and Quality Audit

**Date:** 2026-12-17  
**Baseline:** Repository commit `a880969`, with the existing working-tree documents.  
**Scope:** LH5-A through LH5-H and their shared preamble.  
**Companion report:** [Module 5 lesson-plan results](LP5.md)

## 1. Overall assessment

The handouts provide a useful capstone workflow, especially pre-declared thresholds, uncertainty reporting, operating-point provenance, clean-machine verification, and presentation fallback planning.

They are not yet a consistent executable continuation of the delivered platform. The highest-impact issues concern unavailable PAUSE observations and SF12 classes, unsupported radio transitions, insufficient measurement logs, incorrect latency topology, and release procedures that do not preserve working paths or manifest integrity.

**Important scope distinction:** [Module 5 is future cohort work](../../README.md#L9). This audit does not treat the absence of completed Module 5 experiments or a final package as a failure. It identifies procedures and acceptance claims that need correction before those activities can produce defensible results.

### Method and limits

- Read all eight handouts, their listings and preamble, and the full lesson plan.
- Inspected selected firmware, RTL, collection/inference/selection sources, numeric metadata, and historical records.
- Built all nine documents with isolated output and automatic package installation disabled.
- Executed selected listing logic with in-memory fixtures or a small isolated package fixture. The S1 child process, operator inputs, and result files were simulated; no serial device or live model was opened.
- Inspected dataset/manifest JSON and CSV values without loading model/preprocessor pickles or PyTorch checkpoints.
- Visually inspected lesson-plan PDF pages 26/29, LH5-A page 6, and LH5-E page 7; this was not an all-page visual signoff.
- Did not retrain, modify implementation or teaching sources, rebuild firmware/bitstreams, operate RF equipment, or run a physical stress test.

**Priorities:** P1 = affects execution or validity of required evidence; P2 = substantive consistency, clarity, or presentation issue; P3 = optional polish.

## 2. Coverage and build results

Build environment: **MiKTeX-pdfTeX 4.19 / MiKTeX 24.4**. Builds used `latexmk -pdf -cd -interaction=nonstopmode -halt-on-error -file-line-error`, isolated output, and `pdflatex -disable-installer %O %S`.

| Handout | Source review | PDF build | Pages | Overfull boxes | Main review focus |
|---|---|---|---:|---:|---|
| [LH5-A](../../LessonPlans/Module%205/LabHandouts/LH5-A_Stress_Test_Plan_and_Beacon_Density.tex) | Complete | Passed | 7 | 69 | Stress configuration, telemetry, runner, evidence |
| [LH5-B](../../LessonPlans/Module%205/LabHandouts/LH5-B_Rapid_Change_LowSNR_and_Endurance.tex) | Complete | Passed | 7 | 0 | Radio transitions, low-SNR validity, endurance analysis |
| [LH5-C](../../LessonPlans/Module%205/LabHandouts/LH5-C_End_to_End_Latency_Instrumentation.tex) | Complete | Passed | 8 | 47 | Data path, timing endpoints, PAUSE response |
| [LH5-D](../../LessonPlans/Module%205/LabHandouts/LH5-D_Benchmarking_Matrix_and_Spec_Table.tex) | Complete | Passed | 6 | 0 | Benchmark comparability and specification claims |
| [LH5-E](../../LessonPlans/Module%205/LabHandouts/LH5-E_Failure_Mode_Catalog.tex) | Complete | Passed | 8 | 134 | Causal evidence, schema validation |
| [LH5-F](../../LessonPlans/Module%205/LabHandouts/LH5-F_Curriculum_Package_and_Instructor_Guide.tex) | Complete | Passed | 8 | 4 | Package layout, manifest, release readiness |
| [LH5-G](../../LessonPlans/Module%205/LabHandouts/LH5-G_Final_Report_Writing.tex) | Complete | Passed | 7 | 0 | Evidence-based writing and scope consistency |
| [LH5-H](../../LessonPlans/Module%205/LabHandouts/LH5-H_Presentation_and_Live_Demo.tex) | Complete | Passed | 7 | 1 | Demo feasibility and factual Q&A |

The lesson plan also built, producing **34 pages** with **88 overfull boxes**. All nine documents completed without a final undefined-reference summary. The handouts contain **no explicit `labfigure`/`includegraphics` references**; missing referenced images are not a finding for this set.

## 3. Reproduced offline checks

### 3.1 Delivered data and model vocabulary

| Property | Result |
|---|---|
| Saved merged rows | **2,197** |
| DATA / ACK / PAUSE rows | **2,047 / 150 / 0** |
| SF vocabulary | **7, 8, 9, 10** |
| Beacon vocabulary | **1, 2** |
| Packet-type vocabulary | **0, 1** |
| Modulation vocabulary | **LoRa only**, training/deployment skipped |
| Recorded distances | **3.0 m only** |
| Full saved dataset SNR range | **8.0 to 14.25 dB** |
| Deployed choices | **CNN(sf), SVM(beacon), SVM(pkt)** |

The full-dataset SNR range above is distinct from the smaller test-subset range reported in the Module 4 audit.

### 3.2 Listing checks

| Check | Executed result |
|---|---|
| S1 wrapper with five simulated children returning exit code 2 | Prints five "finished" messages and records five ordinary result entries; no exit status recorded |
| Actual live-runner argument branch with the wrapper's arguments | Requests an additional duration interactively |
| S1 result entry shape | Only `cfg`, `t`, `log`, `fifo_peak`, `fifo_ovf`; no accuracy or PER fields |
| S4 ratio with balanced numeric predictions `[0, 1, 0, 1]` | Prints **0.000**, not 1.000 |
| S4 gap expression with consecutive wrapped sequence `[65535, 0]` | Reports **65,534 missing packets** |
| S4 gap expression with `[10, 10, 11]` | Reports **-1 missing packets** |
| Failure validator with eight duplicate `F1` rows, empty causal/evidence fields, and valid depth/status tokens | Exits 0 and prints **`PASS  8 entries, 8 depth-2+`** |
| Package manifest, first invocation on one-file fixture | One entry; every recorded hash matches |
| Same generator, second invocation without payload changes | Includes its old manifest, overwrites it, and immediately fails its own manifest-file hash |

The executed Python listings were extracted from the handouts. Imports and external I/O were replaced where necessary to keep checks isolated; the relevant decision, counting, validation, and hashing logic was preserved.

### 3.3 Arithmetic checks

- UART at 115200 baud, 8N1: **43 bytes = 3.732639 ms**; **35 bytes = 3.038194 ms**.
- A 64-byte FIFO represents approximately **5.556 ms** of continuous UART input, not 64 complete forwarding frames.
- The ideal 43-byte UART frame ceiling is approximately **267.907 frames/s**. This is an analytical transport ceiling, not an observed radio/system capacity.
- The configured power expression maps a requested `20` to **`0x82`**.
- Standard LoRa airtime calculation for **32 bytes, BW125 kHz, CR4/5, explicit header, radio CRC enabled, eight preamble symbols, DE=0** gives **71.936 ms at SF7** and **452.608 ms at SF10**. These are calculations from the configured parameters, not scope measurements.
- With independent samples, the probability of observing nothing above the population p99 is approximately **90.4% at n=10**, **74.0% at n=30**, and **60.5% at n=50**.

### 3.4 Evidence fingerprints

SHA-256:

- [Merged dataset](../../Code/Tools/CampaignCollect/merged_dataset.csv): `2bbc9a84dd095f902ecf2790eaf07339c836f1046c8d2631f00fd3d1301a1b06`
- [Preprocessing manifest](../../Code/AIML/preprocess_manifest.json): `427b3d518a913345ff577237eddf05ce74b6db7b4a559c0bba6565211a4ccd73`
- [Deployment manifest](../../Code/AIML/deployment_manifest.json): `c394d7db7ff28038fc3b2794f7731f2ae644d015937c51ee2645f70dee85f781`

## 4. Prioritized findings

### LH5-01 - Required PAUSE capture and prediction are unavailable on the delivered path

**Priority:** P1  
**Affected:** LH5-A, LH5-C, LH5-D, LH5-E, LH5-H.  
**Evidence:** Observed, reproduced class inventory, and historical capture evidence.

[LH5-A](../../LessonPlans/Module%205/LabHandouts/LH5-A_Stress_Test_Plan_and_Beacon_Density.tex#L128) requires an ILA burst containing PAUSE; LH5-C times a `pkt=PAUSE` prediction; B5 and the live demo require PAUSE classification.

The [Threat scheduler](../../Code/Nucleo_RFM95_Threat/Core/Src/main.c#L248) transmits PAUSE while outside RX. Its normal forwarding path receives packets through the RX interrupt; it does not synthesize a self-transmit observation. [TestLog](../../TestLog.md#L48) explicitly records that these captures contain DATA/ACK and gaps, not PAUSE.

Independently, the trained packet classifier has only classes 0/1 and the beacon classifier only 1/2. Adding a captured PAUSE packet alone would not make either model recognize the new class.

**Improvement:** Make observed DATA/ACK suppression and target-console response the baseline PAUSE evidence. Gate over-the-air PAUSE classification on an additional observation path, suitable labeled data, and retrained/evaluated class support. Keep injected simulation vectors distinct from hardware receptions.

**Closure check:** Every required PAUSE row has an identified producer, and every expected predicted class exists in the deployed encoder.

### LH5-02 - SF12 acceptance requires unsupported firmware and an absent learned class

**Priority:** P1  
**Affected:** LH5-B, LH5-D.  
**Evidence:** Observed and reproduced inventory.

[S2](../../LessonPlans/Module%205/LabHandouts/LH5-B_Rapid_Change_LowSNR_and_Endurance.tex#L22) expects correct SF12 predictions; [B3](../../LessonPlans/Module%205/LabHandouts/LH5-D_Benchmarking_Matrix_and_Spec_Table.tex#L22) requires 50 SF12 measurements.

The saved encoder contains SF7-SF10 only. [The recorded SF11/SF12 attempt](../../TestLog.md#L605) was abandoned and reverted. The current [Target transmit loop](../../Code/Nucleo_RFM95_TargetA/Core/Src/main.c#L285) still has a 500 ms timeout, and the radio initialization does not establish a validated SF12 configuration.

**Improvement:** Use supported SFs for the baseline, or explicitly require and validate the firmware/data/model extension first. Distinguish an unsupported-class/OOD experiment from an in-vocabulary accuracy test.

**Closure check:** The system can receive and label the requested SF before a "packets to first correct" requirement is imposed.

### LH5-03 - S1 schedules and capacity claims are not implemented or isolated

**Priority:** P1  
**Affected:** LH5-A, LH5-B, LH5-D.  
**Evidence:** Observed.

The [S1 matrix](../../LessonPlans/Module%205/LabHandouts/LH5-A_Stress_Test_Plan_and_Beacon_Density.tex#L55) requires fixed intervals and two ALOHA ranges, but supplies no scheduling modification. [The delivered initiator](../../Code/Nucleo_RFM95_TargetA/Core/Src/main.c#L330) schedules at 1,000 ms. LH5-B's S2/S4 instructions use two seconds, while the lesson-plan baseline uses one.

S1 also changes schedule, station count, and PAUSE behavior together. Randomizing a sole initiator with a reactive responder does not, by itself, create the independent-initiator collision experiment implied by "random initiator collisions."

**Improvement:** Document configuration mechanisms and record actual transmission times. Separate role/scheduling experiments from a controlled offered-load sweep. If every tested configuration passes, report the highest tested passing configuration, not an established maximum.

**Closure check:** Saved event times demonstrate the declared schedule and support the specific capacity conclusion.

### LH5-04 - FIFO peak and overflow instructions reference telemetry that is not wired

**Priority:** P1  
**Affected:** LH5-A, LH5-B, LH5-F.  
**Evidence:** Observed.

[LH5-A's measurements](../../LessonPlans/Module%205/LabHandouts/LH5-A_Stress_Test_Plan_and_Beacon_Density.tex#L74) assign FIFO count to `LED(5:0)` and a sticky overflow alarm to `LED(15)`.

The [actual RTL](../../Code/ingest_top/ingest_top.srcs/sources_1/new/ingest_top.vhd#L124) uses LEDs 0-5 for individual status signals and LEDs 15-8 for a selected feature-memory byte. The ILA `fifo_count` probe is a constant zero. FIFO-full is not a latched overflow count.

Even a direct live count would not preserve a brief peak for a human observer.

**Improvement:** Require a verified instrumentation build with real occupancy, peak, and dropped-write counters, or restrict the measurements to available signals. Specify reset behavior and enough count bits to represent full occupancy, 64.

**Closure check:** Controlled input produces a known nonzero occupancy/peak and an observable overflow event through the exact interface used by the handout.

### LH5-05 - The S1 wrapper can wait for hidden input and record failed runs as finished

**Priority:** P1  
**Affected:** LH5-A.  
**Evidence:** Reproduced with isolated fixtures.

[The wrapper](../../LessonPlans/Module%205/LabHandouts/LH5-A_Stress_Test_Plan_and_Beacon_Density.tex#L83) passes only the COM port. The maintained [live runner](../../Code/AIML/live_inference.py#L102) also accepts duration and prompts if it is omitted. Because stdout is redirected, the child prompt goes into the log rather than the operator's visible wrapper output.

The wrapper ignores the child's exit code. Five simulated immediate exit-code-2 failures still produced five "finished" messages and normal result entries. Its timeout also measures process lifetime, including startup/input, rather than a verified acquisition interval.

**Improvement:** Pass both supported arguments, use the script's graceful duration handling, verify acquisition start and exit status, and record elapsed acquisition time, frame count, and failure reason. Treat forced termination as incomplete evidence.

**Closure check:** A startup failure or absent acquisition cannot produce a successful-looking five-minute record.

### LH5-06 - Logged predictions cannot reconstruct the required ground truth and artifact schema

**Priority:** P1  
**Affected:** LH5-A, LH5-B, LH5-C, LH5-H.  
**Evidence:** Observed; wrapper output shape reproduced.

LH5-A says to calculate accuracy by post-processing stdout, and LH5-B requires accuracy columns in the preceding JSON. The actual JSON contains only `cfg`, `t`, `log`, `fifo_peak`, and `fifo_ovf`.

The maintained [live runner](../../Code/AIML/live_inference.py#L141) already writes archived/latest logs, contrary to the repeated "stdout only" description. However, each prediction row lacks observed source ID, sequence, true packet type/SF, RSSI/SNR, and experiment identity. A predicted beacon ID is not independent ground truth for its own accuracy.

Its `lat` timer surrounds `eng.predict`, excluding parsing and sequence preparation. CRC/reader rejects return silently, so LH5-H's terminal-reject rollback trigger is not available either.

**Improvement:** Define one structured per-frame evaluation record, plus run metadata and reject counters. Record truth separately from predictions, share one serial reader, and generate summary JSON from that record.

**Closure check:** Accuracy, transition timing, loss, and latency can be independently recomputed from the saved files with documented field meanings.

### LH5-07 - PER accounting confuses transmission counts, sequence gaps, and intentional suppression

**Priority:** P1  
**Affected:** LH5-A, LH5-B.  
**Evidence:** Observed.

[LH5-A](../../LessonPlans/Module%205/LabHandouts/LH5-A_Stress_Test_Plan_and_Beacon_Density.tex#L74) uses summed station sequence numbers as transmitted totals. [Target B](../../Code/Nucleo_RFM95_TargetB/Core/Src/main.c#L257) echoes Target A's sequence, so a gap can reflect DATA never received by B, rather than an ACK transmitted and then lost.

Both startup offsets and 16-bit wrap affect sequence-based estimates. FPGA observations and host passthrough receptions also have different acceptance points. A period in which PAUSE prevented transmission belongs in a suppression/availability metric, not in the denominator of actual-transmission PER.

**Improvement:** Use per-role TX counters or event logs over matched intervals, join by source/type/sequence/epoch, and assign losses only where instrumentation distinguishes stages. Report unobservable causes as unresolved.

**Closure check:** The accounting handles an intentionally suppressed transmission, a DATA missed by B, an ACK lost after transmission, a duplicate, and a wrap without counting the same loss twice.

### LH5-08 - Changing only Target A's SF breaks the stated cooperative experiment

**Priority:** P1  
**Affected:** LH5-B, LH5-H.  
**Evidence:** Observed.

[LH5-B](../../LessonPlans/Module%205/LabHandouts/LH5-B_Rapid_Change_LowSNR_and_Endurance.tex#L22) and [the demo script](../../LessonPlans/Module%205/LabHandouts/LH5-H_Presentation_and_Live_Demo.tex#L96) expect A's SF10 DATA and B's SF7 ACK to remain observable simultaneously.

The delivered radios use a single configured SF: [Target B](../../Code/Nucleo_RFM95_TargetB/Core/Src/main.c#L53) and [the Threat](../../Code/Nucleo_RFM95_Threat/Core/Src/main.c#L65) do not automatically follow A. The lesson plan's alternative assumption that B follows A is also not implemented.

**Improvement:** Use a coordinated retuning protocol and matched observation settings, or specify additional reception capability for a mixed-SF experiment. Separate reflash/reacquisition downtime from classifier transition behavior.

**Closure check:** Independent reception evidence confirms the traffic exists before interpreting missing predictions as a model failure.

### LH5-09 - S2 explanations misdescribe both model memory and the learned tasks

**Priority:** P1  
**Affected:** LH5-B.  
**Evidence:** Observed against the inference implementation and prior audit.

[The transition explanation](../../LessonPlans/Module%205/LabHandouts/LH5-B_Rapid_Change_LowSNR_and_Endurance.tex#L33) says the candidates classify independently and insists first-correct SF occurs within two packets. The deployed CNN consumes eight observations; its history can straddle a transition for more than two.

It also calls beacon/type predictions direct byte reads and diagnoses any flip as a packing bug. [The engine](../../Code/AIML/inference.py#L85) actually runs learned models. The direct target field is forbidden per task, although [Module 4's audit](LH4.md) found a deterministic role-alias proxy.

The live buffer and inter-arrival timestamp are shared across emitters, unlike training's per-emitter sequence grouping. This already-confirmed mismatch must not be blamed automatically on FPGA feature computation.

**Improvement:** Explain the actual input window, emitter history, warm-up, retained features, and class support. Measure first-correct and sustained-correct behavior separately; investigate model, data, and radio causes before assigning a firmware/RTL fault.

**Closure check:** A transition trace can be explained from the actual observations supplied to the deployed model, without asserting an unsupported two-packet bound.

### LH5-10 - S3's physical settings do not establish the promised SNR conditions

**Priority:** P1  
**Affected:** LH5-B.  
**Evidence:** Observed, reproduced register arithmetic, and historical evidence.

[The S3 matrix](../../LessonPlans/Module%205/LabHandouts/LH5-B_Rapid_Change_LowSNR_and_Endurance.tex#L56) assumes +20 dBm is the strongest baseline and that 8 m plus obstruction produces negative-SNR/OOD observations.

The current [power expression](../../Code/Nucleo_RFM95_TargetA/Core/Src/main.c#L58) wraps the requested 20 to `0x82`. The [historical high-power run](../../TestLog.md#L452) already failed monotonicity. Distance and obstruction alone do not guarantee a particular SNR distribution.

The caption also asks Target B to remain powered but not transmit, although the delivered responder ACKs valid DATA unless explicitly disabled or isolated.

**Improvement:** Verify each physical setting, document how the responder is silenced, and classify conditions from measured distributions rather than expected bins. Preserve the old +20 dBm acquisition as historical evidence, not a calibrated high-power baseline.

**Closure check:** Each S3 run has verified participants/settings and measured SNR support for the claimed condition.

### LH5-11 - S3 conflates successful reception with classifier robustness

**Priority:** P1  
**Affected:** LH5-B, LH5-D.  
**Evidence:** Observed.

[The degradation analysis](../../LessonPlans/Module%205/LabHandouts/LH5-B_Rapid_Change_LowSNR_and_Endurance.tex#L77) predicts beacon/type accuracy will collapse when CRC starts failing. But the [Threat receive callback](../../Code/Nucleo_RFM95_Threat/Core/Src/main.c#L861) discards radio CRC failures before forwarding. Those packets disappear from the classifier's sample rather than automatically becoming incorrect predictions.

With Target A only, SF7, DATA, each task also has a single ground-truth class. Always predicting those classes can appear perfect while reception yield collapses. Overlaying configuration-indexed results onto the old aggregate SNR curve further mixes axes and class populations.

**Improvement:** Plot received/transmitted yield, conditional accuracy, and correct outputs per transmission separately. Use measured SNR bins with sample/class counts and matched baseline slices. Label fixed-class stress as such.

**Closure check:** A failing RF link cannot be represented as a robust classifier solely because the surviving few packets are classified correctly.

### LH5-12 - S4's analysis gives incorrect ratios and fragile sequence-gap totals

**Priority:** P1  
**Affected:** LH5-B.  
**Evidence:** Reproduced.

[The analysis listing](../../LessonPlans/Module%205/LabHandouts/LH5-B_Rapid_Change_LowSNR_and_Endurance.tex#L117) counts `pred_pkt` using string keys `DATA`/`ACK`, while the delivered labels are numeric 0/1. Balanced predictions `[0, 1, 0, 1]` produce **DATA/ACK ratio 0.000**.

Counting predictions also measures model-output balance, not the true link's DATA/ACK balance. The gap formula `(max - min + 1) - len` reports **65,534** for consecutive wrapped values `[65535, 0]` and **-1** for `[10, 10, 11]`.

The proposed six-column CSV omits `gt_*` fields that the accuracy code needs. These are described in prose, but their actual producer/join is not supplied; neither are the promised FIFO and memory time series.

**Improvement:** Standardize numeric/decoded label representation, use observed packet types for link balance, distinguish zero ACKs explicitly, and calculate ordered modular gaps with reset/duplicate handling. Complete the logger-to-analysis schema.

**Closure check:** The balanced, wrapped, duplicate, and missing-ACK cases produce meaningful separate metrics, and the prescribed logger output runs through the analysis without manual column invention.

### LH5-13 - The six-stage latency sum double-counts a path that does not exist

**Priority:** P1  
**Affected:** LH5-C, LH5-D.  
**Evidence:** Observed and calculated.

[LH5-C's model](../../LessonPlans/Module%205/LabHandouts/LH5-C_End_to_End_Latency_Instrumentation.tex#L20) assumes a subsequent 35-byte feature transfer after FPGA processing. The [RTL](../../Code/ingest_top/ingest_top.srcs/sources_1/new/ingest_top.vhd#L133) instead forwards the incoming wire directly to the host, which [parses 43-byte raw frames](../../Code/AIML/live_inference.py#L60).

Subtracting the proposed sequential terms from total latency therefore cannot isolate Threat firmware time. The residual also includes any omitted USB, driver, buffering, scheduling, and GPIO-adapter delays.

The nominal timing check is stale: configured 32-byte SF7 airtime calculates to **71.936 ms**, not approximately 50 ms, before firmware/serial/host contributions. The expected partial mean near 55 ms should not be a required confirmation.

**Improvement:** Instrument the actual branching path, define timing boundaries and measured settings, and keep theoretical budgets separate from physical measurements. Use quadrature only for appropriately modeled standard uncertainties; generic tolerance bounds are not automatically independent standard deviations.

**Closure check:** All stages correspond to real events, and the firmware residual is not simply an unexplained catch-all that is forced to make the sum match.

### LH5-14 - GPIO instructions use wrong existing pins and uncalibrated endpoint semantics

**Priority:** P1  
**Affected:** LH5-C.  
**Evidence:** Observed.

[Step 1](../../LessonPlans/Module%205/LabHandouts/LH5-C_End_to_End_Latency_Instrumentation.tex#L44) identifies PA8/PA5 and `sx1276_send()` as existing instrumentation. Both delivered Targets instead pulse **PB10** around their register-driven TX; see [Target A](../../Code/Nucleo_RFM95_TargetA/Core/Src/main.c#L285) and [Target B](../../Code/Nucleo_RFM95_TargetB/Core/Src/main.c#L294).

The host snippet toggles a pin on every result but captures only rising edges. In a one-target stream that marks every other result; under losses/mixed traffic it can pair the wrong transaction. Device edge resolution does not establish 1 us host-to-pin timing accuracy over USB.

The current top-level port list also does not export `frame_valid` to JA[2]; that endpoint requires an explicit instrumented build and constraint.

**Improvement:** Provide one verified pin/edge/firmware/bitstream map. Use a defined pulse or both edges with event matching, calibrate adapter latency, and distinguish prediction completion from console display time.

**Closure check:** Every measured edge maps to the same packet and has a justified timing uncertainty.

### LH5-15 - S5's UART endpoint cannot identify RF recovery, and 500 ms is not a universal bound

**Priority:** P1  
**Affected:** LH5-C, LH5-D, LH5-H.  
**Evidence:** Observed.

[S5 wiring and intervals](../../LessonPlans/Module%205/LabHandouts/LH5-C_End_to_End_Latency_Instrumentation.tex#L115) put Target USART2 on Ch.3, then define recovery as the next DATA transmission marked by "Ch.3 high." A UART idle/high level does not identify an RF TX. Its first falling edge could also start a different console message, not `I'm Jammed`.

The [500 ms hold-off](../../Code/Nucleo_RFM95_TargetA/Core/Src/main.c#L703) begins when the last PAUSE is received. Button release is a different event; an in-flight PAUSE and the normal transmit schedule can extend the release-to-next-DATA interval.

[Target B](../../Code/Nucleo_RFM95_TargetB/Core/Src/main.c#L229) continues responding with ACK while paused and never initiates the expected DATA recovery event. The Threat's PAUSE console line is printed after its transmit wait, not at TX start.

**Improvement:** Decode the actual acknowledgement message or add an explicit event marker; measure RF recovery with the Target TX pulse. Define role-specific recovery and record the last addressed PAUSE reception, button release, and first qualifying resumed transaction.

**Closure check:** An idle UART, unrelated log line, or responder ACK cannot be mistaken for initiator recovery.

### LH5-16 - The required RSSI-targeting specification has no producing handout procedure

**Priority:** P1  
**Affected:** LH5-A, LH5-C, LH5-D.  
**Evidence:** Observed.

[LH5-D](../../LessonPlans/Module%205/LabHandouts/LH5-D_Benchmarking_Matrix_and_Spec_Table.tex#L108) cites LH5-C for targeting accuracy. LH5-C covers latency cycles but omits the lesson plan's two distance orientations and ten trials in each direction.

Other contracts also diverge: LH5-A initially assigns S5 to LH5-B; the lesson plan uses ten latency trials while LH5-C requires 30; and LH5-C says its thresholds are mirrored from LH5-D even though that specification table contains blank result cells, not those thresholds.

Distance alone is not the target-selection truth. The implementation selects among nonstale observed RSSI entries, not whichever station is geometrically nearer.

**Improvement:** Add an explicit targeting procedure recording the eligible RSSI snapshot/age, selected ID, actual addressed receiver, and trial outcome. Reconcile S5 ownership, repetitions, thresholds, and handling of ties/no eligible target.

**Closure check:** Both latency and targeting cells can be filled from the required saved trials without borrowing an unstated procedure.

### LH5-17 - Benchmark acceptance needs bounded statistics and directional regression rules

**Priority:** P1  
**Affected:** LH5-D, LH5-C.  
**Evidence:** Observed; sampling calculation reproduced.

[LH5-D](../../LessonPlans/Module%205/LabHandouts/LH5-D_Benchmarking_Matrix_and_Spec_Table.tex#L22) uses 50 samples per point and [LH5-C](../../LessonPlans/Module%205/LabHandouts/LH5-C_End_to_End_Latency_Instrumentation.tex#L145) uses small-sample p99 thresholds. These are suitable descriptive exercises, but not automatically reliable tail certifications.

The fallback that adds independently measured host contributions cannot reconstruct the paired end-to-end latency distribution. Summing component percentiles is not the percentile of their sum.

The otherwise useful [comparability rules](../../LessonPlans/Module%205/LabHandouts/LH5-D_Benchmarking_Matrix_and_Spec_Table.tex#L61) omit cadence, receiver configuration, truth/class population, warm-up, and measurement method. "Any metric" drifting more than 5% is called a regression without defining direction, percentage points versus relative change, a zero baseline, or sampling uncertainty.

**Improvement:** Specify empirical versus population claims, paired samples, timeout treatment, class support, and uncertainty. Define per-metric adverse direction and change units. Make "highest tested passing" distinct from a maximum.

**Closure check:** An improvement, a zero-baseline comparison, or a change in class mix cannot be mislabeled as a statistically established regression.

### LH5-18 - Failure examples teach causal conclusions contradicted by the baseline

**Priority:** P1  
**Affected:** LH5-E, LH5-F, LH5-G.  
**Evidence:** Observed against historical results and implementation.

The starter table is correctly labeled for replacement, but the [depth-2 walkthrough](../../LessonPlans/Module%205/LabHandouts/LH5-E_Failure_Mode_Catalog.tex#L171) uses factual language about PAUSE rows, a live B5 drop, and beacon accuracy remaining near 1.0.

[The recorded operating-condition experiment](../../TestLog.md#L1100) instead reports beacon and packet accuracy **0.696** for clean-to-contended evaluation, and attributes the SF gap primarily to geometry. Canonical CNN training included both regimes; the clean-only model is a separate experiment. There are no saved PAUSE rows.

The examples also describe an unaged RSSI table despite the [implemented stale-entry filter](../../Code/Nucleo_RFM95_Threat/Core/Src/main.c#L841). F6 changes meaning across lesson plan, catalog, and instructor-guide examples.

**Improvement:** Keep fictional examples visibly hypothetical. For real entries, require a run/artifact pointer, observed symptom, tested causal hypothesis, and fix evidence. Preserve model identity and distinguish measured shift from its proposed explanation.

**Closure check:** The same failure ID and experimental result retain the same meaning throughout the catalog, report, instructor guide, and presentation.

### LH5-19 - The failure-log validator can certify empty, duplicate evidence and rejects its own depth token

**Priority:** P1  
**Affected:** LH5-E.  
**Evidence:** Reproduced.

[The validator](../../LessonPlans/Module%205/LabHandouts/LH5-E_Failure_Mode_Catalog.tex#L48) checks header-key presence rather than nonempty field values and does not enforce unique IDs.

Eight identical rows with empty `failure_mode`, `observed_in`, `root_module`, and `root_cause` fields printed **`PASS  8 entries, 8 depth-2+`**. Meanwhile, the starter F3 row uses depth `2`, but the accepted vocabulary is `0`, `1`, `2+`.

It is also presented as a validator to run throughout the project while always demanding the final eight-entry/two-deep-entry quota.

**Improvement:** Validate nonempty required values, unique IDs, evidence references, and one depth vocabulary. Separate structural validation of a running log from final completeness checks; do not require invented failures to meet a count.

**Closure check:** The empty/duplicate fixture fails, the corrected starter schema is accepted structurally, and an honest early log is not mislabeled malformed merely for being short.

### LH5-20 - The canonical package rearrangement breaks existing relative paths

**Priority:** P1  
**Affected:** LH5-F.  
**Evidence:** Observed.

[The proposed layout](../../LessonPlans/Module%205/LabHandouts/LH5-F_Curriculum_Package_and_Instructor_Guide.tex#L110) moves scripts into `Host`, data into `Data`, and models into `Models`. The current scripts do not use that layout:

- [Preprocessing](../../Code/AIML/preprocess.py#L22) looks for data under its parent `Tools/CampaignCollect` and writes/reads task artifacts under its own `artifacts`.
- [Live inference](../../Code/AIML/live_inference.py#L34) expects task models under its own `artifacts`.
- [The collector](../../Code/Tools/CampaignCollect/collect.py#L216) discovers `campaigns`, not the proposed `campaign_configs`.
- Moving lesson-plan sources directly into `LessonPlans` breaks their existing `../glossary` relationship to the glossary placed in that same folder.

**Improvement:** Preserve the repository's working structure or explicitly adapt all dependent paths and source inputs as part of packaging. Prefer a tested release procedure over an attractive but incompatible example tree.

**Closure check:** The unpacked package works from its documented entry points without the original checkout, path aliases, or manual file relocation.

### LH5-21 - Regenerating the package manifest invalidates its own integrity record

**Priority:** P1  
**Affected:** LH5-F.  
**Evidence:** Reproduced.

[The generator](../../LessonPlans/Module%205/LabHandouts/LH5-F_Curriculum_Package_and_Instructor_Guide.tex#L54) walks the package before writing `package_manifest.json` and does not exclude that file.

On a one-payload-file fixture, the first invocation produced one correct entry. The second included the old manifest as a second entry, then overwrote it. Its recorded manifest hash immediately disagreed with the generated file.

Checking one large file does not establish whole-package integrity. The ignore list can also omit shipped directories unless archive construction uses the same policy, and a missing Git revision silently becomes null.

**Improvement:** Exclude the manifest itself, define the exact shipped-file set, require or explicitly explain version provenance, and verify every listed hash/size plus missing/unlisted files against the finished archive.

**Closure check:** Regeneration without payload changes is stable, all recorded hashes match, and one changed or omitted payload makes verification fail.

### LH5-22 - The package's dataset-readiness gate is stale and incomplete

**Priority:** P1  
**Affected:** LH5-F.  
**Evidence:** Observed against the prior reproduced audit.

[Package verification](../../LessonPlans/Module%205/LabHandouts/LH5-F_Curriculum_Package_and_Instructor_Guide.tex#L44) requires a "thirteen-check" LH4-A audit, but [LH4-A](../../LessonPlans/Module%204/LabHandouts/LH4-A_Dataset_Loading_and_Validation.tex#L9) defines nine.

The [Module 4 audit](LH4.md) already reproduced that the current saved dataset fails run-overlap check 9 and that the old validation manifest describes a different split. Presence of both regime labels and readable model files does not resolve that failure.

The package checklist also needs a consistent account of C3 removed, C4 deferred, modulation skipped, supported classes, and known historical limitations.

**Improvement:** Tie readiness to the exact shipped data/artifact hashes and a current pass, explicit waiver, or failed status. Provide a non-mutating replay smoke test; do not require blanket execution of scripts that train or overwrite evidence merely to check packaging.

**Closure check:** The release identifies precisely what passed and what remains limited, without promoting stale validation to current certification.

### LH5-23 - Report instructions and cross-handout deliverables mix incompatible scopes

**Priority:** P2  
**Affected:** LH5-A, LH5-B, LH5-F, LH5-G, LH5-H.  
**Evidence:** Observed.

Examples of drift include:

- LH5-A asks for a four-task figure while its procedure correctly specifies three.
- [LH5-G's structure](../../LessonPlans/Module%205/LabHandouts/LH5-G_Final_Report_Writing.tex#L19) describes a four-task contribution/results, while the writing steps specify three; it adds a mandatory prior-work section absent from the lesson-plan outline.
- LH5-G asks learners to reuse the unimplemented "final validated" feature-export diagram and describes clean C1-C4 comparisons despite C3/C4 not being collected.
- LH5-F's sample README supplies a completed status and a specific "verified environment"; these need to be populated from the actual release test, not copied as certification.
- LH5-H still asks for a four-task host terminal/backup video in otherwise three-task instructions.

**Improvement:** Maintain one baseline statement and deliverable map: four model families, three deployed tasks, actual campaigns/classes, current limitations, and explicit future extensions. Generate final claims from the measured experiment and release inventory.

**Closure check:** The abstract, results tables, package README, slides, and demo all describe the same implemented system and evidence status.

### LH5-24 - The scripted model-selection answer does not match the saved selection

**Priority:** P2  
**Affected:** LH5-H.  
**Evidence:** Observed against archived metrics and selection code.

[The Q&A answer](../../LessonPlans/Module%205/LabHandouts/LH5-H_Presentation_and_Live_Demo.tex#L122) says SVM has the lowest median latency, approximately 0.35 ms, and RF was disqualified at approximately 186 ms.

The [deployment manifest](../../Code/AIML/deployment_manifest.json#L13) instead records homogeneous-suite medians of approximately **0.541 ms SVM**, **0.438 ms MLP**, and **224.321 ms RF**. [Selection](../../Code/AIML/select_model.py#L143) applies weighted scores; an over-budget model is penalized/flagged, not excluded by a hard eligibility gate.

The chosen model mix is correct, but the scripted explanation is not. These homogeneous-suite measurements also are not a direct benchmark of the final mixed suite's complete live path.

**Improvement:** Cite the exact manifest and score components. Separate observed accuracy, correlation-sensitive evaluation limitations, timing envelopes, and hypothetical architectural explanations.

**Closure check:** A presenter can reproduce the numbers and winner rationale from the released artifacts without relying on stale example values.

### LH5-25 - The demo asserts regulatory compliance without supporting verification

**Priority:** P2  
**Affected:** LH5-H.  
**Evidence:** Observed; compliance itself not assessed.

[The prepared answer](../../LessonPlans/Module%205/LabHandouts/LH5-H_Presentation_and_Live_Demo.tex#L122) gives an unconditional "Yes" to FCC compliance based on directed messaging, power, frequency, and operator gating.

Those facts alone do not establish compliance of the actual hardware, antenna, radio configuration, and operating conditions. The delivered Threat even requests a different power setting from the scripted +14 dBm description, with the power-encoding issue noted above.

**Improvement:** Replace the blanket assurance with a bounded statement supported by verified module/certification conditions, applicable operating requirements, and institutional review as appropriate. Keep classroom operation within the verified configuration.

**Closure check:** The answer cites an actual compliance basis and its conditions. This audit makes no claim that the setup is compliant or noncompliant.

### LH5-26 - Several required tables are visibly lost outside the page

**Priority:** P2  
**Affected:** LH5-A, LH5-C, LH5-E, LH5-F.  
**Evidence:** Reproduced build; selected pages visually confirmed.

| Handout/table | Reported float excess height | Other evidence |
|---|---:|---|
| LH5-A S1 matrix | 361.8 pt | Largest hbox overflow 191.6 pt; page 6 clips right columns and lower rows |
| LH5-C uncertainty table | 338.7 pt | Largest hbox overflow 104.8 pt |
| LH5-E starter catalog | 1,339.7 pt | Page 7 shows only the upper entries; causes occupy a tiny column and continue off-page |
| LH5-F package checklist | 117.9 pt | Largest hbox overflow 84.4 pt |

These are not merely harmless log warnings: the two inspected handout pages lose required information. The reported LH5-C/LH5-F issues were identified from compiler diagnostics, not full visual inspection.

**Improvement:** Use wrapping columns with realistic width allocation and multipage tables; separate long explanatory text from the comparison grid. Check renderings, not just exit codes.

**Closure check:** All configurations, uncertainty requirements, catalog entries, and package items are readable and present in the final PDFs.

## 5. Suggested handoff contracts

These are proposed improvements, not files or features implemented by this audit:

| Artifact | Minimum useful contract |
|---|---|
| Run manifest | Configuration ID, status, acquisition interval, roles/schedules, radio settings, firmware/bitstream/model hashes, instrument setup |
| Frame log | Observed source/type/sequence/epoch, timestamps with clock identity, physical features, independent truth, predictions, prediction completion |
| Stage counters | Defined TX/RX/accepted/rejected/drop totals, reset epochs, occupancy peak, instrumentation identity |
| Latency record | Matched event IDs, actual start/end definitions, raw samples, failed transactions, uncertainty, warm-up policy |
| Specification | Measured value or bound, operating point, sample count, uncertainty, source artifact, pass/fail/deferred status |
| Failure record | Unique ID, symptom, evidence link, hypothesis/confirmed cause, chain depth, remediation and verification |
| Release manifest | Exact shipped-file inventory, hashes/sizes, version provenance, dependency versions, verification result |

## 6. Recommended remediation order

1. **Before any stress run:** fix supported-class and capture assumptions, establish radio/scheduling capabilities, and correct the S1 runner.
2. **Before reporting metrics:** provide truth-bearing logs and real counters; repair PER, S4 arithmetic, timing topology, GPIO endpoints, and S5 targeting/recovery definitions.
3. **Before deriving specifications:** reconcile conditions and statistical claims; keep empirical observations separate from hypothesized causes and theoretical ceilings.
4. **Before packaging/presentation:** preserve working paths, fix repeatable manifest generation and current validation gates, update factual claims, and repair clipped tables.

## 7. Final validation status

- **9/9 document builds passed.**
- The listed wrapper, analysis, validator, and manifest defects were reproduced offline.
- Hardware S1-S5 results, B1-B6 timing, operating-envelope limits, regulatory compliance, and a clean-machine release test remain **unverified by this audit**.
- No source fixes, training, model regeneration, or hardware operations were performed. Only this report and its lesson-plan companion were added; earlier audit results and project evidence were preserved.
