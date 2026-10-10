# External card-memory experiment

2026-10-22. Analytical experiment completed; no Quartus, HDL simulation, hardware
run, source import, guest-media change or host edit. All new files are task-local.

## Result

Test a serialized 256 KiB card store with synthetic host and 65C02 requesters,
first against the existing SDRAM read interface, then against byte-write support.
The current idle-only spare port cannot guarantee a CPU deadline. A bounded
arbiter and completion adapter are prerequisites, even after Ethernet removal.
Do not integrate an unlicensed CPU or guess the Gemini host register map to run
this experiment. The specification in MEASURE.md needs neither.

The executed 80-case response-time calculation finds conditional bounds of
415 ns with no queued competitor, 600 ns with one, and 662 ns with a 16-tick
additional blackout. These use an optimistic four-tick adapter allowance. Only
the first fits a full nominal 1.9 MHz cycle (526 ns); all fit 1.02 MHz (980 ns).
A twelve-tick adapter raises even the first bound to 538 ns. These are assumed
worst-case bounds, not observed latency or proof that a faster design is
impossible. The available sampling window may be shorter than one CPU cycle.

## Verified inputs and changed baseline

INPUTS.csv records exact SHA256 hashes and byte counts of local inputs.
Apple-IIe-Card HEAD is `0cc0600ae13700b68d2935da888cc4a74e38b267`.
Existing README and research/rules changes were preserved.

MacLC was inspected read-only at
`C:/Workspace/Git/MacLC_MiSTer`, HEAD
`07770d622facce6215dc98daa197511286817825`, parent
`814a7e0d1df1700ca7cbf02a2b9fea0243fcaf86`. The working tree additionally has
a MacLC.qsf whitespace/newline change. HEAD removes Ethernet, TV/de-flicker,
CD/audio, external floppy and MT32-pi/Toolbox paths; BUILD.md:11-21 describes
the retained internal floppy, two SCSI disks and progressive video. The actual
files.qip/QSF diff confirms removal of Ethernet/TV source assignments. This
does not measure savings or prove reduced-host boot correctness.

At initial inspection, `output_files/MacLC.fit.summary` said Oct 22
17:59:50, Quartus 17.0.2 Build 602 Lite, sys_top, 5CSEBA6U23I7:

| Original-host report | Used / capacity | Arithmetic remainder |
| --- | ---: | ---: |
| ALMs needed | 32,537 / 41,910 | 9,373 |
| ALMs placed | 36,144 / 41,910 | 5,766 |
| M10Ks | 528 / 553 | 25 |
| DSP blocks | 55 / 112 | 57 |
| PLLs | 5 / 6 | 1 |

Registers: 31,166; logical block-memory bits: 4,264,704. The fit report
:5483-5499 distinguishes needed/placed ALMs and reports 97% LAB occupancy.
STA summary still has HDMI setup slack -0.084 ns at slow 1100 mV/-40 C.
These original reports precede reduction commit 18:41:59 -0400; INPUTS.csv
preserves their initial hashes. They establish neither reduced-host utilization
nor its timing. This corrects the now-stale first-round host HEAD of 814a7e0.

During final verification, the separate host build replaced these report files.
The newly observed fit at 18:57:15 reports 22,899 ALMs needed, 23,014 registers,
482 M10Ks, 3,867,392 logical memory bits, 45 DSPs and four PLLs. Arithmetic
remainders are 19,011 ALMs needed and 71 M10Ks. LATE-FIT-SUMMARY.txt preserves
that summary; INPUTS-LATE.csv records the replacement report hashes. The new STA
summary's 184 reported slack entries have a minimum of +0.076 ns. This compact
observation does not audit constraints, I/O timing or source-to-build identity;
the separate host owner must establish those before treating it as the reduced
baseline. No build was started here. Neither 71 free blocks nor the old 25 can
hold the full 256-block byte-wide card store. Source line citations below refer
to 07770d6; original fit/STA citations above describe the initial reports,
which are no longer the live files.

`local/Apple-II_MiSTer/` contains a ZIP, not a Git checkout. Running git there
finds the enclosing card repository and gives the wrong source revision.
The ZIP SHA256 is
`c474744878f2e41865d08eccc8b1f4f7d2b3db6a34ba13d75f3424a839825a9d`;
its archive comment identifies `c701e64099d633a26cb1de002edfae07fb16a8fa`.
ZIP-SOURCES.csv verifies four relevant Git blob hashes against the first-round
manifest. No sources were extracted or copied into tracked output.

Inspected ZIP sources: WDC CPU `rtl/cpu/wdc65c02/cpu_65c02.sv:11-14,591-639`
samples data/advances the bus on enabled cycles; main execution additionally
requires !stall and rdy. Interrupt sampling and stopping CE differ. The CPU
and ALU have Jamie Blanks copyright notices, with no explicit reuse grant found;
`rtl/apple2.v` has attribution without a grant. `Apple-II.sv:5-19` carries
GPL-2.0-or-later for that wrapper, not blanket coverage for dependencies.
LC `rtl/sdram.v:5-18` carries GPL-3.0-or-later. This experiment imports none.
The standalone `apple2.v:278-320` schedules CPU/video RAM reads by phases and
returns main/aux in parallel. It is not an external-memory handshake wrapper.

Rechecked [Apple IIe Technical Note #10, Memory Access and Timing and Processor
Speed](https://mirrors.apple2.org.za/ground.icaen.uiowa.edu/Mirrors/umich/technotes/tn/aiie/TN.AIIE.010):
Startup 1.0 services trapped accesses while the CPU is suspended. Active display
writes have exceptions including screen holes and slot-6 motor activity.
Ordinary RAM latency must be counted separately from those intentional service
pauses. The note does not supply a PDS aperture, firmware physical layout or
arbitration bound. Its normal-speed description is approximate; the 1.02/1.9 MHz
design inputs and full 256 KiB physical store follow the card-resources report's
Apple hardware-specification evidence. No exact clock divider is established.

## Existing interface and placement

Paths below are relative to the read-only LC checkout at the revision above.

| Evidence | Consequence |
| --- | --- |
| `rtl/pll/pll_0002.v:25-36`, `MacLC.sv:105-113,2487` | Memory clock is 65 MHz, system clock 32.5 MHz; names/comments saying 64/128 MHz are stale. |
| `rtl/sdram.v:345-352,466-501` | Priority is floppy window, download, CPU, spare port. Spare admission requires no host oe/we level, parity, no floppy guard/window and refresh age below 480. Continuous host requests can starve it. |
| `MacLC.sv:2531-2537` | Spare eth_* port now belongs to floppy writeback reads. Preserve its stable bundle and distinct response; there is no free dedicated card port. |
| `rtl/sdram.v:448-458,494-501` | Spare read ack and data appear together at E7 after ACTIVE E0. Writes acknowledge at E0, before CAS E2. Ack is held until request drops. Completion cannot mean both posted acceptance and memory visibility. |
| `rtl/sdram.v:477-478` | Spare writes force ds=11: both bytes. Byte writes cannot safely reuse it directly. |
| `rtl/sdram.v:473-481` | Only address bits 22:0 reach row/bank/column. Input bit 23 is ignored; apparent higher regions alias. |
| `rtl/addrController_top.v:161-167,199-214` | Existing map uses word 000000-4FFFFF RAM, 500000-53FFFF ROM, 580000-5BFFFF VRAM, 600000-7FFFFF floppy regions. Preserve these and verify every requester before allocation. |
| `MacLC.sv:28-34,1126` | DDR is tied inactive at clk_sys; pds_claim is tied low. Earlier Ethernet/TV/PDS mux details no longer describe this host. Card host access needs a new integration seam. |

Placement choices:

- Full BRAM: 256 blocks at ordinary 1024x8 packing; raw 10,240-bit lower
  bound is 205. Neither fits the original host's 25 blocks or the late fit's
  71. Dual ports still require collision ordering.
- Shared SDRAM: contiguous 128K words, with byte masks. Word 540000-55FFFF
  (byte A80000-ABFFFF) is a candidate gap in the inspected map, not a reservation.
  Confirm installed capacity, every producer's range, aliases and startup clears
  before use. It needs at least 16 MiB addressable storage under this map.
- DDR: a reserved 256 KiB region through existing MiSTer DDRAM signals is an
  alternative. Recover sys allocation/address units and verify scaler/HPS
  coexistence before selecting an address; do not edit sys. No measured DDR
  latency bound exists here. Random byte reads cannot rely on burst throughput.
- Hybrid BRAM/external: requires the physical firmware/bank layout first.
  A 128 KiB BRAM subset still costs 128 blocks, exceeding even the late 71.
  A cache adds coherence work and cannot conceal an arbitrary cold read delay.

Do not duplicate the optional 1 MiB memory expansion service: it is host RAM
allocation and software service, separate from the card's 256 KiB store.

## Proposed transaction and ownership contract

This is an experiment interface, not a recovered Gemini register specification.
Use one outstanding request per master and one shared serialized commit order.
Internal physical card address is 18 bits; bank translation precedes acceptance.
No assumption assigns the upper physical 128 KiB to video or ROM.

| Channel | Fields and edge semantics, in memory clock domain |
| --- | --- |
| Request, CPU and host separately | valid, ready, write, addr[17:0], wdata[15:0], be[1:0]. Accept on valid && ready; hold bundle until accepted. CPU uses one byte lane; host test requests use aligned one/two-byte accesses. Reject odd two-byte requests in this harness. |
| Response, per master | valid, ready, rdata[15:0], denied. Hold data/status until consumed; issue exactly one response per accepted request, including denied writes. |
| Memory adapter | One frozen owner/address/write bundle until native ack and data are captured. Drain request/ack back to zero before reuse of the legacy port. Do not route host cpu_done to the card. |
| Quiesce | Stop acceptance of CPU cycles, finish the accepted memory operation, drain posted writes, then assert stopped. Bank/protection changes take effect only at this boundary in the test. Reset cannot cancel a physically issued write; drain it before beginning the next epoch. |

At acceptance, check a test-only physical-page protection bitmap and an explicit
loader-unlock state. Denied CPU writes leave storage unchanged. Firmware loading
is allowed only while stopped and unlocked; readback and a write-drain fence
precede protection lock and CPU release. Test this policy; do not map it to
Startup $0D bit 3 without evidence. The first-round static observations establish
a memory context change and stream/address candidates, not protection semantics.

Concurrent same-byte accesses have arbiter order: a read sees the last committed
write before it. Cross-word host accesses are separate ordered operations unless
later evidence requires atomicity. A trapped write commits once, captures one
service record, and resumes only on explicit host service completion. Ordinary
RAM completion and trap release are distinct events. A trapped read consumes
host-supplied data once. Host service can access card memory while CPU is stopped.

Choose byte-enable support on a dedicated adapter/controller port for the final
experiment. A temporary whole-word-port test can use atomic read-modify-write:
retain ownership across read and write, and prevent all same-word intervening
writers. This takes two SDRAM transactions, not the one modeled below. With two
services and a four-tick gap, add 12 ticks: even the optimistic 27 becomes 39,
over the fast budget. Do not drop the untouched byte or acknowledge a posted
write as globally committed. Stores followed by host readback require a fence.

Small buffers: one request/response slot per requester plus one memory-owner
register; start without cache or posted CPU writes. A 16-entry descriptor FIFO
at an assumed 64 bits/entry is 1024 logical bits, not a measured M10K allocation.
Two 1 KiB byte stream queues would normally cost two M10Ks; they are optional,
not a latency solution. Protection at an assumed 1 KiB granularity uses 256 bits.
Page size, permissions and descriptor size are test choices, not card facts.
No ALM, register, DSP or PLL measurements were made for this glue.

## Executed latency model

`latency-model.ps1` is a bounded analytical sweep with no runtime dependencies
beyond PowerShell. `model-results.csv` contains its 80 default cases. Default
checks verified the case count, 27-tick optimistic bound and crossing sensitivity.
It models one outstanding CPU read and Q complete competing transactions allowed
ahead of it, including queued host/card transfers. It is not cycle simulation,
a workload trace or an execution test of the CPU/controller.

At 65 MHz, tick = 15.384615 ns. Nominal cycle budgets are 63.725 ticks at
1.02 MHz and 34.211 at 1.9 MHz. Use floors 63 and 34 for conservative whole-tick
budgets; actual launch/sample phases and input setup must later tighten them.

Bound in ticks:

`L = H + B + R + G + P + S + Q * (S + T)`

| Term | Default | Evidence or assumption |
| --- | ---: | --- |
| S, own/competing service occupancy | 8 | Source E0..E7 sequence; next issue E8. Read data E7; rounding to eight is conservative. |
| B, residual operation already running | 8 | At most one non-preemptible access; rounded upward. |
| R, one refresh interruption | 6 | Source refresh issue followed by five ref_busy ticks. Assumes at most one during this bound. |
| P, start alignment | 1 | Source t[0] admission; assumes same parity policy. |
| H, adapter request/response overhead | 4 or 12 | Assumed total, not measured. Four ticks allows one clk_sys tick each direction; twelve illustrates synchronization/registration cost. Neither is a CDC proof. |
| T, competing transaction turnaround | 4 | Assumed ack/request low and rearm cost; must measure legacy level handshake. |
| G, cumulative extra exclusion | 0,8,16,32 | Sensitivity to floppy guards/windows/downloads; NOT measured floppy timing. |
| Q, transactions admitted ahead | 0,1,2,4,8 | Enforceable arbitration policy parameter; never inferred from average host load. |

The sum is valid only if no further unaccounted transaction, refresh or exclusion
can intervene. With recurring exclusions, prove a cumulative G over the entire
response interval; do not add a single-window length and claim a global bound.
Current idle-only arbitration has unbounded Q/G and therefore no finite result.

| H | G | Q | Bound ticks / ns | 1.02 MHz margin | 1.9 MHz margin |
| ---: | ---: | ---: | ---: | ---: | ---: |
| 4 | 0 | 0 | 27 / 415.385 | 36 ticks | 7 ticks |
| 4 | 0 | 1 | 39 / 600.000 | 24 | -5 |
| 4 | 16 | 0 | 43 / 661.538 | 20 | -9 |
| 12 | 0 | 0 | 35 / 538.462 | 28 | -1 |
| 12 | 16 | 1 | 63 / 969.231 | 0 | -29 |

At one external transaction per byte cycle, normal/fast payload is 1.02/1.9 MB/s;
whole-word traffic is 2.04/3.8 MB/s and ideal service occupancy 12.55%/23.38%.
The eight-tick controller ceiling is 8.125 million transactions/s or 16.25 MB/s
word payload before all other work. The 130 MB/s pin-rate ceiling is irrelevant
to a single random access deadline. Atomic byte RMW doubles transaction demand
to 25.11%/46.77%, before turnaround. No display scanout load is added: host
scanout currently uses BRAM. Host rendering writes still compete normally.

Suggested arbiter comparison: (A) unchanged idle-only negative control;
(B) card ordinary-memory reads take the next eligible grant after the current
access and mandatory floppy/refresh work (Q=0); (C) bounded fair service allowing
one host/card operation first (Q=1). A host burst must be split into individual
grants. B must also have a measured host/floppy progress bound; CPU priority alone
is not a complete integration policy. Firmware bulk loading occurs stopped and
does not require a CPU-cycle deadline. Intentional traps have a separate,
host-software-defined service duration; never disguise RAM stalls as traps.

## Next gate and missing evidence

MEASURE.md gives the smallest user-run procedure and standalone harness contract.
No HDL/synthesis project is supplied: byte masks, new bounded arbitration and
board-safe region selection are not yet implemented interfaces, while copying
the standalone CPU would cross unresolved license boundaries. A self-authored
traffic generator is sufficient once those concrete choices are made.

Needed for hardware: installed SDRAM size/configuration, confirmed scratch
reservation, the owner-approved isolated build location and physical MiSTer run.
Needed to claim historical timing: exact card clock/sample behavior, stop/reset
ordering, bank/protection map and host memory-port width/side effects, followed
by original-software traces. The late reduced-host fit/STA reports must be paired
with their source/configuration hashes. The bounded calculation remains useful
without these inputs; it establishes the required measurements, not compatibility.
