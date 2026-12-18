# Module 4 Lab Handouts - Consistency and Quality Audit

**Date:** 2026-12-17  
**Baseline:** Repository commit `a880969`, with the existing working-tree documents.  
**Scope:** LH4-A through LH4-H and their shared preamble.  
**Companion report:** [Module 4 lesson-plan results](LP4.md)

## 1. Overall assessment

The handouts contain a substantial runnable implementation and useful historical artifacts. The saved preprocessing arrays are reproducible, and the recorded deployment choices follow the implemented rubric.

The most important issues are methodological and integration-related:

- Current validation fails, yet downstream artifact consumption does not establish a current passed gate.
- CNN training histories include observations assigned to validation/test.
- The live CNN history mixes emitters that training keeps separate.
- The comparison protocol uses correlated CV folds and reuses test results for model selection.
- Several handout listings omit fixes already present in the maintained scripts, including missing alignment outputs, unsafe training imports, and deployment bootstrap/helper code.

**Recommendation:** Correct these contracts before relying on new accuracy comparisons or promoting the live pipeline as equivalent to offline evaluation. Preserve the current artifacts as a named historical experiment.

### Method and limits

- Read every Module 4 handout, including its code listings, plus the lesson plan and preamble.
- Inspected relevant implementation files, JSON manifests, numeric array artifacts, and selected historical evidence.
- Built all nine documents in isolated output with automatic package installation disabled.
- Executed selected definitions/expressions in isolated in-memory checks rather than importing training scripts.
- Read numeric arrays with `allow_pickle=False`; did not deserialize `.pkl` or `.pt` files.
- Rebuilt preprocessing transforms in memory, but did **not** train/retrain classifiers, run live inference, access hardware, or remeasure latency.
- Existing sources, artifacts, data, manifests, and PDFs were preserved. Only the two new reports were added to the repository.

**Priorities:** P1 = affects execution or validity of required evidence; P2 = substantive consistency/clarity/presentation issue; P3 = optional polish. Reproduced checks are distinguished from static observations and historical reported results.

## 2. Coverage and build results

Build environment: **MiKTeX-pdfTeX 4.19 / MiKTeX 24.4**. Builds used `latexmk -pdf -cd -interaction=nonstopmode -halt-on-error -file-line-error`, isolated output, and `pdflatex -disable-installer %O %S`.

| Handout | Source review | Fresh PDF | Pages | Overfull boxes | Main review focus |
|---|---|---|---:|---:|---|
| [LH4-A](../../LessonPlans/Module%204/LabHandouts/LH4-A_Dataset_Loading_and_Validation.tex) | Complete | Passed | 9 | 1 | Validation contract and current evidence |
| [LH4-B](../../LessonPlans/Module%204/LabHandouts/LH4-B_Preprocessing_and_Feature_Selection.tex) | Complete | Passed | 8 | 1 | Feature/label provenance, preprocessing, leakage |
| [LH4-C](../../LessonPlans/Module%204/LabHandouts/LH4-C_Baselines_and_Random_Forest.tex) | Complete | Passed | 8 | 1 | Training populations and CV |
| [LH4-D](../../LessonPlans/Module%204/LabHandouts/LH4-D_SVM_and_Feature_Importance.tex) | Complete | Passed | 9 | 0 | CV, model interpretation, report output |
| [LH4-E](../../LessonPlans/Module%204/LabHandouts/LH4-E_MLP_Classifier.tex) | Complete | Passed | 10 | 0 | Early stopping, calibration, seed/evaluation roles |
| [LH4-F](../../LessonPlans/Module%204/LabHandouts/LH4-F_CNN_and_Sim_to_Real.tex) | Complete | Passed | 13 | 0 | Sequence isolation and shift experiment |
| [LH4-G](../../LessonPlans/Module%204/LabHandouts/LH4-G_Performance_vs_Condition_Analysis.tex) | Complete | Passed | 9 | 0 | Alignment, import side effects, stratification |
| [LH4-H](../../LessonPlans/Module%204/LabHandouts/LH4-H_Real_Time_Inference_and_Final_Pipeline.tex) | Complete | Passed | 12 | 4 | Selection, deployment contract, live parity |

The lesson plan also built, producing 36 pages. **9/9 documents completed**, with no final undefined-reference summaries. The handouts contain **no explicit `labfigure`/`includegraphics` references**, so missing referenced image assets are not a finding for this set.

## 3. Reproduced artifact baseline

### 3.1 Dataset and preprocessing

| Property | Result |
|---|---|
| Saved merged rows | 2,197 |
| Rows retained by `inter_arrival_ms > 0` | **2,185** |
| Filtered rows | 12 |
| Train / validation / test | **1,529 / 329 / 327** |
| SF features / classes | **5 / 4** |
| Beacon features / classes | **6 / 2** |
| Packet features / classes | **6 / 2** |
| Modulation features / classes | **6 / 1**, model training skipped |
| Retained SF test counts | SF7: 237; SF8/SF9/SF10: 30 each |
| Retained beacon/type test counts | Beacon 1/DATA: 296; Beacon 2/ACK: 31 |

Executing only the actual preprocessing definitions in memory reproduced all **12 feature matrices and 12 label arrays exactly**, with maximum numeric difference `0.0`. No save method or classifier training was invoked.

Saved training matrices had maximum absolute mean approximately `1.996e-8` and maximum standard-deviation error `1.192e-7`, comfortably within the handout's `1e-4` tolerance.

### 3.2 CNN membership and reconstruction

| Check | Result |
|---|---:|
| Training windows containing validation/test observations | **1,387 / 1,529** |
| Validation observations appearing in training-window inputs | **326 / 329** |
| Test observations appearing in training-window inputs | **325 / 327** |
| Validation windows containing training observations | 328 / 329 |
| Test windows containing training observations | 324 / 327 |

All nine saved target-index arrays match the reconstructed grouping order exactly. All nine sequence arrays agree with reconstruction from saved row matrices within `rtol=1e-6, atol=1e-6`; maximum absolute difference is below `3.9e-7`.

The small float differences are not reported as a substantive artifact mismatch. The constituent-row overlap is independently established by the matching indices and reconstruction.

### 3.3 Historical metrics and selection

These are values read from manifests, not newly measured model predictions:

| Model | SF correct / total | Recorded SF accuracy |
|---|---:|---:|
| RF | 316 / 327 | 0.966361 |
| SVM | 315 / 327 | 0.963303 |
| MLP | 316 / 327 | 0.966361 |
| CNN | 322 / 327 | 0.984709 |

All four model families report 327/327 for beacon and packet type. Deterministic retained-field proxies recover both labels on all 327 test rows without a classifier.

The exact selection function, supplied archived metrics and latencies, reproduces every recorded weighted score with **zero difference** and chooses:

```text
sf: CNN
beacon: SVM
pkt: SVM
```

### 3.4 Evidence fingerprints

SHA-256:

- [Merged dataset](../../Code/Tools/CampaignCollect/merged_dataset.csv): `2bbc9a84dd095f902ecf2790eaf07339c836f1046c8d2631f00fd3d1301a1b06`
- [Preprocessing manifest](../../Code/AIML/preprocess_manifest.json): `427b3d518a913345ff577237eddf05ce74b6db7b4a559c0bba6565211a4ccd73`
- [CNN manifest](../../Code/AIML/cnn_manifest.json): `e3e9097f8d7db3cd8297f7a542411490e56fac9935f28c6d6a4a3e69aafd5407`
- [Deployment manifest](../../Code/AIML/deployment_manifest.json): `c394d7db7ff28038fc3b2794f7731f2ae644d015937c51ee2645f70dee85f781`

## 4. Prioritized findings

### LH4-01 - The required validation gate is currently failed, but artifact presence can bypass that fact

**Priority:** P1  
**Evidence:** Reproduced.

[LH4-A](../../LessonPlans/Module%204/LabHandouts/LH4-A_Dataset_Loading_and_Validation.tex#L9) requires validation before preprocessing. Executing the exact existing checks on the saved merge returns normally for checks 1-8 and **fails check 9** because all ten run IDs span partitions.

The archived [validation manifest](../../Code/AIML/validation_manifest.json) describes the earlier 1,700/200/297 split. [Preprocessing](../../Code/AIML/preprocess.py#L51) checks CSV existence but does not verify a current validation result or input hash.

This carries forward the [Module 3 lineage/split findings](LH3.md); it is now a concrete entry-gate problem for Module 4.

**Improvement:** Tie gate status and any explicit waiver to the exact dataset revision. Downstream scripts should distinguish a current pass, an acknowledged experimental limitation, and stale evidence.

**Closure check:** Changing the dataset invalidates its previous certification, and a failed/waived independence check cannot be silently represented as a clean pass.

### LH4-02 - All nine checks can pass an invalid partition vocabulary

**Priority:** P1  
**Evidence:** Reproduced on a constructed copy of the data.

[The integrity check](../../Code/AIML/load_and_validate.py#L160) tests run overlap, but neither it nor the other checks requires the split values to be `train`, `val`, and `test`, or requires nonempty partitions.

Replacing the split column with the typo **`trian`** made all nine exact check functions return normally, despite there being no usable training/validation/test partition.

**Improvement:** Validate permitted split names, required populations, per-task class support, and group overlap as separate properties. Distinguish warning/skip/waiver results from passed checks in the manifest.

**Closure check:** Invalid labels, empty required partitions, and impossible task class coverage fail the entry contract before a successful validation manifest is written.

### LH4-03 - The forbidden-only sanity check does not prove retained features are leakage-free

**Priority:** P1  
**Evidence:** Reproduced deterministic proxies; source interpretation observed.

[LH4-B](../../LessonPlans/Module%204/LabHandouts/LH4-B_Preprocessing_and_Feature_Selection.tex#L260) treats high forbidden-only accuracy as proof the list is correct and says a result below 0.95 means it is incomplete.

That is a positive control, not a completeness test. High accuracy on excluded fields says nothing about retained proxies; lower accuracy can reflect sample support or the chosen classifier rather than a missing forbidden field.

Current retained features demonstrate the gap:

```text
label_beacon = pkt_type + 1   on 327/327 test rows
label_pkt    = beacon_id - 1  on 327/327 test rows
```

Both proxy fields are retained for the corresponding tasks and rank first in archived RF importance.

**Improvement:** Audit retained features for deterministic target relationships and run/session confounding. Explicitly label the current beacon/packet result as role-alias classification until independent role/class combinations are collected.

**Closure check:** A high positive-control score is not used to certify the remaining matrix, and the reported task matches what the model could actually learn.

### LH4-04 - CV is neither run-independent nor consistent with the lesson plan's training-only protocol

**Priority:** P1  
**Evidence:** Observed; actual fold membership reproduced.

[LH4-C](../../LessonPlans/Module%204/LabHandouts/LH4-C_Baselines_and_Random_Forest.tex#L145) and [LH4-D](../../LessonPlans/Module%204/LabHandouts/LH4-D_SVM_and_Feature_Importance.tex#L118) concatenate train and validation, then use ordinary stratified CV on already scaled arrays.

For the current SF population, every held-out CV fold shares its run IDs with that fold's training population: **5, 6, 6, 5, and 10 shared runs**. The scaler was also fitted before these inner splits, so some fold-validation observations contributed to its fitted statistics.

This is distinct from fitting on the final test split; the concern here is the claimed CV independence and fold-local fitting.

**Improvement:** Define the desired group/temporal guarantee and use a compatible split plus preprocessing pipeline fitted inside each fold. Document the classical train+validation refit versus neural early-stopping protocol rather than calling them identical.

**Closure check:** Each fold satisfies its declared independence rule, and reported CV scores come from transformations fitted without that fold's held-out observations.

### LH4-05 - CNN histories cross train/validation/test boundaries

**Priority:** P1  
**Evidence:** Reproduced against saved indices and arrays.

[The sequence builder](../../Code/AIML/cnn_train.py#L112) groups all rows by run/emitter, builds each history, then [assigns the target row's split](../../Code/AIML/cnn_train.py#L124) to the entire window.

Under the current row-level split, **1,387 training windows** contain held-out observations and **325 of 327 test observations** appear as context in training inputs.

The handout correctly prevents cross-emitter histories, but that is not sufficient to establish partition isolation. [LH4-G's description](../../LessonPlans/Module%204/LabHandouts/LH4-G_Performance_vs_Condition_Analysis.tex#L19) of row-level splitting as a leakage guard is incorrect.

**Improvement:** Establish independent groups/partitions before constructing windows, and verify constituent-row membership, not only target-row indices. Define any intentional causal-history sharing explicitly rather than presenting it as ordinary held-out evaluation.

**Closure check:** The intended train/evaluation membership assertions pass for every window. Revised model performance must be measured separately; this audit did not quantify its change.

### LH4-06 - LH4-F does not produce the alignment files required by LH4-G

**Priority:** P1  
**Evidence:** Observed.

[LH4-G's prerequisites](../../LessonPlans/Module%204/LabHandouts/LH4-G_Performance_vs_Condition_Analysis.tex#L14) require `src_test.npy`. [LH4-F's supplied builder](../../LessonPlans/Module%204/LabHandouts/LH4-F_CNN_and_Sim_to_Real.tex#L117) accumulates sequences, labels, splits, and regimes but no source-row indices.

The maintained [builder](../../Code/AIML/cnn_train.py#L126) includes the missing index tracking and [save](../../Code/AIML/cnn_train.py#L142). The repository artifacts exist, but a learner reconstructing them from the handout does not create them.

**Improvement:** Update the handout from the maintained producer and explain that indices refer to the post-filter dataset revision. Record that revision so later row reordering cannot silently misalign stratifiers.

**Closure check:** A fresh LH4-F run produces all required alignment arrays, and their indices/labels match the exact CSV used by LH4-G.

### LH4-07 - The handout's evaluation imports execute training scripts

**Priority:** P1  
**Evidence:** Observed import path and module-level executable code; not executed during the audit.

[LH4-G imports `MLP` from the training module](../../LessonPlans/Module%204/LabHandouts/LH4-G_Performance_vs_Condition_Analysis.tex#L95) and [imports `CNN1D` the same way](../../LessonPlans/Module%204/LabHandouts/LH4-G_Performance_vs_Condition_Analysis.tex#L107).

Both training files run training/artifact-writing loops at module scope. Importing them is not a read-only model-definition operation. The maintained [stratification script](../../Code/AIML/stratified.py#L62) deliberately avoids those imports.

**Improvement:** Use safe model definitions without importing executable training entry points. Align the handout with the maintained solution or separate definitions from guarded execution using the existing module structure.

**Closure check:** Running an evaluation step does not train models, overwrite weights, change manifests, or launch a seed sweep as an import side effect.

### LH4-08 - Live CNN history does not match training history

**Priority:** P1  
**Evidence:** Exact live buffer-update block executed with a constructed stream.

Training keys histories by `(run_id, beacon_id)`. [The live runner](../../Code/AIML/live_inference.py#L94) creates one buffer per task and [appends every incoming emitter](../../Code/AIML/live_inference.py#L140).

Using alternating emitter IDs and an identity scaler to isolate grouping:

```text
Actual live history after eight frames: [1, 2, 1, 2, 1, 2, 1, 2]
Training-style history for final ID 2:  [0, 0, 0, 0, 2, 2, 2, 2]
```

This discrepancy exists in both the live handout and maintained runner. A successful fixed-SF demonstration does not establish offline/live parity.

**Improvement:** Define and reuse one history-construction contract, including emitter isolation, startup padding, source resets, and stream interruptions.

**Closure check:** Replaying the same ordered multi-emitter observations produces matching offline/live tensors before testing model predictions.

### LH4-09 - The live handout imports a reader that does not exist

**Priority:** P1  
**Evidence:** Observed.

[LH4-H's live listing](../../LessonPlans/Module%204/LabHandouts/LH4-H_Real_Time_Inference_and_Final_Pipeline.tex#L434) imports `read_frame` from `collect`. [The collector](../../Code/Tools/CampaignCollect/collect.py) has no such function, and the listing does not establish its sibling-folder import path.

The maintained [live runner](../../Code/AIML/live_inference.py#L34) establishes the helper path and [defines its own reader](../../Code/AIML/live_inference.py#L60).

**Improvement:** Provide the actual reader/import bootstrap or explicitly direct students to the maintained implementation. Keep reader semantics and CRC/rejection behavior documented.

**Closure check:** The listed script resolves its imports from the documented working directory before it attempts a hardware run.

### LH4-10 - The handout's selection script is missing its logging/bootstrap dependencies

**Priority:** P1  
**Evidence:** Reproduced for the first driver statement; source bindings inspected.

Assembled as the instructed separate selection script, [LH4-H Steps 2-5](../../LessonPlans/Module%204/LabHandouts/LH4-H_Real_Time_Inference_and_Final_Pipeline.tex#L195) do not define `log` or import `joblib`.

Executing the exact [first driver statement](../../LessonPlans/Module%204/LabHandouts/LH4-H_Real_Time_Inference_and_Final_Pipeline.tex#L343) produces:

```text
NameError: name 'log' is not defined
```

The later schema check also needs `joblib`. Imports in the separate inference library do not supply those names to the driver. The handout manifest stores only median latencies even though the deliverable requires persisted tail statistics and an archived log.

**Improvement:** Include the complete driver bootstrap and full manifest shape, following the maintained [selection script](../../Code/AIML/select_model.py#L13). Do not require students to infer missing setup from unrelated files.

**Closure check:** The reconstructed driver runs to a schema-checked manifest with all required statistics and logs, without hidden session globals.

### LH4-11 - The deployment schema check validates an old CSV schema, not the live feature contract

**Priority:** P1  
**Evidence:** Observed.

[LH4-H describes the check as validating live input](../../LessonPlans/Module%204/LabHandouts/LH4-H_Real_Time_Inference_and_Final_Pipeline.tex#L382). It actually compares saved preprocessor column names with the schema in the historical validation manifest.

It does not verify live parser output, units, history shape, class encoding, or that weights/preprocessors/data belong to the same run. The actual live runner also supplies a fixed `distance_m = 3.0`, which would not be valid measured input after extending collection to varied distances.

**Improvement:** Verify the actual parser-to-preprocessor sample contract and model/preprocessor lineage. Reject required but unavailable live measurements rather than substituting plausible constants. Treat old schema compatibility as one check, not complete deployment validation.

**Closure check:** A missing or wrongly scaled live field, mismatched artifact bundle, or incompatible sequence shape is detected before a deployment success result is written.

### LH4-12 - The reported test set is reused to choose the deployed model

**Priority:** P1  
**Evidence:** Observed data flow.

[LH4-H's rubric](../../LessonPlans/Module%204/LabHandouts/LH4-H_Real_Time_Inference_and_Final_Pipeline.tex#L184) ranks candidates using test accuracy and test-derived worst-bucket accuracy. Earlier handouts also use test-based seed variation and feature importance to suggest changes.

That can be a development comparison, but the chosen model's score on those same observations is not an untouched final estimate. [The lesson plan](../../LessonPlans/Module%204/Module4.tex#L581) explicitly describes a different evaluate-once protocol.

**Improvement:** Allocate model-selection evidence separately from final reporting, or clearly identify the current scores as selection-set results. Record which decisions used each population.

**Closure check:** The final selected-pipeline evaluation uses data not previously used to choose its model/features/protocol, or the limitation is explicitly disclosed.

### LH4-13 - The rubric ranks candidates without enforcing evidence or latency eligibility

**Priority:** P2  
**Evidence:** Exact scoring function executed on recorded and constructed inputs.

The actual recorded scores reproduce exactly, but [the scoring function](../../Code/AIML/select_model.py#L143) substitutes low component scores for missing evidence and still adds fixed interpretability/complexity points.

Two constructed checks illustrate the policy:

- With all accuracy/robustness/latency evidence absent, ranking still produces **RF as winner**.
- A candidate RF with **p99 = 120 ms** wins with score **4.25** when its accuracy/robustness dominate. The 8 ms p99 target is only flagged, not an eligibility filter.

The historical log's description of RF being "disqualified" is therefore not the algorithm the code implements. The handout permits written latency justification, but that waiver is not represented in selection eligibility.

**Improvement:** Define minimum evidence and latency/waiver eligibility before ranking. Preserve missing/failed evaluations explicitly instead of producing an apparently complete winner from partial evidence.

**Closure check:** No-evidence input cannot produce a deployment-ready choice, and over-budget selection has the declared rejection or explicit waiver outcome.

### LH4-14 - Latency and live-accuracy evidence do not cover the claimed interval and outputs

**Priority:** P1  
**Evidence:** Observed measurement and log fields; no new timing benchmark.

[The live runner](../../Code/AIML/live_inference.py#L145) starts timing only after parsing and sequence-buffer scaling. That is narrower than timing from frame reception through preprocessing/classification, and narrower than the claim in [the historical narrative](../../TestLog.md#L1292) that buffer maintenance is included.

[The microbenchmark](../../Code/AIML/select_model.py#L117) measures one model family applied to all three tasks on a fixed synthetic input, not each candidate task separately or the selected CNN/SVM/SVM combination end-to-end.

The live log prints predictions and latency but not the original frame ID, sequence, raw truth fields, or rejected/dropped-frame counts needed to compute general per-frame accuracy after the fact. Alternation alone is not complete ground truth or proof of no frame loss.

**Improvement:** Name every timing interval and benchmark the selected pipeline on representative inputs. Preserve paired input/prediction identifiers and the declared truth source. Keep fixed-condition demo evidence separate from transition/generalization testing.

**Closure check:** Accuracy can be independently recalculated from retained records, and the reported p99 measures the exact interval required by the budget.

### LH4-15 - The clean-to-contended experiment changes more than operating condition

**Priority:** P1  
**Evidence:** Observed protocol and dataset populations.

[LH4-F](../../LessonPlans/Module%204/LabHandouts/LH4-F_CNN_and_Sim_to_Real.tex#L316) acknowledges reusing a scaler fitted on clean plus contended training observations. That is target-domain preprocessing access, not a completely clean-only training pipeline.

The comparison also changes class support: clean test covers SF7-SF10, contended test is SF7 only; emitter 2 and ACK do not occur in clean training. Geometry/session effects are documented in the [log](../../TestLog.md#L1114).

[The causal narrative](../../LessonPlans/Module%204/LabHandouts/LH4-F_CNN_and_Sim_to_Real.tex#L349) nevertheless directly attributes the gap to physical contention effects.

**Improvement:** Define the experiment as source-only evaluation or explicit adaptation, match the evaluated label population, and separate acquisition confounders from the hypothesized operating-condition effect. Refit preprocessing for a truly source-only baseline.

**Closure check:** The experiment states all target-domain access and evaluates comparable populations; the causal conclusion does not exceed what was controlled.

### LH4-16 - Fine-tuning recovery is required even though the retained result does not meet it

**Priority:** P2  
**Evidence:** Reproduced manifest arithmetic.

[The checklist](../../LessonPlans/Module%204/LabHandouts/LH4-F_CNN_and_Sim_to_Real.tex#L468) requires SF recovery of at least half the operating-condition gap.

The saved manifest records gap **0.977778** and recovery **0.303922**, approximately **31.1%** of the gap, below the required **0.488889** absolute recovery. This is a valid negative result, not evidence that the student should keep tuning until the test score passes.

**Improvement:** Grade the protocol, evidence, uncertainty, and interpretation. Keep the recovery target as a hypothesis and distinguish canonical model artifacts from experimental adaptation results.

**Closure check:** A correctly run unsuccessful mitigation can complete the lab with an honest result and a justified next experiment.

### LH4-17 - SNR buckets do not isolate SNR robustness or establish low-SNR performance

**Priority:** P2  
**Evidence:** Reproduced.

The test SNR range is **9.0-14.25 dB**. [The quantile code](../../Code/AIML/stratified.py#L226) produces edges:

```text
[9.0, 9.5, 9.5, 9.75, 11.75, 14.25]
```

Bucket counts are **47, 0, 102, 97, 81**. The first and third buckets contain only SF7; the highest contains SF7: 1, SF8: 27, SF9: 26, SF10: 27.

The resulting worst bucket mixes class difficulty and SNR. It cannot establish behavior at negative SNR or a general classification floor. Wilson bounds are stored but the plotted curves do not show the error bars required by the lesson plan.

**Improvement:** Handle repeated boundaries explicitly, report per-bucket class support, distinguish observed conditional accuracy from isolated SNR effects, and annotate unavailable ranges.

**Closure check:** A robustness claim identifies its support range/population, and an empty bucket or class-mixture shift cannot be mistaken for a measured environmental threshold.

### LH4-18 - The handout misinterprets discrete distance values as bin edges

**Priority:** P2  
**Evidence:** Exact handout bucketing function executed on constructed data.

[LH4-G's type-based heuristic](../../LessonPlans/Module%204/LabHandouts/LH4-G_Performance_vs_Condition_Analysis.tex#L153) treats a float array with more than two entries as continuous edges. The distance caller supplies a float array of distinct distance values.

For requested distances `[1.0, 3.0, 5.0, 8.0]`, the function produced **three** bucket centers `[2.0, 4.0, 6.5]` with counts `[1, 1, 2]`, rather than four independent distances.

The current dataset's constant distance hides this path. The maintained [implementation](../../Code/AIML/stratified.py#L166) already uses an explicit continuous/discrete flag.

**Improvement:** Update the handout to the explicit contract and retain a small discrete-distance check.

**Closure check:** Each supplied distance is represented as its own bucket, independently of NumPy dtype or the number of distances.

### LH4-19 - Unknown evaluation labels are dropped, changing the population being scored

**Priority:** P2  
**Evidence:** Exact preprocessing method exercised on constructed data.

[The transform method](../../Code/AIML/preprocess.py#L122) removes evaluation rows whose labels were not present during fitting. With two constructed test rows labeled SF7 and SF10 and an encoder fitted to SF7/SF8, it returned only **one** row.

The warning is useful, but downstream accuracy can then describe only the known-class subset while appearing to describe the original test population.

**Improvement:** For a fixed-class benchmark, treat missing training classes as a split/data-contract failure. If open-set/partial coverage is intentional, persist excluded counts and report coverage alongside conditional accuracy.

**Closure check:** Every denominator is traceable to the requested evaluation population, including unknown-class cases.

### LH4-20 - The SVM comparison listing omits most of its result row

**Priority:** P2  
**Evidence:** Reproduced exact expression.

[LH4-D's summary expression](../../LessonPlans/Module%204/LabHandouts/LH4-D_SVM_and_Feature_Importance.tex#L275) mixes a conditional expression with concatenated formatted strings. When RF accuracy exists, the true branch contains only the task and RF value.

With RF `0.966`, SVM `0.963`, kernel `rbf`, delta `-0.003`, and importance correlation `0.5`, the exact expression prints:

```text
sf          0.966
```

[The maintained script](../../Code/AIML/svm_train.py#L253) already formats the components separately.

**Improvement:** Update the handout from the maintained summary logic and check both present/missing comparison-data cases.

**Closure check:** The printed row contains every advertised column and can actually populate the deliverable's comparison table.

### LH4-21 - Successful PDF builds still leave clipped instructions

**Priority:** P2  
**Evidence:** Reproduced build diagnostics and targeted visual inspection.

The handouts produced **seven overfull boxes** in total. On **LH4-H PDF page 11**, [the schema-check checklist item](../../LessonPlans/Module%204/LabHandouts/LH4-H_Real_Time_Inference_and_Final_Pipeline.tex#L488) extends off the page; the build reports approximately **97.8 pt** overflow.

The lesson plan's feature-selection table is more severe and is documented in [LP4.md](LP4.md). No missing-reference image issue was found in these handouts because they contain no explicit image references.

**Improvement:** Break long identifiers/paths and use wrapping table columns without globally shrinking the text. Review the rendered pages as a separate gate from successful compilation.

**Closure check:** Required instructions and comparison criteria are legible in the PDF, not merely present in the source.

## 5. Additional consistency and quality improvements

| Area | Evidence / opportunity | Improvement |
|---|---|---|
| Check count | [LH4-A Step 2 says ten](../../LessonPlans/Module%204/LabHandouts/LH4-A_Dataset_Loading_and_Validation.tex#L110), while the code and table contain nine | Use one count and distinguish fatal checks, warnings, skips, and waivers |
| Constant scaling | [LH4-B says zero variance makes StandardScaler divide by zero](../../LessonPlans/Module%204/LabHandouts/LH4-B_Preprocessing_and_Feature_Selection.tex#L146) | The installed scaler returned `[0.0, 0.0]` for a constant column; justify dropping it as non-informative, not as an unavoidable scaler failure |
| Single-class policy | [LH4-C calls Dummy/Tree/RF undefined for one class](../../LessonPlans/Module%204/LabHandouts/LH4-C_Baselines_and_Random_Forest.tex#L114) | Explain the skip as lack of a meaningful classification task, rather than applying the SVC restriction to every estimator |
| Feature interpretation | C/D prescribe particular dominant features or error pairs | Treat those as hypotheses; current beacon/packet importance is dominated by retained role proxies |
| Permutation importance | [LH4-D presents it as trustworthy for correlated features](../../LessonPlans/Module%204/LabHandouts/LH4-D_SVM_and_Feature_Importance.tex#L10) | Explain correlated substitutes and unrealistic shuffled combinations; it is not automatically a cure for correlation |
| Kernel comparison | The code retains the overall winner but asks learners to compare linear versus RBF performance | Preserve per-kernel comparison evidence if that interpretation is required |
| Calibration comparison | [LH4-E requires an MLP curve at least as good as SVM's](../../LessonPlans/Module%204/LabHandouts/LH4-E_MLP_Classifier.tex#L382) | The SVM is trained without probability output and no SVM reliability curve is supplied; define a valid comparison or remove it |
| Required metrics | RF/MLP/CNN deliverable expectations exceed the plots/metrics generated by their scripts | Add explicit learner steps or a common evaluator for macro-F1, confusion matrices, and required curves |
| Experimental checkpoints | Clean-only and fine-tuned model states are not retained as reproducible standalone experiment artifacts | Save/configure them if future audits must replay the shift result, clearly separate from the canonical deployed model |
| Frozen layers | Fine-tuning freezes parameters but calls `model.train()` on the whole network | Explain that frozen feature layers may still have stochastic dropout behavior; define whether that is intended |
| Confidence failures | [Inference catches arbitrary probability exceptions](../../Code/AIML/inference.py#L101) and returns no probability | Distinguish unsupported probability APIs from unexpected model/preprocessor failures |
| Invalid duration | [The live runner turns a parse error into an unlimited run](../../Code/AIML/live_inference.py#L114) | Make finite-duration input errors explicit without silently changing the stopping policy |
| Live RF reconfiguration | [The lesson-plan demo changes only Target A's SF](../../LessonPlans/Module%204/Module4.tex#L971) | Reconfigure all required radios compatibly and define history/reset handling before expecting prediction transitions |
| Demo scope | LH4-H asks for five minutes; the logged historical run is three minutes at fixed SF7 | Preserve the distinction and do not credit unrecorded transition/distance tests |
| Logs and provenance | No archived logs are tracked or locally available in the inspected checkout; manifests cite original-workstation paths | Provide a durable retrieval/regeneration route and link artifacts by hashes/run identity |
| Dependencies | Runtime/library versions are not captured consistently with artifacts | Record the tested environment, particularly for serialized estimator/checkpoint compatibility |
| Upstream field semantics | `payload_len` repeats the TX-power-byte issue identified in Module 3 | Correct the shared schema narrative; it is constant and dropped from the current feature matrices |

## 6. Suggested minimal regression/assessment checks

Use focused checks around the actual failure modes rather than a broad coverage target:

1. **Validation:** legal split vocabulary, nonempty populations, per-task support, current input fingerprint, and explicit waiver state.
2. **Leakage:** retained target proxies, run-disjoint CV, and constituent-row membership for sequence inputs.
3. **Preprocessing:** shape/order/class encoding, exact filtering/coverage accounting, and replay against saved arrays.
4. **Evaluation:** no training on import; source-row alignment; discrete versus continuous stratifiers; comparable class support.
5. **Selection:** required evidence, declared latency eligibility, current artifact lineage, and an independent final-reporting population.
6. **Live inference:** multi-emitter offline/live tensor parity, complete parser dependencies, actual live-schema checks, and paired input/prediction records.
7. **Documentation:** reconstruct the scripts from a clean starting state, then build and visually inspect the instructional output.

## 7. Validation record and correction order

### Checks executed

- **9/9** document builds completed.
- **24 preprocessing arrays** reproduced exactly in memory.
- **Nine sequence arrays** reconstructed within `1e-6`; all target indices matched.
- Actual sequence membership quantified: **1,387 training windows** contain held-out observations.
- All nine existing validator functions exercised: current check 9 fails; constructed invalid split vocabulary passes them.
- Actual CV membership checked: held-out-fold run IDs overlap training in every fold.
- Deterministic role proxies verified on **327/327** test observations.
- Wilson interval arithmetic checked against recorded numerators/denominators.
- Rubric scores and choices reproduced exactly; missing-evidence and over-budget counterexamples tested.
- Exact live buffer update demonstrated emitter mixing.
- Unknown-label filtering, discrete-distance bucketing, driver bootstrap failure, and SVM summary truncation reproduced.
- SNR support, repeated quantile edge, bucket counts, and class composition checked.
- Two targeted rendered pages visually inspected.

No classifier was trained, no serialized model was loaded, and no inference accuracy/latency was newly measured.

### Recommended correction order

1. Resolve current validation status, run/window leakage, and retained protocol-label proxies.
2. Align CNN architecture and offline/live history construction.
3. Repair the F-to-G alignment handoff and imports that trigger training.
4. Fix H's driver/live bootstrap and validate the real deployment contract.
5. Define tuning, selection, uncertainty, and final-evaluation populations.
6. Reframe shift/robustness acceptance and preserve sufficient experiment evidence.
7. Align metric/logging outputs and fix the clipped documentation.
8. Run a fresh, explicitly versioned experiment and a coordinated live validation after those corrections.

**Audit disposition:** This first Module 4 consistency/quality pass is complete. Findings remain open; no implementation fixes or model-result recertification were performed.
