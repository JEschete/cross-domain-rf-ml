# Module 5 Lesson Plan - Consistency and Quality Audit

**Date:** 2026-12-17  
**Baseline:** Repository commit `a880969`, with the existing working-tree documents.  
**Primary source:** [Module5.tex](../../LessonPlans/Module%205/Module5.tex)  
**Companion report:** [Module 5 lab-handout results](LH5.md)

## 1. Overall assessment

Module 5 has a strong capstone structure: characterize the integrated system, investigate failures, package the curriculum, and communicate evidence. Its emphasis on finding limits rather than concealing failures is worth preserving.

The main problem is that the proposed experiments, delivered implementation, and final-report narrative describe different systems:

- Four-task requirements coexist with a three-task deployment.
- Required PAUSE observations and SF12 predictions are outside the delivered capture path and trained label vocabulary.
- The latency model assumes serialized FPGA feature export, while the implemented host path receives raw UART passthrough.
- Several required counters and GPIO endpoints are not available as described.
- Hypothetical failure chains and planned validation sometimes become statements of completed, demonstrated results.
- Important tables are clipped in the rebuilt PDF.

**Recommendation:** Reconcile the experiment prerequisites and measurement contracts before cohort execution. Treat Module 5 as a proposed validation program, not as evidence that the delivered platform already passed it.

### Method and limits

- Read the complete lesson plan, all eight handouts, and their shared preamble.
- Cross-checked relevant Target A, Target B, Threat, FPGA, collection, inference, selection, and preprocessing sources; inspected JSON manifests, the saved dataset, and historical test records.
- Built all nine documents in isolated output with automatic package installation disabled.
- Executed bounded offline checks of selected handout listings, dataset/class inventories, register and timing arithmetic, and package-manifest behavior. Runtime fixtures did not operate hardware or start live inference.
- Visually inspected lesson-plan PDF pages **26 and 29**, LH5-A page **6**, and LH5-E page **7**. Page numbers here refer to physical PDF pages, including front matter.
- Did not train models, deserialize model/preprocessor files, run firmware or Vivado builds, change sources/data, or operate radio/test equipment.

**Evidence labels:** Observed = source/artifact inspection; reproduced = executed offline check; historical = an existing test record, not a new measurement.

**Priorities:** P1 = affects execution, reproducibility, or validity of required evidence; P2 = substantive consistency, clarity, or presentation issue; P3 = optional polish.

## 2. Strengths and confirmed baseline

- **9/9 documents built successfully.** The lesson plan produced **34 pages**, with no final undefined-reference summary.
- Pre-declared thresholds, preserved failures, baseline comparisons, source-linked specifications, clean-machine testing, and backup-demo planning are useful educational practices.
- LH5-C explicitly requires measurement uncertainty and allows a residual stage to be reported as unresolvable. LH5-D requires operating-point and artifact identity before making regression claims.
- The actual deployment is **CNN for `sf`, SVM for `beacon`, and SVM for `pkt`**. Modulation is a documented single-class skip.
- The saved dataset has **2,197 rows: 2,047 DATA and 150 ACK**, no PAUSE rows, SF7-SF10 only, and one recorded distance, 3 m. The full saved dataset's SNR range is **8.0 to 14.25 dB**; this is not a newly measured operating envelope.
- The repository's [status statement](../../README.md#L9) appropriately identifies Module 5 as future cohort work. Missing completed Module 5 experiments are therefore not, by themselves, audit failures.

## 3. Prioritized findings

### LP5-01 - Planned validation becomes an assertion of completed validation

**Priority:** P1  
**Evidence:** Observed.

The [final architecture section](../../LessonPlans/Module%205/Module5.tex#L814) states that the system has been validated through Module 5 and that all interfaces have been characterized under nominal and stressed conditions. This conflicts with the repository's explicit future-work status.

The distinction matters because subsequent report and presentation instructions reuse this diagram and retrospective wording. A prospective curriculum can describe a desired outcome, but that description cannot certify the current implementation.

**Improvement:** Label the diagram and specification as the intended completion state until their evidence gates pass. Use explicit statuses such as planned, measured, failed, deferred, and not applicable.

**Closure check:** A reader can distinguish the executed Modules 1-4 baseline, its known limitations, and every still-proposed Module 5 result without consulting an external explanation.

### LP5-02 - Entry requirements exceed the deployed tasks and supported classes

**Priority:** P1  
**Evidence:** Observed and reproduced inventory.

The [prerequisites](../../LessonPlans/Module%205/Module5.tex#L170), schedule, specification table, and package checklist require four trained/deployed tasks. Most handouts correctly describe three.

The [preprocessing manifest](../../Code/AIML/preprocess_manifest.json#L7) records these label vocabularies:

| Task | Delivered classes | Consequence for Module 5 |
|---|---|---|
| SF | 7, 8, 9, 10 | SF12 is not a possible deployed output |
| Modulation | LoRa only | No nontrivial deployed modulation classifier |
| Beacon | 1, 2 | Threat ID 255 is not a trained class |
| Packet type | 0, 1 | PAUSE, value 2, is not a trained class |

Thus S2/B3 and the PAUSE-classification requirements need more than running the existing inference script. [Historical SF11/SF12 work](../../TestLog.md#L605) also ended with those configurations abandoned and firmware reverted.

**Improvement:** Define a supported baseline and a separately gated extension. Require verified radio support, collected labels, preprocessing, training, and independent evaluation before adding classes to required acceptance criteria.

**Closure check:** Every required prediction belongs to the deployed model's vocabulary, and task counts agree throughout objectives, tables, deliverables, and assessment.

### LP5-03 - Stress configurations assume radio behavior not supplied by the platform

**Priority:** P1  
**Evidence:** Observed.

The [S1 matrix](../../LessonPlans/Module%205/Module5.tex#L268) assumes selectable ALOHA schedules and observable Threat PAUSE frames. The delivered initiator instead uses a [fixed 1,000 ms schedule](../../Code/Nucleo_RFM95_TargetA/Core/Src/main.c#L330). The Threat does not receive and forward its own transmissions; the [historical capture explanation](../../TestLog.md#L48) explicitly documents this.

The [S2 procedure](../../LessonPlans/Module%205/Module5.tex#L310) changes Target A alone and assumes Target B replies at the new SF. LH5-B instead says B remains at SF7. Neither procedure supplies coordinated receiver reconfiguration: Target B and the Threat have fixed configured SF values.

Even after matching SFs, the existing 200 ms ACK deadline needs attention: calculated SF10 airtime for the configured 32-byte packet is approximately 452.608 ms.

**Improvement:** Add a capability/readiness matrix for each configuration: roles, actual schedules, all radio settings, receiver tuning, deadlines, capture path, and supported labels. Distinguish protocol stress from an independently generated ingest-load experiment.

**Closure check:** Each configuration can be established through documented steps on the stated firmware, and its expected traffic can reach the stated observer.

### LP5-04 - The latency decomposition and final diagram describe an unimplemented data path

**Priority:** P1  
**Evidence:** Observed; arithmetic reproduced.

The [latency model](../../LessonPlans/Module%205/Module5.tex#L445) adds a 43-byte input transfer, FPGA processing, and a subsequent 35-byte host transfer. The [final diagram](../../LessonPlans/Module%205/Module5.tex#L814) similarly routes feature BRAM through a UART transmitter into inference.

The actual [top-level RTL](../../Code/ingest_top/ingest_top.srcs/sources_1/new/ingest_top.vhd#L133) directly assigns the incoming UART wire to the host output. The host [reads 43-byte forwarding frames](../../Code/AIML/live_inference.py#L60), not 35-byte FPGA feature exports. FPGA feature computation and host reception are parallel branches, not the serial critical path shown.

The individual calculations, **3.733 ms for 43 bytes** and **3.038 ms for 35 bytes**, are correct at 115200 baud, but their sum does not describe this implementation.

**Improvement:** Draw and instrument the delivered path first. Separate FPGA-processing validation from host inference on raw passthrough, or explicitly make feature serialization a prerequisite implementation task.

**Closure check:** Every latency term has a real producer, consumer, start event, end event, and byte count. Concurrent stages are not added as though sequential.

### LP5-05 - Required metrics lack a consistent counting and observation contract

**Priority:** P1  
**Evidence:** Observed.

[S1](../../LessonPlans/Module%205/Module5.tex#L291) asks for transmission counts from sequence numbers, FPGA observation totals, four-stage PER decomposition, FIFO peaks, and live accuracy. These are not interchangeable measurements:

- The packet sequence is [16-bit](../../Code/Nucleo_RFM95_TargetA/Core/Src/main.c#L216), not the 32-bit value stated in the stress philosophy.
- Target B echoes the DATA sequence in its ACK; its sequence range is not an independent transmitted-packet count.
- The [LED map](../../Code/ingest_top/ingest_top.srcs/sources_1/new/ingest_top.vhd#L124) does not expose the handouts' FIFO-count/latched-overflow display, and the ILA FIFO-count probe is tied to zero.
- The [live log](../../Code/AIML/live_inference.py#L141) contains predictions and prediction-call duration, not per-frame truth, source sequence, FPGA counts, or stage-loss counters.
- Scheduled transmissions intentionally suppressed by PAUSE are not transmitted packets lost in flight.

**Improvement:** Specify metric numerators, denominators, reset epochs, counter widths, event identities, and observation locations before testing. Supply a shared run record that separates transmissions, observed receptions, predictions, and intentional suppression.

**Closure check:** Another reviewer can recompute each result from saved evidence without inferring ground truth from the predictions being evaluated.

### LP5-06 - The low-SNR experiment does not yet justify the claimed classification envelope

**Priority:** P1  
**Evidence:** Observed, reproduced inventory, and historical evidence.

[S3](../../LessonPlans/Module%205/Module5.tex#L335) assumes particular SNR bands from power/distance settings and uses +20 dBm as the comfortable baseline. The historical [+20 dBm point failed monotonicity](../../TestLog.md#L452); the current register expression evaluates to `0x82`, not a validated +20 dBm operating point.

The sweep changes power, distance, and obstruction together. Its single Target A/SF7/DATA configuration can characterize that condition, but cannot establish general multi-class accuracy limits. Accuracy among received frames also excludes packets that the radio could not decode.

The previous dataset has no distance sweep and no negative-SNR samples. Its aggregate accuracy-vs-SNR curve is not automatically comparable to a fixed-SF7 low-SNR sweep; [the Module 4 audit](LP4.md) explains the class-mix and evaluation limitations.

**Improvement:** Record achieved SNR distributions and reception yield; validate power settings; compare matched, within-class conditions. Report conditional classification accuracy separately from successful classifications per transmitted packet.

**Closure check:** Any minimum-SNR or maximum-distance claim states its tested classes, geometry, sample support, loss rate, and uncertainty. Unreached boundaries remain bounds, not invented thresholds.

### LP5-07 - S5 has conflicting event definitions, trial counts, and handoff requirements

**Priority:** P1  
**Evidence:** Observed.

The [lesson-plan S5 procedure](../../LessonPlans/Module%205/Module5.tex#L382) alternates between button press and first Threat log line as the response start; requests ten latency trials and two ten-trial targeting orientations; and places S5 in Session 17.

[LH5-C](../../LessonPlans/Module%205/LabHandouts/LH5-C_End_to_End_Latency_Instrumentation.tex#L115) instead requests 30 cycles at three dwell times, adds a classifier-PAUSE endpoint, and imposes a recovery p99 of 500 ms. The retrospective suggests approximately 1,500 ms recovery. LH5-C does not actually provide the two-orientation RSSI-targeting procedure that LH5-D expects it to produce.

Recovery is not simply the payload hold-off: the [firmware](../../Code/Nucleo_RFM95_TargetA/Core/Src/main.c#L703) starts that interval at PAUSE reception, not button release. Target B is an ACK responder, not a DATA initiator.

**Improvement:** Define one S5 protocol with exact physical events, role-specific behavior, targeting evidence, dwell times, repetitions, and acceptance rules. Propagate it to the schedule, handouts, specification, and rubric.

**Closure check:** Every S5 specification cell has a producing procedure and a saved observation; all documents use the same endpoint and population for a given metric.

### LP5-08 - Specification language overstates what the proposed samples can establish

**Priority:** P1  
**Evidence:** Observed; sampling arithmetic reproduced.

The [specification table](../../LessonPlans/Module%205/Module5.tex#L554) asks for maximum stations/frame rate, minimum classifiable SNR, maximum distance, and maximum stable runtime. Testing up to three stations and running for 30 minutes establishes tested operating points, not necessarily those boundaries.

Likewise, p99 from ten S5 trials or 50 benchmark samples is a descriptive sample statistic, not a strong tail guarantee. Under independent sampling, 50 draws have approximately **60.5% probability of including no observation above the true population p99**.

Failed/dropped transactions also need explicit treatment; measuring only successfully classified packets can hide the worst cases.

**Improvement:** Separate highest tested passing value, observed failure bracket, analytical ceiling, and certified limit. Label small-sample empirical percentiles with sample counts and uncertainty; predefine handling of timeouts and censored results.

**Closure check:** A passing finite test is not presented as proof of an untested maximum, and percentile claims specify both their population and evidential strength.

### LP5-09 - Expected causal stories conflict with recorded evidence

**Priority:** P1  
**Evidence:** Observed against historical records and earlier reproduced audits.

The [failure catalog](../../LessonPlans/Module%205/Module5.tex#L615) is usefully marked as a template, but later prose and the [retrospective](../../LessonPlans/Module%205/Module5.tex#L997) turn examples into established project history.

Important inconsistencies include:

- The retrospective says the run-keyed split prevents within-run leakage; [Module 4's audit](LH4.md) reproduced run and sequence overlap.
- The operating-condition story emphasizes PAUSE/half-duplex effects, while [the recorded experiment](../../TestLog.md#L1107) attributes the SF gap primarily to changed geometry and beacon/type gaps to new-class support.
- F6 means an address-checking failure in the lesson plan but collateral RF disruption in LH5-E; LH5-F supplies yet another tie-based diagnosis.
- The delivered Threat already [excludes stale RSSI entries](../../Code/Nucleo_RFM95_Threat/Core/Src/main.c#L841), contrary to the handout's "not aged" example.

**Improvement:** Give each catalog entry an evidence pointer and distinguish symptom, hypothesis, confirmed cause, and remediation status. Label fictional teaching examples as fictional. Grade causal reasoning, not conformity to a predetermined failure count or explanation.

**Closure check:** Every retrospective factual claim is supported by an actual artifact, and the same failure ID means the same thing throughout the package.

### LP5-10 - Curriculum packaging needs a single executable release contract

**Priority:** P1  
**Evidence:** Observed; companion-report package checks reproduced.

The [package requirements](../../LessonPlans/Module%205/Module5.tex#L652) appropriately demand a self-contained, usable curriculum. However, their eleven-item checklist differs from LH5-F's eleven-item checklist, the model scope differs, and "latest"/minimum tool versions coexist with a requirement for exact tested versions.

More materially, LH5-F's proposed rearrangement breaks existing data/model paths, and its manifest becomes self-inconsistent when regenerated. These are documented and reproduced where applicable in [LH5-20 through LH5-22](LH5.md).

**Improvement:** Establish one release inventory and authoritative layout, preserve or deliberately update relative paths, and define a read-only replay/smoke test. Record tested tool/dependency versions and known upstream validation failures or waivers.

**Closure check:** A clean unpack can build the documents and exercise the packaged data-to-prediction path without using the developer's original checkout or silently regenerating evidence.

### LP5-11 - Schedule, assessment, and final-deliverable instructions have drifted

**Priority:** P2  
**Evidence:** Observed.

Several cross-document mismatches make completion ambiguous:

| Contract | Lesson plan | Handouts |
|---|---|---|
| Stress dimensions | Says four; lists S1-S5 | Five, but LH5-A initially sends S5 to LH5-B |
| Latency stages | Says five; equation/table contain six | Six |
| S5 ownership | Session 17 | LH5-C, after LH5-B and with latency work |
| Assessment | [Stress rubric](../../LessonPlans/Module%205/Module5.tex#L932) names S1-S4 | S5 is required elsewhere |
| Final report | [Seven numbered sections](../../LessonPlans/Module%205/Module5.tex#L719) | LH5-G adds a mandatory eighth section through prior-work comparison |
| Live demonstration | Recommended, 2-3 minutes | Required preparation for 3-4 minutes, with backup |
| Classification | Four tasks repeatedly | Mostly three, with residual four-task deliverables |

**Improvement:** Add a small objective-to-handout-to-artifact-to-assessment map, then reconcile the counts and ownership against it. Identify mandatory baseline work separately from extensions.

**Closure check:** A learner can determine exactly what is due in each session and how every learning objective is assessed.

### LP5-12 - Successful compilation hides severely clipped tables

**Priority:** P2  
**Evidence:** Reproduced build and visual inspection.

The lesson plan builds, but its log contains **88 overfull boxes**, a largest horizontal overflow of approximately **197 pt**, and oversized floats:

| Table | Source location | Reported excess height |
|---|---|---:|
| S1 configurations | [Table ending at line 288](../../LessonPlans/Module%205/Module5.tex#L268) | 579.5 pt |
| Failure catalog | [Table ending at line 638](../../LessonPlans/Module%205/Module5.tex#L615) | 469.3 pt |
| Package contents | [Table ending at line 680](../../LessonPlans/Module%205/Module5.tex#L656) | 127.9 pt |

Physical PDF page 26 loses the right-hand S1 columns and lower configuration rows. Page 29 squeezes causes into a very narrow column and loses lower catalog content below the page.

**Improvement:** Use wrapping columns, shorter summaries with prose detail, and multipage tables where needed. Do not rely on shrinking the entire table until it becomes unreadable.

**Closure check:** Every required cell is visible in the rendered document at normal reading size; no table extends beyond the printable page.

## 4. Recommended remediation order

1. **Freeze the supported baseline:** three tasks, actual label vocabularies, firmware capabilities, and future-work status.
2. **Repair experiment contracts:** observable PAUSE behavior, coordinated SF settings, real scheduling, and role-specific recovery.
3. **Repair measurement contracts:** actual data path, GPIO endpoints, counters, ground truth, and shared run records.
4. **Make specifications defensible:** matched operating conditions, explicit bounds, appropriate uncertainty, and non-prescriptive outcomes.
5. **Prepare the release:** working layout, repeatable manifest, current validation status, consistent report/demo claims.
6. **Repair rendered tables and assessment mapping**, then perform a cohort-readiness walkthrough.

## 5. Validation outcome

- Lesson plan and all eight handouts: **build passed**.
- Several contract defects and listing failures: **confirmed by source inspection or isolated execution**, detailed in the companion report.
- S1-S5 hardware performance, B1-B6 latency, maximum capacity, radio compliance, and clean-machine release usability: **not newly verified**.
- Changes made by this audit: **only the two new audit reports**. Existing source, data, models, manifests, PDFs, and earlier audit reports were preserved.
