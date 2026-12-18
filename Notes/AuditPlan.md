# Consistency and Quality Audit Plan

**Prepared:** 2026-12-16  
**Status:** Planning only; the audit has not been executed.  
**Primary goal:** Make the implementation, curriculum, research claims, and supporting evidence tell the same accurate, reproducible story.

## 1. Purpose and scope

This is an audit of an educational system, not just a code review. A successful outcome is a package that a new instructor or student can follow without relying on undocumented decisions, the original workstation, or assumptions that contradict the implementation.

Prioritize:

1. **Technical consistency:** Protocols, units, timing, feature definitions, labels, and configuration agree across firmware, RTL, Python, and teaching materials.
2. **Evidence quality:** Every reported result identifies the exact inputs, implementation, configuration, and limitations that support it.
3. **Reproducibility:** A fresh checkout can reproduce the supported software workflows and build the intended hardware projects using documented prerequisites.
4. **Instructional quality:** Learning objectives, procedures, deliverables, verification steps, and module handoffs are complete and aligned.
5. **Presentation consistency:** Terminology, figures, tables, code listings, glossary usage, and rendered document layout are coherent.
6. **Maintainability:** Contributor-owned code has understandable boundaries, explicit failure behavior, and focused regression protection.

### In scope

- The three active STM32 firmware roles, their configuration/build files, and their shared bring-up ancestry.
- The FPGA ingestion design, constraints, debug configuration, testbenches, reference pipeline, and archived signoff.
- Capture, campaign collection, dataset merging, EDA, validation, preprocessing, training, selection, and live inference.
- Five lesson plans, all 40 lab handouts, their preambles, the curriculum sequence, glossary, and template.
- The research paper, figures, presentation, root overview, validation log, and published artifacts.
- The legacy engagement simulator as a separately identified teaching/design asset.
- Dependencies, toolchain instructions, repository hygiene, and content licensing boundaries.

### Not goals of this audit

- Adding models, campaigns, radio modes, hardware features, or a new architecture.
- Executing Module 5 or collecting deferred datasets merely to make the repository appear complete.
- Reformatting vendor/generated code, flattening intentional differences between lab stages, or restructuring the repository wholesale.
- Silently replacing historical captures, results, model files, reports, or PDFs with newly generated outputs.
- Treating a formatting pass, a successful build, or an old PASS entry as proof of end-to-end correctness.

## 2. Project understanding and audit map

The project is a five-module, hardware-grounded curriculum integrating embedded firmware, RF communications, FPGA design, and machine learning. Two Nucleo-L476RG/RFM95W targets exchange DATA/ACK traffic, while a third interceptor forwards captured traffic toward a Nexys A7-100T. The protocol includes a 32-byte radio packet and a 43-byte forwarding frame. The FPGA design computes 32-byte per-emitter feature records; host tools also consume a raw UART passthrough. Establishing which path supports each dataset and result is an early audit priority.

The [project overview](../README.md) reports hardware execution of Modules 1-4 and specifies Module 5 as future cohort work. The deployed ML tasks are spreading factor, emitter identity, and packet type; modulation is single-class in the collected LoRa-only dataset.

| Area | Primary entry points | Audit emphasis |
|---|---|---|
| Project narrative | [README](../README.md), [TestLog](../TestLog.md), [paper source](../ResearchPaper/FinalReport/Eschete_RF_AI_FPGA_Curriculum.tex) | Current scope versus historical execution versus planned work |
| Firmware | [Target A](../Code/Nucleo_RFM95_TargetA/), [Target B](../Code/Nucleo_RFM95_TargetB/), [Threat](../Code/Nucleo_RFM95_Threat/), [base firmware](../Code/Nucleo_RFM95W_Base/) | Role-specific behavior, shared protocol, configuration, regeneration |
| FPGA | [ingestion project](../Code/ingest_top/), [ILA example](../Code/ila_0_ex/), [loopback project](../Code/Nexys_LoopBack/) | Active source sets, stage boundaries, simulation versus hardware |
| Acquisition and reference | [tools](../Code/Tools/), [Python reference](../Code/Tools/RefPipeline/ref_pipeline.py), [collector](../Code/Tools/CampaignCollect/collect.py) | Byte-level agreement, provenance, units, data loss |
| Dataset and ML | [merge script](../Code/Tools/CampaignCollect/merge_dataset.py), [ML pipeline](../Code/AIML/) | Validation lineage, leakage, reproducibility, deployment parity |
| Curriculum | [sequence](../LessonPlans/Curriculum_Sequence.tex), [lesson plans and handouts](../LessonPlans/), [glossary](../LessonPlans/glossary.tex), [template](../LessonPlans/Template/LP_Template.tex) | Learning progression, runnable instructions, uniform presentation |
| Publication package | [final report](../ResearchPaper/FinalReport/), [figure inventory](../FigList.txt), [presentation](../Eschete_Presentation.pptx) | Claim traceability, figure completeness, source/render consistency |
| Legacy simulator | [simulator README](../Code/EngagementSim/README.md), [configuration](../Code/EngagementSim/pyproject.toml), [tests](../Code/EngagementSim/tests/) | Honest legacy status, documented setup, retained functionality |

### Reported baselines to trace, not assume

| Reported item | Required distinction |
|---|---|
| 10 passing FPGA verification cases | Eight testbench source files, with the end-to-end testbench run against three captures; distinguish cases from unique testbenches |
| 100 MHz timing closure and 105,975 endpoints | Identify the archived design/configuration; do not attach these figures automatically to today's source |
| 2,200 collected rows, 2,197 merged rows, 2,185 model-ready rows | Explain each exclusion and tie counts to a specific dataset revision |
| CNN SF accuracy approximately 0.985, with 327 test examples | Identify split policy, sequence construction, evaluation population, and uncertainty limitations |
| 362 frames over approximately three minutes at 2 fps, p99 inference latency approximately 1.6 ms | Separate observed demo behavior from independent accuracy measurement and full-path latency |
| C1, C2 SF7-SF10, and C5a/C5b executed | Distinguish C3 removal, C4 deferral, unexecuted SF11/SF12 configurations, and Module 5 plans |

These are historical claims found during planning, not independently reproduced audit results.

## 3. Audit operating rules

### 3.1 Preserve evidence and distinguish versions

- Record the starting commit, dirty/untracked state, available tools, and artifact inventory before executing checks.
- Classify files as current authored source, intentional lab-stage snapshot, generated output, vendor content, recorded evidence, or legacy material.
- Do not assume the newest file, the implementation, or the paper is automatically the specification. Resolve disagreements against intended behavior and evidence for the relevant stage.
- For each contract or claim, record its intended definition, implementation revision, supporting artifact, and documents that repeat it.
- Keep original evidence immutable. Generate new results in a separate audit output location or disposable checkout; record hashes and commands.
- Preserve historical failures as teaching evidence. Corrections should distinguish the original observation from the corrected behavior.

### 3.2 Respect execution boundaries

- Begin with static review and offline replay. Run expensive training or synthesis only when needed to answer a defined question.
- Assume the workstation and attached devices may be shared. Do not seize COM ports, reflash boards, start transmissions, or alter global toolchains without operator coordination.
- Hardware checks require an authorized bench setup, verified wiring, an agreed operating configuration, and an identified device owner.
- Do not import training scripts as a harmless inspection technique: several perform logging, artifact writes, or training at module scope.
- Establish artifact provenance before loading serialized models. Inspect metadata and hashes before deserialization.
- A missing tool, capture, or device is a **blocked check**, not a pass and not automatically a code defect.

### 3.3 Use explicit evidence states

Use these states consistently:

- **Reported:** A document or archived result makes the claim.
- **Observed:** Static inspection or artifact inspection confirms a specific fact.
- **Reproduced:** A recorded command/test independently produced the expected result.
- **Failed:** A reproducible check violates an agreed requirement.
- **Blocked:** Required inputs, equipment, or tooling are unavailable.
- **Not applicable / deferred:** Excluded with a reason and a clearly stated impact on scope.

Do not promote a concern to a confirmed defect without sufficient evidence. Do not mark an entire subsystem passed when only a sample was inspected.

## 4. High-value questions identified during planning

These are prioritized investigation prompts, not completed findings.

| Priority | Observed basis | Question to resolve |
|---|---|---|
| First | [RTL top level](../Code/ingest_top/ingest_top.srcs/sources_1/new/ingest_top.vhd) forwards the physical UART input directly to USB-UART; [collection](../Code/Tools/CampaignCollect/collect.py) and [live inference](../Code/AIML/live_inference.py) parse 43-byte forwarding frames | Which results exercise FPGA-computed feature records, and which exercise host decoding of the raw passthrough? Do diagrams and claims describe the demonstrated path accurately? |
| First | [Merge](../Code/Tools/CampaignCollect/merge_dataset.py) permits row-level fallback; [validation](../Code/AIML/load_and_validate.py) rejects run IDs spanning partitions; the [validation manifest](../Code/AIML/validation_manifest.json) records an earlier split population | Does the nine-check PASS apply to the dataset used for the published model results? Which artifacts became stale after the split changed? |
| First | [CNN training](../Code/AIML/cnn_train.py) constructs windows by run/emitter before assigning each window its target row's split | Can a training window contain validation/test rows under row-level splitting? Quantify actual overlap before interpreting the reported accuracy. |
| First | [Live inference](../Code/AIML/live_inference.py) maintains a sequence buffer per task; [training](../Code/AIML/cnn_train.py) groups sequences by run and emitter | Do live and offline sequences have the same ordering, emitter boundaries, scaling, and warm-up semantics? |
| Early | [Module 1 preamble](../LessonPlans/Module%201/LabHandouts/LabHandout_Preamble.tex) always renders figure placeholders; [Module 4 preamble](../LessonPlans/Module%204/LabHandouts/LabHandout_Preamble.tex) includes available images | Which missing visuals are absent assets, and which are suppressed by macro policy? Adding images alone may not resolve the presentation problem. |
| Early | [Signoff summary](../Code/ingest_top/signoff_lh2h/signoff_summary.md) records BRAM mis-inference and a future fix; current RTL includes later integration changes | Can each timing/resource claim be tied to the exact source, debug setting, and bitstream that produced it? |
| Early | [Preprocessing manifest](../Code/AIML/preprocess_manifest.json) and other manifests contain original-workstation paths; [ignore rules](../.gitignore) exclude log files | Can a fresh checkout locate the evidence and regenerate the artifacts without the original workstation? |
| Early | [README](../README.md), [curriculum sequence](../LessonPlans/Curriculum_Sequence.tex), [figure inventory](../FigList.txt), and [paper](../ResearchPaper/FinalReport/Eschete_RF_AI_FPGA_Curriculum.tex) describe different stages of scope evolution | Are four planned tasks versus three deployed tasks, C3 removal versus deferral, and historical versus future deliverables labeled consistently? |

## 5. Execution order and dependencies

Do not begin with a repository-wide style rewrite. Resolve meaning and evidence first; apply presentation changes against the agreed content.

| Pass | Activities | Prerequisites | Exit artifact |
|---|---|---|---|
| 0. Baseline | Inventory authored/generated/historical assets, build routes, tools, evidence, and scope | None | Repository map and blocked-check list |
| 1. Contracts and claims | Establish wire/feature/data contracts; map headline claims to artifact revisions | Pass 0 | Contract register and claim-to-evidence matrix |
| 2. Technical verification | Review firmware, RTL, collection, ML evaluation, and live inference; run focused offline checks | Relevant contracts from Pass 1; ML requires dataset lineage first | Reproduced results and prioritized findings |
| 3. Curriculum and presentation | Audit all handouts, source listings, figures, terminology, and rendered outputs | Inventory first; final wording depends on Passes 1-2 | Complete document checklist and visual defect list |
| 4. Focused remediation | Make small, separately reviewable fixes; update dependent teaching material and evidence | Confirmed findings and agreed intended behavior | Linked changes and targeted regression results |
| 5. Release rehearsal | Repeat supported workflows from a clean environment; review the assembled package | Relevant fixes and documentation complete | Final disposition, limitations, and signoff |

Firmware and RTL review can proceed independently once their shared contract is established. Figure inventory and visual baseline work can begin while technical checks run. Model selection and live-quality claims cannot be signed off before dataset and sequence integrity are resolved.

For each pass, nominate one owner and a reviewer appropriate to the domain. Reserve hardware/toolchain access before scheduling physical checks; estimate execution effort after Pass 0 identifies actual blockers.

## 6. Detailed audit workstreams

### A. Repository structure, provenance, and build reproducibility

**Inputs:** [Repository overview](../README.md), [ignore rules](../.gitignore), [toolchain notes](../Code/STM32/TOOLCHAIN_CHECK.md), [firmware presets](../Code/Nucleo_RFM95_TargetA/CMakePresets.json), [simulator metadata](../Code/EngagementSim/pyproject.toml).

**Checks**

- [ ] Map every maintained executable, source project, input dataset, generated artifact, and published document to its owning workflow.
- [ ] Identify the active FPGA project/source set and distinguish it from loopback, ILA example, and archived lab variants.
- [ ] Record supported working directories, launch commands, required executables, Python dependencies, device support, and environment assumptions.
- [ ] Compare dependency declarations with actual imports across ML, collection, EDA, tools, and the simulator. Do not assume the simulator's dependency files cover the rest of the repository.
- [ ] Verify configured build backends and entry points rather than assuming a dependency installation proves the application is runnable.
- [ ] Check absolute paths in project files, manifests, testbenches, editor tasks, and instructions. Distinguish harmless historical provenance from paths required for execution.
- [ ] Compare tracked files with a fresh-checkout inventory. Identify locally available but unpublished inputs, ignored logs cited as evidence, and outputs that cannot be rebuilt.
- [ ] Establish whether source/PDF pairs, model artifacts, and archived bitstreams are intentionally versioned; document their regeneration and retention policy.
- [ ] Check that vendor licenses remain intact and that code, curriculum, paper, and third-party reference materials are distributed under their respective terms.
- [ ] Keep source papers excluded by the existing policy; do not redistribute third-party reference PDFs as audit outputs.

**Evidence and completion:** A newcomer-facing workflow map, dependency/toolchain matrix, and reproducibility blockers. Every supported workflow either works from a fresh checkout or lists a specific external prerequisite and acquisition procedure.

### B. Cross-domain interface and terminology consistency

**Inputs:** [Packet definitions](../Code/Nucleo_RFM95_TargetA/Core/Inc/lh1f_defs.h), [Threat firmware](../Code/Nucleo_RFM95_Threat/Core/Src/main.c), [packet parser](../Code/ingest_top/ingest_top.srcs/sources_1/new/pkt_parser.vhd), [feature extraction](../Code/ingest_top/ingest_top.srcs/sources_1/new/feature_extract.vhd), [reference pipeline](../Code/Tools/RefPipeline/ref_pipeline.py), [collector](../Code/Tools/CampaignCollect/collect.py), [paper](../ResearchPaper/FinalReport/Eschete_RF_AI_FPGA_Curriculum.tex).

**Checks**

- [ ] Create a contract table for the 32-byte radio packet, 43-byte forwarding frame, 32-byte feature record, collected CSV, merged CSV, and per-task model input.
- [ ] For every field record offset/name, width, signedness, byte order, unit/scale, valid range, producer, consumer, and owning lab stage.
- [ ] Reconcile DATA/ACK/PAUSE identifiers, modulation-code bit packing, beacon identifiers, payload length meaning, and reserved fields.
- [ ] Specify each CRC by polynomial, initialization, reflection, final XOR, protected bytes, and transmitted byte order. Verify names against behavior rather than relying on labels such as "ITU."
- [ ] Confirm known-vector results and nested CRC coverage across firmware, RTL, reference, collection, and live parsing. Record intentional differences in rejection policy.
- [ ] Check RSSI sign extension, quarter-dB SNR conversion, frequency-error units, timestamp units, and counter rollover.
- [ ] Define whether inter-arrival time is global or per emitter at each stage; distinguish first-frame/reset behavior from an actual zero interval.
- [ ] Trace the physical host data path, including the raw passthrough and BRAM readback. Do not equate transport through the FPGA with consumption of FPGA-computed features.
- [ ] Recalculate rate and latency arithmetic with UART framing included: at 115200 baud and 8N1, a byte occupies 10 bit-times and a 43-byte frame approximately 3.73 ms.
- [ ] Align terminology across docs: target/station/beacon/emitter, interceptor/Threat, decoded metadata versus derived features, clean/contended, simulation versus hardware.

**Evidence and completion:** One reconciled contract register with links to all implementations and document copies. Representative golden inputs produce the same decoded fields, and every intentional stage-specific difference is explicit.

### C. STM32 firmware quality and role consistency

**Inputs:** [Target A](../Code/Nucleo_RFM95_TargetA/), [Target B](../Code/Nucleo_RFM95_TargetB/), [Threat](../Code/Nucleo_RFM95_Threat/), [Module 1 handouts](../LessonPlans/Module%201/LabHandouts/), [validation history](../TestLog.md).

**Checks**

- [ ] Compare shared protocol/radio helpers across the three roles; separate legitimate role differences from accidental drift.
- [ ] Trace the DATA initiator, ACK responder, and interceptor state machines against the corresponding handout descriptions.
- [ ] Verify packet lengths, sequence association, duplicate handling, deadline arithmetic, reset/recovery, and bounded buffer use.
- [ ] Review interrupt/main-loop ownership, ring-buffer publication, DMA buffer lifetime, UART busy/error handling, overflow accounting, and recovery after transfer failure.
- [ ] Verify the documented USART3 NVIC fix in configuration, generated initialization, interrupt handlers, and DMA completion behavior.
- [ ] Cross-check radio configuration, self-reported SF, campaign labels, and claimed output-power settings. Distinguish an intended register setting from a measured RF outcome.
- [ ] Preserve the recorded +20 dBm anomaly as historical evidence; determine whether current firmware and instructions still reproduce it or describe a later correction.
- [ ] Confirm supported SF configurations separately from merely present SF11/SF12 campaign files.
- [ ] Reconcile pin assignments, clocks, UART baud, DMA channels, interrupt priorities, and board settings across configuration files, source, wiring figures, and handouts.
- [ ] Build all three active roles using documented presets; assess diagnostics in contributor-owned code separately from vendor diagnostics.
- [ ] In a disposable copy, verify that the documented CubeMX regeneration route preserves required custom behavior and does not erase fixes.

**Evidence and completion:** Role-difference matrix, build logs, and focused protocol/error-path checks. Shared behavior agrees, intended role differences are explained, and required fixes survive the documented build/regeneration workflow.

### D. FPGA RTL, simulation, and physical signoff

**Inputs:** [RTL and testbenches](../Code/ingest_top/ingest_top.srcs/), [capture fixtures](../Code/ingest_top/data/), [archived signoff](../Code/ingest_top/signoff_lh2h/), [reference pipeline](../Code/Tools/RefPipeline/ref_pipeline.py), [Module 2 handouts](../LessonPlans/Module%202/LabHandouts/).

**Checks**

- [ ] Inventory testbench files separately from scenario executions; reproduce the seven other testbench cases plus clean/mixed/corrupt end-to-end cases.
- [ ] Verify testbench top selection, language standard, termination behavior, runtime, file paths, and failure propagation.
- [ ] Compare all 256 feature-record rows against independently generated reference output for each recorded capture.
- [ ] Check that tests expose their failure conditions rather than merely printing PASS after an incomplete run.
- [ ] Review UART synchronization/reset, FIFO full/empty transitions, simultaneous reads/writes, registered-read latency, and parser backpressure.
- [ ] Check malformed length, each CRC failure, truncated frames, noise/re-synchronization, consecutive frames, and delimiter-like payload bytes.
- [ ] Review per-emitter state updates, signed arithmetic, timestamp/count rollover, first-frame initialization, and back-to-back access to the same record.
- [ ] Reconcile simulation reset behavior with inferred memory structure. A simulation workaround must not silently change the intended synthesized resource shape.
- [ ] Verify that ILA probes expose the signals the handouts claim to inspect; label constant/proxy probes honestly.
- [ ] Build the relevant debug and production configurations; record device, constraints, source revision, IP versions, and `g_DEBUG` value.
- [ ] Check setup/hold slack, unconstrained paths, clock definitions, CDC results, inferred latches, utilization, and power-estimate assumptions.
- [ ] Keep historical Module 2 signoff distinct from later-source signoff. Record any accepted resource deviation rather than silently rewriting history.

**Evidence and completion:** Reproducible simulation logs, zero-byte reference differences for the three canonical scenarios, and configuration-specific physical reports. For a configuration claiming the existing signoff envelope, require 100 MHz timing closure, nonnegative setup/hold slack, no unexplained unconstrained paths or CDC issues, and an explicit resource/power disposition.

### E. Acquisition, campaign metadata, and dataset integrity

**Inputs:** [Raw capture](../Code/Tools/RawCapture/raw_capture.py), [campaign collection](../Code/Tools/CampaignCollect/), [merge](../Code/Tools/CampaignCollect/merge_dataset.py), [EDA](../Code/Tools/EDA/), [validator](../Code/AIML/load_and_validate.py), [validation manifest](../Code/AIML/validation_manifest.json).

**Checks**

- [ ] Trace each merged row to its original campaign configuration, run, recorded input, and collection conditions.
- [ ] Distinguish requested ground truth from measured/self-reported values; retain mismatches as evidence instead of silently relabeling them.
- [ ] Test partial reads, serial timeouts/disconnects, corrupt frames, restart/re-synchronization, and truncated input using offline fixtures or a controlled serial substitute first.
- [ ] Check CSV column names/order, numeric types, null policy, units, timestamp basis, and explicit handling of unknown fields or malformed rows.
- [ ] Verify discovery excludes combined outputs, dry runs, and previously generated merged data.
- [ ] Validate deduplication keys against sequence rollover, resets, repeated runs, and legitimate repeated observations.
- [ ] Account for 2,200 collected, 2,197 merged, and 2,185 post-filter rows using row-level exclusion reasons, not just totals.
- [ ] Recompute campaign/class/regime counts and verify every label is present where the chosen evaluation policy requires it.
- [ ] Reconcile `clean`/`contended` labels with physical conditions; do not infer interference or geometry solely from a campaign name.
- [ ] Explicitly compare run-level split intent, row-level fallback behavior, validator expectations, and the split actually stored in the dataset.
- [ ] Tie validation output to an input hash and split-policy identifier. An earlier PASS must not authenticate a subsequently regenerated dataset.
- [ ] Reconcile missing campaigns and unexecuted configurations across the dataset, EDA plots, handouts, and paper.

**Evidence and completion:** Dataset lineage table, exclusion ledger, schema/range results, split-overlap report, and current validation disposition. Do not weaken the run-level integrity check merely to obtain a green result; resolve the policy or publish the limitation explicitly.

### F. ML methodology, evaluation, and artifact consistency

**Inputs:** [Preprocessing](../Code/AIML/preprocess.py), [baselines](../Code/AIML/baselines.py), [SVM](../Code/AIML/svm_train.py), [MLP](../Code/AIML/mlp_train.py), [CNN](../Code/AIML/cnn_train.py), [stratified analysis](../Code/AIML/stratified.py), [model selection](../Code/AIML/select_model.py).

**Checks**

- [ ] Verify feature selection, imputation if present, variance filtering, scaling, and label encoding use only the permitted training information.
- [ ] Reconcile per-task feature order, forbidden columns, class mappings, array shapes, source-row indices, and saved preprocessing metadata.
- [ ] Retain the SF frequency-error confounding caveat. Test proxy leakage as well as explicitly forbidden columns.
- [ ] Treat perfect beacon/packet scores in the DATA/ACK role-aliasing dataset as limited evidence, not proof of general emitter recognition.
- [ ] Audit CNN window membership, chronological ordering, run/emitter boundaries, target labeling, and padding before evaluating model quality.
- [ ] Quantify overlap of every window's constituent rows across train/validation/test, not only overlap of target-row indices.
- [ ] Check that hyperparameter search, early stopping, fine-tuning, and deployment selection do not use the reported test set as an independent validation set.
- [ ] If test data influenced model choice, label the existing estimate accordingly; plan genuinely held-out evaluation instead of claiming independence.
- [ ] Recompute accuracy, per-class results, confusion matrices, and interval calculations from identified predictions/labels where available.
- [ ] Evaluate whether correlated rows and overlapping windows undermine the independence assumptions of the reported Wilson intervals; qualify uncertainty rather than reporting false precision.
- [ ] Check class imbalance and sparse strata; report support counts and undefined metrics instead of success-shaped defaults.
- [ ] Verify regime-shift and fine-tuning results use the intended populations, disjoint adaptation/evaluation data, and documented geometry.
- [ ] Capture seeds, library versions, hardware/device, training configuration, dataset hash, and model/preprocessor hashes.
- [ ] Distinguish deterministic preprocessing checks from stochastic retraining. Agree on meaningful metric tolerances before reruns; do not demand identical neural-network weight files.
- [ ] Confirm the LoRa-only modulation task is consistently skipped, not represented by stale or misleading performance results.

**Evidence and completion:** Per-task lineage/evaluation cards and a leakage report. Reported results are either reproduced under a defensible evaluation protocol or clearly restricted as exploratory/historical results. Artifact and metric revisions cannot be mixed.

### G. Live inference and operational behavior

**Inputs:** [Inference library](../Code/AIML/inference.py), [live runner](../Code/AIML/live_inference.py), [deployment manifest](../Code/AIML/deployment_manifest.json), [LH4-H](../LessonPlans/Module%204/LabHandouts/LH4-H_Real_Time_Inference_and_Final_Pipeline.tex).

**Checks**

- [ ] Verify deployed choices load matching weights, architecture, feature order, scaler, encoder, and task definitions.
- [ ] Compare duplicated training/inference model definitions; determine whether a small shared definition would remove demonstrated drift without making imports execute training.
- [ ] Replay identical frames through collection/preprocessing and the live path; compare decoded values, scaled inputs, sequence tensors, and predictions.
- [ ] Check sequence isolation by emitter, stream restart, missing frames, timestamp rollover, warm-up, and transition between operating conditions.
- [ ] Verify missing artifacts, invalid duration/configuration, unknown model choices, malformed frames, and incompatible feature inputs produce explicit actionable failures or documented rejections.
- [ ] Distinguish an unsupported probability interface from a real prediction failure; do not hide unrelated exceptions.
- [ ] Check buffering, frame-loss accounting, logging overhead, clean shutdown, and stale/no-data behavior.
- [ ] Benchmark on a named host with warm-up and sample count recorded. Separate model-call time, all-task preprocessing/inference, serial transport, and full RF-to-result latency.
- [ ] Apply the existing 8 ms inference budget to an explicitly defined measurement interval; report median, p95, p99, and maximum instead of using median alone to imply a hard ceiling.
- [ ] Reassess the random-forest latency conclusion under the recorded implementation/environment before generalizing it to the model family.
- [ ] Verify live correctness against recorded ground truth, including all intended tasks and counts. A stream of plausible predictions or a fixed-SF run alone does not establish general accuracy.

**Evidence and completion:** Offline/live parity results, failure-path checks, and a scoped deployment benchmark. Any hardware demo states what was exercised and what remained untested.

### H. Curriculum accuracy, progression, and usability

**Inputs:** [Curriculum sequence](../LessonPlans/Curriculum_Sequence.tex), [all lesson plans](../LessonPlans/), [Module 5 specification](../LessonPlans/Module%205/Module5.tex), [TestLog](../TestLog.md).

**Checks**

- [ ] Build a complete matrix covering all five lesson plans and all 40 handouts; do not sign off the set based only on representative samples.
- [ ] For each handout record objective, prerequisites, starting state, required equipment/software, procedure, expected output, acceptance check, deliverable, and next consumer.
- [ ] Verify each module handoff: firmware to ingestion, ingestion to collection, dataset to preprocessing, artifacts to live inference, and validated system to Module 5.
- [ ] Check that code listings match the intended stage implementation. Mark excerpts as partial when they cannot be pasted or compiled independently.
- [ ] Reconcile duplicated handouts/listings, including copies embedded in project folders or the paper appendix.
- [ ] Verify commands, paths, filenames, working directories, COM-port examples, tool versions, and expected outputs using the supported environment.
- [ ] Preserve progressive learning steps: a Module 1 skeleton need not look like the final Module 3 design, but the transition must be explicit.
- [ ] Verify the four documented integration faults are reflected consistently in troubleshooting, corrected procedures, implementation status, and historical evidence.
- [ ] Distinguish planned capability from executed capability throughout: four tasks versus three deployable tasks, removed/deferred campaigns, and Module 5 specification versus completed validation.
- [ ] Ensure Module 5 prerequisites are achievable from the delivered Modules 1-4 subset, or state the additional collection/hardware work required.
- [ ] Evaluate workload and missing instructor knowledge against the stated four-session-per-module structure; identify tasks requiring additional equipment or elapsed runtime.
- [ ] Check that deliverables assess the stated learning objectives and cross-domain reasoning, not just whether a screenshot was submitted.
- [ ] Include practical failure recognition and recovery guidance where earlier execution exposed recurring setup mistakes.

**Evidence and completion:** A 40-handout completeness matrix and module handoff checklist. A new learner can identify the required starting state, execute the instructions, recognize success/failure, and produce the next stage's inputs.

### I. Document formatting, figures, terminology, and rendered quality

**Inputs:** [Preambles and module sources](../LessonPlans/), [shared glossary](../LessonPlans/glossary.tex), [template](../LessonPlans/Template/LP_Template.tex), [figure inventory](../FigList.txt), [paper](../ResearchPaper/FinalReport/), [slides](../Eschete_Presentation.pptx).

**Checks**

- [ ] Establish a small visual reference sheet: heading hierarchy, margins, fonts, colors, table style, listing style, captions, headers/footers, and info/warning/deliverable boxes.
- [ ] Compare all five handout preambles and the lesson-plan/template definitions. Identify accidental differences separately from justified document-type differences.
- [ ] Audit figure macro behavior before requesting new assets: unconditional placeholders, fallback placeholders, image search paths, and actual inclusion.
- [ ] Regenerate the figure inventory from current sources and compare it with available assets and the existing inventory.
- [ ] Assign each expected figure a state: present and correct, missing, suppressed, obsolete, deferred, or intentionally omitted.
- [ ] Check captions against the actual image, wiring, labels, board revision, operating condition, and software version.
- [ ] Verify diagrams consistently show the implemented data path and identify planned paths explicitly.
- [ ] Standardize units, numeric precision, symbols, acronyms, task/campaign names, lab identifiers, and capitalization.
- [ ] Verify glossary definitions, first-use expansion, links, citations, equation references, cross-document references, and bibliography entries.
- [ ] Reconcile build comments with actual glossary mode and the number of LaTeX passes required; do not assume one pass resolves references.
- [ ] Compile all publication-target documents in isolated output locations and inspect errors, unresolved references, missing assets, and layout warnings.
- [ ] Visually inspect rendered pages, not only build logs: clipped code, overflowing tables, orphan headings, blank pages, split deliverable boxes, and unreadable screenshots.
- [ ] Review every rendered document; inspect every flagged page and every figure/table/listing, using representative pages only to establish the initial style baseline.
- [ ] Compare committed PDFs with their source revision and build output. Review slide claims and figures against the final paper and evidence.

**Evidence and completion:** Figure/status inventory, documented style decisions, build logs, and page-specific visual findings. Release documents have no accidental placeholders, broken references, clipped content, or unexplained source/render mismatch. Deferred visuals must be explicit draft limitations, not silently counted as complete.

### J. Research claims, evidence packaging, and legacy boundaries

**Inputs:** [README](../README.md), [paper source](../ResearchPaper/FinalReport/Eschete_RF_AI_FPGA_Curriculum.tex), [TestLog](../TestLog.md), [signoff summary](../Code/ingest_top/signoff_lh2h/signoff_summary.md), [ML manifests](../Code/AIML/), [legacy simulator](../Code/EngagementSim/).

**Checks**

- [ ] Create a claim-to-evidence row for every headline number and major capability statement repeated in the overview, paper, curriculum, or slides.
- [ ] Record numerator/denominator, units, population, configuration, source revision, artifact hash, and calculation route for quantitative claims.
- [ ] Distinguish synthesis estimates from physical measurements, simulation agreement from hardware execution, and a working demo from a generalization result.
- [ ] Keep implementation validation separate from evidence of educational effectiveness; do not imply a cohort learning-outcomes study was conducted.
- [ ] Trace the four integration-fault narratives to original observations and clearly distinguish proposed fixes from executed/retested fixes.
- [ ] Preserve the stated limitations of campaign coverage, role/label aliasing, session confounding, geometry changes, and unexecuted Module 5 work.
- [ ] Verify comparisons with prior research describe differences in inputs, class counts, conditions, and evaluation methodology rather than implying direct equivalence.
- [ ] Confirm all cited logs, figures, captures, models, and reports are available in the release or have a stable documented retrieval/regeneration route.
- [ ] Reconcile the legacy simulator's local description with the root overview; do not present its simulated capabilities as measurements of the physical platform.
- [ ] Run the simulator's existing unit tests and a focused setup/launch check if it remains a supported deliverable. Do not require modernization merely because it is legacy.
- [ ] Define a minimal release manifest linking authored sources, datasets, model bundles, PDFs, firmware/FPGA outputs, licenses, and known limitations.

**Evidence and completion:** Claims matrix and release inventory. Every released claim is supported, qualified, corrected, or removed; unresolved empirical work is clearly future work.

## 7. Validation strategy and execution notes

### 7.1 Start with existing checks

| Layer | Existing starting point | Required result/evidence |
|---|---|---|
| Legacy simulator | `python -m unittest discover -s tests -v` from [the simulator folder](../Code/EngagementSim/) | Exit status and test results, kept separate from hardware claims |
| Firmware | Documented CMake Debug/Release presets in each active role | All three roles build; diagnostics reviewed |
| Reference pipeline | [Reference CLI](../Code/Tools/RefPipeline/ref_pipeline.py) and recorded captures | Generated reference dumps and exact comparison results |
| RTL | [Existing testbenches](../Code/ingest_top/ingest_top.srcs/sim_1/new/) and archived scenario list | All ten named verification cases accounted for |
| Dataset | [Nine-check validator](../Code/AIML/load_and_validate.py) | Results tied to the exact dataset; split-policy conflicts remain visible |
| ML | Existing manifests, arrays, model bundles, and training scripts | Consistent lineage and reproducible evaluation before expensive retraining |
| Deployment | Recorded-stream replay through the actual live parsing/inference path | Input/sequence/prediction parity and measured latency scope |
| Documents | Existing per-document build routes | Successful builds plus rendered-page review |

**These are proposed audit executions, not commands run while preparing this plan.** Several scripts overwrite manifests, arrays, logs, or datasets; run them only after preserving the baseline in a disposable copy or approved separate output workflow.

For the already-supported reference CLI, a Windows invocation can write outside the archived fixture directory:

```powershell
# Run from a disposable repository copy; create audit-output there first.
python .\Code\Tools\RefPipeline\ref_pipeline.py `
  --capture .\Code\ingest_top\data\capture_clean.bin `
  --out .\audit-output\ref_clean.txt
```

Compare generated output with the matching RTL dump, not merely with another Python-produced file. Repeat for mixed and corrupt captures using the recorded corruption seed/configuration.

### 7.2 Add only focused missing checks

After confirming a gap, prefer a small regression case in the existing test location or a narrowly scoped harness:

- Golden frames testing CRC coverage, signed decoding, SNR scaling, and field offsets.
- Serial chunking/restart cases that fail under lost partial reads or incorrect re-synchronization.
- Dataset examples exercising duplicate keys, missing labels, and run-level versus row-level split conflicts.
- Sequence membership cases proving whether a window crosses a split or emitter boundary.
- Offline/live comparisons using the same ordered frames and saved preprocessing.
- Artifact mismatch and invalid-input cases that require an explicit failure.
- Automated document link/asset checks where they replace repeated manual errors.

Do not add a blanket coverage target, a new linting ecosystem, or a repository-wide formatter as a substitute for these checks. If repeatable checks are later automated in CI, separate fast offline checks from optional toolchain/hardware jobs and report skipped hardware coverage explicitly.

## 8. Findings, prioritization, and remediation

### Severity

| Level | Meaning | Examples |
|---|---|---|
| P0 - Release blocker | Invalidates a central claim, breaks a required handoff, or creates a serious hardware-use hazard | Unsupported accuracy claim caused by confirmed evaluation leakage; instructions that cannot produce the required input |
| P1 - High | Material correctness, reproducibility, or instructional failure | Wrong units, stale manifest attached to new data, training/live input mismatch, required missing dependency |
| P2 - Medium | Important clarity, maintainability, or presentation defect | Unexplained stage drift, broken cross-reference, missing instructional figure, clipped listing |
| P3 - Low | Cosmetic or optional improvement with no effect on correctness or completion | Minor wording or spacing preference |

Assign severity from demonstrated impact, not from the subsystem name. A missing wiring figure can be more serious than a cosmetic image omission.

### Finding record

Each finding should contain:

| Field | Required content |
|---|---|
| ID and title | Stable identifier such as `AUD-001`; one specific issue |
| Category and severity | Workstream, P0-P3, and rationale |
| Evidence state | Observed, reproduced, failed, blocked, or deferred |
| Location/version | File and line, document page, artifact hash, commit/configuration |
| Expected versus actual | Agreed contract and observed divergence |
| Impact | Affected learners, workflows, claims, or outputs |
| Reproduction | Minimal inputs/commands and actual result |
| Proposed correction | Smallest adequate change and dependent documents/artifacts |
| Verification | Focused check that would fail before the correction and pass after it |
| Owner/disposition | Owner, reviewer, status, and justification for accepted limitations |

### Remediation rules

1. Confirm intended behavior before changing code or teaching content.
2. Group fixes by one contract or root cause, not by an opportunistic cleanup sweep.
3. Update implementation, corresponding listings/procedures, and dependent claims together.
4. Add focused regression evidence and rerun only directly affected checks first.
5. Invalidate or regenerate downstream artifacts when their source data/configuration changes.
6. Preserve historical results with their original context; publish new results separately.
7. Reopen a finding if the fix only hides a warning, relaxes a meaningful check, or leaves another consumer inconsistent.

## 9. Deliverables and exit criteria

The audit should produce the following logical deliverables. They may share one report or tracker; separate files are not required for every item.

1. Repository/source-of-truth map and reproducibility prerequisites.
2. Protocol, feature, and dataset contract register.
3. Claim-to-evidence matrix with artifact/version lineage.
4. Prioritized findings with reproduction and closure evidence.
5. Complete lesson-plan/40-handout checklist and module handoff matrix.
6. Figure inventory and rendered-document quality checklist.
7. Validation results grouped into reproduced, failed, blocked, and deferred checks.
8. Release-readiness summary with explicit limitations and follow-up owners.

### Completion gates

- [ ] All in-scope areas have a recorded disposition; none is silently omitted.
- [ ] Every interface field used by multiple domains has one agreed definition or an explicit stage-specific distinction.
- [ ] Headline claims map to identifiable evidence and the exact implementation/data revision.
- [ ] Dataset validation, split policy, model evaluation, and live sequence behavior are reconciled.
- [ ] Existing FPGA verification cases are reproducible, or their blockers and release impact are stated.
- [ ] Supported firmware/software build and launch routes work from a clean environment without undocumented workstation state.
- [ ] All five lesson plans and 40 handouts have completed content checks; release-target documents pass build and visual review.
- [ ] Required figures, links, glossary references, and code listings are usable; intentional deferrals are visibly labeled.
- [ ] No unresolved P0 findings remain for a release-ready designation. P1 findings are fixed or explicitly accepted with a defensible limitation and owner.
- [ ] Historical/deferred work is not represented as newly validated, and no archived evidence was silently overwritten.

An audit can be **complete with blockers**, but that is not the same as **release-ready**. If tools, hardware, evidence, or missing campaigns prevent a claim from being verified, the final report must preserve that uncertainty.

## 10. Recommended first execution slice

Start with the issues most likely to change the meaning of the published results:

1. Trace raw UART passthrough versus FPGA feature-record consumption end to end.
2. Reconcile the current dataset, row-level split fallback, validator, and archived validation manifest.
3. Inspect CNN window membership across splits and compare emitter grouping with live inference.
4. Tie FPGA signoff and ML metrics to exact source/data/configuration revisions.
5. Reconcile executed versus planned curriculum scope and inventory suppressed/missing figures.

Only after these questions are resolved should the bulk formatting pass and final publication refresh proceed. This ordering avoids polishing an internally inconsistent account.