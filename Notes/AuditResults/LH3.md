# Module 3 Lab Handouts - Consistency and Quality Audit

**Date:** 2026-12-17  
**Baseline:** Repository commit `a880969`, with the existing working-tree documents.  
**Scope:** LH3-A through LH3-H and their shared preamble.  
**Companion report:** [Module 3 lesson-plan results](LP3.md)

## 1. Overall assessment

The handouts have a useful structure: establish a baseline, instrument the pipeline, characterize it, collect controlled data, and prepare a documented handoff. Several revisions have correctly narrowed the implementation to raw UART passthrough, SF7-SF10, and DATA/ACK observations.

The main remaining risks are that **the prescribed observations are not always possible**, **measurements can be misinterpreted**, and **the saved dataset cannot be recreated from the current raw files**.

Highest-priority work:

1. Reconcile the ILA probe map, widths, and capture strategy.
2. Correct PER/latency definitions and the instrumentation needed to measure them.
3. Make the collection listing, actual utility, and later instructions agree.
4. Preserve unique immutable runs and reconcile raw/merged/validated dataset versions.
5. Resolve grouped splitting versus class coverage before claiming a Module 4-ready dataset.

### Method and limits

- Read all eight complete handout sources and listings, the preamble, and the Module 3 lesson plan.
- Cross-checked selected RTL, ILA configuration, constraints, firmware, collector/merger/EDA tools, raw and merged CSVs, and existing validation evidence.
- Built all nine Module 3 documents in isolated output; no package installation was enabled.
- Executed focused Python checks using selected **Python 3.13.1** and existing **pandas 2.2.3**. No dependencies were installed.
- Inspected two warning-selected rendered pages, not every page.
- Did not access serial ports, transmit RF, reflash hardware, run new HDL simulations or Vivado implementation, or retrain models.
- Existing sources, captures, CSVs, manifests, and PDFs were preserved. Only the two new audit reports were created in the repository.

**Priorities:** P1 = affects execution or validity of required evidence; P2 = substantive consistency/clarity/presentation issue; P3 = optional polish. "Observed" denotes source/artifact evidence; "reproduced" identifies an executed offline check.

## 2. Coverage and build results

The build used `latexmk -pdf -cd -interaction=nonstopmode -halt-on-error -file-line-error`, isolated output, and the engine command `pdflatex -disable-installer %O %S`. Environment: **MiKTeX-pdfTeX 4.19 / MiKTeX 24.4**.

| Handout | Source reviewed | Fresh PDF | Pages | Overfull boxes | Main review focus |
|---|---|---|---:|---:|---|
| [LH3-A](../../LessonPlans/Module%203/LabHandouts/LH3-A_Pre_Integration_Verification.tex) | Complete | Passed | 7 | 2 | Baseline prerequisites and observable evidence |
| [LH3-B](../../LessonPlans/Module%203/LabHandouts/LH3-B_FPGA_Deployment_and_ILA.tex) | Complete | Passed | 9 | 0 | ILA identity, widths, capture window |
| [LH3-C](../../LessonPlans/Module%203/LabHandouts/LH3-C_First_Live_Frame.tex) | Complete | Passed | 8 | 3 | Packet matching, CRC diagnosis, deployment sequence |
| [LH3-D](../../LessonPlans/Module%203/LabHandouts/LH3-D_PER_and_Latency.tex) | Complete | Passed | 7 | 1 | Loss denominators, timestamps, latency reference |
| [LH3-E](../../LessonPlans/Module%203/LabHandouts/LH3-E_Throughput_and_Stress_Test.tex) | Complete | Passed | 6 | 1 | Overflow alarm, offered load, production comparison |
| [LH3-F](../../LessonPlans/Module%203/LabHandouts/LH3-F_Collection_Script_and_C1_C2.tex) | Complete | Passed | 12 | 5 | Collector behavior, protocol fields, sweep settings |
| [LH3-G](../../LessonPlans/Module%203/LabHandouts/LH3-G_Campaigns_C3_C4_C5.tex) | Complete | Passed | 5 | 1 | Campaign scope, timing mode, class interpretation |
| [LH3-H](../../LessonPlans/Module%203/LabHandouts/LH3-H_Dataset_Merging_EDA_Handoff.tex) | Complete | Passed | 12 | 2 | Reproducibility, splitting, EDA/data contract |

The lesson plan also passed, producing 34 pages. **9/9 documents built**, with no final undefined-reference summaries. This does not validate hard-coded references, executable listings, scientific interpretations, or rendered layout.

## 3. Reproduced dataset and measurement evidence

### 3.1 Saved merged artifact

The existing [merged dataset](../../Code/Tools/CampaignCollect/merged_dataset.csv) contains:

| Property | Result |
|---|---|
| Rows / columns | **2,197 / 23** |
| Campaigns | C1: 800; C2: 800; C5: 597 |
| Regimes | clean: 1,600; contended: 597 |
| Train / validation / test | **1,538 / 330 / 329** |
| SF classes | SF7: 1,597; SF8/SF9/SF10: 200 each |
| Modulation classes | LoRa only |
| Emitter/type pairs | Beacon 1 / DATA: 2,047; Beacon 2 / ACK: 150 |
| PAUSE / C4 observations | None |
| Distance labels | All 3.0 m |
| `payload_len` values | All 14 |
| Unique run IDs | 10; **all 10 span partitions** |
| Missing values in the four primary label columns | None found |

SHA-256: `2bbc9a84dd095f902ecf2790eaf07339c836f1046c8d2631f00fd3d1301a1b06`

### 3.2 Current raw inputs versus saved outputs

| Calculation | Result |
|---|---|
| Non-dry-run input files / rows | 10 / 2,200 |
| Duplicate rows by the merge key | 7: four in C1 +14 dBm, three in C5a |
| Current deduplicated row count | **2,193** |
| Exact handout grouped split | **1,696 / 200 / 297** train/validation/test |
| Exact maintained split functions, including fallback | **1,535 / 329 / 329** |
| Saved merged row count and split | **2,197**, with **1,538 / 330 / 329** |
| Archived validation-manifest split | **1,700 / 200 / 297** |

These calculations ran in memory; the merge/validation programs' output-writing entry points were not executed.

A concrete lineage conflict:

| Same run ID: `C1_pwr14_2026-05-03T12:00:00Z` | Current raw file | Saved merged rows |
|---|---|---|
| Observation date | May 4 | May 3 |
| Rows | 200 | 200 |
| First / last sequence | 460 / 170 | 373 / 572 |
| Mean RSSI | **-45.185 dBm** | **-71.235 dBm** |

Current [raw +14 dBm file](../../Code/Tools/CampaignCollect/logs/campaign_c1_txpwr_14/results_campaign_c1_txpwr_14.csv) SHA-256: `c41621d428719b15a8dec1b717c54a42609ed37364b953d0bcdc053c83678cbf`

### 3.3 Positive aspects to retain

- LH3-F accurately identifies the 43-byte passthrough path and quarter-dB SNR conversion.
- LH3-G explicitly removes C3 and requires matching SF on transmitter and receiver before collection.
- The maintained merger emits a prominent warning when it falls back to row-level splitting.
- The existing downstream integrity check correctly rejects run overlap; do not remove that check merely to obtain a green result.
- Historical anomalies and deferred work are retained in [TestLog.md](../../TestLog.md).
- The Module 3 figure macro includes existing images when available; it does not unconditionally suppress them.

## 4. Prioritized findings

### LH3-01 - The ILA table, IP settings, and port map disagree

**Priority:** P1  
**Evidence:** Observed against source and saved IP configuration.

[LH3-B's probe table](../../LessonPlans/Module%203/LabHandouts/LH3-B_FPGA_Deployment_and_ILA.tex#L50) assigns frame-valid to probe 4 and says [probes 9-11 are zero](../../LessonPlans/Module%203/LabHandouts/LH3-B_FPGA_Deployment_and_ILA.tex#L74). The actual listing maps frame-valid to probe 6 and zeros probes **4, 5, and 11**.

The [IP creation instructions](../../LessonPlans/Module%203/LabHandouts/LH3-B_FPGA_Deployment_and_ILA.tex#L87) set PROBE0-3 to one bit, but [the declaration](../../LessonPlans/Module%203/LabHandouts/LH3-B_FPGA_Deployment_and_ILA.tex#L98) and received-byte signal require **probe 1 to be eight bits**. The [saved IP](../../Code/ingest_top/ingest_top.srcs/sources_1/ip/ila_0/ila_0.xci#L2055) uses eight bits.

Correct current map:

```text
0 raw RX (1)          1 decoded byte (8)    2 byte strobe (1)
3 FIFO full (1)       4 constant zero (3)   5 constant zero (6)
6 frame valid (1)     7 frame reject (1)    8 beacon ID (8)
9 packet type (2)    10 RSSI (8)           11 constant zero (6)
```

**Impact:** Following the IP wizard instructions does not reproduce the declared interface, and using the table misidentifies observations. Required parser-state/FIFO-occupancy captures cannot be obtained from constant-zero channels.

**Improvement:** Maintain one probe manifest shared by the wizard settings, declaration, port map, waveform labels, and assessment. Either expose the required internal signals or explicitly defer those observations.

**Closure check:** The generated IP widths match the mapped signals, and every claimed probe carries the named information rather than a placeholder.

### LH3-02 - The prescribed ILA buffer cannot capture the requested UART frame

**Priority:** P1  
**Evidence:** Reproduced arithmetic; saved capture configuration inspected.

[LH3-B](../../LessonPlans/Module%203/LabHandouts/LH3-B_FPGA_Deployment_and_ILA.tex#L86) uses 1,024 samples at 100 MHz. [LH3-C](../../LessonPlans/Module%203/LabHandouts/LH3-C_First_Live_Frame.tex#L66) requests 50 consecutive decoded bytes and [45 pre-trigger samples for a whole frame](../../LessonPlans/Module%203/LabHandouts/LH3-C_First_Live_Frame.tex#L76).

| Quantity | Time / samples |
|---|---:|
| 1,024 samples at 100 MHz | **10.24 us** |
| 45 samples at 100 MHz | **0.45 us** |
| One byte at 115200, 8N1 | **86.806 us** |
| 43-byte frame | **3.733 ms** |
| Continuous 100 MHz samples covering that frame | At least **373,264** |

[The saved IP](../../Code/ingest_top/ingest_top.srcs/sources_1/ip/ila_0/ila_0.xci#L2063) has storage qualification disabled.

**Improvement:** Provide separate raw-bit and byte/event-qualified capture modes, with explicit trigger/qualification conditions and units. Triggering on any byte strobe also does not guarantee that the first byte is the delimiter.

**Closure check:** A captured buffer contains all required frame bytes and the relevant valid/reject event, not a short window around one byte.

### LH3-03 - The first-frame procedure power-cycles away its debug configuration without reloading it

**Priority:** P1  
**Evidence:** Observed procedure gap; no hardware test.

[LH3-B programs the debug bitstream](../../LessonPlans/Module%203/LabHandouts/LH3-B_FPGA_Deployment_and_ILA.tex#L152). [LH3-C then requires all boards powered off](../../LessonPlans/Module%203/LabHandouts/LH3-C_First_Live_Frame.tex#L26), powers the Nexys back on, and immediately expects the ILA/pipeline to be active.

The documented JTAG-programmed SRAM configuration is volatile unless an explicit configuration-memory boot workflow has been established. None is specified here.

Related edit/retest instructions in D/E say re-synthesize and reprogram without consistently naming implementation and new bitstream generation.

**Improvement:** After the safe wiring power cycle, reload the identified debug bitstream and matching probes file before starting traffic. Use one explicit rebuild/program sequence for all instrumentation changes.

**Closure check:** Every observation records the actual programmed image and matching probe definition; a previous image cannot masquerade as validation of new RTL.

### LH3-04 - The field comparison allows discrepancies that should be exact

**Priority:** P2  
**Evidence:** Observed.

[LH3-C Step 6](../../LessonPlans/Module%203/LabHandouts/LH3-C_First_Live_Frame.tex#L109) pairs an ILA capture with the terminal's "last reception line." The probe set lacks a sequence/timestamp identifier for reliably matching that packet.

[Step 7](../../LessonPlans/Module%203/LabHandouts/LH3-C_First_Live_Frame.tex#L139) accepts +/-3 dB RSSI differences, describing the field as unsigned rounding; Step 6 uses +/-2 dB. The compared values originate from the same signed metadata byte, not two independent RF measurements.

**Improvement:** Match observations using explicit packet identity, then require exact ID/type/raw RSSI agreement. Treat display radix, scaling, and packet mismatch separately from physical measurement tolerance.

**Closure check:** The comparison can identify the same ten packets at both observation points and fails on an incorrect decoded field rather than hiding it inside a tolerance.

### LH3-05 - The CRC debugging decision tree attributes faults from insufficient evidence

**Priority:** P1  
**Evidence:** Observed; a constructed counterexample was checked offline.

[LH3-C](../../LessonPlans/Module%203/LabHandouts/LH3-C_First_Live_Frame.tex#L95) says that matching manually calculated CRC-8 plus FPGA rejection proves a VHDL CRC bug. The parser also checks the embedded CRC-16. An outer-valid, inner-invalid frame should be rejected.

Conversely, a bad CRC-8 at the captured interface does not uniquely prove that firmware calculated the wrong polynomial; byte corruption, misalignment, or an incomplete capture are alternatives.

The audit constructed a frame with a changed inner CRC and a recomputed valid outer CRC. The collector's outer check passed, while the dual-CRC reference rejected it.

**Improvement:** Verify complete framing, both CRCs, byte order, and the capture itself before assigning a fault to firmware or RTL. Use this constructed case as a small diagnostic exercise.

**Closure check:** The decision tree recognizes a legitimate inner-CRC rejection and does not label every bad transport frame a firmware-construction failure.

### LH3-06 - PER mixes unmatched count windows and unsupported loss attribution

**Priority:** P1  
**Evidence:** Observed; illustrative arithmetic reproduced.

[LH3-D](../../LessonPlans/Module%203/LabHandouts/LH3-D_PER_and_Latency.tex#L40) takes a start/end difference for transmitted sequence numbers but uses only the FPGA's final accumulated feature count, without taking its start count or specifying a synchronized reset.

A zero-loss interval with 40 pre-existing features and 150 new transmissions would therefore report:

```text
1 - (40 + 150) / 150 = -26.67% PER
```

[The decomposition](../../LessonPlans/Module%203/LabHandouts/LH3-D_PER_and_Latency.tex#L46) then treats a FIFO-full yes/no observation as a packet-loss quantity and calls a combined parser rejection counter CRC loss. The Threat's [printed reception row](../../Code/Nucleo_RFM95_Threat/Core/Src/main.c#L237) occurs after queue draining/DMA-start handling, so missing printed rows are not uniquely RF loss.

[LH3-E](../../LessonPlans/Module%203/LabHandouts/LH3-E_Throughput_and_Stress_Test.tex#L70) additionally expects high PER because a paused target did not transmit. Suppressed opportunities are not lost transmitted packets and do not enter a transmitted-packet denominator.

**Improvement:** Use matched start/end deltas or a defined reset window, explicit transmitter counts, packet identities, and disjoint loss categories. Record intentionally suppressed transmissions separately. Report unmeasured stages as unmeasured.

**Closure check:** A zero-loss run gives 0%, prior runtime cannot change the answer, and stage totals reconcile without counting a full flag as an unknown number of lost packets.

### LH3-07 - The alternative latency method subtracts unrelated clocks and uses the wrong field offset

**Priority:** P1  
**Evidence:** Observed.

[LH3-D's timestamp alternative](../../LessonPlans/Module%203/LabHandouts/LH3-D_PER_and_Latency.tex#L137) subtracts sender and interceptor ticks as if they share an epoch. Independent board resets and clock drift contribute unknown offsets; 1 ms tick resolution does not make the subtraction an absolute latency measurement.

It also locates the sender timestamp at embedded radio bytes 12-15. The [packet builder](../../Code/Nucleo_RFM95_TargetA/Core/Src/lh1f_packet.c#L38) and [collector](../../Code/Tools/CampaignCollect/collect.py#L62) use **radio bytes 9-12**, or **forwarding-frame bytes 19-22**.

The GPIO method ends at `frame_valid`, while the stated latency ends at feature-row availability.

**Improvement:** Use a common measurement instrument or a documented clock-calibration method. Fix the offset and distinguish parser acceptance from feature-memory commit. State measurement bandwidth/trigger requirements for the short FPGA output pulse.

**Closure check:** The decoded timestamps are correct and the method's clock/endpoint uncertainties are included rather than being reported as RF latency.

### LH3-08 - The SF10 latency setup and theoretical acceptance values do not match the reference configuration

**Priority:** P1  
**Evidence:** Observed configuration conflicts; airtime estimates calculated offline.

[LH3-D Step 5](../../LessonPlans/Module%203/LabHandouts/LH3-D_PER_and_Latency.tex#L131) changes only Target A using `g_SPREADING_FACTOR`. The delivered firmware uses `LORA_SF`, and the Threat must match the transmitter's SF, as [LH3-F correctly explains](../../LessonPlans/Module%203/LabHandouts/LH3-F_Collection_Script_and_C1_C2.tex#L363).

[The GPIO routing example](../../LessonPlans/Module%203/LabHandouts/LH3-D_PER_and_Latency.tex#L113) also pairs `JA[2]` with E17. [The master XDC](../../Code/NeededFiles/Nexys-A7-100T-Master.xdc#L88) maps `JA[2]` to D18 and E17 to `JA[8]`.

For the [documented PHY](../../LessonPlans/Module%201/LabHandouts/LH1-D_Two_Node_Packet_Test.tex#L54), using 32 payload bytes, 125 kHz bandwidth, CR4/5, explicit header, payload CRC, and eight preamble symbols:

| SF | Estimated RF airtime | Plus 43-byte UART time, before firmware/FPGA overhead |
|---|---:|---:|
| 7 | **71.936 ms** | **75.669 ms** |
| 8 | 133.632 ms | 137.365 ms |
| 9 | 246.784 ms | 250.517 ms |
| 10 | **452.608 ms** | **456.341 ms** |

These use `T_symbol = 2^SF / bandwidth` and the explicit-header LoRa payload-symbol equation with low-data-rate optimization off for SF7-SF10. They are estimates, not measurements. They do not support the handout's **55 ms / 375 ms, +/-15%** acceptance bands.

**Improvement:** Provide a complete transmitter/receiver configuration change and a verified pin mapping. Recalculate the budget from actual packet/PHY parameters and then compare measured distributions to it.

**Closure check:** Both radios communicate at the selected SF, the probe is on the intended pin, and a correct implementation is not failed by an inconsistent theoretical threshold.

### LH3-09 - The overflow alarm conflicts with the existing LED driver and does not measure overflow

**Priority:** P1  
**Evidence:** Observed RTL integration.

[LH3-E adds a driver for LED 7](../../LessonPlans/Module%203/LabHandouts/LH3-E_Throughput_and_Stress_Test.tex#L43), but [the current top level](../../Code/ingest_top/ingest_top.srcs/sources_1/new/ingest_top.vhd#L129) already drives LEDs 7:6 to zero. The instructions do not remove/split the existing assignment or declare the new signal.

The latch sets on `fifo_full`, which means capacity reached, not necessarily that an arriving byte was dropped. A drop requires a rejected write attempt. Neither the latch nor a full flag measures peak occupancy.

[LH3-G](../../LessonPlans/Module%203/LabHandouts/LH3-G_Campaigns_C3_C4_C5.tex#L97) then watches LED 15 for overflow, although that LED belongs to the feature-byte display.

**Improvement:** Supply one complete signal/LED-map change with a single driver. Distinguish "was full," rejected-write count, and maximum occupancy; add only the instrumentation needed for the stated metric.

**Closure check:** A full-without-write case and an actual rejected write are distinguishable, and the documented LED is the one driven by the alarm.

### LH3-10 - The stress test does not establish the claimed throughput ceiling or FIFO headroom

**Priority:** P2  
**Evidence:** Observed procedure/implementation comparison.

[LH3-E](../../LessonPlans/Module%203/LabHandouts/LH3-E_Throughput_and_Stress_Test.tex#L10) claims to determine the ceiling, but the offered traffic is approximately 0.5-2 fps against a 267.9 fps theoretical UART capacity. Holding PAUSE can reduce received traffic; the Threat's own transmissions are not forwarded into this FIFO.

[The explanatory box](../../LessonPlans/Module%203/LabHandouts/LH3-E_Throughput_and_Stress_Test.tex#L96) says the parser processes one byte per clock and refers to a "half-duplex-leaked PAUSE." The [parser](../../Code/ingest_top/ingest_top.srcs/sources_1/new/pkt_parser.vhd) uses request/wait/capture states, and the radio cannot receive its own simultaneous transmission through this path.

**Improvement:** Call the exercise baseline-load characterization unless a controlled offered-load sweep is supplied. Record actual input rate and distinguish a lower bound on sustained capacity from a measured ceiling. Do not prescribe increasing FIFO depth or input-link speed without identifying the bottleneck.

**Closure check:** Every capacity/headroom claim names the offered load, occupancy observation, and failure threshold or explicitly states that the ceiling was not reached.

### LH3-11 - The supplied collector listing does not implement the workflow later steps require

**Priority:** P1  
**Evidence:** Observed.

[LH3-F's listing](../../LessonPlans/Module%203/LabHandouts/LH3-F_Collection_Script_and_C1_C2.tex#L184) appends to a user-chosen file in the working directory. [The dry-run instructions](../../LessonPlans/Module%203/LabHandouts/LH3-F_Collection_Script_and_C1_C2.tex#L306) instead expect an automatically created nested log directory, an additional start prompt, and overwrite behavior.

[The maintained utility](../../Code/Tools/CampaignCollect/collect.py#L258) implements that later workflow. A learner who copies the listing does not produce the directory structure consumed by the C1/C2 checks or LH3-H's discovery.

C4 has another handoff gap: [LH3-G](../../LessonPlans/Module%203/LabHandouts/LH3-G_Campaigns_C3_C4_C5.tex#L46) requests an appropriate config with `distance_m`, but the collector reads `fixed_distance_m`, and no C4 configs are provided in the inspected configuration folder.

**Improvement:** Make one maintained implementation authoritative, and label abbreviated listings as non-executable sketches if that is their purpose. Supply or explicitly instruct creation of valid C4 configs and all required output locations.

**Closure check:** Starting with the described files, a dry run lands where the next step expects, and every advertised campaign is discoverable with the correct schema.

### LH3-12 - Run identity and retention do not match the stated provenance guarantee

**Priority:** P1  
**Evidence:** Observed; same-ID/different-execution data reproduced.

[LH3-F defines `run_id` as one collection invocation](../../LessonPlans/Module%203/LabHandouts/LH3-F_Collection_Script_and_C1_C2.tex#L82). In the actual collector, it is copied unchanged from JSON, while output is overwritten at a fixed config-specific filename.

The raw and merged +14 dBm observations in Section 3 share one run ID but come from different dates and have substantially different RSSI distributions.

**Improvement:** Separate campaign configuration from execution identity. Preserve each run and its configuration/build metadata under an immutable identifier; make any overwrite an explicit action rather than the normal collection path. Document resets/restarts within a run.

**Closure check:** Repeating a configuration creates a distinct execution and cannot silently replace evidence used by an earlier merged dataset.

### LH3-13 - The raw, merged, and validated handoff artifacts do not share a reproducible lineage

**Priority:** P1  
**Evidence:** Reproduced.

The current input set deduplicates to **2,193 rows**, while [the saved merge](../../Code/Tools/CampaignCollect/merged_dataset.csv) has **2,197**. The exact current split functions then produce **1,535 / 329 / 329**, not the saved **1,538 / 330 / 329**.

[The validation manifest](../../Code/AIML/validation_manifest.json) describes another split population, **1,700 / 200 / 297**. Its nine-check PASS is not evidence that the current stored split satisfies the current validator.

**Improvement:** Record input/output hashes and producer/configuration versions. Recover or identify the source set for the historical artifact; do not regenerate over it without preserving its identity. Validate the exact output revision that will be consumed downstream.

**Closure check:** The named source set reproduces the named merge, and its validation result is attached to that exact hash.

### LH3-14 - The split and class-support guarantees cannot both hold for the collected runs

**Priority:** P1  
**Evidence:** Reproduced with exact repository/handout functions.

[LH3-H](../../LessonPlans/Module%203/LabHandouts/LH3-H_Dataset_Merging_EDA_Handoff.tex#L147) forbids run overlap and [requires representative 70/15/15 partitions](../../LessonPlans/Module%203/LabHandouts/LH3-H_Dataset_Merging_EDA_Handoff.tex#L327).

On the current raw inputs, its exact split function leaves validation and test with only SF7 / Beacon 1 / DATA. The maintained merger's documented fallback restores class presence by breaking run independence.

Executing [the existing `check_9_split_integrity`](../../Code/AIML/load_and_validate.py#L160) against the stored merge produced **FAIL**, identifying all ten run IDs.

The [red-bar rule](../../LessonPlans/Module%203/LabHandouts/LH3-H_Dataset_Merging_EDA_Handoff.tex#L255) is also insufficient for its claimed 30-test-samples target: 15% of 150 is 22.5; 200 rows are the simple row-level minimum even before group constraints.

**Improvement:** Check class-by-run feasibility before collection, plan independent repetitions, and choose one explicit policy. Preserve the historical row-level results as qualified exploratory evidence rather than weakening the integrity test.

**Closure check:** Group independence and class-support requirements are both checked, or a clearly disclosed limitation prevents an independent-evaluation claim.

### LH3-15 - The dataset schema misidentifies a wire field and overstates independent label sources

**Priority:** P1  
**Evidence:** Observed and reproduced.

[LH3-F](../../LessonPlans/Module%203/LabHandouts/LH3-F_Collection_Script_and_C1_C2.tex#L51) calls frame byte 15 `payload_len`; that is radio byte 5, defined/written as TX power by [the packet builder](../../Code/Nucleo_RFM95_TargetA/Core/Src/lh1f_packet.c#L33). All saved `payload_len` values are 14, not a measured radio-payload length.

[The label-integrity warning](../../LessonPlans/Module%203/LabHandouts/LH3-F_Collection_Script_and_C1_C2.tex#L298) starts by saying all labels originate from configuration, but the listing and actual utility derive both emitter and packet-type labels from received fields.

**Improvement:** Correct the field contract and classify each label as controlled, self-reported, or independently verified. Preserve requested TX power explicitly, including the distinction between a requested setting and a physically validated output. Coordinate schema changes with archived-data interpretation.

**Closure check:** A golden packet's decoded names/units match the firmware definition, and no label is described as independently controlled when it is copied from the observation.

### LH3-16 - Host collection does not inherit the FPGA's double-CRC validation

**Priority:** P1  
**Evidence:** Observed path; constructed frame checked offline.

The host consumes raw passthrough data, and [the collector](../../Code/Tools/CampaignCollect/collect.py#L158) checks only the outer CRC-8. The internal FPGA parser's acceptance does not gate those bytes.

For a frame whose embedded CRC-16 was changed and outer CRC-8 recomputed, the outer collector check passed and its parser returned fields, while the dual-CRC reference accepted zero frames.

**Improvement:** State the host dataset's validation boundary explicitly. If double-CRC-clean data are required, enforce or record that property on the host path rather than inferring it from FPGA activity. Preserve rejection/error counts alongside collected rows.

**Closure check:** The constructed inner-CRC failure has an explicit documented disposition, and a host CSV is not described as proof that the FPGA accepted every row.

### LH3-17 - The sweep refactor does not produce all the settings and metadata it claims

**Priority:** P1  
**Evidence:** Observed; register expression evaluated.

[LH3-F's power macro](../../LessonPlans/Module%203/LabHandouts/LH3-F_Collection_Script_and_C1_C2.tex#L108) evaluates as follows:

| Requested dBm | `REG_PA_CONFIG_VAL` |
|---:|---|
| 2 | `0x80` |
| 8 | `0x86` |
| 14 | `0x8C` |
| 20 | **`0x82`**, the same result as a requested value of 4 |

The four-bit mask wraps the requested 20 dBm setting. The procedure's startup print echoes the request; it does not verify emitted power. The historical [monotonicity failure](../../TestLog.md#L494) remains relevant, but its register/root-cause narrative should be checked against this actual expression rather than repeated uncritically.

The SF handoff is also incomplete: [LH3-G](../../LessonPlans/Module%203/LabHandouts/LH3-G_Campaigns_C3_C4_C5.tex#L23) tells learners to restore an LH3-F `g_lora_sf` packet-builder fix that LH3-F never actually supplies. The repository has that [packet-builder change](../../Code/Nucleo_RFM95_TargetA/Core/Src/lh1f_packet.c#L35). LH3-F's initial refactor updates A/B, then later assumes the Threat has matching configurable definitions too.

**Improvement:** Provide the complete validated sweep configuration and packet-metadata changes for each affected role. Distinguish intended setting, register readback, transmitted metadata, and measured RF behavior. Retain historical failed runs with their original configuration.

**Closure check:** All declared sweep values map to validated settings, all nodes use compatible SF, and packet self-reports agree with the actual configuration.

### LH3-18 - C5b's "five-minute timed run" stops at the packet cap first

**Priority:** P1  
**Evidence:** Exact termination helper executed; recorded observation span checked.

[LH3-G](../../LessonPlans/Module%203/LabHandouts/LH3-G_Campaigns_C3_C4_C5.tex#L84) says timed mode continues for the configured duration regardless of packet count. [The C5b config](../../Code/Tools/CampaignCollect/campaigns/campaign_c5b.json) sets both 300 seconds and 300 packets.

[The actual termination helper](../../Code/Tools/CampaignCollect/collect.py#L120) stops on either threshold. With `received=300` and only 150 seconds elapsed, the exact helper returned `True`.

The 300 recorded C5b rows span **149.901 seconds from first to last host timestamp**, consistent with a two-fps packet-cap stop. That span is an observation interval, not a measurement of all process startup/wait time.

**Improvement:** Define whether the run is duration-only, count-only, or first-limit-wins, and make code/configuration/procedure agree. Record start/end times and the actual termination reason.

**Closure check:** The claimed five-minute run cannot terminate solely because the 300th packet arrived halfway through.

### LH3-19 - The C2 timing-trend acceptance is contradicted by the retained data

**Priority:** P2  
**Evidence:** Reproduced summaries, excluding nonpositive join intervals.

[LH3-F](../../LessonPlans/Module%203/LabHandouts/LH3-F_Collection_Script_and_C1_C2.tex#L401) says means and IQR increase with SF, and [the checklist](../../LessonPlans/Module%203/LabHandouts/LH3-F_Collection_Script_and_C1_C2.tex#L413) still broadly requires increasing inter-arrival time.

| SF | Median IA (ms) | Mean IA (ms) | IQR (ms; inclusive quantiles) |
|---|---:|---:|---:|
| 7 | 1,001 | 993.808 | 1 |
| 8 | 1,001 | 1,006.221 | 0 |
| 9 | 1,001 | 1,066.608 | 1 |
| 10 | 1,001 | 1,031.508 | 1 |

The proposed monotonic trend is not present. The same section's 7-28 ms airtime estimate also does not match the configured 32-byte PHY estimates in LH3-08.

**Improvement:** Ask learners to test the hypothesis and explain scheduler-limited cadence, outliers, and uncertainty. Do not require a particular trend as evidence that collection worked. Separate global stream intervals from per-emitter intervals and ACK RTT.

**Closure check:** Acceptance rewards valid collection/analysis even when the hypothesis fails, and the plotted quantity has one definition.

### LH3-20 - Regime labels and emitter claims exceed the dataset's independent information

**Priority:** P1  
**Evidence:** Reproduced data inventory; historical interpretation reviewed.

[The merger](../../Code/Tools/CampaignCollect/merge_dataset.py#L182) labels every C5 row `contended`, including 297 C5a single-station rows. The observed emitter/type mapping is perfectly one-to-one, and the [C5 teaching note](../../LessonPlans/Module%203/LabHandouts/LH3-G_Campaigns_C3_C4_C5.tex#L103) still discusses distinguishing a Threat class absent from the data.

[LH3-H's interpretation](../../LessonPlans/Module%203/LabHandouts/LH3-H_Dataset_Merging_EDA_Handoff.tex#L270) prescribes half-duplex/ACK collisions as the cause of the shift. [TestLog](../../TestLog.md#L1114) instead identifies a geometry change as the historical explanation, despite all stored distance labels being 3.0 m.

**Improvement:** Keep acquisition conditions and interpretation separate. Match geometry and class support when isolating contention, label the single-station baseline honestly, and disclose the packet-type/emitter alias. Treat physical causation as a supported conclusion or hypothesis, not as a required caption.

**Closure check:** The regime comparison identifies confounders and unavailable classes, and role-label prediction is not presented as demonstrated hardware fingerprinting.

### LH3-21 - Missing figures and clipped path instructions limit independent use

**Priority:** P2  
**Evidence:** Reproduced asset/build checks and targeted visual inspection.

| Handout | Referenced figures | Files present |
|---|---:|---:|
| LH3-A | 1 | 0 |
| LH3-B | 3 | 0 |
| LH3-C | 3 | 0 |
| LH3-D | 1 | 0 |
| LH3-E | 1 | 0 |
| LH3-F | 1 | 0 |
| LH3-G | 1 | 0 |
| LH3-H | 0 | 0 |
| **Total** | **11** | **0** |

The [shared macro](../../LessonPlans/Module%203/LabHandouts/LabHandout_Preamble.tex#L106) supports real inclusion, so these are missing referenced assets rather than suppressed available images.

The eight handouts produced **15 overfull boxes**. On **LH3-F PDF page 9**, [the output-path paragraph](../../LessonPlans/Module%203/LabHandouts/LH3-F_Collection_Script_and_C1_C2.tex#L338) extends off the page; the build reports approximately **293.1 pt** horizontal overflow.

**Improvement:** Prioritize the wiring, ILA, and latency-capture visuals needed to execute/interpret the procedures. Use breakable path listings or a short file tree instead of long inline paths. Review the actual pages after correction.

**Closure check:** Required visuals are present or visibly deferred, and all paths needed for the next step are legible in the released PDF.

## 5. Smaller corrections and instructional improvements

| Area | Evidence / opportunity | Recommended improvement |
|---|---|---|
| LH3-A prerequisite | [It says forwarding frames were confirmed on the debug UART](../../LessonPlans/Module%203/LabHandouts/LH3-A_Pre_Integration_Verification.tex#L14) | Keep USART2 console observations separate from USART3 binary evidence |
| Optional versus mandatory | [The loopback is optional](../../LessonPlans/Module%203/LabHandouts/LH3-A_Pre_Integration_Verification.tex#L88), but the final checklist demands all nine items pass | Permit explicit N/A with rationale; do not grade an unimplemented optional path as a failure |
| Capture equipment | [LH3-A requests an adapter capture](../../LessonPlans/Module%203/LabHandouts/LH3-A_Pre_Integration_Verification.tex#L73) after earlier handouts removed that requirement | List the required adapter or provide the verified passthrough alternative and safe connection order |
| Debug prerequisites | LH3-A expects an ILA dashboard before LH3-B adds/configures it | Identify which incoming bitstream has debug support, or move the check to B |
| Sequence diagnosis | [A skipped console sequence is called a missed transmit interrupt](../../LessonPlans/Module%203/LabHandouts/LH3-A_Pre_Integration_Verification.tex#L47) | Treat it as an observation with multiple possible causes; the transmitter uses main-loop scheduling |
| UART diagnosis | [LH3-C treats two transmitter stop bits as a likely one-stop-bit receiver mismatch](../../LessonPlans/Module%203/LabHandouts/LH3-C_First_Live_Frame.tex#L52) | Extra idle stop time is not inherently a framing failure; verify actual bit timing and receiver behavior |
| Parser observability | [LH3-C requires parser-state transition captures](../../LessonPlans/Module%203/LabHandouts/LH3-C_First_Live_Frame.tex#L155) | The corresponding probe is zero; expose it or remove that mandatory artifact |
| Failure evidence | The deliverable requires a pre-fix failure even when a learner encountered none | Supply a recorded/controlled diagnostic case or accept a documented no-fault run |
| Instrumentation symbols | [LH3-D names `TX_TRIG_*`](../../LessonPlans/Module%203/LabHandouts/LH3-D_PER_and_Latency.tex#L112), while the current firmware configures PB10 directly | Provide real declarations or use the existing pin configuration consistently |
| Hardware names | [LH3-C uses `uart_rxd` in one constraint instruction](../../LessonPlans/Module%203/LabHandouts/LH3-C_First_Live_Frame.tex#L27) | Use the actual `uart_rx_pin` port and distinguish physical PMOD numbering from HDL indices |
| Stress baseline | [LH3-E Step 2 says two seconds](../../LessonPlans/Module%203/LabHandouts/LH3-E_Throughput_and_Stress_Test.tex#L54), but its result table says one second | State the actual scheduled and measured cadence; the saved C5a median is 1,001 ms |
| Production resource check | [LH3-E requires two BRAM tiles](../../LessonPlans/Module%203/LabHandouts/LH3-E_Throughput_and_Stress_Test.tex#L105) | Resolve the inherited Module 2 inference exception rather than assuming disabling ILA fixes it |
| Debug/production comparison | [A change over one percentage point is attributed to ILA timing](../../LessonPlans/Module%203/LabHandouts/LH3-E_Throughput_and_Stress_Test.tex#L107) | Control configuration/environment and report counts/uncertainty before assigning causation |
| SF scope remnants | [LH3-F still says "all six SF CSV files"](../../LessonPlans/Module%203/LabHandouts/LH3-F_Collection_Script_and_C1_C2.tex#L390) | Remove SF11/SF12 remnants or mark their configs as unexecuted; align the 9/11-file statements |
| Missing C4 | [LH3-H requires all five plots](../../LessonPlans/Module%203/LabHandouts/LH3-H_Dataset_Merging_EDA_Handoff.tex#L328), but no C4 data exist | Mark the distance plot unavailable; do not present an FSPL-only plot as empirical distance validation |
| Merge schema behavior | [Missing columns are warnings](../../Code/Tools/CampaignCollect/merge_dataset.py#L158), and extra columns are ignored on output | Define which schema violations block handoff and retain explicit exclusion/error evidence |
| Inter-arrival reset | [The collector subtracts raw ticks directly](../../Code/Tools/CampaignCollect/collect.py#L167) | Define rollover, board reset, and first-row behavior; preserve run boundaries |
| EDA execution | H's snippets share `df`/plot state and the correlation snippet does not create a fresh figure | State execution order or use the standalone EDA helpers with independent figures and explicit inputs |
| Build guidance | The preamble says one pass while its glossary comments describe multiple passes | Use a single tested build recipe and rendered-page review |

## 6. Better measurement and data handoffs

For each experiment, record:

1. **Identity:** source revision, board roles, firmware/radio settings, bitstream/probe file, and unique execution ID.
2. **Observation boundary:** exactly where bytes, accepted frames, features, and host rows are counted.
3. **Timebase:** start/end events, clock/epoch, measurement resolution, drift/offset assumptions.
4. **Stopping rule:** elapsed duration, received packet count, or first-limit-wins; preserve the actual reason.
5. **Data status:** valid/rejected/partial records, missing classes, known anomalies, and immutable source hashes.
6. **Interpretation:** the measured result, its uncertainty, and what it does not prove.

Useful focused checks before the next hardware session:

- Validate ILA widths and capture-time coverage from the manifest.
- Exercise count-window arithmetic with prior activity, resets, and suppressed transmissions.
- Test outer-valid/inner-invalid frames on the chosen host validation path.
- Check timed termination independently from packet-count termination.
- Verify each repeated acquisition gets a new identity and preserves old output.
- Rebuild the merge from an identified input set and run the exact split-integrity check.
- Test class-by-run feasibility before training rather than after a misleading perfect score.

## 7. Validation record and recommended correction order

### Checks executed

- **9/9** document builds completed; no final undefined-reference summaries.
- **11** handout figure references checked; **0** matching files found.
- Saved merge inspected: **2,197 rows, 23 columns, 10 runs**.
- Exact handout split reproduced: minority SF/emitter/type classes absent from validation/test.
- Exact maintained split functions reproduced on current raw inputs: **2,193 rows**, split **1,535 / 329 / 329**.
- Exact existing split-integrity function executed on saved merge: **FAIL for all 10 runs**.
- C1 raw/merged same-ID mismatch and input hashes recorded.
- Timed termination guard checked: **stops at 300 packets before 300 seconds**.
- C5b recorded host-timestamp span: **149.901 s**.
- Constructed CRC counterexample checked against host helpers and the dual-CRC reference.
- ILA timing, UART duration, configured LoRa airtime, power-register expression, and sample-count arithmetic recomputed.
- C1/C2 empirical summaries recomputed; prescribed monotonic trends are not supported.
- Targeted visual clipping confirmed in lesson-plan page 27 and LH3-F page 9.

### Correction order

1. Fix ILA configuration/capture instructions and deployed-image identity.
2. Correct PER, latency, and overflow measurement contracts.
3. Reconcile the collector listing, firmware sweeps, and timed-run behavior.
4. Preserve execution identity and restore raw-to-merged-to-validation lineage.
5. Resolve split/class-support requirements and disclose regime/label confounding.
6. Align current campaign scope, data dictionary, and hypothesis-based acceptance.
7. Restore figures and fix clipped layout.
8. Perform a new fresh-learner hardware walkthrough using the corrected procedures.

**Audit disposition:** This first Module 3 consistency/quality pass is complete. Findings remain open. No fixes, new hardware validation, HDL signoff, or model-result recertification were performed.
