# Module 3 Lesson Plan - Consistency and Quality Audit

**Date:** 2026-12-17  
**Baseline:** Repository commit `a880969`, with the existing working-tree documents.  
**Primary source:** [Module3.tex](../../LessonPlans/Module%203/Module3.tex)  
**Companion report:** [Module 3 lab-handout results](LH3.md)

## 1. Overall assessment

Module 3 has a strong organizing idea: turn the integrated platform into a characterized measurement instrument, then use controlled experiments to produce a trustworthy dataset. The layered debugging approach and emphasis on provenance are useful.

The current lesson plan does not consistently describe the implemented or executed version of that idea:

- It still requires campaigns, packet types, and observations removed from the handouts.
- Its architecture diagram contradicts the correctly described raw-stream collection path.
- Several measurement procedures do not establish the metric they claim to measure.
- Its independent-run splitting requirement cannot be satisfied by the supplied campaign design.
- The current raw collection files no longer reproduce the archived merged dataset.
- Important experimental tables are clipped in a freshly built PDF.

**Recommendation:** Reconcile the measurement and dataset contracts before declaring Module 3's handoff ready for independent reuse. Do not silently replace the historical dataset or reinterpret its results while correcting the curriculum.

### Scope and method

- Read the complete lesson plan, all eight Module 3 handouts, and the shared preamble.
- Cross-checked the implemented ILA wiring/configuration, selected firmware and constraints, collection/merge tools, dataset files, EDA helpers, validation manifest, and relevant validation-log entries.
- Built all nine Module 3 documents in isolated output with automatic package installation disabled.
- Executed bounded Python checks through the selected interpreter: dataset counts/hashes, exact split functions, the existing split-integrity check, collector termination logic, a constructed CRC case, and timing/register arithmetic.
- Visually inspected lesson-plan PDF page 27 and LH3-F PDF page 9, selected from build warnings.
- Did **not** operate hardware, access serial ports, reflash boards, run Vivado/HDL simulations, retrain models, or conduct a full-page visual review.
- Did not change teaching sources, implementation files, existing PDFs, datasets, or archived manifests.

**Evidence labels:** "Observed" means source/artifact comparison; "reproduced" means an executed offline check. Numerical radio calculations are configuration-based estimates, not new RF measurements.

**Priorities:** P1 = affects reproducibility, required behavior, or validity of assessment/evidence; P2 = substantive clarity/presentation issue; P3 = optional polish.

## 2. Strengths to preserve

- The physical / baud / protocol / integrity debugging layers provide a useful investigation order.
- The plan explicitly identifies experiment configuration and data provenance as part of the engineering deliverable.
- [The host-collection section](../../LessonPlans/Module%203/Module3.tex#L565) correctly states that Python receives unchanged 43-byte forwarding frames through a passthrough.
- [The splitting discussion](../../LessonPlans/Module%203/Module3.tex#L742) recognizes correlated samples and the need to separate campaign runs.
- The four assessment weights total **100%**.
- The [validation log](../../TestLog.md) preserves failed expectations, scope reductions, and subsequent interpretation rather than hiding them.
- All nine documents completed their fresh LaTeX build. The lesson plan produced **34 pages**.

These strengths should be retained while making the surrounding procedures and acceptance rules agree with them.

## 3. Prioritized findings

### LP3-01 - The assessed campaign scope is no longer the handouts' scope

**Priority:** P1  
**Evidence:** Observed and reproduced dataset inventory.

[The campaign matrix](../../LessonPlans/Module%203/Module3.tex#L539), [Session 12 deliverable](../../LessonPlans/Module%203/Module3.tex#L792), and [Module 4 transition](../../LessonPlans/Module%203/Module3.tex#L989) still require five campaigns, SF7-SF12, modulation variation, and PAUSE rows.

| Topic | Current handout / recorded status |
|---|---|
| C2 spreading factors | [LH3-F executes SF7-SF10](../../LessonPlans/Module%203/LabHandouts/LH3-F_Collection_Script_and_C1_C2.tex#L360); SF11/SF12 were abandoned in the [log](../../TestLog.md#L605) |
| C3 modulation | [Explicitly removed from LH3-G](../../LessonPlans/Module%203/LabHandouts/LH3-G_Campaigns_C3_C4_C5.tex#L12); the dataset has only LoRa |
| C4 distance | Still specified as a lab, but [not executed in this cycle](../../TestLog.md#L524); no C4 rows are present |
| C5 configurations | [LH3-G specifies C5a/C5b](../../LessonPlans/Module%203/LabHandouts/LH3-G_Campaigns_C3_C4_C5.tex#L69), not the lesson plan's ALOHA/PAUSE C5c-e set |
| PAUSE observations | [LH3-F states they are not received through this interception path](../../LessonPlans/Module%203/LabHandouts/LH3-F_Collection_Script_and_C1_C2.tex#L86); the dataset has zero PAUSE rows |
| Dataset size | Current merged artifact: **2,197 rows**, not the stated 2,500-3,500 |

**Impact:** A learner can complete the current procedures and still be unable to satisfy the lesson-plan rubric. Historical execution, current requirements, and future extensions are mixed.

**Improvement:** Publish a scope/status matrix distinguishing the required current baseline, specified-but-unexecuted C4, removed C3, and optional extensions. Update objectives, tables, deliverables, expected class sets, and the Module 4 readiness statement together.

**Closure check:** Every mandatory assessed campaign has an executable procedure and attainable data requirements. Deferred work is neither silently passed nor treated as an unexplained student failure.

### LP3-02 - The final architecture diagram contradicts the actual collection path

**Priority:** P1  
**Evidence:** Observed.

[The collection text](../../LessonPlans/Module%203/Module3.tex#L567) correctly describes raw forwarding-frame passthrough. However, [the final diagram](../../LessonPlans/Module%203/Module3.tex#L837) routes feature BRAM through a UART-export block to Python and describes all connections as validated.

[The implemented top level](../../Code/ingest_top/ingest_top.srcs/sources_1/new/ingest_top.vhd#L136) instead wires the raw serial input directly to the host output. [LH3-F](../../LessonPlans/Module%203/LabHandouts/LH3-F_Collection_Script_and_C1_C2.tex#L20) explicitly says there is no separate FPGA feature-export path.

The diagram also draws the Threat transmitter and the interceptor as separate hardware blocks with an RF arrow between them, although a source comment identifies them as the same board.

**Impact:** The figure suggests a fourth radio/receive path and implies that collected rows passed through FPGA feature computation and CRC gating when they did not.

**Improvement:** Draw one physical Threat board with separate receive/transmit roles. Show the internal FPGA pipeline and the independent raw passthrough as separate paths. Label proposed interfaces as proposed, and distinguish a latest per-ID feature row from a stream of per-observation CSV records.

**Closure check:** The diagram, prose, RTL, and collector agree on board count, data format, processing stages, and validation boundaries.

### LP3-03 - Required debug observations are not supported by the specified instrumentation

**Priority:** P1  
**Evidence:** Observed; capture-window arithmetic reproduced.

[The recommended probes](../../LessonPlans/Module%203/Module3.tex#L305) and [first-frame exercise](../../LessonPlans/Module%203/Module3.tex#L336) assume framing-error status, parser state, byte count, FIFO occupancy, sequence identity, and separate packet-CRC status.

The [implemented probe map](../../Code/ingest_top/ingest_top.srcs/sources_1/new/ingest_top.vhd#L147) contains constant-zero placeholders for parser state, byte counter, and occupancy. It observes `fifo_full`, not a UART framing-error detector.

The prescribed 1,024-sample ILA at 100 MHz records **10.24 microseconds**. One 115200-8N1 byte takes **86.806 microseconds**, and a 43-byte frame takes **3.733 milliseconds**. It cannot provide the full-frame byte history required for the proposed CRC analysis without a different capture strategy.

**Improvement:** Define a verified instrumentation contract: signal meaning, width, source, sample clock, trigger, capture qualification, and supported observation. Separate raw-waveform captures from byte/event-qualified captures. Do not accept constant proxy channels as measurements.

**Closure check:** Each requested waveform and metric can actually be observed with the documented design and capture settings. The companion report details the conflicting ILA configuration instructions.

### LP3-04 - PER and latency need consistent measurement boundaries and clocks

**Priority:** P1  
**Evidence:** Observed; illustrative arithmetic reproduced.

The intended metrics are useful, but their procedures do not consistently measure them:

- [The PER definition](../../LessonPlans/Module%203/Module3.tex#L385) includes PAUSE transmissions that the source interceptor cannot receive itself. [LH3-D](../../LessonPlans/Module%203/LabHandouts/LH3-D_PER_and_Latency.tex#L20) correctly excludes those from its baseline.
- [Sequence number versus observation count](../../LessonPlans/Module%203/Module3.tex#L394) is only meaningful with matching windows, reset/rollover handling, and role semantics. An ACK echoes DATA sequence numbers; it is not automatically an independent transmitted-packet count.
- [The latency definition](../../LessonPlans/Module%203/Module3.tex#L407) ends at feature availability, while the GPIO procedure stops at parser `frame_valid`, before the feature write commits.
- [The timestamp alternative](../../LessonPlans/Module%203/Module3.tex#L440) subtracts ticks from different boards without accounting for their independent boot offsets or clock drift. Millisecond resolution does not remove that offset.
- The proposed per-stage loss decomposition lacks the counters/event identities needed to separate RF loss, forwarding loss, malformed candidates, and FIFO loss.

**Improvement:** Give each metric a start event, end event, unit, denominator, observation window, uncertainty, and required counter. Treat intentionally suppressed transmissions separately from packets actually transmitted and lost. Mark unavailable decompositions as unmeasured rather than estimating them from unrelated flags.

**Closure check:** Known zero-loss examples produce 0% PER independent of prior runtime, and the latency method measures the declared endpoint on a common or calibrated timebase.

### LP3-05 - The experimental design cannot satisfy the promised independent-run class coverage

**Priority:** P1  
**Evidence:** Reproduced using the handout's exact split function.

[The sample-count discussion](../../LessonPlans/Module%203/Module3.tex#L559) argues that 200 rows per class support a 70/15/15 split with 30 test rows. [The splitting rule](../../LessonPlans/Module%203/Module3.tex#L742) correctly forbids splitting one run across partitions.

Those requirements are incompatible when minority SF classes each have only one collection run. On the current raw inputs, the handout's split yields **1,696 train / 200 validation / 297 test rows** after deduplication. Both validation and test contain only SF7, Beacon 1, and DATA.

The current producer instead falls back to row-level splitting. The stored merged artifact has all **10 run IDs spanning partitions**, and the existing downstream split-integrity check fails on it.

**Improvement:** Plan independent repeated runs per class before collection and test split feasibility before declaring the dataset complete. State whether the current historical row-level split is an exploratory compromise; it must not also be called independent-run validation.

**Closure check:** A reproducible split satisfies the chosen group-independence and class-support rules simultaneously, or the handoff clearly identifies which guarantee is unavailable and why.

### LP3-06 - The current raw data no longer reproduce the archived merged handoff

**Priority:** P1  
**Evidence:** Reproduced.

The plan emphasizes provenance, but the current inputs do not regenerate the published artifact:

| Item | Current result |
|---|---|
| Discovered non-dry-run CSVs | 10 files, 2,200 rows |
| Rows after the documented deduplication key | **2,193** |
| Maintained merge-function split | **1,535 / 329 / 329** train/validation/test |
| Saved merged artifact | **2,197 rows**, split **1,538 / 330 / 329** |
| Archived validation manifest | Earlier split **1,700 / 200 / 297** |

A concrete example is the +14 dBm C1 run: its current raw file contains observations from **May 4**, while the same `run_id` in the merged artifact contains observations from **May 3**. Their RSSI means are **-45.185 dBm** and **-71.235 dBm**, respectively.

The [collector uses a fixed output filename](../../Code/Tools/CampaignCollect/collect.py#L262), [overwrites it](../../Code/Tools/CampaignCollect/collect.py#L104), and [copies the configuration's static run ID](../../Code/Tools/CampaignCollect/collect.py#L182). Those choices do not preserve one immutable execution per identifier.

**Improvement:** Preserve each execution separately, generate or require a genuinely unique run identifier, and attach input hashes/configuration snapshots to merge and validation results. Restore a documented lineage for the historical dataset rather than silently replacing it with today's regenerated rows.

**Closure check:** A fresh merge from the named immutable source set reproduces the named dataset exactly, and its validation result identifies that exact version.

### LP3-07 - The data dictionary and label provenance disagree with the producer

**Priority:** P1  
**Evidence:** Observed and reproduced column/value inventory.

- [The CSV schema](../../LessonPlans/Module%203/Module3.tex#L603) calls radio byte 5 `payload_len`. [The firmware](../../Code/Nucleo_RFM95_TargetA/Core/Src/lh1f_packet.c#L33) writes the TX-power field there, and [the collector](../../Code/Tools/CampaignCollect/collect.py#L57) mislabels it. All 2,197 stored rows contain `payload_len = 14`.
- The schema/label warning says labels originate in configuration, but [the collector](../../Code/Tools/CampaignCollect/collect.py#L188) derives emitter and packet-type labels from the received fields.
- [The merge requirements](../../LessonPlans/Module%203/Module3.tex#L737) demand PAUSE target/duration columns that the collector does not write.
- [The C1 exercise](../../LessonPlans/Module%203/Module3.tex#L655) uses `tx_power_label`, which is also absent. TX-power EDA recovers the intended setting from a run-ID string instead.

**Improvement:** Publish one field/provenance table distinguishing wire values, controlled settings, derived measurements, and labels copied from self-reports. Preserve key experimental settings explicitly rather than hiding them in names. Coordinate any schema correction with historical-data compatibility.

**Closure check:** Each field has one meaning, unit, source, and consumer, and every advertised validation can be performed from preserved data rather than an inferred filename convention.

### LP3-08 - The operating-condition interpretation assumes causes the experiment does not isolate

**Priority:** P1  
**Evidence:** Observed, supported by dataset counts and the project's own later interpretation.

[The regime discussion](../../LessonPlans/Module%203/Module3.tex#L769) attributes differences to collisions, half-duplex shadowing, and PAUSE traffic. The current dataset instead:

- Includes **297 single-station C5a rows labeled `contended`**.
- Contains no PAUSE rows and no ALOHA campaign.
- Has only two emitter/type pairs: **Beacon 1 = DATA** and **Beacon 2 = ACK**.
- Has only one modulation class and one recorded distance label.
- Is described in [the validation log](../../TestLog.md#L1114) as having a geometry-driven RSSI shift, not the intended isolated contention effect.

The absence of ACK/Beacon 2 in the clean regime also makes part of the comparison a new-class problem, not simply a change in channel conditions.

**Improvement:** Define regimes from measured configuration/conditions, not campaign-family names alone. Match geometry, power, timing, and class support when testing a specific causal hypothesis. Teach competing explanations and uncertainty instead of prescribing the expected physical cause.

**Closure check:** The report states what varied, what was held constant, and what the data can and cannot establish. Perfect role classification is not presented as evidence of RF fingerprint recognition.

### LP3-09 - Several expected trends are being used as mandatory outcomes despite contrary evidence

**Priority:** P2  
**Evidence:** Reproduced summaries; historical anomaly confirmed in the log.

[C1 acceptance](../../LessonPlans/Module%203/Module3.tex#L661) requires monotonic RSSI. The stored dataset's means at requested +2/+8/+14/+20 dBm are **-82.250 / -75.920 / -71.235 / -77.415 dBm**. The [log deliberately preserves that failure](../../TestLog.md#L494).

[The C2 deliverable](../../LessonPlans/Module%203/Module3.tex#L674) expects inter-arrival time to increase with spreading factor. All four recorded medians are **1,001 ms**; the positive-interval IQRs are **1 / 0 / 1 / 1 ms**, and the mean decreases from SF9 to SF10.

The latency budget also needs parameter-based recalculation: under the documented 32-byte, BW125, CR4/5, explicit-header, CRC-on, eight-preamble-symbol configuration, estimated SF7 airtime is **71.936 ms**, not 50 ms.

**Improvement:** Separate instrument correctness from an experimental hypothesis. Grade correct setup, data retention, uncertainty, and interpretation when an expected trend fails. Update theoretical references from the actual PHY settings; do not tune acceptance merely to fit a historical result.

**Closure check:** A scientifically valid observation can pass the procedure-quality assessment while honestly rejecting the original hypothesis.

### LP3-10 - The narrative and assessment overstate what is new in Module 3

**Priority:** P2  
**Evidence:** Observed.

[The context](../../LessonPlans/Module%203/Module3.tex#L163) says neither earlier module connected the subsystems physically. However, [LH1-H](../../LessonPlans/Module%201/LabHandouts/LH1-H_FPGA_Ingestion_EndToEnd.tex#L602) already runs the end-to-end chain, and [LH2-A](../../LessonPlans/Module%202/LabHandouts/LH2-A_Vivado_Project_Setup.tex#L276) records live captures through it.

[The Session 9 deliverable](../../LessonPlans/Module%203/Module3.tex#L360) requires a diagnosed failure before its fix. Learners who reproduce the corrected reference design without such a failure need a valid assessment route rather than an incentive to invent one.

**Improvement:** Present Module 3 as instrumented re-verification, characterization, and controlled collection. Provide an approved recorded/synthetic diagnostic case when no live fault occurs. Map each session to its handouts and explicitly identify optional versus required equipment.

**Closure check:** The progression describes the actual prior state, and assessment rewards reasoning without requiring an accidental failure.

### LP3-11 - Critical experiment tables are clipped despite a successful document build

**Priority:** P1  
**Evidence:** Reproduced build warnings and targeted visual review.

The fresh lesson-plan build emitted **190 overfull-box warnings**, many associated with a few oversized tables rather than 190 independent defects.

The log reports floats too large by approximately:

- **892.3 pt** at the experimental-variable table.
- **144.3 pt** at the campaign matrix.
- **62.7 pt** at the C5 configuration table.

On **PDF page 27, printed page 24**, [the experimental-variable table](../../LessonPlans/Module%203/Module3.tex#L527) places the ML-relevance column off the page edge and continues below the page. The required information is not usable as rendered.

**Improvement:** Give long descriptions bounded wrapping columns and allow tables to span pages, or replace them with compact configuration lists. Review the rendered experimental matrix and C5 table after fixing the shared cause.

**Closure check:** Every required variable, condition, and acceptance statement is visible and legible in the released PDF, not merely present in the source.

## 4. Additional consistency improvements

| Area | Evidence / opportunity | Recommended improvement |
|---|---|---|
| C1 setup | [The plan says "no Threat" while requiring an interceptor](../../LessonPlans/Module%203/Module3.tex#L654) | Say Target B off, Threat receiving, PAUSE disabled |
| Resource units | [The ILA note says five of 270 BRAM tiles](../../LessonPlans/Module%203/Module3.tex#L333); LH3-B says two baseline tiles of 135 | Distinguish 18-Kb blocks from 36-Kb tiles and reconcile the historical zero-BRAM inference exception from Module 2 |
| Required observability | [The hardware list treats a logic analyzer as optional](../../LessonPlans/Module%203/Module3.tex#L908) | Supply a valid alternative for required latency/serial timing evidence, or list the instrument as required shared equipment |
| Cable inventory | [Only Micro-B cables are listed](../../LessonPlans/Module%203/Module3.tex#L906) | Retain the Nucleo Mini-B versus Nexys Micro-B distinction established in Module 1 |
| Ground truth | Configuration settings and transmitted self-reports are treated interchangeably | Record intended setting, register readback, packet metadata, and physical measurement as different evidence |
| Collection time | Campaign durations assume two-second traffic, while delivered firmware uses one-second scheduling | Generate estimates from the stated cadence and stopping condition |
| Inter-arrival semantics | Global received-stream spacing is mixed with per-emitter spacing and ACK round-trip time | Name each quantity separately; a DATA-to-ACK receive interval is not a complete TX-to-ACK RTT |
| Scope of instrumentation | Debug source, production source, and archived bitstreams are treated as one state | Record source/configuration hashes, probe maps, and bitstream identity at each measurement |
| Build route | [Comments prescribe `makeglossaries`](../../LessonPlans/Module%203/Module3.tex#L3), while the source uses no-index glossaries | Publish one tested build command and settle references automatically |
| Figures | [The collector architecture remains a literal diagram placeholder](../../LessonPlans/Module%203/Module3.tex#L574) | Replace it with the reviewed actual data path, not the contradictory final diagram |

## 5. Suggested handoff/assessment structure

| Checkpoint | Required evidence |
|---|---|
| Integration re-verification | Named hardware/build configuration; accurate probe map; complete sampled frames or event-qualified captures; matched packet identities |
| Performance characterization | Common-window counters, explicit loss categories, common/calibrated timing reference, known offered load, uncertainty |
| Campaign execution | Unique execution IDs, immutable inputs, exact settings and status, honest hypothesis outcomes, available class/run support |
| Module 4 handoff | Reproducible merge, agreed split policy, input/output fingerprints, current validation result, schema/provenance, scope limitations |

A useful improvement would be a short "what this measurement does not prove" box at each checkpoint. For example, a raw host CSV does not prove FPGA feature export; a no-overflow test at 2 fps does not establish the UART ceiling; a campaign label alone does not demonstrate contention.

## 6. Validation record and next actions

| Check | Result |
|---|---|
| Complete source review | Lesson plan, eight handouts, shared preamble |
| Fresh PDF builds | **9/9 completed**; lesson plan 34 pages |
| Lesson-plan layout | 190 overfull boxes; experimental table visibly clipped |
| Handout figure inventory | 11 references; no referenced assets found |
| Saved merged dataset | 2,197 rows / 23 columns / 10 runs |
| Recomputed current-source deduplication | 2,193 rows, not the saved 2,197 |
| Handout grouped split | Validation/test missing minority SF, Beacon 2, and ACK classes |
| Existing split-integrity check on saved merge | **Failed**; all 10 run IDs span partitions |
| New hardware/HDL/ML execution | Not performed |
| Corrections applied | None |

Offline runtime checks used the selected **Python 3.13.1** interpreter; the exact downstream check used existing **pandas 2.2.3**. Document builds used **MiKTeX-pdfTeX 4.19 / MiKTeX 24.4** and `latexmk`, with installation disabled and output isolated from the repository.

**Recommended correction order**

1. Agree on current required scope and the actual collection/validation path.
2. Repair the instrumentation and measurement procedures.
3. Preserve raw-run identity and restore dataset lineage.
4. Resolve the independent-run split/class-support contract.
5. Align campaign settings, schema, empirical interpretation, and acceptance.
6. Fix tables/figures and perform a fresh-learner walkthrough before hardware revalidation.

**Audit disposition:** This first Module 3 consistency/quality pass is complete. Findings remain open. It does not establish new hardware signoff or a full visual approval.
