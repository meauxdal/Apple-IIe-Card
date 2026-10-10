# Reusable FPGA components

Task 03, inspected 2026-10-22. Research only; no sources imported, HDL changed,
builds run, guest media modified, commits made, or other task outputs required.

## Conclusion

Apple-II_MiSTer is useful as a component and behavioral reference, not a card
implementation to transplant. Its smallest promising CPU dependency is two
SystemVerilog files, `wdc65c02/cpu_65c02.sv` and `wdc65c02/cpu_alu.sv`. Both lack
an explicit reuse grant in the inspected revision. Treat selection as conditional
on permission and independent bus-cycle validation. No inspected alternative is
an established, drop-in, accurate IIe Card CPU with complete license evidence.

Ordinary IIe banking is concentrated in `rtl/apple2.v`, but that file also embeds
two CPU instances, video timing, a fixed ROM, and Saturn support. Use it to locate
and test ordinary IIe behavior; card-specific mapping, firmware protection and
Gemini/PDS control still need evidence and separate implementation.

The immediate integration risk is memory. The standalone core declares 256 KiB
of main/auxiliary/Saturn RAM and 68 KiB of two-drive WOZ track/metadata buffers.
The current LC fit has only 25 M10Ks free. Even one 32 KiB track buffer exceeds
their combined raw bit capacity. External memory and buffering experiments are
necessary before choosing an integration target. This does not establish that
card logic itself cannot fit.

## Revisions and evidence scope

Pinned revisions below were obtained from GitHub's commit/tree APIs. All path
and line references use these revisions. [SOURCE-MANIFEST.json](../../../../MacLC_MiSTer/tests/iie/fixtures/research/fpga-components/SOURCE-MANIFEST.json)
records inspected source paths, Git blob SHA-1 identifiers and immutable URLs;
it contains metadata, not implementation sources.

| Label | Repository | Revision |
| --- | --- | --- |
| A | [MiSTer-devel/Apple-II_MiSTer][A] | `c701e64099d633a26cb1de002edfae07fb16a8fa`, 2026-10-14, release 20261013 |
| M | [gyurco/apple2efpga][M] | `518f05fba289fa7effe9d7a46a38a856d01c06e0`, 2025-03-14 |
| T | [mist-devel/T65][T] | `7027ad169553911b1d55ce6d220364e7c8595b94`, 2022-11-13 |
| R | [Arlet/verilog-65C02-microcode][R] | `46aaeb8e01e49d49bbc9918eabe17eee50620b2a`, 2023-03-29, default branch `main` |
| H | [hoglet67/CoPro6502][H] | `3c796eacb5b4b5d56c9ad074a309deea7b8cf823`, 2019-02-01 |

Local rules, README, FEASIBILITY, BASELINE, RESEARCH and RESEARCH-TASKS were read.
Apple-IIe-Card HEAD was `0cc0600ae13700b68d2935da888cc4a74e38b267`.
MacLC HEAD was `814a7e0d1df1700ca7cbf02a2b9fea0243fcaf86`; its existing
`MacLC.qsf` modification was preserved. No Apple-II_MiSTer checkout was present
in the inspected immediate `C:/Workspace/Git/` directory inventory. Online
sources were read through GitHub; no clone or source download was written.

Apple's [TIL06571, Hardware Specifications][spec], PDF p. 2, establishes a 65C02
at 1.02/1.9 MHz, two 64 KiB address banks, 256 KiB physical card RAM, firmware in
protected RAM, host RAM use and supported drives/display modes. It does not
establish CPU manufacturer/stepping, bus-cycle details or a Gemini register map.
Those distinctions govern candidate suitability.

## Component boundaries in Apple-II_MiSTer

| Component at A | Observed interface and dependencies | Card use |
| --- | --- | --- |
| `rtl/cpu/wdc65c02/cpu_65c02.sv`, `cpu_alu.sv` | `wdc65c02` plus combinational `wdc65c02_alu`; 16-bit address, 8-bit input/output, write, SYNC, vector/interrupt state; `clk`, `ce`, synchronous active-high reset, `stall`, `rdy`, active-low IRQ/NMI; optional state bus | First CPU candidate, conditional on license and silicon-variant tests |
| `rtl/apple2.v` | Ordinary address decode and soft switches, language-card/main/aux selection; also instantiates both NMOS and WDC CPUs, `ramcard`, timing/video and fixed ROM | Reference/extraction boundary, not a ready card bus wrapper |
| `rtl/timing_generator.v`, `rtl/video_generator.v` | 14.31818 MHz IIe timing/HAL equations, CPU enables, video addresses, character lookup/shift output, PAL mode | Useful for ordinary IIe timing tests; prove what Gemini exposes before retaining/replacing |
| `rtl/rom.v` | Synchronous initialized memory; `apple2.v:793-798` fixes 16 KiB `apple2e.hex` | Replace with evidence-backed firmware RAM/protection; standalone ROM is not Startup upload behavior |
| `rtl/ramcard.v` | Saturn slot-5 banking at C0Dx, 18-bit RAM address | Exclude: matching the card's physical byte count does not make Saturn its memory model |
| `rtl/woz/disk_ii_woz.sv` and WOZ dependencies | Slot-6 controller, two flux-drive models and per-drive block-image engines | Conditional later disk reference/backend; not proven to match Gemini's floppy controller |
| `rtl/apple2_top.v` | Adds keyboard, paddle counters, disk, HDD, serial, mouse, sound cards, Z80 and video pipeline | Exclude from initial card dependency set |
| `Apple-II.sv`, `files.qip` | MiSTer shell interface, PLL/video/HPS, main/aux/Saturn BRAM, state-manager/DDR and image mounting | Reference only. Do not merge a second complete shell into LC |

Boundary evidence: A `files.qip:2-59`; `apple2.v:79-100,278-320,328-419,
464-605,617-678,705-798`; `apple2_top.v:487-499,697-743,779-975,1002-1123`;
`Apple-II.sv:775-875`. These paths are linked in the manifest.

### CPU timing and accuracy caveats

A WDC CPU samples `din` and launches the next bus cycle on `ce`. The 6 MHz
comment in its port list describes its GameKing lineage, not a required IIe
Card rate. `ce_n` has no phase-1 function (`cpu_65c02.sv:1428-1429`). Main state
advances under `ce && !stall && rdy && !in_stp` when state loading is inactive;
reset takes precedence. IRQ/NMI
sampling continues on `ce` while stalled/RDY-low (`591-639`). Thus stopping
`ce`, asserting `stall`, and pulling `rdy` low are observably different.

The standalone instance ties `stp_nop=1`, making STP a NOP (`apple2.v:765-788`).
Do not inherit this policy for the card without checking its actual CPU. The
WDC core includes Rockwell bit operations, WAI/STP and WDC undefined-opcode
timing; a generic label of "65C02" does not establish those semantics for the
card. Keep reset, decimal flags/cycles, dummy reads, RMW accesses, interrupt
polling, NOP lengths, WAI/STP and RDY behavior on the validation list.

A `wdc65c02/README.md:3-11` claims SingleStepTests/perfect6502 validation;
`cpu_alu.sv:82-87` claims zero ADC flag mismatches against several variants.
These are author claims, not tests rerun here. A's complete tree contains no
corresponding test harness/results. The older CPU and disk modules' comments
also describe testing; comments alone do not establish a reproducible pass.

### Memory and clocking are not interchangeable wrappers

A `apple2.v:278-320` time-multiplexes CPU/video addresses using PHASE_ZERO,
returns main and auxiliary data in parallel on a 16-bit `ram_do`, and latches
them at a specific AX/CAS/RAS/Q3 phase. `aux` chooses the write bank. Main/aux
selection also depends on ALTZP, RAMRD/RAMWRT, 80STORE, PAGE2 and HIRES
(`407-419,464-605`). CPU enable follows the PHASE_ZERO falling edge (`693-703`).
This is a scheduled BRAM interface, not a request/acknowledge external-memory
interface. Holding only the CPU does not define safe video sampling or
single-completion I/O writes; retained write/address outputs require an explicit
transaction wrapper. Test stalls on writes and I/O, not only RAM reads.

A `Apple-II.sv:790-823` instantiates 64 KiB main, 64 KiB auxiliary and 128 KiB
Saturn memories and registers their output again. `rtl/dpram.vhd:32-58` uses
Cyclone V `altsyncram`, bidirectional dual-port mode and per-port new-data reads.
Mixed-port collisions and host/CPU ownership still need a defined policy.
Its state-loading port is not a tested PDS access port.

A `rtl/pll/pll_0002.v:22-28` requests 57.272727 and 14.318181 MHz from 50 MHz.
`Apple-II.sdc:1-24` applies a video/gamma multicycle constraint, not a CPU/card
timing contract. None of that proves the card's 1.9 MHz schedule or LC clock
crossings. A CPU using enables need not inherently consume another PLL; whether
an accurate complete card does is unmeasured. Do not copy standalone video
constraints into LC. `apple2_top.v:698` also gates the disk clock with machine
enable/pause; re-evaluate clock control before reuse.

The ancestral [Edwards reconstruction][edwards], section "The Clock Generator"
(PDF pp. 2-3), explains the standalone II+'s stretched cycle and interleaved
CPU/video accesses. It supplies lineage, not Gemini clocking evidence.

## Other CPU candidates

| Candidate | Evidence and limits | Decision |
| --- | --- | --- |
| A WDC pair | Explicit bus-cycle sequencer, no explicit memory macro/PLL/DSP dependency; author claims instruction tests. Both files carry Jamie Blanks copyright only | Best first technical experiment; permission and trace validation remain open |
| M `R65Cx2.vhd` | Table-driven R65C02 by A. Daly, derived from Peter Wendrich; enable, active-low IRQ/NMI/reset, 16/8-bit bus, active-low write and debug registers (`1-32`). Header supplies attribution, not a reuse grant | Historical comparison; no reason to prefer its unresolved rights/accuracy over A |
| T `T65.vhd`, `T65_ALU.vhd`, `T65_MCode.vhd`, `T65_Pack.vhd` | BSD-style source/synthesized-form permission in each file. README:43-48 and `T65.vhd:102-107` explicitly describe incomplete/untested 65C02 mode and missing instructions. RDY is read-only gated internally (`255-256`); Enable is separate | Reject as an unmodified card 65C02 despite clear license notices |
| R `generic/` microcoded CPU | Seven HDL files plus `microcode.hex`, 512x32 control ROM. README:60-92 documents absent extensions and deliberately reduced cycle counts, including no taken-branch/page-cross penalties. Next-address `AD` can change during RDY-low (`10-37`) | Reject for historical timing accuracy; "small" is a design goal, not a Cyclone V measurement |
| H `src/Arlet/cpu_65c02.v`, `ALU.v` | CPU header explicitly grants reuse for Ottens and Banks/Spittles contributions. README documents synchronous-memory interface, missing Rockwell/WDC opcodes, disabled CMOS BCD flags and a wait-state DIHOLD issue. CPU enables NOP support but comments out correct BCD flags (`39-49`) | Secondary comparison only; fix/validate documented behavior and establish ALU license coverage before adoption |

R's `generic/fsm/README.md` expressly says its alternate controller is unfinished
and incorrect. Its Spartan-6 implementation uses vendor primitives; neither
directory is a Cyclone V resource baseline. H reports 80 MHz in an XC6SLX9-2
Matchbox configuration with 64 KiB internal RAM, without a pinned fit report or
tool version. That is an author-reported timing result, not ALMs or card fit.

## Per-file license evidence

No root LICENSE/COPYING/NOTICE file was found in A's complete recursive tree.
Inspect grants individually; the GPL notice on a wrapper does not establish
permission for every nested dependency. "No grant found" means the inspected
file contains no explicit permission/SPDX notice; it is not a claim about all
possible external grants. No such external grant was assumed here.

| Revision/path | Inspected evidence | Reuse status from this audit |
| --- | --- | --- |
| A `rtl/cpu/wdc65c02/cpu_65c02.sv` | Line 1 Jamie Blanks copyright; entire file inspected for grant | Unresolved |
| A `rtl/cpu/wdc65c02/cpu_alu.sv` | Line 1 same copyright; no grant | Unresolved |
| A `rtl/apple2.v` | Lines 1-9 Edwards lineage; no grant | Unresolved |
| A `rtl/timing_generator.v` | Lines 3-13 Szombathelyi/Edwards attribution; no grant | Unresolved |
| A `rtl/video_generator.v` | Lines 3-18 same lineage; no grant | Unresolved |
| A `rtl/apple2_font_rom.v` | No notice; loads `video2.hex` at line 19 | Unresolved; exclude standalone font dependency |
| A `rtl/ramcard.v` | Lines 1-2 Alex Freed lineage; no grant | Unresolved; excluded |
| A `rtl/rom.v` | No grant or copyright notice found | Unresolved; exclude fixed ROM |
| A `rtl/dpram.vhd` | No grant; instantiates vendor `altsyncram` | Wrapper and vendor dependency need appropriate coverage |
| A `rtl/spram.vhd` | No grant found | Unresolved |
| A `rtl/apple2_top.v` | Lines 4-17 W. Soltys, GPL-3.0-or-later | Explicit grant for this file; dependency coverage separate |
| A `Apple-II.sv` | Lines 5-19 Sorgelig, GPL-2.0-or-later | Explicit grant; exclude standalone wrapper |
| A `rtl/video/video_pipeline.sv` | Lines 1-2 SPDX MIT, Newsdee copyright | Explicit identifier; check dependency closure before import |
| A `rtl/woz/disk_ii_woz.sv` | Behavioral/provenance comments, no grant | Unresolved |
| A `rtl/woz/disk_ii_rom.v` | Lines 1-9 identify and embed a 256-byte Disk II boot ROM; no grant | Unresolved code/image rights; not card firmware |
| A `rtl/woz/flux_drive.v` | Lines 4-17 Alan Steremberg, GPL-3.0-or-later | Explicit grant |
| A `rtl/woz/woz_floppy_controller.sv` | Lines 4-17 same author/grant | Explicit grant |
| A `rtl/woz/woz_bram.sv` | No grant found | Unresolved |
| A `rtl/woz/woz_cell525.sv` | Timing/test comments, no grant | Unresolved |
| M `R65Cx2.vhd` | Lines 3-8 Daly/Wendrich lineage, copyright | Unresolved |
| M `disk_ii.vhd` | Lines 7-8 Edwards/Szombathelyi attribution | Unresolved; older nibble backend, not assumed licensed fallback |
| T `T65.vhd` | Header includes permission, retention, synthesized-form notices, nonendorsement and disclaimer | Explicit BSD-style terms |
| T `T65_ALU.vhd` | Lines 11-43, same conditions | Explicit BSD-style terms |
| T `T65_MCode.vhd` | Lines 11-43, same conditions | Explicit BSD-style terms |
| T `T65_Pack.vhd` | Lines 11-43, same conditions | Explicit BSD-style terms |
| R `generic/cpu.v`, `alu.v`, `abl.v`, `abh.v`, `ctl.v`, `regfile.v` | Each has Ottens copyright; no grant found in any | Each unresolved |
| R `generic/microcode.v` | No notice; no root license in tree | Unresolved; control-image rights also need checking |
| H `src/Arlet/cpu_65c02.v` | Lines 4-18 explicit permissive notices from named contributors | Retain both notices |
| H `src/Arlet/ALU.v` | No in-file license notice; root contains GPLv3 text | Record root text, but establish applicability/provenance before importing this dependency |

ROM/keyboard/font/slot image availability does not establish redistribution
permission or identity with card firmware. No image rights were inferred.

## Resource evidence and limits

**Measured local report, not a card estimate:**
`C:/Workspace/Git/MacLC_MiSTer/output_files/MacLC.fit.summary`, successful fitter
run 2026-10-22 17:59:50 as printed, Quartus 17.0.2 Build 602 Lite,
5CSEBA6U23I7, revision MacLC, top `sys_top`: 32,537/41,910 ALMs, 31,166 registers,
528/553 RAM blocks, 4,264,704/5,662,720 block-memory bits, 55/112 DSP blocks and
5/6 PLLs. Remaining: 9,373 ALMs, 25 M10Ks, 57 DSPs and one PLL. Source equivalence
and timing closure were not established. No card/65C02 hierarchy was found by a
targeted search of its fit report.

SHA256, summary: `d3429403e93470cacb013fe3e4bb3a7ae0df6d597788bb1ff1fcce5e73a1fe41`.
SHA256, `MacLC.fit.rpt`: `f8970e69253ee34560c4a554b2936d1d73b6d668650a06d2998c22e9cb9adbae`.
The latter's RAM Summary lines 10270-10271 assign 192 M10Ks to each 196608x8
dual-clock scanout memory. This supports a 1024x8-per-block planning example;
it is not a measurement of A's differently configured RAMs.

| Source-declared memory at A | Logical capacity | Packing estimate at 1024x8/M10K |
| --- | ---: | ---: |
| Main plus auxiliary, `Apple-II.sv:790-807` | 128 KiB / 1,048,576 bits | 128 M10Ks |
| Saturn, `810-817` | 128 KiB / 1,048,576 bits | 128 M10Ks, excluded |
| Two 5.25-inch WOZ tracks | 2 x 32 KiB | 64 M10Ks |
| Two WOZ metadata RAMs | 2 x 2 KiB | 4 M10Ks |
| Standalone main/aux/Saturn plus those disk buffers | 324 KiB / 2,654,208 bits | 324 M10Ks before ROMs/video/other buffers |

Disk declaration evidence: `disk_ii_woz.sv:163` two-drive generate and `298` selects
`IS_35_INCH=0`; `woz_floppy_controller.sv:21-24,99-119,179-212` declares a 32 KiB
track and 2 KiB metadata per drive, with the second-side RAM generated only for
3.5-inch configuration. Parameter values take precedence over stale nearby
"16KB" comments. These are declared storage capacities, not fitted allocations.
The disk wrapper also instantiates `disk_ii_rom.v` at line 478. Separately,
`video_generator.v:69-85` declares an 8 KiB writable character memory initialized
from `video2.hex`; it is not included in the table's RAM/buffer subtotal.

Free M10K raw capacity is only 25 x 10240 = 256000 bits = 31.25 KiB; this bound
holds even with ideal packing. The full 256 KiB card RAM alone has a raw-capacity
lower bound of 205 blocks, or 256 at the example byte-wide packing. Host expansion
RAM is a different service; do not automatically add another MiB of FPGA BRAM.

A's tree has no fit/map/timing reports or resource summaries. Releases contain
bitstreams, which do not supply component utilization or source-equivalent fit
evidence. The inspected T/M/R trees likewise supplied no applicable component
fit report. No numerical CPU ALM/register estimate is justified by these sources.
The WDC pair declares no RAM arrays or vendor PLL/DSP instances: zero dedicated
RAM/DSP/PLL use is a structural expectation to test, not a fitted result. Glue,
banking, host bridge, timing and external-memory arbiters remain unmeasured.

## Smallest candidate set and missing card work

Start with the A WDC CPU/ALU pair only, once its reuse terms are established.
Tie state writes inactive and keep diagnostic outputs observable. Add an
independently specified memory transaction wrapper and only the IIe banking
needed for the first experiment. Do not take all of `files.qip` or instantiate
`apple2_top` just to obtain its CPU.

Exclude the NMOS CPU, Z80/T80 SoftCard, Saturn, Mockingboards, physical Apple
mouse-card MCU, standalone SSC, no-slot clock, HDD driver ROM, PS/2/virtual
keyboard, save-state/DDR manager, disk sounds/overlays, standalone palette and
composite processing. These are ordinary machine/backend features, not evidence
for additional card hardware. Exclusion here means initial dependency scope;
it does not remove the required original-card input, storage, sound or display
behavior. Mac-serviced equivalents still need their original protocol.

Neither A nor the alternatives provides verified Gemini/PDS identification,
access widths/acknowledgement, host/card RAM windows, CPU reset/run/halt/speed
control, protected firmware mapping, interrupts/mailboxes, host expansion-memory
services, or display/Option Panel switching. The ordinary IIe VBL/floating-bus
and soft-switch semantics must also be reconciled with Gemini; dropping the
standalone video pipeline does not prove all timing logic is unnecessary.

For 5.25-inch images, WOZ is a later conditional backend candidate. Its P6-style
controller and drive model are not a proven implementation of the card's
controller. Image conversion depends on Main_MiSTer, not just HDL
(`disk_ii_woz.sv:19-20`). `IS_35_INCH` support in a flux engine does not establish
white UniDisk 3.5 SmartPort compatibility, and the card's Mac-serviced internal
storage must not be replaced with A's private slot-7 HDD firmware.

## Next concrete experiments

1. Obtain file-specific reuse coverage for A's WDC pair and banking/timing
   candidates. Prepare an isolated CPU simulation using the pinned pair, a
   transaction log, and a memory model with bounded completion delay. Run
   reset/vector, decimal ADC/SBC, page crossing, RMW and IRQ/NMI sequences;
   insert pauses at each read/write phase and verify exactly one side effect
   per accepted bus cycle. Compare the intended card CPU variant, not only
   final register values. Exercise both STP policies explicitly until resolved.
2. Use the [SingleStepTests 65x02 corpus][sst] at
   `2f6980a2d95757486c7bee24355c360e40e2a224` plus
   [Klaus Dormann's tests][klaus] at
   `7954e2dbb49c469ea286070bf46cdd71aeb29e4b` as complementary tests. The former
   README describes randomly generated emulator-reference tests, not direct
   hardware traces; the latter includes functional, extended-opcode, decimal
   and interrupt tests. Pin variant/configuration/test hashes and publish
   mismatch logs. Neither suite alone proves Gemini behavior.
3. After that gate, ask the user to run a small Quartus component fit, not a full
   LC build: 5CSEBA6U23I7/17.0.2, pinned CPU/ALU, constant WDC_MODE=1, state-write
   disabled, registered observable input/output harness, intended fabric clock
   constraint and separate CPU-enable rate. Keep outputs observable so logic
   survives optimization. Record CPU hierarchy and wrapper separately: ALMs,
   registers, RAM bits/M10Ks, DSPs, PLLs, warnings and setup/hold results.
4. Measure memory independently: actual 64Kx8/128Kx8 bidirectional-port
   configurations, WOZ 32Kx8 plus 2Kx8 per drive, and an external-memory wrapper
   with only bounded buffers in BRAM. Compare fitted allocation and collision
   behavior; do not substitute a dummy RAM for a real integrated fit claim.
   Stress host/card contention and worst-case latency against the eventual
   1.02/1.9 MHz schedules before adding display or storage.

No experiment above was executed in this research-only phase. Simulator commands
were absent from the current PATH check (`iverilog`, `verilator`, `yosys`,
`ghdl`); that is not proof the tools are uninstalled. Do not download substitutes.

Exact missing inputs: reusable-license evidence for the named unresolved files;
an Apple-II_MiSTer source-matched Quartus fit/map/STA report with configuration;
the current WDC core's claimed test harness, test revisions and logs; the card's
actual CPU marking/variant and Gemini timing/memory behavior; the selected
Startup image and uploaded firmware identity; and installed simulator paths
when experiments are authorized. Local card references contain the owner's
guide, ordinary IIe scan and display specification, but no Note #10 in the
inspected reference directory. These gaps limit adoption/compatibility claims;
they do not prevent the component boundaries and memory-capacity findings above.

[A]: https://github.com/MiSTer-devel/Apple-II_MiSTer/tree/c701e64099d633a26cb1de002edfae07fb16a8fa
[M]: https://github.com/gyurco/apple2efpga/tree/518f05fba289fa7effe9d7a46a38a856d01c06e0
[T]: https://github.com/mist-devel/T65/tree/7027ad169553911b1d55ce6d220364e7c8595b94
[R]: https://github.com/Arlet/verilog-65C02-microcode/tree/46aaeb8e01e49d49bbc9918eabe17eee50620b2a
[H]: https://github.com/hoglet67/CoPro6502/tree/3c796eacb5b4b5d56c9ad074a309deea7b8cf823
[spec]: https://savagetaylor.com/TIL/TIL06571.pdf
[edwards]: https://www.cs.columbia.edu/~sedwards/papers/edwards2009retrocomputing.pdf
[sst]: https://github.com/SingleStepTests/65x02/tree/2f6980a2d95757486c7bee24355c360e40e2a224
[klaus]: https://github.com/Klaus2m5/6502_65C02_functional_tests/tree/7954e2dbb49c469ea286070bf46cdd71aeb29e4b
