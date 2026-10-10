# Card-first experiments and viability gates

Research task 06. Checked 2026-10-22. Research and experiment specification only;
no HDL, source imports, builds, guest-media changes, or hardware tests.

## Conclusion

Proceed with card subsystem experiments. Complete LC integration remains
unproven. The quickest useful sequence is:

1. Inspect original Startup software and capture its absent-card path.
2. Simulate CPU/memory/control separately, then replay evidence-backed host cycles.
3. Measure a small FPGA card harness, especially external-memory service latency.
4. Integrate the verified protocol with original Startup on the LC host.
5. Extend through display/storage and Option Panel round trips.

Do software inspection and CPU tests independently; missing Gemini documentation
must not force either to wait. A host-cycle replayer can validate implemented
transactions, but cannot establish that its invented responses match the card.
Original unmodified Startup is the later integration test.

The present LC fit has room in logic but very little block RAM. Adding the whole
256 KiB card RAM in M10Ks cannot fit beside that configuration even with ideal
packing. External card RAM, a separately measured reduced host, or an isolated
card harness deserves investigation. This does not establish that card logic
fits, or that external RAM meets its deadlines. No absolute ALM estimate is
defensible from the evidence inspected here.

## Evidence and limits

All local MacLC paths below are read-only under
`C:/Workspace/Git/MacLC_MiSTer/`. Card project HEAD was
`0cc0600ae13700b68d2935da888cc4a74e38b267`; MacLC HEAD was
`814a7e0d1df1700ca7cbf02a2b9fea0243fcaf86`. Existing shared changes were preserved.
MacLC's only reported tracked change was `MacLC.qsf`; the inspected diff adds
blank space and changes the final newline, without changing an assignment.
That alone does not prove which source/configuration generated the reports.

| ID | Independently checked evidence | Implication |
| --- | --- | --- |
| L1 | `output_files/MacLC.fit.summary`, lines 1-23: successful fit, report timestamp Oct 22 17:59:50, Quartus 17.0.2 Build 602 Lite, `sys_top`, `5CSEBA6U23I7` | Resource baseline, not proof of timing closure or current-source provenance |
| L2 | `output_files/MacLC.sta.summary`, lines 205-207: Slow 1100mV -40C HDMI clock setup slack -0.084 ns, TNS -0.321 ns | This report does not meet all reported setup requirements |
| L3 | `output_files/MacLC.sta.rpt`, header and lines 1607-1617: report timestamp Oct 22 18:01:05; zero unconstrained clocks, 10 unconstrained input ports/129 paths and 52 output ports/89 paths | Review port intent and exceptions; these counts alone do not identify a functional defect |
| L4 | `output_files/MacLC.fit.rpt`, line 7321 and RAM table at 10270-10271; `rtl/vram_bram.sv`, lines 25-65 | Scanout mirror uses 384 M10Ks, two 196608 x 8 dual-clock memories at 192 each; CPU reads still use SDRAM |
| L5 | `MacLC.sv`, lines 1237-1289, 1471, 1550: PDS select/ack/data mux and `pds_claim`; line 1088: existing Ethernet IRQ route | Useful host seams, not evidence of IIe Card decode, access widths, DMA, or IRQ mapping |
| L6 | `verilator/sim.v`, lines 109, 317, 1238: same-clock memory, Ethernet PDS model, `sim_ram`; `verilator/Makefile`, lines 17, 58, 70-105 | Existing simulation infrastructure is available as source, but substitutes memory and is not a card model; default options disable assertions |
| A1 | [Apple TIL 6571](https://savagetaylor.com/TIL/TIL06571.pdf), pp. 1-2 | 65C02 at 1.02/1.9 MHz; 256 KiB card RAM, two 64 KiB Apple II banks, protected firmware in card memory, host memory use up to 1 MiB; external drive controller and host peripherals |
| A2 | Local `local/references/Apple-IIe-Card-Owners-Guide.pdf`, printed pp. 36-37, 46-47, 118-122, 135; [remote copy](https://www.savagetaylor.com/wp-content/uploads/2019/12/AppleIIeCrd2.1.pdf) | ProDOS File System startup dependency; Option Panel entry/Continue/Restart/Quit behavior; 32-bit addressing and file sharing must be disabled |
| A3 | Local `local/references/Apple-Macintosh-12-inch-RGB-Display-Specs-and-Pin-Assignments-TIL06175.pdf`, p. 1 | LC/Card 560x384 display, 60.15 Hz vertical, 30.24 MHz dot clock; no pixel depth or framebuffer architecture given |
| A4 | [Apple TIL 8086](https://savagetaylor.com/TIL/TIL08086.pdf), System 7 Compatibility section | Software 2.1 supports System 6.0.8 and 7.0.1; software 2.0 is incompatible with System 7.0 |
| A5 | [Apple TIL 10807](https://savagetaylor.com/TIL/TIL10807.pdf), p. 1 | Later software/OS mismatches can produce defective-card errors or partial display; do not diagnose these as RTL defects without checking versions |
| A6 | [Apple Miscellaneous Technical Note 7](https://downloads.reactivemicro.com/Users/Grant_Stockley/Apple%202%20Tech%20Notes%201993%2003.pdf#page=539), collection PDF p. 539 | Apple II-side card identifier `$FBDD = $02`; `$FBBE` is firmware version, initially `$00`. This is not Macintosh-side card detection |

The complete relevant guide pages were text-inspected locally with pypdf;
TIL 6175 was text-inspected with pdfplumber after pypdf rejected its content
stream. Remote PDF screenshots were unavailable. Hardware behavior was not
inferred from PDF layout. Note #10 itself was not recovered: the March 1993
collection's index lists it on PDF p. 3; the index is not its interface contents.

Report hashes, SHA256:

```text
MacLC.fit.summary d3429403e93470cacb013fe3e4bb3a7ae0df6d597788bb1ff1fcce5e73a1fe41
MacLC.fit.rpt     f8970e69253ee34560c4a554b2936d1d73b6d668650a06d2998c22e9cb9adbae
MacLC.sta.summary ea135f5ea9f10bf284322342699dae2d7a5d879ab917e53099dfe4d7e9c40661
MacLC.sta.rpt     3da579e182981dd70d4d5fc8baae481ad42cbd691b2cb992be76b1324fdc8d57
MacLC.qsf        8fb669fb74bc8a738e67ae149d79270291ad45c4da2843239563a02145466786
```

Local guide hash:
`e3b20a4fa01fded9b23c6f895b8e45f7e008000caa015374eb189d7f6869014d`.
Local TIL 6175 hash:
`d57437a4b96ef6b2d78bd9d0a88807bb517d569ca2ae1d78c8bc74daa5aec947`.

## Available software and first pairing

The user supplied `C:/Workspace/Git/Apple-IIe-Card/local` during this research.
`local/software/` contains the following original inputs. Hashes identify
containers; archive contents, application versions and firmware are unverified.

| File | Bytes | SHA256 |
| --- | ---: | --- |
| `Apple-IIe-Card-v1-0.sit` | 486776 | `3deab5fcb9f5775bb6a8d3798bbc9bce84ef96affec02ed617d939d105a656ef` |
| `Apple-IIe-Card-v2-0.sit` | 1602678 | `6cbe2fa5954663a8479cfb7ca49897e57a09d3318c310354f2daf628e7b35a86` |
| `Apple-IIe-Card-v2-1.sit` | 1576762 | `dbe63ac535a2973981d4a18d84e186a381378df7183c220712210d96ff40a4f6` |
| `Apple-IIe-Card-v2-2.sit` | 1578478 | `91bc80549f169b4ee826255bf1a68e82ae81415086f16da6a7b77eb878a2453a` |
| `Apple-IIe-Card-221-image.sit` | 1108423 | `ecb99f5450de3b39f363ee23072730e497e1ed0b51c367f60462d9cd01437c92` |
| `IIe_Startup_222d1_sea.bin` | 222592 | `a3d3ac9444413befcd970e69acddc7fc9e018916172f91325875e649d9d6fde2` |
| `_Apple_II_Blank_Disk_Images.zip` | 47425 | `e0a4985c826d8ccd01e12e180a7dcd437c0162f4f08a83e3eca2a191185f118d` |

All five `.sit` headers begin `SIT!`. The `.bin` header names
`IIe Startup 2.2.2d1.sea`, type `APPL`, creator `aust`, with data/resource fork
length fields 199767/22545 bytes. These are header measurements, not successful
extraction or proof of the contained application's version. No archive or guest
image was modified or extracted in this task.

Use software 2.1 with original LC/System 6.0.8 provisionally, because A4 explicitly
supports that pairing. Verify the archive's actual `vers` resource and Read Me
before adopting it. System 6.0.8 installation media, LC ROM and a working host
disk are not identified by this directory inventory. Do not substitute a random
System version or the development 2.2.2d1 build to get past an unexplained error.
Later versions become separate regression configurations.

## Experiment sequence

| Experiment | Required inputs and method | Observable result and limit |
| --- | --- | --- |
| E0: first Startup probe | Extract a copy of the 2.1 archive preserving resource forks. Hash disk/application forks; inventory `CODE`, `vers`, firmware resources and installed components. Trace/disassemble from launch through the first card-dependent branch on an otherwise booting LC with no card. | PC, effective address, access width, byte strobes, data, exception and branch outcome. Establish the absent-card path and first discriminating access. No card model or positive response is required. A generic emulator may help static investigation, but cannot substitute for the LC bus path. |
| E1: card unit simulation | Selected licensed 65C02 candidate, evidence-backed memory/control specification, synthetic test program and independent expected results. Initially use ideal RAM; repeat with delayed completions. | Instruction/bus trace and memory signatures. Isolates CPU, banking, protection and stop/reset semantics without consuming FPGA space. Does not exercise Macintosh software, real SDRAM or physical CDC. Unknown Gemini semantics remain pending, not invented. |
| E2: host-cycle replay | Turn E0 and subsequent disassembly/documentation into transactions. Label every expected reply as documented, software-derived, hardware-measured, or hypothetical. Drive the same proposed card module as E1; vary completion delays and host/card ordering. | First mismatching transaction, no lost/duplicate writes, no unexplained acknowledgements. Exposes lane mapping, endian and control errors. A synthetic positive detection reply alone does not pass recognition. |
| E3: FPGA card harness | User-built small MiSTer project using upstream `sys`, card module, test sequencer/host replayer, card RAM, counters and bounded trace. First measure on-chip RAM as a latency reference; then external memory. Include identical shell and instrumentation in each comparison. | Fitted resource delta; measured worst request latency, refresh/arbitration stalls, CPU deadline misses, mismatch/overflow counters. Physical proof of this subsystem configuration only. Original Startup, LC contention and genuine video remain untested. |
| E4: LC integration | Proven card interface plus original ROM, selected OS/Startup, required extensions and immutable input media with disposable working copies. Integrate at PDS mux and memory requester seams; audit bus errors, strobes and IRQ mapping from evidence. | Unpatched Startup launch, initialization trace, first 65C02 fetch and later boot/display. This is the first positive test of original host software. Repeat memory stress with real LC/video/sound/floppy activity. |
| E5: compatibility round trips | Passing E4 plus display/storage/input/sound paths and original Option Panel. Exercise the modes and peripherals required by the agreed compatibility target. | Continue, Restart, Quit and relaunch with state checks; later peripheral matrix. Passing one game or a BASIC prompt is insufficient. |

E1 and E0 can proceed independently. E2 requires protocol evidence. E3 can start
with synthetic memory traffic before E2 is complete, provided it is called a
memory experiment rather than a compatible card. Do not build a full standalone
Apple II around the CPU just to produce a reassuring screen.

## Acceptance gates

These are proposed tests, not results. Pass each gate only for the recorded
configuration. Keep unsupported/unknown cases separate from pass and fail.

| Gate | Concrete acceptance criteria | Evidence retained |
| --- | --- | --- |
| G0: repeatable host/software baseline | Mac boots and opens ordinary files with the selected ROM/OS; original Startup follows a reproducible absent-card path; actual software/fork versions are recorded. Enable the documented ProDOS startup component for storage tests. Disable 32-bit addressing and file sharing where applicable (A2). | Input hashes, host configuration, initial preferences and first card-sensitive branch trace |
| G1: CPU/memory/control | Independent expected results match all selected documented 65C02 instruction cases, including decimal flags, interrupt entry/return and reset. Test both Apple II banks and language-card/soft-switch behavior in the chosen component. Under a temporary documented harness map, exercise all 256 KiB physical RAM with walking-address/data and host/CPU byte-lane patterns; repeat under the recovered real map. Protection permits firmware loading only through the recovered allowed path and blocks forbidden writes. Reset/run/halt and both speed selections match recovered semantics; accepted memory requests complete once, including stop/reset during a pending request. | Per-test expected/actual signatures, first failure bus cycle, outstanding-request count and explicit list of unverified CPU/card cases |
| G2: host recognition | Original unmodified Startup takes its normal card-present branch and proceeds into initialization. The same host with card disabled takes its original absent-card branch. Every discriminating read and completion has evidence; unmapped accesses retain host behavior. Test each software-used access width/lane and any documented aliases. Do not assume a declaration ROM or borrow Ethernet addresses. | Positive/negative traces with PC and returned data; evidence for each response. This gate can precede G1 completion but does not replace it |
| G3: firmware/startup | Original Startup's observed RAM tests, firmware setup/protection and control transitions complete without bypasses. Capture first reset-vector fetch and execution of the actual uploaded/installed firmware. Where that firmware exposes A6's interface, check `$FBDD = $02` and its version byte, not a hardcoded host-side identity. Reach the normal idle/boot boundary without forcing PC or substituting ordinary IIe ROM. | Firmware source/hash and loaded-memory digest, setup transaction log, first instruction trace, status/protection observations |
| G4: display | First verify memory contents for 40/80-column text, normal/inverse/MouseText and documented graphics modes. Verify page/bank/mixed-mode changes against a specified reference. Then verify the original software's host display setup and transition to/from the IIe mode, including the documented LC 560x384 path (A3), without presuming 4 bpp. Require no out-of-range mirror access or deadline underrun; check offscreen contents and palette/stride restoration. | Frame captures or image hashes from a deterministic oracle; host video register/VRAM traces; underrun and bounds counters. Synthetic harness video passes only a renderer subtest |
| G5: storage | Use one configured boot device first, then exercise the required independent paths: Macintosh internal SuperDrive/SmartPort, host ProDOS hard-disk storage and external 5.25 controller. Verify boot, known-sector reads, write/read-back on disposable images, eject/no-media/error and write-protection handling. Recheck Mac floppy access after IIe use. Add UniDisk only when the target includes it; record it pending otherwise. | Sector/file checksums, original-image hashes unchanged, device-service trace, error/status results and shared-memory latency counters |
| G6: Option Panel and host services | Enter with Control-Command-Esc; Continue resumes the interrupted work; pending settings stay pending until Restart. Restart makes a cold reset and applies the settings (A2). Quit returns to a usable Mac desktop; relaunch works. Check text/graphics/palette restoration, input ownership, disk buffers, sound and interrupt state through transitions. Include host-memory expansion when implementing that service. RAM-disk preservation across Quit is not a pass criterion: A2 documents its erasure. | Saved Apple II state signature at controlled boundaries, Mac memory/file sentinels, before/after frames, actual control transactions and pending-request drain/reset checks |

For Continue, compare a controlled test program's logical continuation point and
RAM signature, not an arbitrary wall-clock PC snapshot. Whether the real card
halts, polls or exchanges a mailbox during the panel must come from evidence.
Restart does not imply that all physical RAM is cleared. Do not turn either
assumption into an implementation requirement.

G6 is a round-trip milestone, not exhaustive compatibility certification. The
repository target also includes serial/LocalTalk, joystick/paddles and period
peripherals. Preserve those requirements in the backlog and test their host/card
service ownership; omitting them from E1-E3 does not make them nonessential.

## Resource and memory gates

L1 gives the following measured host baseline; free counts are subtraction.
These replace the different October 10 figures in `docs/FEASIBILITY.md` for this
experiment plan only.

| Resource | Used / device capacity | Remaining |
| --- | ---: | ---: |
| ALMs | 32537 / 41910 | 9373 |
| Registers | 31166 used | No independent capacity budget inferred |
| Block memory bits | 4264704 / 5662720 | 1398016 raw bits |
| M10Ks | 528 / 553 | 25 |
| DSP blocks | 55 / 112 | 57 |
| PLLs | 5 / 6 | 1 |

Raw free memory bits are not allocatable M10K capacity: only 25 blocks are free.
At 10240 bits per block, 256 KiB requires at least 205 blocks before port/width
packing; even 128 KiB requires at least 103. The local byte-wide RAM precedent
instead predicts about 256/128 blocks respectively. These are arithmetic bounds
and packing estimates, not a synthesis result for card RAM.

A hypothetical scanout change from two 196608 x 8 memories to two 131072 x 8
memories saves 128 M10Ks at the current packing. Applied to L1, that would use
400 and leave 153. It still cannot house all 256 KiB of card memory; 128 KiB
would leave only 25 at the same packing. No such change was made. It requires
guest VRAM aperture/probing, row stride, offscreen storage, byte enables, mirror
bounds and mode-switch resynchronization checks. Display-size arithmetic is not
evidence that shrinking guest VRAM or mirror storage is compatible.

Use these provisional budgets instead of inventing an ALM total:

- Existing host: all added card logic, interfaces, caches, queues and probes must
  fit within the measured remainder, subject to a new combined placement.
- Isolated harness: measure the upstream MiSTer shell first; subtract its actual
  use from device totals, then measure CPU/control, bridge, RAM and observability
  additions. An on-chip 256 KiB latency reference is plausible to investigate,
  not guaranteed to fit with the shell and chosen port organization.
- Reduced host: do not credit removals until paired fits quantify them. Keep
  required floppy/storage, sound, display and serial services in the configuration.
  Removing an Ethernet requester must preserve the shared floppy path.
- DSP/PLL: do not allocate a new PLL or DSP merely because one is available. Test
  a common clock plus enables first where card timing permits; determine jitter,
  clock phase and wait-state requirements before choosing the final scheme.

For external RAM, each request needs an explicit ownership/completion contract
for CPU, host and any recovered display/service client. Host expansion RAM is
not automatically a second hardware memory bank or a DMA master: establish how
original software services it before adding hardware.

At one byte per CPU cycle, 1.9 MHz represents a synthetic 1.9 MB/s card-CPU
traffic envelope, with a nominal 526 ns cycle (980 ns at 1.02 MHz). Actual bus
phases, setup time, allowed stalls and host concurrency can make the deadline
shorter or alter the traffic. These rates are not a sufficient SDRAM test.
Measure maximum request-to-data time and service gaps during refresh, host bursts,
floppy, sound and display traffic. A memory-only harness can inject those loads;
E4 must validate the real schedule. Do not hide missed deadlines by slowing the
CPU unless verified original wait-state behavior permits it.

If scanout also moves externally, separately measure its burst deadline and
buffer occupancy. Conditional 560x384 at 60.15 Hz needs 6.47 MB/s active pixels at
4 bpp or 12.93 MB/s at 8 bpp, before other traffic. Neither depth is established
for the card's LC path here. A shared-memory average bandwidth calculation cannot
establish timely line delivery.

Fit acceptance is the actual device's resource limits, legal RAM/PLL placement,
and nonnegative required setup/hold/recovery/removal/pulse-width checks at all
applicable corners, with reviewed constraints and CDC. There is no arbitrary
utilization percentage gate. L2's existing violation must be resolved or precisely
accounted for as an open baseline defect, not reported as a timing-closed card
build. Critical card paths cannot be false-pathed to manufacture a pass.

## Observability and reproducible build requests

Use a shared trace record across simulation and FPGA capture:

```text
test_id, config_hash, sequence, clock_domain, local_cycle, master,
address, width, byte_enable, read_write, write_data, read_data,
request, completion, cpu_run_reset, bank_protect, irq_status
```

Order crossings by request/response sequence identifiers; counters in unrelated
clock domains are not a common timestamp. Retain cycle-level trace around the
first mismatch and summary counters elsewhere. Capture maximum latency, maximum
queue depth, lost/duplicate requests, deadline misses and trace overflow. Trigger
on the first probe, first firmware write, CPU release, first instruction, and
first failed assertion. A trace overflow makes that trace incomplete, not passing.
Instrument implemented signals only; unknown register fields stay unnamed.

The existing simulation `--noassert` default must not be inherited by a new
gate test. L6's same-clock simplified memory cannot prove SDRAM or asynchronous
CDC. Audit actual wrapper/configuration rather than relying on the older
`verilator/architecture.md` description, which differs from the current Makefile.

Future user-run Quartus measurements, after separate implementation authorization:

| Build | Controlled comparison | Required report |
| --- | --- | --- |
| B0 | Pinned upstream MiSTer shell plus sequencer/counters, no card; same device/tool/settings as B1/B2 | ALMs, registers, M10Ks and per-memory width/depth/ports, DSP/PLL, STA and constraints |
| B1 | B0 plus selected CPU, card memory/control and on-chip RAM reference | B1-B0 resource delta; memory-test and CPU signatures; actual RAM packing |
| B2 | Same card harness with external card RAM and needed queues/arbitration | Resource delta and worst latency under deterministic injected loads; physical MiSTer run required |
| B3 | Matching reproducible LC baseline and LC plus passing card module | Combined fit/STA, required host regression and G2-G6 traces; measure instrumentation costs and also validate probes-disabled build |
| B4 | Separate reduced-LC baseline and identical card addition, only if B3 cannot meet resources/timing/service deadlines | Measured savings and the same compatibility gates; one feature removal per comparison |

Every build needs source revision plus local-diff hash, exact QSF/SDC/IP inputs,
upstream `sys` revision, Quartus version, seed, parameter set, compiled media
manifest, reports and RBF hash. Device here is `5CSEBA6U23I7`; local QSF and fit
report identify seed 4. Synthesis totals are screening evidence; only placement
and STA plus physical tests establish the corresponding hardware gate. No full
Quartus build was requested or run by this research task.

## Execution boundary and decisions

Locally completed: working-rule/source/report inspection, primary-document text
checks, software-container header/hash inventory and bounded arithmetic. Bundled
Python was available. `iverilog`, `verilator`, `ghdl`, `yosys`, `quartus_sh` and
`pdftotext` were not resolved on this PowerShell PATH. This is not proof they are
uninstalled; no alternate toolchain was sought or downloaded.

Next local work can inspect extracted Startup resources/disassembly and design
tests without FPGA hardware. Executing E1/E2 requires a selected implementation,
testbench and simulator path. B0-B4 require user-run Quartus builds. E3-E5 also
require the user's MiSTer/SDRAM hardware and capture path. A host simulation can
exercise original software, but its simplified RAM cannot settle the physical
service-latency question.

- Continue full MacLC integration when the evidence-backed card model passes
  G1-G3, actual combined fit/STA meets the device and timing requirements, and
  concurrent memory clients meet their deadlines without required host regressions.
  Do not reduce the host merely because M10K use looks high.
- Try a separate reduced host when the full host demonstrably blocks resources,
  timing or memory service and a specific reduction has a measured benefit with
  compatible guest behavior. Reapply every required host/card gate. Keep upstream
  `sys` unchanged; adapt local integration outside it. License coverage remains a
  prerequisite to importing the host/component sources (see `docs/BASELINE.md`).
- Investigate in isolation when CPU/bridge correctness, card semantics or memory
  deadlines remain uncertain, or both host variants fail. An isolated result is
  useful subsystem evidence; it does not waive original Startup/Option Panel goals.
- A failing gate sends work to that subsystem and its first divergent trace.
  A missing input marks a gate pending. Neither result alone rejects card-first
  research or justifies patching original Startup to claim compatibility.

## Exact remaining inputs and next experiment

Missing: Note #10 contents and verified Gemini/PDS mapping/control semantics;
resource-fork-preserving extraction of the supplied archives with inner file
hashes; actual 2.1 version/firmware metadata; known LC ROM/System 6.0.8/host-disk
paths and hashes; simulator and Quartus executable paths; selected licensed
65C02/component revision; MiSTer SDRAM configuration and capture method. No
original LC/card hardware is available per `docs/RESEARCH.md`; independent
silicon timing/trace evidence therefore remains an external validation input.
Do not classify a generic IIe emulator as that oracle.

The next concrete experiment is E0: use a preserved copy of
`local/software/Apple-IIe-Card-v2-1.sit`, verify its application version and
resource forks, then locate and record the first absent-card branch on the
chosen LC/System 6.0.8 baseline. Deliver the preceding card-facing accesses with
address, width, lanes, data, completion/exception and 68k PC, and identify which
reply would change the branch. If execution is unavailable, finish the bounded
static slice first and label its unexecuted paths. That result enables a small
evidence-backed E2 replay without committing to a full LC/card build. In parallel,
the first user-run FPGA experiment should be B0/B2-style memory service testing
once a harness exists; no fabricated register map is needed for that measurement.
