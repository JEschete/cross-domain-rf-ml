# Module 1 Lesson Plan - Consistency and Quality Audit

**Date:** 2026-12-16  
**Baseline:** Repository commit `a880969`, with the existing working-tree documents.  
**Primary source:** [Module1.tex](../../LessonPlans/Module%201/Module1.tex)  
**Companion report:** [Module 1 lab-handout results](LH1.md)

## 1. Overall assessment

Module 1 has a strong educational structure: quantitative hardware selection, progressively more capable firmware, explicit cross-domain interfaces, and an observable end-to-end demonstration. The main weakness is **revision drift between the lesson plan, the handouts, and the delivered implementation**.

The lesson plan currently promises capabilities and verification steps that the handouts do not consistently implement. Its scheduling, PAUSE-response expectations, development-environment description, and module handoff need reconciliation before an instructor can use it as an authoritative assessment guide.

**Recommendation:** Revise the technical baseline and assessment dependencies before doing the final formatting pass. The source builds, but that does not make all of its requirements executable or its claims mutually consistent.

### Scope and method

- Read the complete lesson-plan source and all eight Module 1 handouts, including their listings and shared preamble.
- Cross-checked selected firmware, CMake, CubeMX configuration, FPGA constraints, and one downstream packet decoder.
- Built all nine Module 1 documents in an isolated output directory with automatic package installation disabled.
- Checked figure references against available files, table numbering, and selected timing/resource calculations.
- Visually inspected lesson-plan PDF page 9 and LH1-G PDF page 15, selected from build warnings.
- Did **not** rebuild firmware, run Vivado, operate hardware, remeasure RF behavior, inspect every rendered page, or independently certify vendor/regulatory claims.
- Did not modify source teaching materials, existing PDFs, or implementation files.

**Evidence labels:** "Observed" means established from source comparison; "reproduced" means an offline build, calculation, or rendered-output check was performed. Hardware behavior inferred from code is not presented as a new bench measurement.

**Priorities:** P1 = affects reproducibility, required behavior, or assessment validity; P2 = substantive clarity/presentation issue; P3 = optional polish.

## 2. What is already working well

- The five learning objectives connect hardware decisions to downstream implementation and design documentation.
- The four assessment weights total **100%** and identify concrete deliverables.
- The radio and forwarding-frame tables provide useful fixed offsets and sizes. The distinction between embedded CRC-16 and forwarding CRC-8 is a good instructional foundation.
- The plan explicitly recognizes half-duplex operation and correctly notes that the interceptor does not forward its own PAUSE transmissions.
- UART throughput arithmetic is consistent: `115200 / 10 / 43 = 267.9` theoretical frames/s, and a frame occupies approximately **3.733 ms**.
- The end-of-module text explicitly defers CRC rejection to Module 2. Keep that boundary rather than turning Module 1 into a second Module 2.
- The lesson plan successfully rebuilt to a **28-page PDF** in the audit environment.

## 3. Prioritized findings

### LP1-01 - The required baseline exceeds the handouts' implemented baseline

**Priority:** P1  
**Evidence:** Observed.

The lesson plan and handouts do not define the same completion target:

| Lesson-plan requirement | Supplied handout behavior |
|---|---|
| [Map all 16 switches to LEDs](../../LessonPlans/Module%201/Module1.tex#L400) | [LH1-E implements four switches and four LEDs](../../LessonPlans/Module%201/LabHandouts/LH1-E_Vivado_Loopback.tex#L75) |
| [Instantiate UART RX/TX and verify a clock counter using ILA](../../LessonPlans/Module%201/Module1.tex#L401) | [LH1-E uses an unclocked direct wire](../../LessonPlans/Module%201/LabHandouts/LH1-E_Vivado_Loopback.tex#L151), with no counter/ILA exercise |
| [Implement at least two initiator scheduling modes](../../LessonPlans/Module%201/Module1.tex#L480) and [submit TDMA and ALOHA designs](../../LessonPlans/Module%201/Module1.tex#L563) | [LH1-F provides a fixed-period initiator and event-driven responder](../../LessonPlans/Module%201/LabHandouts/LH1-F_Beacon_Firmware.tex#L279), not a randomized scheduling implementation |
| [Compare RSSI displayed on the FPGA with the receiver log](../../LessonPlans/Module%201/Module1.tex#L680) | [LH1-H exposes beacon ID and frame count](../../LessonPlans/Module%201/LabHandouts/LH1-H_FPGA_Ingestion_EndToEnd.tex#L389), not RSSI |

**Why it matters:** A student can finish the provided handouts and still fail the lesson-plan requirements. Conversely, an instructor may credit a direct-wire loopback as verification of UART decoding or clocking that it never exercised.

**Recommended improvement:** Define one mandatory Module 1 baseline. Mark additional scheduling, wider switch coverage, and ILA work as extensions unless procedures and assessment evidence are supplied. Match the capstone checks to the outputs actually exposed by the bring-up design.

**Closure check:** Every mandatory requirement maps to a handout step, an observable result, and a deliverable. No grade depends on an unspecified implementation.

### LP1-02 - Session 3 is assessed using a subsystem introduced in Session 4

**Priority:** P1  
**Evidence:** Observed.

[Session 3 validation](../../LessonPlans/Module%201/Module1.tex#L539) requires the interceptor as a sniffer and PAUSE sender. Its [deliverable](../../LessonPlans/Module%201/Module1.tex#L559) includes a PAUSE response/recovery log, while the interceptor is introduced in [Session 4](../../LessonPlans/Module%201/Module1.tex#L571). The [rubric](../../LessonPlans/Module%201/Module1.tex#L749) nevertheless makes the cooperative-target deliverable due in Session 3.

LH1-F acknowledges the dependency and gives an alternating F/G/H completion order, but that dependency is not reflected in the lesson-plan checkpoint structure.

**Why it matters:** The apparent sequential schedule has an undisclosed dependency. Learners can interpret unavailable equipment/software as failure to complete their own work.

**Recommended improvement:** Split the Session 3 checkpoint into:

1. Target firmware and baseline DATA/ACK evidence.
2. PAUSE co-validation, due after the Session 4 interceptor is available.

State whether an instructor-provided interceptor image is an alternative and identify its version if used.

**Closure check:** Every assessed artifact can be produced using resources available by its due session.

### LP1-03 - PAUSE requirements are not conditional on the selected target or receive opportunity

**Priority:** P1  
**Evidence:** Observed; scheduling arithmetic reproduced in the companion report.

The [behavior specification](../../LessonPlans/Module%201/Module1.tex#L499) explicitly permits ACK transmission while paused. The [exercise](../../LessonPlans/Module%201/Module1.tex#L548) nevertheless expects Target A to stop and Target B not to print a PAUSE message, although selection is based on whichever target has the strongest fresh RSSI observation.

There are additional incompatible expectations:

- The [100 ms button-to-message criterion](../../LessonPlans/Module%201/Module1.tex#L552) treats a scheduler interval as an end-to-end response bound, omitting transmission time, half-duplex receive opportunities, and main-loop processing.
- The [capture objective](../../LessonPlans/Module%201/Module1.tex#L579) says "every DATA, ACK, and PAUSE frame," while the [architecture](../../LessonPlans/Module%201/Module1.tex#L595) correctly excludes own transmissions and explains half-duplex behavior.
- If Target B is selected, allowing its ACKs means a PAUSE does not necessarily stop the ping-pong traffic.
- The fixed five-second observation lifetime must be considered when specifying a sustained hold that stops the observations used for selection.

**Recommended improvement:** Define separate cases for an A-selected baseline, a B-selected case, and stale/no-target behavior. Require a pre-test RSSI snapshot to establish the selected station. Distinguish button press, PAUSE reception, scheduling inhibition, hold-off expiry, and first resumed DATA as separate events.

Keep the cooperative PAUSE behavior explicit; do not describe it as a guaranteed absence of RF traffic or as proof of unrestricted packet capture.

**Closure check:** The same acceptance table appears in the lesson plan and LH1-F/G/H, and every timing bound identifies its start/end events and supporting measurement.

### LP1-04 - Radio byte 5 has inconsistent meaning at the downstream handoff

**Priority:** P1  
**Evidence:** Observed, including a limited downstream decoder check.

[The lesson-plan packet table](../../LessonPlans/Module%201/Module1.tex#L456) and [LH1-F](../../LessonPlans/Module%201/LabHandouts/LH1-F_Beacon_Firmware.tex#L42) define byte 5 as TX power. The [packet builder](../../Code/Nucleo_RFM95_TargetA/Core/Src/lh1f_packet.c#L33) writes `14` there. However, the [campaign decoder](../../Code/Tools/CampaignCollect/collect.py#L57) reads the same byte as `payload_len`.

**Why it matters:** The promise that the Module 1 format can be consumed directly downstream is not currently true at the semantic level. A plausible constant such as `14` can conceal the mistake because it is accepted as ordinary numeric data.

**Recommended improvement:** Establish a canonical field dictionary and align the decoder, CSV schema, teaching tables, and dependent consumers with the chosen meaning. Do not silently reinterpret archived datasets; distinguish their historical field naming from any corrected schema.

**Closure check:** One golden packet decodes to the same named fields and units in the packet specification, firmware, and host decoder. This audit did not assess the downstream impact on model results.

### LP1-05 - The stated development environment is not the environment the handouts instruct students to install

**Priority:** P2  
**Evidence:** Observed.

The [development-environment section](../../LessonPlans/Module%201/Module1.tex#L328) says the full workflow, including integrated CubeMX, needs no additional tools. [LH1-B explicitly installs CMake](../../LessonPlans/Module%201/LabHandouts/LH1-B_Dev_Environment_Setup.tex#L33) and [standalone CubeMX](../../LessonPlans/Module%201/LabHandouts/LH1-B_Dev_Environment_Setup.tex#L59).

The lesson plan also offers standalone CubeIDE as fully supported, whereas later handouts assume VS Code windows, a CMake project, bundle commands, and CMake-specific role configuration.

**Recommended improvement:** Publish one tested reference route with required versus optional components and recorded versions. If CubeIDE remains an alternative, supply a short equivalence map for generation, source registration, compile definitions, flashing, and serial monitoring. Otherwise label it an adaptation rather than a fully documented route.

**Closure check:** A fresh-machine walkthrough needs no undocumented installation and no guessing about which IDE-specific instruction applies.

### LP1-06 - The hardware reference is not a complete or consistent procurement checklist

**Priority:** P2  
**Evidence:** Observed.

[The hardware table](../../LessonPlans/Module%201/Module1.tex#L727) lists only Micro-B cables for both board types, while [LH1-B](../../LessonPlans/Module%201/LabHandouts/LH1-B_Dev_Environment_Setup.tex#L16) requires Mini-B for the Nucleo and [LH1-E](../../LessonPlans/Module%201/LabHandouts/LH1-E_Vivado_Loopback.tex#L21) requires Micro-B for the Nexys.

The reference list omits the soldering/current-measurement equipment required by LH1-A. It calls a logic analyzer optional, but [LH1-F requires instrumentation screenshots](../../LessonPlans/Module%201/LabHandouts/LH1-F_Beacon_Firmware.tex#L589) and a measured timing tolerance.

**Recommended improvement:** Split the BOM into per-station parts, shared bench equipment, and optional extension equipment. Specify cable connector types and data capability. Either supply timing instrumentation or provide an equivalent assessment route.

**Closure check:** An instructor can prepare all mandatory labs from the consolidated BOM without discovering a new required instrument mid-session.

### LP1-07 - Link-budget examples need explicit units and a clearly identified operating profile

**Priority:** P2  
**Evidence:** Observed; the related LH1-D numerical contradiction is reproduced in the companion report.

The [path-loss equation](../../LessonPlans/Module%201/Module1.tex#L268) uses the `-147.55` constant without explicitly stating that distance is in metres and frequency in hertz. The [worksheet](../../LessonPlans/Module%201/Module1.tex#L277) presents frequency in MHz. Entering `915` rather than `915e6` changes the answer by 120 dB.

The worksheet also combines a 915 MHz illustrative carrier, +2 dBi antenna gains, and SF12 sensitivity, while the practical baseline uses 906.5 MHz, spring antennas, and SF7. These can be valid separate examples, but their purpose and conversion to the measured lab configuration are not explained.

**Recommended improvement:** Put units beside every equation variable and supply one worked dimensional check. Label trade-study assumptions separately from the bench reference configuration. Connect LH1-D's comparison to the same gains, losses, distance, and radio settings.

**Closure check:** The worked answer is reproducible with the stated units; the bench acceptance range does not contradict the handout's own normal example measurements.

### LP1-08 - The label-leakage explanation mixes up the prediction target and the remedy

**Priority:** P2  
**Evidence:** Observed from the stated bit packing and explanation.

[The rationale paragraph](../../LessonPlans/Module%201/Module1.tex#L468) says the low packet-type bits let a model learn packet type "even when" the task is modulation classification, then presents masking those bits when making a label as the leakage remedy.

These are different issues:

- Low bits directly encode packet type.
- Upper bits directly encode modulation kind.
- Unpacking a ground-truth label is not sufficient to prevent that target, or a deterministic proxy, from being used as an input feature.

**Recommended improvement:** Use a small task-specific table: target label, source bits, and forbidden input columns. Explain the distinction between constructing labels and excluding label-bearing features. Keep the introductory explanation independent of a particular model's ability to achieve a fixed leakage-test accuracy.

**Closure check:** Each example names one prediction target and accurately identifies which information would reveal that target.

### LP1-09 - All three architecture illustrations are suppressed despite existing image files

**Priority:** P2  
**Evidence:** Reproduced asset inventory and rebuilt PDF text.

The [figure macro](../../LessonPlans/Module%201/Module1.tex#L71) always draws a placeholder. Its three call sites reference existing files:

| Call site | Existing asset | Rebuilt PDF page |
|---|---|---|
| [Target state machine](../../LessonPlans/Module%201/Module1.tex#L516) | [BFA.png](../../LessonPlans/Module%201/Images/BFA.png) | 17 |
| [Interceptor architecture](../../LessonPlans/Module%201/Module1.tex#L652) | [RFA.png](../../LessonPlans/Module%201/Images/RFA.png) | 22 |
| [System architecture](../../LessonPlans/Module%201/Module1.tex#L692) | [Module1Subsystem.png](../../LessonPlans/Module%201/Images/Module1Subsystem.png) | 23 |

**Why it matters:** These are the diagrams needed to explain the cross-domain reasoning that the lesson plan assesses. Collecting more images will not fix a macro that ignores them.

**Recommended improvement:** Review the existing diagrams against the current three-node architecture, then enable real inclusion with an explicit missing-file fallback. Do not assume an existing image is up to date merely because it exists.

**Closure check:** All three rebuilt figures contain the reviewed artwork, and their captions accurately describe it.

### LP1-10 - A successful PDF build still leaves reproducibility and layout issues

**Priority:** P2  
**Evidence:** Reproduced build diagnostics and targeted visual inspection.

- [The build comments](../../LessonPlans/Module%201/Module1.tex#L3) prescribe `makeglossaries`, while [the source](../../LessonPlans/Module%201/Module1.tex#L26) uses the no-index glossary route.
- The fresh build reported **eight overfull boxes**; the largest horizontal overflow was **46.1 pt**.
- On PDF page 9, long extension identifiers visibly extend beyond the normal text column. Relevant [source text](../../LessonPlans/Module%201/Module1.tex#L306) includes lengthy inline tool names rather than breakable entries.
- Other warnings identify the SPI table, inline PAUSE expression, and full-width architecture placeholder.

**Recommended improvement:** Document the actual build route, let the build tool repeat passes until references settle, and address the specific long identifiers/tables. Prefer breakable identifiers or structured lists over globally shrinking the font.

**Closure check:** A clean rebuild succeeds with resolved references, and flagged pages are visually reviewed. This audit did not perform a full 28-page layout signoff.

## 4. Additional clarity improvements

These are smaller corrections or instructional improvements, not newly reproduced hardware failures.

| Area | Evidence / opportunity | Improvement |
|---|---|---|
| Module naming | [Context paragraph](../../LessonPlans/Module%201/Module1.tex#L150) places ML in Module 3; [the transition](../../LessonPlans/Module%201/Module1.tex#L803) correctly refers to Module 4 | Use one module/topic map everywhere |
| Ring-buffer ownership | [Architecture text](../../LessonPlans/Module%201/Module1.tex#L648) calls the ISR and PAUSE scheduler "two main producers," while [LH1-G](../../LessonPlans/Module%201/LabHandouts/LH1-G_Receiver_Firmware.tex#L63) specifies an ISR-producer/main-consumer ring | Describe two activities, but only one producer of received-frame queue entries |
| RTT expectation | [The plan](../../LessonPlans/Module%201/Module1.tex#L545) suggests less than 120 ms; [LH1-D](../../LessonPlans/Module%201/LabHandouts/LH1-D_Two_Node_Packet_Test.tex#L566) accepts a 120-180 ms mean | State whether this is an intentional stage-specific change; use the same event definitions and evidence |
| Regulatory wording | [The introductory claim](../../LessonPlans/Module%201/Module1.tex#L120) guarantees the approach avoids FCC violations | Replace an unconditional compliance claim with the applicable authorized-lab constraints and a requirement to verify the selected configuration; this audit did not certify compliance |
| Assessment quality | [The rubric](../../LessonPlans/Module%201/Module1.tex#L736) assigns weights but no performance levels | Define observable "meets / partially meets / not yet" criteria, including interpretation of failed tests |
| Session usability | [The schedule](../../LessonPlans/Module%201/Module1.tex#L164) is not mapped to LH1-A through LH1-H | Add a session-to-handout map, estimated preparation time, and explicit instructor-provided resources |
| Trade-study continuity | [Session 1](../../LessonPlans/Module%201/Module1.tex#L284) assesses a report, but the handouts begin with an already-selected breakout | Explain whether selection is a genuine design choice or a comparison exercise constrained by the reference platform |
| Historical evidence | Some procedures describe the intended design, others the executed baseline | Label "required baseline," "optional extension," and "historical observation" rather than blending them |

## 5. Suggested revised assessment map

This is a recommendation, not an implemented curriculum change.

| Checkpoint | Handout relationship | Evidence appropriate at that point |
|---|---|---|
| Session 1 | Trade-study activity; LH1-A/B/E preparation can be assigned separately | Selection rationale, dimensionally correct link budget, complete procurement list |
| Session 2 | LH1-A through LH1-E, with RF and FPGA tracks identified | Assembly/power checks, three-node register-access record, two-node link log, documented loopback scope |
| Session 3 | LH1-F implementation and baseline validation | Both target builds, CRC known vector, fixed-cadence DATA/ACK results; PAUSE co-validation explicitly pending |
| Session 4 | LH1-G, return to LH1-F validation, then LH1-H | Selected-target PAUSE evidence, forwarding/ingestion observations, known limitations, final handoff inventory |

Provide one final handoff checklist naming the firmware projects, their configurations, the five bring-up RTL sources, active constraints, expected packet definitions, and the checks deliberately deferred to Module 2.

## 6. Validation record and next actions

| Check | Result |
|---|---|
| Lesson-plan source review | Complete |
| Cross-check against all eight handouts | Complete |
| Offline LaTeX build | Passed; 28 pages |
| Internal table numbering | Radio packet = Table 5; forwarding frame = Table 7 |
| Referenced architecture assets | 3 present, all suppressed by the macro |
| Final build overfull-box warnings | 8 |
| Targeted visual review | PDF page 9 reviewed; not a full-document signoff |
| Firmware/FPGA build and hardware validation | Not performed |
| Corrections applied | None; this report records findings and recommendations |

Build environment: **MiKTeX-pdfTeX 4.19 / MiKTeX 24.4**, using `latexmk` with `-pdf -cd -interaction=nonstopmode -halt-on-error -file-line-error` and the engine command `pdflatex -disable-installer %O %S`. Outputs were isolated from the repository. The companion report records the handout build failure and per-document results.

**Recommended correction order**

1. Agree on the mandatory baseline and dependency-aware assessment checkpoints.
2. Reconcile packet semantics and PAUSE/measurement acceptance criteria.
3. Repair the fresh-learner execution gaps identified in the handout report.
4. Align equipment, toolchain, and build instructions.
5. Restore reviewed figures and fix the identified layout issues.
6. Conduct a fresh-learner walkthrough and coordinated hardware validation before declaring the module independently reproducible.