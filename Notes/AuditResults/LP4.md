# Module 4 Lesson Plan - Consistency and Quality Audit

**Date:** 2026-12-17  
**Baseline:** Repository commit `a880969`, with the existing working-tree documents.  
**Primary source:** [Module4.tex](../../LessonPlans/Module%204/Module4.tex)  
**Companion report:** [Module 4 lab-handout results](LH4.md)

## 1. Overall assessment

Module 4 has a useful progression: validate data, establish classical baselines, compare neural models, examine operating conditions, and deploy selected models. The explicit attention to leakage, uncertainty, and simpler alternatives is educationally valuable.

The current lesson plan does not consistently match the implemented experiment:

- It mixes a four-task, eight-feature design with a three-task deployment using task-specific feature counts.
- It describes a different CNN architecture and preprocessing contract from the handouts.
- Independence guarantees conflict with the actual split, cross-validation, and sequence construction.
- Some expected scientific outcomes are mandatory acceptance criteria despite contrary archived results.
- The live experiment, latency definition, and evidence requirements need reconciliation.
- A central feature-selection table is clipped in the rebuilt PDF.

**Recommendation:** Resolve the evaluation and training/live input contracts before interpreting the reported accuracy as independent generalization evidence. Preserve existing results as historical evidence; do not silently replace them while correcting the method.

### Method and limits

- Read the complete lesson plan, all eight handouts and their listings, and the shared preamble.
- Inspected the relevant preprocessing, training, stratification, selection, and inference implementations, plus JSON manifests and numeric array artifacts.
- Built all nine documents in isolated output with automatic package installation disabled.
- Executed bounded checks using the selected Python interpreter: validation functions, preprocessing replay in memory, sequence membership/reconstruction, proxy-label identities, cross-validation membership, rubric arithmetic, and selected listing behavior.
- Loaded numeric arrays with `allow_pickle=False`. Did **not** deserialize saved model/preprocessor pickles or PyTorch checkpoints, retrain classifiers, run live inference, use hardware, or remeasure latency.
- Visually inspected lesson-plan PDF page 30 and LH4-H PDF page 11; this was not a full-page visual signoff.
- Did not change teaching sources, implementation, training artifacts, datasets, manifests, or existing PDFs.

**Evidence labels:** "Observed" identifies source/artifact inspection. "Reproduced" identifies an executed offline check. Recorded accuracy and latency remain historical values, not new prediction or timing measurements.

**Priorities:** P1 = affects reproducibility, required behavior, or validity of evaluation; P2 = substantive clarity/presentation issue; P3 = optional polish.

## 2. Strengths and reproduced evidence

- All nine documents built successfully. The lesson plan produced **36 pages**.
- The existing preprocessing class, run only in memory on the saved merged CSV, reproduced all **12 feature matrices and 12 label arrays exactly**.
- Training matrices satisfy the stated scaling tolerance: maximum absolute mean approximately `2.0e-8`; maximum standard-deviation error approximately `1.2e-7`.
- Saved CNN target-row indices match the documented grouping order. Reconstructing sequence values from the saved row matrices agrees within `1e-6`; maximum difference was below `3.9e-7`, not evidence of a substantive artifact mismatch.
- The actual Wilson helper calculates the reported SF intervals consistently.
- Recomputing the weighted selection scores from archived manifests/latencies gives **zero score difference** and the same choices: **CNN for SF, SVM for beacon and packet type**.
- Single-class modulation and missing distance variation are explicitly skipped in several handouts. Those honest limitations should be carried through all objectives and deliverables.

Reproducible artifacts are a positive result, but they do not by themselves establish an independent evaluation protocol.

## 3. Prioritized findings

### LP4-01 - Entry requirements and assessed task scope exceed the delivered dataset

**Priority:** P1  
**Evidence:** Observed and reproduced inventory.

[The prerequisites](../../LessonPlans/Module%204/Module4.tex#L176) require at least 2,500 observations across C1-C5. The saved input has **2,197 rows**, four SF classes, one modulation class, and no C3/C4 observations. Preprocessing retains **2,185 rows**, split **1,529 / 329 / 327**.

The objectives, schedule, rubric, and [Module 5 handoff](../../LessonPlans/Module%204/Module4.tex#L1205) repeatedly require four trained/deployed tasks. [LH4-H](../../LessonPlans/Module%204/LabHandouts/LH4-H_Real_Time_Inference_and_Final_Pipeline.tex#L19) correctly specifies three deployed tasks because modulation is LoRa-only.

The existing nine-check gate also fails the current dataset's run-overlap check, while the archived validation manifest describes an earlier split.

**Improvement:** Define the current baseline explicitly: four configured task definitions, three nontrivial trained/deployed tasks, and one documented skip. Reconcile the input threshold and validation waiver/status policy rather than treating artifact presence as proof that the entry gate passed.

**Closure check:** A learner using the delivered input can satisfy the stated baseline without inventing classes, silently waiving independence, or producing a meaningless modulation classifier.

### LP4-02 - The preprocessing narrative describes fields and transformations absent from the actual input

**Priority:** P1  
**Evidence:** Observed against the CSV and producer/consumer code.

[The sentinel section](../../LessonPlans/Module%204/Module4.tex#L257) describes FPGA `0xFFFFFFFF` inter-arrival sentinels and dropping rows where `obs_count == 1`. The CSV has no `obs_count` or RSSI-delta column. [The actual preprocessor](../../Code/AIML/preprocess.py#L57) filters `inter_arrival_ms > 0`, removing 12 rows.

[The signed-field section](../../LessonPlans/Module%204/Module4.tex#L277) correctly says not to decode signed values again, but [the pipeline diagram](../../LessonPlans/Module%204/Module4.tex#L394) still says "Decode Signed Fields."

The input comes from host decoding of raw forwarding frames, not serialized FPGA feature rows. [The live architecture text](../../LessonPlans/Module%204/Module4.tex#L831) acknowledges that, while the introduction and final diagram continue to call it FPGA feature export.

**Improvement:** Align the narrative with the actual 23-column dataset and its host-side derivations. Separate implemented first-row handling from an optional FPGA sentinel design. Label the signed-field step as validation, not another conversion.

**Closure check:** Every preprocessing operation has an actual input column, documented producer, and measurable row/value effect.

### LP4-03 - The lesson plan specifies a different CNN and model-input contract

**Priority:** P1  
**Evidence:** Observed; saved shapes verified.

[The CNN section](../../LessonPlans/Module%204/Module4.tex#L697) convolves along an eight-element feature vector shaped `(B, 1, 8)`. [LH4-F](../../LessonPlans/Module%204/LabHandouts/LH4-F_CNN_and_Sim_to_Real.tex#L151) and [the implementation](../../Code/AIML/cnn_train.py#L64) instead consume eight observations from one emitter, shaped `(B, 8, F)` and transposed to `(B, F, 8)`.

This changes the scientific question: local relationships between different features are not the same as temporal relationships between successive packets.

The actual retained dimensions are:

| Task | Features | Classes | CNN input |
|---|---:|---:|---|
| SF | 5 | 4 | `(B, 8, 5)` |
| Beacon | 6 | 2 | `(B, 8, 6)` |
| Packet type | 6 | 2 | `(B, 8, 6)` |
| Modulation | 6 | 1 | Training skipped |

The [MLP table](../../LessonPlans/Module%204/Module4.tex#L649), [multi-task diagram](../../LessonPlans/Module%204/Module4.tex#L934), and final "shared scaler" handoff also retain fixed/shared assumptions that disagree with per-task preprocessing.

**Improvement:** Make the temporal model the stated baseline, or clearly label the feature-axis version as a separate optional experiment. Specify each axis, task-specific feature order, scaler, history key, padding policy, and class encoding.

**Closure check:** The lesson plan, handouts, saved shapes, inference inputs, and architecture explanation all describe the same model.

### LP4-04 - The stated held-out evaluation is compromised by run and sequence overlap

**Priority:** P1  
**Evidence:** Reproduced on the actual dataset and saved sequence indices.

The [evaluation objective](../../LessonPlans/Module%204/Module4.tex#L157) promises leakage avoidance. The saved dataset instead places all ten run IDs in multiple partitions.

The CNN compounds that overlap by constructing histories before partitioning and assigning each window only its target row's split:

- **1,387 of 1,529 training windows** contain validation or test observations.
- **326 of 329 validation observations** occur in training-window inputs.
- **325 of 327 test observations** occur in training-window inputs.

This is exposure of held-out observations as training context; it does not mean the test labels were directly passed as training targets. It nevertheless contradicts the claimed isolation.

[LH4-G](../../LessonPlans/Module%204/LabHandouts/LH4-G_Performance_vs_Condition_Analysis.tex#L19) incorrectly calls the row-level fallback a leakage guard.

**Improvement:** Choose the deployment-relevant independence unit first, split independent runs/groups before sequence construction, and assert disjoint constituent observations where required. If the historical experiment is retained, identify it as a correlated within-session comparison rather than independent-run generalization.

**Closure check:** Membership tests prove the chosen isolation guarantee, and revised performance is evaluated under that declared protocol. This audit did not estimate how much accuracy would change.

### LP4-05 - Tuning, comparison, and final selection use inconsistent dataset roles

**Priority:** P1  
**Evidence:** Observed; cross-validation membership reproduced.

[The schedule](../../LessonPlans/Module%204/Module4.tex#L203) describes validation-set grid search. [The evaluation protocol](../../LessonPlans/Module%204/Module4.tex#L579) instead requires training-only CV and says the validation set is not for hyperparameter selection.

[RF](../../Code/AIML/baselines.py#L145) and [SVM](../../Code/AIML/svm_train.py#L104) concatenate train and validation for CV/refitting. Neural models optimize on training rows with validation early stopping. That difference can be legitimate, but it is not the single protocol currently described.

The CV folds are also not run-disjoint: shared run counts are **5, 6, 6, 5, and 10** across the five folds. Scaling is performed before the CV split rather than being refit inside each fold.

Finally, [the selection rubric](../../LessonPlans/Module%204/Module4.tex#L1003) uses test accuracy and test-derived robustness to choose the deployment model, conflicting with the "evaluate once" account of an untouched final test.

**Improvement:** Define development, tuning, early-stopping, model-selection, and final-reporting populations explicitly. Fit preprocessing within grouped CV where that guarantee is intended. Reserve a final independent evaluation or qualify the existing selected-model estimate.

**Closure check:** The same data-role diagram explains every script and the final reported result; test-derived model choice is not described as untouched final evaluation.

### LP4-06 - Forbidden-column rules leave deterministic answer proxies

**Priority:** P1  
**Evidence:** Reproduced without training a model.

[The feature rules](../../LessonPlans/Module%204/Module4.tex#L301) remove the direct target field but retain:

- `pkt_type` for emitter identification.
- `beacon_id` for packet-type classification.

On all **327 retained test rows**, `label_beacon == pkt_type + 1` and `label_pkt == beacon_id - 1`. The archived RF importance ranks those retained proxy fields first.

The forbidden-only logistic-regression exercise is a positive control demonstrating that excluded fields can reveal a label. It does not prove that retained fields are safe or that the list is complete.

**Improvement:** Distinguish role/metadata classification from RF fingerprint inference. Audit deterministic proxies and session correlations, and collect roles/classes that can vary independently before claiming broader identification ability.

**Closure check:** The experiment's stated learning target cannot be recovered trivially from a retained protocol-role alias, or that limitation is explicitly the subject of the lesson rather than evidence of general classifier skill.

### LP4-07 - The interval formula is not Wilson, and row dependence is not accounted for

**Priority:** P2  
**Evidence:** Observed formula mismatch; actual helper checked.

[The lesson-plan formula](../../LessonPlans/Module%204/Module4.tex#L585) is the symmetric normal/Wald approximation, not the Wilson interval named in the preceding sentence.

For 327/327 correct:

```text
Displayed normal formula: [1.0000, 1.0000]
Actual Wilson helper:    [0.9884, 1.0000]
```

The handout/helper implementation is correct for the stated binomial calculation. However, correlated runs and overlapping windows mean that row count alone is not the number of independent experimental observations. Confidence-interval overlap also does not establish equivalence between models.

**Improvement:** Use the actual Wilson formula/helper and explain its assumptions. Distinguish descriptive row-level intervals from uncertainty across independent sessions; use an appropriate grouped/paired evaluation when making comparative claims.

**Closure check:** The equation, code, and reported interval agree, and the independence assumptions are stated alongside the metric.

### LP4-08 - The operating-condition exercise prescribes an outcome and causal explanation not established by the experiment

**Priority:** P1  
**Evidence:** Observed and reproduced manifest arithmetic.

[The protocol](../../LessonPlans/Module%204/Module4.tex#L749) requires recovery of at least half the gap and [expects a moderate 5-20% drop](../../LessonPlans/Module%204/Module4.tex#L754).

The archived SF result is:

| Metric | Recorded value |
|---|---:|
| Clean-to-clean | 0.977778 |
| Clean-to-contended | 0.000000 |
| Gap | 0.977778 |
| Fine-tuned contended accuracy / recovery | 0.303922 |
| Half-gap requirement | 0.488889 |

The requirement was not met. Other interpretation limits are material:

- The "clean-only" model reuses scaling fitted on clean and contended training rows.
- Clean test covers four SF classes; contended test covers SF7 only.
- Beacon/packet tasks introduce previously absent classes across regimes.
- [The project log](../../TestLog.md#L1114) identifies changed geometry as the historical explanation rather than the prescribed contention mechanism.

**Improvement:** Grade a correctly executed and critically interpreted experiment, not a guaranteed recovery fraction. Match label populations and acquisition conditions for a specific shift hypothesis, and name target-domain preprocessing access explicitly.

**Closure check:** The report distinguishes observation, hypothesis, confounding, and adaptation assumptions; a failed recovery hypothesis is retained as a valid result.

### LP4-09 - The data do not support the requested low-SNR classification floor

**Priority:** P2  
**Evidence:** Reproduced test-set stratification.

[The lesson plan](../../LessonPlans/Module%204/Module4.tex#L775) proposes broad SNR bands down to -20 dB and [requires an 80% classification floor](../../LessonPlans/Module%204/Module4.tex#L796). Actual retained test SNR is only **9.0-14.25 dB**.

The implementation uses quantiles instead, with bucket counts **47, 0, 102, 97, 81** because a quantile boundary repeats. The lower populated buckets are entirely SF7, while the highest is dominated by SF8-SF10. Accuracy differences therefore mix operating condition and class composition.

Distance is constant and correctly skipped by the implementation.

**Improvement:** State the measured support range and bucket construction. Report unavailable floors as "not established," include per-class support, and avoid attributing a class-mixture effect solely to SNR.

**Closure check:** Every curve and threshold claim is supported by observations in the relevant range and population; empty buckets are explicit.

### LP4-10 - Live inference and its assessment do not preserve one input/measurement contract

**Priority:** P1  
**Evidence:** Observed; buffer behavior reproduced on a constructed alternating-emitter stream.

Training keeps histories per run/emitter, but [the live runner](../../Code/AIML/live_inference.py#L94) keeps one buffer per task. With alternating emitters, the live history mixes both stations; it is not the CNN input defined in LH4-F.

Other inconsistencies:

- [The latency protocol](../../LessonPlans/Module%204/Module4.tex#L978) starts after frame reception; actual timing starts after parsing and sequence-buffer updates.
- The 996 ms initiator-cycle calculation is not the minimum spacing between DATA and ACK arrivals.
- [The SF-change exercise](../../LessonPlans/Module%204/Module4.tex#L971) changes only Target A, omitting compatible receiver/responder settings.
- The lesson plan calls for a 60-second changed-condition demo, LH4-H calls for five minutes, and [the archived logged demonstration](../../TestLog.md#L1275) is a three-minute fixed-SF7 run. The log notes a prior unarchived five-minute run.
- Several passages require four parallel predictions, while the deployed engine runs three selected tasks sequentially.

**Improvement:** Define one offline/live sequence contract, coordinated hardware reconfiguration, one latency interval, and explicit demo variants/durations. Separate an optional hardware exercise from mandatory assessment and distinguish a fixed-condition demo from transition testing.

**Closure check:** The same ordered observations produce matching offline/live input tensors, and the archived demo proves the specific duration, conditions, and metrics claimed.

### LP4-11 - The feature-selection table is unusable in the rebuilt PDF

**Priority:** P1  
**Evidence:** Reproduced build warnings and visual inspection.

[The table source](../../LessonPlans/Module%204/Module4.tex#L310) uses unbounded columns for long feature names, leaving the rationale column too narrow. The clean build reports:

```text
X Columns too narrow (table too wide)
Float too large for page by 466.57047pt
```

On **PDF page 30, printed page 26**, the rationale descends in a narrow column beyond the page, and the complete task table is not visible. The build emitted **70 overfull-box warnings**, many from this shared table problem rather than independent defects.

**Improvement:** Use bounded wrapping columns or a per-task list that can break across pages. Review the rendered result; a successful LaTeX exit is not sufficient.

**Closure check:** All task labels, forbidden features, and rationales are legible and complete in the released PDF.

## 4. Additional consistency and teaching improvements

| Area | Evidence / opportunity | Improvement |
|---|---|---|
| Required outputs | [The report requirements](../../LessonPlans/Module%204/Module4.tex#L620) require macro-F1/confusion matrices across families; supplied scripts primarily report accuracy, with SVM-specific classification plots | Supply the missing evaluation steps or mark additional outputs as learner implementation work |
| Plot claims | [Wilson error bars are required](../../LessonPlans/Module%204/Module4.tex#L793); the stratified implementation stores bounds but draws lines without those bars | Render uncertainty or state clearly where it is available |
| Pipeline API | [The exercise](../../LessonPlans/Module%204/Module4.tex#L419) names `get_task_data`, `emitter`, and configurable scaler/regime arguments | Align with the actual `Preprocessor`, `beacon` task key, and saved-array workflow |
| Input dimensions | MLP/input diagrams use eight fixed features | Use `F_task` and derive values from the preprocessing manifest |
| Model output | Architecture tables say Dense + Softmax while training uses logits with `CrossEntropyLoss` | Distinguish training logits from inference probabilities to prevent double-softmax implementations |
| Baseline expectations | Six balanced SF classes and two modulation classes are used as current examples | Label them hypothetical; use current class counts for the baseline report |
| Model-family conclusions | Expected RF/NN winners are prescribed before the evidence is considered | Grade justified comparison, uncertainty, and suitability, not a predetermined winning family |
| Selection evidence | Median latency is scored, but p99 is described as the deployment constraint | State eligibility/waiver rules before ranking and benchmark the selected mixed-task pipeline |
| Live evidence | Predictions alone do not preserve paired truth, sequence identity, or dropped-frame counts | Log the inputs/identifiers needed for a reproducible accuracy calculation |
| Artifact lineage | Manifests contain historical workstation/log paths but no full input/model fingerprint chain | Record dataset, preprocessing, model, and evaluation revision identities and tested runtime versions |
| Shared scaler | [The final handoff](../../LessonPlans/Module%204/Module4.tex#L1212) says four task models plus a shared scaler | Describe the three deployed choices and per-task scaler/encoder bundles |
| Physical-field naming | `payload_len` still repeats the upstream TX-power-byte mislabeling | Resolve the shared contract identified in the Module 3 audit; it is dropped as constant in the current model matrices |
| Build guidance | Source comments still call for an external glossary pass despite no-index glossary configuration | Publish one tested build command and a separate visual-review gate |

## 5. Suggested assessment and handoff gates

1. **Dataset gate:** exact input hash, current validation result/waivers, feasible independent split, explicit class support.
2. **Preprocessing gate:** named fields, task-specific features/classes, train-only fitting, observed filtering counts, saved-array replay.
3. **Evaluation gate:** disjoint run/window membership where required, fold-local preprocessing, explicit data roles, truthful uncertainty.
4. **Comparison gate:** common populations or clearly stated differences; no deterministic answer proxies disguised as RF inference.
5. **Deployment gate:** offline/live tensor parity, compatible hardware configuration, actual live-schema validation, selected-pipeline timing, paired prediction/truth evidence.

The cleanest teaching improvement is to require a short "what this result does not establish" statement with each metric: a reproducible score need not be an independent score; a fixed-SF demo need not demonstrate transitions; a high-SNR slice does not establish a low-SNR operating floor.

## 6. Validation record and correction order

| Check | Result |
|---|---|
| Complete source review | Lesson plan, eight handouts, shared preamble |
| Fresh PDF builds | **9/9 completed** |
| Preprocessing replay | **24 saved arrays reproduced exactly** |
| CNN sequence reconstruction | Nine sequence arrays agree within `1e-6`; target indices exact |
| Training windows containing held-out observations | **1,387 / 1,529** |
| Test observations present in training context | **325 / 327** |
| Current data integrity | Run-overlap check fails |
| Rubric recomputation | All scores exact; same three deployed choices |
| Visual review | Feature table and final-handout checklist clipping confirmed |
| New classifier training, model loading, hardware, latency benchmark | Not performed |
| Fixes applied | None |

**Recommended order**

1. Resolve split/window independence and protocol-label proxies.
2. Align the preprocessing/CNN/live input contracts.
3. Repair stale executable handout listings and dependency handoffs.
4. Define a defensible tuning/selection/final-evaluation protocol.
5. Reframe shift/robustness expectations around supported evidence.
6. Align deployment timing/logging and artifact lineage.
7. Fix the clipped table and perform a fresh-learner walkthrough.

**Audit disposition:** This first Module 4 consistency/quality pass is complete. Findings remain open; historical model accuracy and live performance were not recertified.
