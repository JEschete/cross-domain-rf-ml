# Module 1 Lab Handouts - Consistency and Quality Audit

**Date:** 2026-12-16  
**Baseline:** Repository commit `a880969`, with the existing working-tree documents.  
**Scope:** LH1-A through LH1-H and their shared preamble.  
**Companion report:** [Module 1 lesson-plan results](LP1.md)

## 1. Overall assessment

The handouts offer a useful progression from assembly to observable integration, with concrete listings, expected output, troubleshooting, and deliverables. The highest-value improvements are not cosmetic:

1. Correct contradictory FPGA UART constraints.
2. Make the documented firmware handoffs complete from newly generated projects.
3. Align acceptance checks with what the supplied firmware and RTL actually measure.
4. Repair the reproducible LH1-F document-build failure.
5. Restore available figures and make the remaining missing visuals explicit.

**Recommendation:** Revise before treating the set as independently reproducible by a new learner. This is not a claim that the previously demonstrated hardware system never worked; the gaps concern whether the current instructions reproduce that system without undocumented steps.

### Review method and limits

- Read all eight sources, including embedded code, and the shared preamble; cross-checked the complete Module 1 lesson plan.
- Inspected selected firmware/CMake/CubeMX sources and the supplied master XDC to resolve specific questions.
- Built all nine Module 1 documents in an isolated directory without enabling package installation.
- Enumerated figure assets, checked rendered table numbers, recomputed selected numerical claims, and visually inspected two warning-selected PDF pages.
- No STM32 compilation, Vivado execution, flashing, RF transmission, serial-port access, or new hardware measurement was performed.
- Current later-stage implementation differences were not automatically classified as defects in an intentionally simpler bring-up lab.
- No teaching material, firmware, RTL, or committed PDF was changed.

**Priorities:** P1 = affects execution or validity of required verification; P2 = substantive consistency/clarity/presentation issue; P3 = optional polish. "Observed" denotes source evidence; "reproduced" denotes an executed offline check. Proposed hardware outcomes remain unverified.

## 2. Coverage and document-build results

Build environment: **MiKTeX-pdfTeX 4.19 / MiKTeX 24.4**. The build used `latexmk` with `-pdf -cd -interaction=nonstopmode -halt-on-error -file-line-error`, an isolated output directory, and `pdflatex -disable-installer %O %S` as the engine command.

| Handout | Source reviewed | Fresh PDF build | Pages | Overfull boxes | Main consistency focus |
|---|---|---|---:|---:|---|
| [LH1-A](../../LessonPlans/Module%201/LabHandouts/LH1-A_Breakout_Assembly.tex) | Complete | Passed | 7 | 1 | Safe power-check wording, assembly evidence |
| [LH1-B](../../LessonPlans/Module%201/LabHandouts/LH1-B_Dev_Environment_Setup.tex) | Complete | Passed | 11 | 3 | Installation sequence, supported environment |
| [LH1-C](../../LessonPlans/Module%201/LabHandouts/LH1-C_SPI_Bringup.tex) | Complete | Passed | 14 | 5 | Three-project handoff, clock assumptions |
| [LH1-D](../../LessonPlans/Module%201/LabHandouts/LH1-D_Two_Node_Packet_Test.tex) | Complete | Passed | 19 | 4 | ACK evidence, loss attribution, RSSI acceptance |
| [LH1-E](../../LessonPlans/Module%201/LabHandouts/LH1-E_Vivado_Loopback.tex) | Complete | Passed | 10 | 0 | UART pins and what a wire loopback proves |
| [LH1-F](../../LessonPlans/Module%201/LabHandouts/LH1-F_Beacon_Firmware.tex) | Complete | **Failed at line 506** | No completed PDF | 5 before failure | CMake listing language, source integration, PAUSE criteria |
| [LH1-G](../../LessonPlans/Module%201/LabHandouts/LH1-G_Receiver_Firmware.tex) | Complete | Passed | 18 | 5 | Missing baseline code, cadence, resource estimates |
| [LH1-H](../../LessonPlans/Module%201/LabHandouts/LH1-H_FPGA_Ingestion_EndToEnd.tex) | Complete | Passed | 19 | 7 | Visible status, bring-up limitations, references |

The lesson plan also passed, producing 28 pages. Thus **eight of nine documents completed their fresh build**. A build pass is not a firmware correctness result or a full visual approval. No final undefined-reference summary remained in the eight successful builds; the interrupted LH1-F run did not reach that completion state.

## 3. Strengths to preserve

- Consistent Objective / Prerequisites / Procedure / Verification / Deliverable structure across the set.
- Useful distinction between USART2 console output and USART3 binary forwarding in LH1-G.
- Explicit USART3 global-interrupt guidance in LH1-C, addressing the previously documented DMA-completion fault.
- The LH1-F CRC-16 known-vector check and explicit removal of old duplicate function definitions.
- The static DMA source-buffer/busy-flag pattern in LH1-G, rather than forwarding from a temporary stack buffer.
- Explicit identification of LH1-H as a bring-up design without CRC rejection or feature extraction.
- A stated F/G/H co-validation sequence, even though parts of its wording are now stale.

## 4. Priority findings

### LH1-01 - LH1-E gives conflicting UART pins and reverses the supplied XDC mapping

**Priority:** P1  
**Evidence:** Observed.

- [Step 8](../../LessonPlans/Module%201/LabHandouts/LH1-E_Vivado_Loopback.tex#L140) describes E3/D3.
- [The executable constraint listing](../../LessonPlans/Module%201/LabHandouts/LH1-E_Vivado_Loopback.tex#L184) assigns D4 to the FPGA input and C4 to its output.
- [The supplied master XDC](../../Code/NeededFiles/Nexys-A7-100T-Master.xdc#L186) instead assigns **C4 to `UART_TXD_IN`** and **D4 to `UART_RXD_OUT`**. It identifies E3 as the clock and D3 as UART CTS elsewhere.

**Impact:** A learner following the explicit listing does not reproduce the supplied board mapping. Multiple contradictory tables cannot be explained away by the later board-revision warning.

**Improvement:** Use one verified signal-direction table: connector/bridge direction, FPGA port direction, package pin, and constraint name. Reconcile the bridge/driver identification in the prose against the board reference as part of the same correction.

**Closure check:** The handout listing agrees with the master XDC and the selected board revision; a coordinated echo test with local echo disabled verifies the physical path.

### LH1-02 - LH1-F cannot complete a clean LaTeX build

**Priority:** P1  
**Evidence:** Reproduced.

The build stops at [the `language=CMake` listing](../../LessonPlans/Module%201/LabHandouts/LH1-F_Beacon_Firmware.tex#L506):

```text
LH1-F_Beacon_Firmware.tex:506: Package Listings Error:
Couldn't load requested language.
```

The [shared preamble](../../LessonPlans/Module%201/LabHandouts/LabHandout_Preamble.tex#L18) loads `listings` but does not define or load the requested CMake language. The document contains another CMake listing at line 516.

**Impact:** An existing PDF is not sufficient evidence that the checked-in source can be rebuilt.

**Improvement:** Supply the intended language definition centrally, or make these listings explicitly language-neutral. Do not suppress the build error to manufacture a successful result.

**Closure check:** A fresh, isolated `latexmk` build completes LH1-F and settles its references without relying on pre-existing auxiliary files.

### LH1-03 - Newly generated Target B and Threat projects do not receive a complete application baseline

**Priority:** P1  
**Evidence:** Observed; firmware compilation was not attempted.

[LH1-C Step 2](../../LessonPlans/Module%201/LabHandouts/LH1-C_SPI_Bringup.tex#L215) applies register-access helpers and console retargeting to Target A. [LH1-D](../../LessonPlans/Module%201/LabHandouts/LH1-D_Two_Node_Packet_Test.tex#L36) explicitly says Target B is still freshly generated, but [Step 2](../../LessonPlans/Module%201/LabHandouts/LH1-D_Two_Node_Packet_Test.tex#L95) assumes the LH1-C helpers already exist in both projects.

The same handoff gap is larger in [LH1-G](../../LessonPlans/Module%201/LabHandouts/LH1-G_Receiver_Firmware.tex#L106): it starts from the generated Threat project, then uses radio helpers, constants, packet/CRC builders, `ms_count`, and console output without a complete import/initialization procedure. [Step 5b](../../LessonPlans/Module%201/LabHandouts/LH1-G_Receiver_Firmware.tex#L382) also prints `rx_count`, but the supplied handout listings do not declare or increment it.

The repository Threat implementation contains the missing [counter and declarations](../../Code/Nucleo_RFM95_Threat/Core/Src/main.c#L96), [radio initialization](../../Code/Nucleo_RFM95_Threat/Core/Src/main.c#L199), and [counter increment](../../Code/Nucleo_RFM95_Threat/Core/Src/main.c#L889). Those are not automatically present in a student's fresh project.

**Improvement:** Add a precise per-project handoff checklist: files/functions to retain or copy, includes/prototypes, timer or tick choice, initialization order, and expected boot output. Require register-access verification on all three physical nodes, not just Target A.

**Closure check:** Starting from the documented LH1-C generated projects, a reviewer reaches both the LH1-D and LH1-G build checkpoints without borrowing undocumented application code.

### LH1-04 - LH1-F creates a new C file without documenting its CMake registration

**Priority:** P1  
**Evidence:** Observed.

[The new packet source](../../LessonPlans/Module%201/LabHandouts/LH1-F_Beacon_Firmware.tex#L147) is created after the old definitions are deleted. The later CMake instructions cover [compile definitions](../../LessonPlans/Module%201/LabHandouts/LH1-F_Beacon_Firmware.tex#L503), not adding that file to the executable.

The [generated source list](../../Code/Nucleo_RFM95_TargetA/cmake/stm32cubemx/CMakeLists.txt#L21) enumerates files rather than automatically compiling every C file in the folder. Both delivered projects explicitly add the helper through `target_sources`: [Target A](../../Code/Nucleo_RFM95_TargetA/CMakeLists.txt#L46) and [Target B](../../Code/Nucleo_RFM95_TargetB/CMakeLists.txt#L46).

**Impact:** File creation alone does not reproduce the repository build; the documented migration can leave unresolved packet-builder/CRC references.

**Improvement:** Include the source-registration step for both projects and distinguish the user-owned root CMake file from the generated CubeMX file.

**Closure check:** Both targets link after the old definitions are removed, and the build explicitly compiles the new packet source.

### LH1-05 - LH1-F instructs learners to place shared receive declarations after their use

**Priority:** P1  
**Evidence:** Observed.

[Step 3](../../LessonPlans/Module%201/LabHandouts/LH1-F_Beacon_Firmware.tex#L283) places a combined listing inside `USER CODE BEGIN 4`, including the receive type and global variables. In the generated file structure this block follows `main`, while [the main-loop listing](../../LessonPlans/Module%201/LabHandouts/LH1-F_Beacon_Firmware.tex#L362) refers to those variables.

The repository already separates them: [receive storage before `main`](../../Code/Nucleo_RFM95_TargetA/Core/Src/main.c#L87), and [callback implementation in block 4](../../Code/Nucleo_RFM95_TargetA/Core/Src/main.c#L660).

**Improvement:** Split each paste block by destination: PTD for types, PV for storage, PFP for prototypes, block 2 for startup, and block 4 for implementations. Include an explicit replacement/retention list for the old LH1-D local variables.

**Closure check:** A literal placement walkthrough produces declarations visible at every use and no duplicate or stale variables.

### LH1-06 - LH1-C depends on an 80 MHz clock setup that it never establishes

**Priority:** P1  
**Evidence:** Observed; arithmetic and repository configuration checked.

The [SPI prescaler](../../LessonPlans/Module%201/LabHandouts/LH1-C_SPI_Bringup.tex#L131) and [TIM2 configuration](../../LessonPlans/Module%201/LabHandouts/LH1-C_SPI_Bringup.tex#L177) assume 80 MHz peripheral/timer clocks. The procedure explicitly [declines default peripheral initialization](../../LessonPlans/Module%201/LabHandouts/LH1-C_SPI_Bringup.tex#L101) but supplies no clock-tree setup or clock verification.

The checked-in configuration does have the required clocks: [Target A](../../Code/Nucleo_RFM95_TargetA/Nucleo_RFM95_TargetA.ioc#L181), with matching values in Target B and Threat. The calculations are correct **when that prerequisite holds**: 2.5 MHz SPI and a 1 kHz TIM2 interrupt.

**Improvement:** Document the clock tree or provide a verified configuration checkpoint. Include a measured tick/cadence check before relying on `ms_count` for scheduling and timeouts. Audit the B1 pin/label assumption at the same fresh-project checkpoint rather than relying on unstated board defaults.

**Closure check:** All three generated projects report the intended clocks, and an independent one-second interval agrees with the firmware timebase. This finding does not assert that the current checked-in clock configuration is wrong.

### LH1-07 - LH1-D's log does not prove the ACK matching and loss attribution it asks students to assess

**Priority:** P1  
**Evidence:** Observed.

[The ACK acceptance code](../../LessonPlans/Module%201/LabHandouts/LH1-D_Two_Node_Packet_Test.tex#L310) checks sender and packet type, then reads `ack_seq` without comparing it to the transmitted sequence. [The CSV row](../../LessonPlans/Module%201/LabHandouts/LH1-D_Two_Node_Packet_Test.tex#L332) records the local outgoing sequence, not the received ACK sequence.

[The analysis instructions](../../LessonPlans/Module%201/LabHandouts/LH1-D_Two_Node_Packet_Test.tex#L549) then infer a lost DATA from gaps in that outgoing sequence and a lost ACK from a missing ACK timestamp. Neither attribution follows from the sender log alone: the local sequence increments regardless of reception, and no ACK can mean either DATA or ACK was lost.

Failure rows also append text to the nominal numeric RSSI field, so the saved CSV does not retain one numeric schema.

**Improvement:** Validate ACK sequence identity, retain both transmitted and acknowledged sequence evidence, and join the two node logs when distinguishing DATA loss from ACK loss. Otherwise call the metric transaction/ACK success rate, not separately measured one-way packet loss. Keep diagnostics outside numeric CSV fields.

**Closure check:** A wrong-sequence ACK is not credited; a missing receiver observation is distinguishable from a missing return ACK; both success and failure rows parse with the same schema.

### LH1-08 - LH1-D's normal RSSI example fails its own acceptance rule

**Priority:** P1  
**Evidence:** Reproduced calculation.

[The link-budget comparison](../../LessonPlans/Module%201/LabHandouts/LH1-D_Two_Node_Packet_Test.tex#L551) predicts about -22 dBm at 1 m and calls -30 to -50 dBm typical. [The checklist](../../LessonPlans/Module%201/LabHandouts/LH1-D_Two_Node_Packet_Test.tex#L568) requires agreement within 10 dB.

Using the stated inputs gives **-21.595 dBm**, so the allowed interval is approximately **-31.595 to -11.595 dBm**. The [example log's -40 dBm](../../LessonPlans/Module%201/LabHandouts/LH1-D_Two_Node_Packet_Test.tex#L470) misses the rule by approximately 18.4 dB while being presented as healthy behavior.

**Improvement:** Reconcile antenna gains, miscellaneous losses, geometry, and the reference measurement. Separate an explanatory free-space estimate from a justified bench acceptance threshold; do not simply widen the threshold without explaining why.

**Closure check:** The worked normal example satisfies the published acceptance rule, and intentionally abnormal examples fail it.

### LH1-09 - LH1-G's 10 Hz requirement does not match its scheduler

**Priority:** P1  
**Evidence:** Observed; calculation reproduced.

[The scheduler waits 100 ms](../../LessonPlans/Module%201/LabHandouts/LH1-G_Receiver_Firmware.tex#L314), transmits, waits for completion, logs, and only then [updates `last_pause_tx_ms`](../../LessonPlans/Module%201/LabHandouts/LH1-G_Receiver_Firmware.tex#L350).

Consequently, 100 ms is an additional delay after completion, not the transmission start-to-start period. Even using the handout's own approximate [50 ms airtime](../../LessonPlans/Module%201/LabHandouts/LH1-G_Receiver_Firmware.tex#L95), the maximum rate before other overhead is:

```text
1000 / (100 + 50) = 6.67 transmissions/second
```

This does not support [the required approximately 100 entries in a ten-second hold](../../LessonPlans/Module%201/LabHandouts/LH1-G_Receiver_Firmware.tex#L559).

**Improvement:** Define the intended timing interval, then align the code, diagrams, logs, and acceptance criteria with that definition. Use timestamped measurements rather than a count inferred from the nominal delay constant.

**Closure check:** The recorded start-to-start intervals and count satisfy one documented criterion under an identified configuration.

### LH1-10 - PAUSE co-validation assumes Target A is selected and ignores freshness/latency conditions

**Priority:** P1  
**Evidence:** Observed; behavioral implications derived from the supplied logic, not bench-tested.

[LH1-F Step 7](../../LessonPlans/Module%201/LabHandouts/LH1-F_Beacon_Firmware.tex#L562) expects Target A's CSV stream to stop. [LH1-H](../../LessonPlans/Module%201/LabHandouts/LH1-H_FPGA_Ingestion_EndToEnd.tex#L610) expects any targeted station to stop the ping-pong stream. However, [the target FSM](../../LessonPlans/Module%201/LabHandouts/LH1-F_Beacon_Firmware.tex#L65) permits ACKs while paused, and [the selector](../../LessonPlans/Module%201/LabHandouts/LH1-G_Receiver_Firmware.tex#L195) may choose Target B.

Other conditions need explicit treatment:

- Suppressing A's DATA also suppresses B's triggered ACKs. If no fresh observations arrive, [the five-second staleness rule](../../LessonPlans/Module%201/LabHandouts/LH1-G_Receiver_Firmware.tex#L174) eventually removes both from selection during a longer hold.
- A 100 ms scheduler delay is not a guaranteed 100 ms button-to-console response.
- "Resume within 500 ms" conflates hold-off expiry with the next scheduled DATA and its later CSV outcome.
- [The handoff test](../../LessonPlans/Module%201/LabHandouts/LH1-G_Receiver_Firmware.tex#L525) needs to preserve A-to-B connectivity while changing reception at the Threat; removing the initiator from all links prevents B from supplying new ACK observations.

**Improvement:** Specify geometry and the expected selected ID before the test, separate A-selected/B-selected/stale-target cases, and define the timing endpoints. State which silence is intended: scheduled DATA, debug CSV, frame-counter increments, or RF activity.

**Closure check:** Each conditional case has its own reproducible observation and does not require ACK suppression that the specification expressly permits.

### LH1-11 - LH1-H uses one-clock pulses as human-visible pass/fail indicators

**Priority:** P1  
**Evidence:** Observed; pulse duration reproduced arithmetically.

[The top-level listing](../../LessonPlans/Module%201/LabHandouts/LH1-H_FPGA_Ingestion_EndToEnd.tex#L550) directly connects byte/frame strobes to LEDs. At 100 MHz, a one-clock pulse is **10 ns**, not a reliable visible blink.

Nevertheless, [the run instructions](../../LessonPlans/Module%201/LabHandouts/LH1-H_FPGA_Ingestion_EndToEnd.tex#L608) require flickering/blinking and [troubleshooting](../../LessonPlans/Module%201/LabHandouts/LH1-H_FPGA_Ingestion_EndToEnd.tex#L630) interprets darkness as no traffic. The checklist also says approximately 1 Hz for `new_frame`, whereas the stated one-DATA-plus-one-ACK cycle yields approximately two frame events per second.

**Improvement:** Use the displayed frame counter as the existing visible evidence and inspect raw strobes with appropriate instrumentation. If visible LEDs are required, specify intentional pulse stretching or a latched/toggled status indicator rather than expecting the raw pulse to be visible.

**Closure check:** The documented indicator can actually be observed using the stated equipment, and its expected aggregate rate matches the traffic model.

### LH1-12 - LH1-H's observable behavior and parser limits need more precise wording

**Priority:** P2  
**Evidence:** Observed.

[The detector](../../LessonPlans/Module%201/LabHandouts/LH1-H_FPGA_Ingestion_EndToEnd.tex#L349) searches for a delimiter and then counts bytes; it does not check the length-field value. The display has no no-data blanking path: it retains its last ID and count.

[The shutdown test](../../LessonPlans/Module%201/LabHandouts/LH1-H_FPGA_Ingestion_EndToEnd.tex#L609) predicts a final `02` and says the display goes silent. A particular final ID depends on shutdown timing. [Troubleshooting](../../LessonPlans/Module%201/LabHandouts/LH1-H_FPGA_Ingestion_EndToEnd.tex#L634) also says a size mismatch means the counter never reaches 42, even though later bytes can satisfy the count.

**Improvement:** Say "the counter stops advancing and the last ID remains displayed." Describe the detector as delimiter-plus-fixed-count bring-up logic, not as evidence of length or CRC validation. Keep rejection/recovery tests in the later parser stage unless scope is deliberately expanded.

**Closure check:** Correct, wrong-length, truncated, and subsequently resumed inputs have documented outcomes that match the bring-up design. No claim exceeds the fields actually checked.

### LH1-13 - LH1-A conflates current measurement with current limiting

**Priority:** P1  
**Evidence:** Observed electrical-procedure inconsistency; no power test performed.

[The materials list](../../LessonPlans/Module%201/LabHandouts/LH1-A_Breakout_Assembly.tex#L34) and [first-power step](../../LessonPlans/Module%201/LabHandouts/LH1-A_Breakout_Assembly.tex#L96) treat a Nucleo rail through a DMM in current mode as equivalent to a supply set to 100 mA compliance. An ammeter measures current; it does not provide that configured current limit.

The procedure also changes from current to voltage measurement without explicitly describing meter-lead/mode changes.

**Improvement:** Distinguish the protected first-power route from a measurement-only route. State the actual protection mechanism, wiring, and meter setup, including the safe transition between current and voltage measurements. Verify the idle-current acceptance range against the specified breakout and operating state rather than treating a state label as a measurement.

**Closure check:** The procedure's protection claim is true for the described setup, and a learner can perform each measurement without ambiguous meter connections.

### LH1-14 - Removed procedures and hard-coded references remain in other handouts

**Priority:** P2  
**Evidence:** Observed; table numbers checked in the rebuilt lesson plan.

| Stale reference | Current evidence |
|---|---|
| [LH1-F says LH1-G requires an adapter-based host parser](../../LessonPlans/Module%201/LabHandouts/LH1-F_Beacon_Firmware.tex#L24) | [LH1-G explicitly retires that parser/adapter procedure](../../LessonPlans/Module%201/LabHandouts/LH1-G_Receiver_Firmware.tex#L530) |
| [LH1-D](../../LessonPlans/Module%201/LabHandouts/LH1-D_Two_Node_Packet_Test.tex#L164) and [LH1-F](../../LessonPlans/Module%201/LabHandouts/LH1-F_Beacon_Firmware.tex#L32) cite lesson-plan Table 4 for the radio packet | The rebuilt packet table is **Table 5**; Table 4 is SPI configuration |
| [LH1-G cites Table 6 for the forwarding frame](../../LessonPlans/Module%201/LabHandouts/LH1-G_Receiver_Firmware.tex#L27) | The rebuilt forwarding table is **Table 7**; Table 6 compares interfaces |
| [LH1-H sends learners to an LH1-E board-file installation instruction](../../LessonPlans/Module%201/LabHandouts/LH1-H_FPGA_Ingestion_EndToEnd.tex#L89) | LH1-E does not provide that instruction and uses [part selection](../../LessonPlans/Module%201/LabHandouts/LH1-E_Vivado_Loopback.tex#L51) instead |
| [LH1-H calls C17 `JA[0]` in the master file](../../LessonPlans/Module%201/LabHandouts/LH1-H_FPGA_Ingestion_EndToEnd.tex#L62) | [Its own constraint step](../../LessonPlans/Module%201/LabHandouts/LH1-H_FPGA_Ingestion_EndToEnd.tex#L575) and [the master XDC](../../Code/NeededFiles/Nexys-A7-100T-Master.xdc#L87) use `JA[1]` |

**Improvement:** Prefer stable section names/labels over typed table/page numbers. When a procedure moves, update incoming references as part of the same change. Separate physical connector pin numbers from HDL index conventions.

**Closure check:** Every cross-handout instruction lands on an existing, applicable procedure and the packet tables are unambiguous.

### LH1-15 - LH1-G's buffer and ISR estimates do not follow from the supplied code

**Priority:** P2  
**Evidence:** Observed; calculations reproduced.

- [The ring implementation](../../LessonPlans/Module%201/LabHandouts/LH1-G_Receiver_Firmware.tex#L145) reserves one entry to distinguish full from empty. A 16-element allocation has **15 usable packet slots**, not 16.
- [The sizing explanation](../../LessonPlans/Module%201/LabHandouts/LH1-G_Receiver_Firmware.tex#L82) adds the Threat's own PAUSE transmissions to receive-queue arrivals, although those transmissions are not placed in that queue.
- At the stated two received frames/s, an initially empty 15-slot queue represents **7.5 seconds of nominal buffering**, not a general worst-case guarantee. A burst model must be stated separately.
- [The ISR estimate](../../LessonPlans/Module%201/LabHandouts/LH1-G_Receiver_Firmware.tex#L281) counts approximately 40 register transactions as 40 wire bytes. [The inherited register helper](../../LessonPlans/Module%201/LabHandouts/LH1-C_SPI_Bringup.tex#L251) sends two bytes per access. Approximately 40 such accesses require approximately **256 microseconds of SPI wire time** at 2.5 MHz, before HAL/GPIO overhead, not approximately 130 microseconds.

**Improvement:** Derive the estimates from usable capacity, actual queue producers, and bytes transferred per operation. Clearly separate estimates, upper bounds, and measured timings.

**Closure check:** Each numerical rationale can be regenerated from the code and stated assumptions; ISR timing is measured before being used as a throughput guarantee.

### LH1-16 - All 21 handout figures are suppressed, including five available assets

**Priority:** P2  
**Evidence:** Reproduced asset inventory; macro behavior observed.

The [shared figure macro](../../LessonPlans/Module%201/LabHandouts/LabHandout_Preamble.tex#L104) always draws a placeholder. It does not attempt to include an image.

| Handout | Figure references | Referenced files present | Referenced files missing |
|---|---:|---:|---:|
| LH1-A | 4 | 3 | 1 |
| LH1-B | 3 | 0 | 3 |
| LH1-C | 3 | 1 | 2 |
| LH1-D | 2 | 1 | 1 |
| LH1-E | 3 | 0 | 3 |
| LH1-F | 1 | 0 | 1 |
| LH1-G | 3 | 0 | 3 |
| LH1-H | 2 | 0 | 2 |
| **Total** | **21** | **5** | **16** |

The five available named assets are the LH1-A header/joints/antenna photos, LH1-C breadboard photo, and LH1-D two-node bench photo in [Module 1 Images](../../LessonPlans/Module%201/Images/). Other photographs with different names may be reusable; this inventory checked referenced filenames, not whether all missing scenes need to be photographed again.

**Improvement:** Enable reviewed image inclusion with a missing-file fallback, then map existing photos/screenshots to the missing references before acquiring new material. Prioritize wiring and pass/fail inspection visuals.

**Closure check:** Available approved images actually render; every remaining placeholder is tracked as a specific missing or intentionally deferred asset.

### LH1-17 - Setup/build instructions and presentation conventions need a small common baseline

**Priority:** P2  
**Evidence:** Observed; layout warnings and one affected handout page reproduced.

- [LH1-B's initial warning](../../LessonPlans/Module%201/LabHandouts/LH1-B_Dev_Environment_Setup.tex#L19) invokes an extension command before the procedure installs VS Code and that extension.
- [LH1-B advertises three host OS families](../../LessonPlans/Module%201/LabHandouts/LH1-B_Dev_Environment_Setup.tex#L14), but much of its required CMake/debug setup is Windows-specific.
- [The preamble's header](../../LessonPlans/Module%201/LabHandouts/LabHandout_Preamble.tex#L3) says one LaTeX pass; [its glossary comments](../../LessonPlans/Module%201/LabHandouts/LabHandout_Preamble.tex#L25) describe multiple passes.
- The successful handout builds produced **25 overfull boxes** in total. The largest was **67.9 pt** at [LH1-G's log-filename instruction](../../LessonPlans/Module%201/LabHandouts/LH1-G_Receiver_Firmware.tex#L526); visual inspection of PDF page 15 confirmed text extending to the page edge.
- Short early examples use `verbatim`, while later examples use a configured `listings` style. Long unbreakable identifiers need local treatment rather than a universal smaller font.

**Improvement:** Put installation steps in executable order; identify the tested host route and label untested alternatives. Provide one build recipe and a consistent code/command style. Review flagged pages after fixing long identifiers and tables.

**Closure check:** A fresh setup can be followed in order; clean builds settle references; reviewed pages stay inside the intended text area.

### LH1-18 - Some error paths still produce success-looking evidence

**Priority:** P1  
**Evidence:** Observed source behavior; faults were not injected.

[The PAUSE transmission loop](../../LessonPlans/Module%201/LabHandouts/LH1-G_Receiver_Firmware.tex#L338) exits on either completion or timeout, then prints the same `PAUSE -> ...` line without distinguishing the outcome. [The UART forwarding code](../../LessonPlans/Module%201/LabHandouts/LH1-G_Receiver_Firmware.tex#L503) sets `tx_busy` and ignores the transmit-start status; its normal completion callback is the only shown path that clears the flag.

**Impact:** Console output and counts can be credited as successful behavior when an operation failed. A failed DMA start can leave subsequent frames repeatedly dropped while the main loop itself remains alive.

**Improvement:** Make completion, timeout, rejected start, and dropped-frame outcomes explicit. State which counters are attempted versus successfully completed operations. Teach the minimum recovery policy needed for the claimed reliability rather than relying on a timeout solely to avoid a blocked loop.

**Closure check:** Controlled error-path tests produce distinguishable failure evidence and the documented recovery behavior; failed operations are not counted as successful transfers.

## 5. Smaller corrections and teaching improvements

| Area | Evidence / opportunity | Suggested improvement |
|---|---|---|
| LH1-A solder inspection | [Materials allow lead-free solder](../../LessonPlans/Module%201/LabHandouts/LH1-A_Breakout_Assembly.tex#L29), while [inspection treats dull joints as bad](../../LessonPlans/Module%201/LabHandouts/LH1-A_Breakout_Assembly.tex#L56) | Judge wetting, geometry, bridging, and mechanical integrity; do not use shininess alone for all solder types |
| LH1-B path syntax | [The JSON note](../../LessonPlans/Module%201/LabHandouts/LH1-B_Dev_Environment_Setup.tex#L56) says JSON requires forward slashes | Explain that escaped backslashes are also valid; forward slashes are simply convenient here |
| LH1-B device targeting | [Multiple-board operation](../../LessonPlans/Module%201/LabHandouts/LH1-D_Two_Node_Packet_Test.tex#L456) identifies COM ports but not debug-probe bindings | Add an explicit board/probe/COM-port map so separate IDE windows cannot silently program the wrong target |
| LH1-C portability | [Folder guidance](../../LessonPlans/Module%201/LabHandouts/LH1-C_SPI_Bringup.tex#L60) treats relocation as inherently destructive | Distinguish absolute build caches and debugger settings from portable source; provide a supported fresh-checkout/reconfigure route |
| LH1-C measurements | [Only Target A runs register bring-up](../../LessonPlans/Module%201/LabHandouts/LH1-C_SPI_Bringup.tex#L215) | Require a per-board result sheet for all three radios before assigning different roles |
| LH1-D timeouts | [Polling waits for TxDone indefinitely](../../LessonPlans/Module%201/LabHandouts/LH1-D_Two_Node_Packet_Test.tex#L284) | Explain the deliberate simplification and require a timeout/error indication before calling the design robust |
| LH1-F code preservation | [Retargeting instructions place functions outside USER CODE blocks](../../LessonPlans/Module%201/LabHandouts/LH1-F_Beacon_Firmware.tex#L224), unlike LH1-C's preservation guidance | Use protected blocks or a separate user-owned source and ensure the retarget is defined only once |
| LH1-F state terminology | [The specification](../../LessonPlans/Module%201/LabHandouts/LH1-F_Beacon_Firmware.tex#L55) names INIT/CONFIG/PAUSED, while [the enum](../../LessonPlans/Module%201/LabHandouts/LH1-F_Beacon_Firmware.tex#L342) does not | Distinguish conceptual phases/guards from implemented enum states; the diagram should show that distinction |
| LH1-G counters | [The checklist](../../LessonPlans/Module%201/LabHandouts/LH1-G_Receiver_Firmware.tex#L536) treats ISR receptions, overflow, forwarding, and RF loss as if one count can establish all of them | Define separate denominators and counter meanings; RF deafness is not a ring overflow |
| LH1-G timebase | [Most listings use `ms_count`](../../LessonPlans/Module%201/LabHandouts/LH1-G_Receiver_Firmware.tex#L265), but [snapshots use `HAL_GetTick()`](../../LessonPlans/Module%201/LabHandouts/LH1-G_Receiver_Firmware.tex#L378) | Choose one timebase or explicitly define the relationship; the current Threat source uses HAL ticks consistently in the inspected paths |
| LH1-H pin terminology | Physical PMOD numbering, HDL indices, and package pins are mixed | Put all three in one canonical table and refer to it rather than repeating informal names |
| Whole set | The lesson plan assesses design reasoning, while many handout deliverables are screenshots/code | Add one short explanation of a cross-domain trade-off or failure diagnosis per handoff |

## 6. Better handoff and validation structure

Use the same short contract at the end of each handout:

1. **Starting state:** exact projects, files, board configuration, and previous evidence required.
2. **Changes made here:** what to add, replace, retain, or remove.
3. **Compile/build checkpoint:** the smallest reproducible command or IDE action.
4. **Observable success:** measurement, units, denominator, tolerance, and expected output shape.
5. **Known limitation:** what a pass does not prove.
6. **Next consumer:** which later handout consumes each artifact.

For F/G/H, distinguish **implementation complete**, **baseline verified**, and **co-validation complete**. A deferred binary-frame/CRC test should remain marked deferred rather than being inferred from a debug message or changing display.

## 7. Recommended correction order and closure

### First: make the documented path executable

- [ ] Correct LH1-E pin/direction instructions.
- [ ] Repair the LH1-F listing-language build failure.
- [ ] Fill the Target B/Threat baseline handoff gaps.
- [ ] Document packet-source CMake registration and correct declaration placement.
- [ ] Establish and verify the clock configuration before timing-dependent firmware.
- [ ] Correct the first-power current-limiting claim.

### Next: make pass/fail evidence meaningful

- [ ] Correct ACK matching, loss attribution, and numeric CSV schema.
- [ ] Reconcile the normal RSSI example with its acceptance range.
- [ ] Align PAUSE cadence, selected-target conditions, freshness, and timing endpoints.
- [ ] Replace unreliable visible-LED expectations and clarify the minimal detector's limits.
- [ ] Distinguish failed operations from successful transmission/forwarding evidence.

### Then: improve consistency and presentation

- [ ] Remove stale adapter, table, and board-installation references.
- [ ] Recalculate ring/ISR resource estimates.
- [ ] Restore reviewed available figures and account for all missing references.
- [ ] Align setup/build conventions and fix the warning-selected layout problems.
- [ ] Rebuild all eight handouts and perform a fresh-learner walkthrough.

**Audit disposition:** Source review and the documented offline checks are complete for this first Module 1 pass. Findings remain open; no fixes were applied. Full hardware validation and full-page visual signoff remain separate work.