# Apple IIe Card FPGA resource estimate

Task 04. Inspected 2026-10-22. Research only; no synthesis, fitting, source
imports, guest-media changes, or changes outside this task directory.

## Conclusion

The card alone looks small enough for a useful MiSTer experiment. A provisional
CPU/memory/control harness budget is 1,000-2,800 ALMs plus 258-260 M10Ks with the
full 256 KiB card memory on chip. This excludes the MiSTer shell and does not
establish original-card compatibility.

Adding a minimally useful card to the existing LC is a different problem.
Reserve 1,350-5,200 incremental ALMs, 650-2,760 registers, and 2-10 M10Ks **with
card RAM external** and existing host services retained. These are low-confidence
engineering allowances, not measured component costs. The local LC fit leaves
9,373 ALMs needed, but only 25 M10Ks. Its current SDRAM spare requester also has
no guaranteed card-service deadline. Memory placement and arbitration are the
first integration gates; arithmetic alone cannot establish fit.

Fuller compatibility provisionally raises the card logic allowance to
1,950-7,200 ALMs before a contingency for unresolved display/Gemini behavior.
A deliberately adverse allocation reaches 11,700 ALMs and 100 M10Ks even with
card RAM external. That exceeds the current host's remainder. It is a stress
scenario, not evidence that the original card requires all those resources.

## Evidence and measurement baseline

Labels below: **M** = existing tool measurement; **S** = source observation;
**C** = arithmetic from stated assumptions; **E** = unmeasured estimate;
**U** = unresolved behavior. KiB means 1,024 bytes; bandwidth uses decimal MB/s.

The Apple-IIe-Card checkout began at
`0cc0600ae13700b68d2935da888cc4a74e38b267`; it contains no card HDL or resource
report. The LC checkout is
`C:/Workspace/Git/MacLC_MiSTer`, HEAD
`814a7e0d1df1700ca7cbf02a2b9fea0243fcaf86`.
Its existing `MacLC.qsf` modification is whitespace/newline only in the inspected
diff and was preserved. This does not prove build/source equivalence.

**M:** `output_files/MacLC.fit.summary`, lines 1-19: Quartus Prime Lite 17.0.2
Build 602, successful fitter run recorded as `Thu Oct 22 17:59:50 2026`,
`sys_top`, `5CSEBA6U23I7`. Report times are reproduced as printed, without an
assumption about the build machine's timezone. `MacLC.qsf:116` selects the same
device; `output_files/MacLC.flow.rpt:120,129` records seed 4 and `MAC_TV525=1`.

| Resource | LC measurement | Device capacity | Arithmetic remainder |
| --- | ---: | ---: | ---: |
| ALMs needed | 32,537 | 41,910 | 9,373 |
| ALMs used in final placement | 36,144 | 41,910 | 5,766 |
| Total registers, including I/O | 31,166 | See note below | Not a separate fit budget |
| M10Ks | 528 | 553 | 25 |
| Logical block-memory bits | 4,264,704 | 5,662,720 | 1,398,016 logical bits |
| Allocated block implementation bits | 5,406,720 | 5,662,720 | 256,000 physical bits |
| DSP blocks | 55 | 112 | 57 |
| PLLs | 5 | 6 | 1 |

**M:** `MacLC.fit.rpt:5479-5570` distinguishes needed ALMs from placed ALMs;
needed includes the fitter's recoverable-packing estimate. It reports 4,046 of
4,191 LABs occupied (97%), 31,064 dedicated logic registers, 102 I/O registers,
and 48,000 MLAB bits. The primary and secondary register rows each have an
83,820 capacity. **S/C:** four fabric registers per ALM give 167,640 structural
register sites, not an independent pool that can be allocated regardless of LUT,
LAB-control, and routing restrictions. See Altera's
[Cyclone V ALM resources](https://docs.altera.com/r/docs/683375/current/cyclone-v-device-handbook-volume-1-device-interfaces-and-integration/alm-resources).
MLAB allocation consumes ALMs; it is not free replacement RAM.

**M:** `MacLC.sta.summary:205-207` reports HDMI setup slack -0.084 ns and TNS
-0.321 ns at slow 1.1 V/-40 C. `MacLC.sta.rpt:1607-1617` lists unconstrained
input/output ports (10/52) and zero unconstrained clocks. Their intended
exceptions need an audit. Fitter success is not timing closure. No complete
source-manifest-to-report correspondence was established in this task.

The older 32,832 ALM / 533 M10K figures in `docs/FEASIBILITY.md` are a different
fit and are not used for the additions below.

### Primary card facts that constrain the budget

**S:** Apple's [TIL06571 hardware specifications](https://savagetaylor.com/TIL/TIL06571.pdf),
revised 1993-07-12, p. 2, specifies a 65C02, nominal 1.02/1.9 MHz operation,
256 KiB physical card RAM, two 64 KiB Apple II banks, protected firmware in card
memory, and use of up to 1 MiB Macintosh RAM. Its overview identifies local
floppy/joystick facilities and reuse of Macintosh peripherals. Preserve the
whole physical memory budget: two Apple II banks do not justify deleting the
other half. Firmware is not automatically an additional ROM allocation beyond
that 256 KiB.

**S:** `local/references/Apple-IIe-Card-Owners-Guide.pdf`, printed p. 100 (PDF
p. 116), explicitly describes software representations of slots/cards and
allocation of Macintosh RAM to the emulated Memory Expansion Card, in 256 KiB
steps up to 1 MiB. Text and rendered page were checked. Host expansion RAM should
remain an allocation within host memory unless a trace establishes another
copy. This does not prove whether transfers use polling, interrupts, or DMA.

**S/U:** `local/references/Apple-Macintosh-12-inch-RGB-Display-Specs-and-Pin-Assignments-TIL06175.pdf`,
p. 1, visually checked, specifies 560x384 with the LC/IIe Card and 60.15 Hz,
30.24 MHz display timing. It does not establish pixel depth, framebuffer layout,
or the Gemini/68020 division of rendering work. A 4 bpp buffer below is an
explicit planning assumption. No standalone Apple II composite renderer is
counted as a known original-card requirement.

## RAM allocation: bits, widths, and ports

**S:** Altera's [M10K definition and configurations](https://resources.altera.com/quartushelp/18.0/reference/glossary/def_m10k.htm)
and [Cyclone V mixed-width tables 7 and 8](https://docs.altera.com/r/docs/683375/current/cyclone-v-device-handbook-volume-1-device-interfaces-and-integration/m10k-blocks-mixed-width-configurations)
support 1,024x8, 512x16, and mode-dependent wider organizations. Ordinary byte
storage uses 8,192 of each block's 10,240 physical bits. The x8 and x10 families
cannot simply be mixed across ports to reclaim the unused bits.

| Storage assumption | Useful bits | Raw 10,240-bit lower bound | Ordinary x8 allocation |
| --- | ---: | ---: | ---: |
| 64 KiB reduced CPU test memory | 524,288 | 52 | 64 M10Ks |
| 128 KiB Apple II banks only | 1,048,576 | 103 | 128 M10Ks |
| Full 256 KiB physical card RAM | 2,097,152 | 205 | 256 M10Ks |
| Optional 1 MiB host expansion, if unnecessarily duplicated | 8,388,608 | 820 | 1,024 M10Ks |
| One tightly packed 560x384x4 frame | 860,160 | 84 | 105 M10Ks |

**C:** x8 allocation is `ceil(bytes/1024)` per independent array. The raw column
is only a capacity lower bound. Exploiting x40 packing for five payload bytes
would require a different access organization; no 205-block byte-addressable,
two-writer card memory implementation has been demonstrated. Do not budget it.
Single-port x16 storage also normally carries 1 KiB/block of payload.

**M:** `MacLC.fit.rpt:10270-10271` allocates 192 M10Ks to each 196,608x8
simple-dual-port, dual-clock VRAM lane: 384 blocks total. These are byte lanes
of one framebuffer, not two framebuffers. `rtl/vram_bram.sv:28,48-59` confirms
the depth, split arrays, independent write strobes, and registered scanout.
This is local, same-device evidence for the ordinary byte packing above.

**C/E:** a packed 16-bit 4 bpp frame can require 105 blocks; separate byte-lane
arrays of 53,760 bytes round independently to 53+53 = 106. Two such frame copies
cost 210-212 blocks. A second card framebuffer is not in the base estimate.
Guest row stride/padding can increase these allocations. Display pixel count
does not define guest-visible VRAM capacity.

Two 1,024x8 queues consume two blocks, even though their combined 16,384 bits
fit under two raw block capacities anyway. Very shallow unrelated queues can
waste most of a block. Choose registers/MLABs for small state only after mapping;
the local fit already illustrates this: its two ascal 32x128 queues each occupy
four M10Ks (`MacLC.fit.rpt:10211,10214`).

Card CPU reads/writes and Macintosh reads/writes require either true dual-port
RAM or serialized ownership; simple dual-port means one write port plus one
read port. A third simultaneous display reader requires scheduling, a coherent
mirror, or another memory port architecture. Two ports do not define same-byte
collision ordering. Altera's
[external conflict-resolution guideline](https://docs.altera.com/r/docs/683375/current/cyclone-v-device-handbook-volume-1-device-interfaces-and-integration/guideline-implement-external-conflict-resolution)
requires external resolution of conflicting writes. Card protocol evidence
must decide whether CPU halt, arbitration, or priority supplies that ordering.

## Component allowances

The following table is the **E** budget for scenario B. All logic ranges are
low confidence; the memory dimensions above have higher confidence conditional
on organization. These endpoints are allocation choices for experiments, not
statistical confidence bounds. No card or CPU ALM measurement was found.

| Incremental function | ALMs | Registers | M10Ks excluding card RAM | Basis and condition |
| --- | ---: | ---: | ---: | --- |
| One 65C02 | 500-1,500 | 150-400 | 0 | Scalar CPU and combinational ALU; no second NMOS CPU |
| Banking, protection, run/reset/status | 100-350 | 40-160 | 0 | Ordinary IIe switches plus allowance for unresolved Gemini controls |
| Host decode, byte lanes, transaction handshake | 200-800 | 120-600 | 0 | Local bridge/register-file comparisons; exact card decode unknown |
| RAM arbiter, external-memory adapter | 150-650 | 100-450 | 0 | Extend an existing controller, no new DDR PHY |
| Display-facing state/address/status handling | 150-900 | 50-350 | 0-2 | Retain original software and LC video path; no proven pixel accelerator |
| Software-service mailboxes, input/speaker state | 50-300 | 30-200 | 0 | Do not instantiate duplicate host SCC, mouse MCU, disk controllers |
| Queues and buffer-control logic | 100-400 | 100-400 | 2-8 | Payload RAM below; register count excludes BRAM contents |
| Clock enables, reset synchronization, bounded counters | 100-300 | 60-200 | 0 | Small observability allowance; no large logic analyzer |
| **Sum, before physical card RAM** | **1,350-5,200** | **650-2,760** | **2-10** | **Estimated, not synthesized** |

For all rows, incremental DSPs are expected to be zero: address counters,
comparators, shifts, and the CPU's add/subtract datapath need no multipliers.
Reserve 0 additional PLLs when clocks can be implemented as enables from an
existing domain; allow 1 if recovered card timing requires another clock.
Neither expectation is a fitted result. A conditional pixel-conversion
experiment can use shifts/LUTs; reserve 0-4 DSPs only for an added filter path.

### Why these ranges are plausible, and where they are weak

**S:** Apple-II_MiSTer was inspected remotely at
[`c701e64099d633a26cb1de002edfae07fb16a8fa`](https://github.com/MiSTer-devel/Apple-II_MiSTer/tree/c701e64099d633a26cb1de002edfae07fb16a8fa),
commit dated 2026-10-14. Its recursive tree contains no `.fit.rpt` or
`.summary` result. No local Apple-II_MiSTer checkout was found in the supplied
Git directory inventory; no sources were imported.

- [WDC CPU](https://github.com/MiSTer-devel/Apple-II_MiSTer/blob/c701e64099d633a26cb1de002edfae07fb16a8fa/rtl/cpu/wdc65c02/cpu_65c02.sv),
  lines 29-84, 532-536, 588-591: 8-bit register state, 16-bit addresses,
  a small sequencer, clock enables, stall/RDY inputs, and savestate ports.
  Its [ALU](https://github.com/MiSTer-devel/Apple-II_MiSTer/blob/c701e64099d633a26cb1de002edfae07fb16a8fa/rtl/cpu/wdc65c02/cpu_alu.sv),
  lines 14-60, uses combinational arithmetic. This supports a small scalar
  implementation and zero mandatory RAM/DSPs, but does not measure ALMs.
  The CPU allowance intentionally spans decoder mapping and FSM recoding.
  `reg` declarations in combinational blocks are not counted as flip-flops.
- [apple2.v](https://github.com/MiSTer-devel/Apple-II_MiSTer/blob/c701e64099d633a26cb1de002edfae07fb16a8fa/rtl/apple2.v),
  lines 173-189, 413-419, 471-498, 507-583: compact soft-switch and bank
  logic. This is ordinary IIe evidence only, not Gemini's register map.
  Its Saturn `ramcard.v` is an unrelated expansion; it is not the IIe Card.
- **M:** local `MacLC.fit.rpt:7291,7311-7313`: SDRAM controller 129.7 ALMs /
  143 registers; TV DDR arbiter 53.2/51; TV DDR bridge 51.5/201; its CDC
  wrapper 58.7/320. These support small adapter allowances, not a latency
  guarantee or a drop-in card bridge. `:7262` gives Ethernet 885.3 ALMs /
  1,632 registers, a larger local PDS example with different functionality.
- **M:** local fetch cache `:7239` uses 68.2 ALMs, 63 registers, three M10Ks
  for 23,552 logical bits. Buffer width/tag overhead can dominate raw payload.
- **S:** [files.qip](https://github.com/MiSTer-devel/Apple-II_MiSTer/blob/c701e64099d633a26cb1de002edfae07fb16a8fa/files.qip),
  lines 2-56, includes Z80, Mockingboards, serial/mouse implementations,
  composite video, overlays, and savestates. A whole-core resource total would
  charge many unrelated functions to the card. None is included merely because
  this standalone core supplies it. Reuse still requires file-level licensing
  and card-behavior review.

For fuller compatibility, add **E** 600-2,000 ALMs and 250-1,300 registers for
card-local floppy-controller behavior, paddle timing, and virtual-drive backend
control. This is the least substantiated logic allowance: Disk II behavior is
not proof of the card's IWM behavior. UniDisk 3.5/SmartPort firmware servicing and
its exact hardware boundary remain unverified. Do not add an entire second
Macintosh SWIM/SCSI/SCC/ASC simply to support software-serviced devices.

A concrete backend RAM warning comes from the candidate source:
[disk_ii_woz.sv](https://github.com/MiSTer-devel/Apple-II_MiSTer/blob/c701e64099d633a26cb1de002edfae07fb16a8fa/rtl/woz/disk_ii_woz.sv),
lines 163 and 298, instantiates two 5.25-inch drive controllers;
[woz_floppy_controller.sv](https://github.com/MiSTer-devel/Apple-II_MiSTer/blob/c701e64099d633a26cb1de002edfae07fb16a8fa/rtl/woz/woz_floppy_controller.sv),
lines 21-23, 109, 179-210, selects a 32 KiB byte track buffer plus 2 KiB metadata
per 5.25-inch drive. **C:** two drives imply 68 KiB and approximately 68 M10Ks
before additional buffering. Comments mentioning other buffer sizes do not
override the actual parameters. This is virtual media backend storage, not an
extra 68 KiB physically present on the original card. External track storage
with 2-8 small queue blocks is an alternative estimate requiring latency tests.

## Scenarios and complete-build accounting

| Scenario | Card logic ALMs / registers (E) | Card M10Ks (C/E) | Incremental DSP / PLL (E) | What it can prove |
| --- | --- | --- | --- | --- |
| A: isolated CPU/control harness | 1,000-2,800 / 400-1,200 | 256 RAM + 2-4 test queues = 258-260 | 0 / 0-1 | CPU/banking/protection and memory scheduling with injected tests; no original host recognition |
| B: minimally useful LC attachment | 1,350-5,200 / 650-2,760 | External RAM; 2-10 buffers/state | 0 / 0-1 | Target unmodified Startup, host input/display/sound and internal-disk boot; requires recovered protocol |
| C: fuller card/peripheral behavior | 1,950-7,200 / 900-4,060 | External RAM/tracks: 4-20; resident tracks: 70-80 | 0 / 0-1 | Adds local external-drive/paddle targets and later round trips; no completeness claim |

A reduced 64/128 KiB harness is useful for CPU/bank tests but cannot substitute
for the full physical-card memory/host-access experiment. Scenario B's omission
of optional external-drive backend hardware is a staged milestone, not a claim
that it is unnecessary for the compatibility goal. C includes B; do not sum the
scenario rows.

**M/C:** LC hierarchy accounting (`MacLC.fit.rpt:6926,6932,6979,7254`) puts
25,645.5 ALMs, 19,652 fabric registers, 477 M10Ks and 22 DSPs under `emu`.
The outside-emu difference is approximately 6,891 ALMs, 11,412 fabric registers,
51 M10Ks and 33 DSPs. `hps_io` is *inside* emu and adds 1,314.2 ALMs / 971
registers. Thus approximately 8,205 ALMs / 12,383 fabric registers / 51 M10Ks /
33 DSPs is an LC-derived shared-services proxy including that HPS wrapper.
It is not a measured empty Template_MiSTer shell; options and synthesis packing
change it. Preserve upstream `sys` and measure the chosen shell separately.

Using this proxy, A gives an illustrative complete harness of roughly
9,205-11,005 ALMs and 309-311 M10Ks, plus any additional harness display logic.
Allow roughly three PLLs if using shell HDMI/audio plus a core clock; confirm
the actual configuration rather than adding this to the LC's five PLLs.

Adding B directly to the measured full LC gives arithmetic totals
33,887-37,737 ALMs and 530-538 M10Ks. C with external tracks gives
34,487-39,737 ALMs and 532-548 M10Ks. These totals retain the LC shell/services
once and assume no duplicated framebuffer or host-memory expansion. They leave
little RAM margin for instrumentation and are not placed/timed predictions.

For comparison, full on-chip card RAM plus B's buffers would total 786-794
M10Ks with this LC. Even the raw 205-block card-memory lower bound cannot fit
its 25-block remainder. A hypothetical VRAM mirror reduction from 384 to 256
blocks would change 528 to 400 and leave 153 blocks, still below 256 card blocks.
This is conditional arithmetic only: guest VRAM semantics and resynchronization
must be verified before such a reduction. Savings from other host reductions
are not measured here. A reduced host with external card RAM remains an option;
it needs its own fit rather than an assumed subtraction of source modules.

### Deliberately adverse allocation

Take B's high end (5,200 ALMs), add 2,000 for local drives/paddles, 3,000 for an
unproven display converter or additional Gemini machinery, and 1,500 for larger
decode/CDC/observability: **11,700 ALMs**. Reserve approximately 7,100 registers,
0-4 DSPs, 0-1 PLL. The display addition is a contingency, not sourced hardware.

Keep physical card RAM external, but retain the source candidate's 68 track
blocks, B's ten blocks, two small peripheral ROM/state blocks, eight line-buffer
blocks, eight trace blocks, and four other queue blocks: **100 M10Ks**.
That is 1,024,000 allocated physical bits; useful bits depend on each width.
The unchanged LC then reaches 44,237 ALMs / 628 M10Ks, over capacity. Moving
those 68 track blocks external and replacing them with eight queue blocks still
leaves a 40-block adverse increment. This scenario exposes the danger of buffer
and instrumentation growth; it is not a hard upper bound on unknown Gemini
functionality. An added full frame would cost another 105-106 blocks per copy.

## Memory placement and service-time risk

| Placement | Incremental storage/control | Concurrency and principal risk |
| --- | --- | --- |
| All card RAM in M10Ks | 256 blocks + stated buffers; arbiter still needed | Predictable synchronous latency; two ports maximum; host/CPU collision rules unresolved |
| 128 KiB in M10Ks, remainder external | 128 blocks + 2-10 buffers; extra address routing | Useful only if recovered mapping permits; current LC still lacks 128 free blocks; crossings between regions must preserve semantics |
| All card RAM in shared SDRAM | 256 KiB external + 2-10 buffer blocks; 150-650 ALM adapter allowance already in B | Host CPU/ROM, sound, floppy, download and other clients compete; guaranteed service requires controller changes |
| Card RAM in HPS DDR | 256 KiB reserved external region + queues, CDC, byte handling | Uses existing MiSTer interface; waitrequest/readdatavalid, arbitration and scaler/HPS traffic mean variable latency |
| External disk tracks, small local stream buffers | 68 KiB candidate storage moved out; 2-8 queue blocks | Media fetch/writeback must meet bit/flux deadlines; a faster average link does not prove this |

These external placements assume a disjoint region actually exists in the
installed SDRAM or DDR allocation map. Neither installed SDRAM size nor a safe
reserved address range has been established. Do not steal guest RAM/ROM, floppy
images, Ethernet/TV allocations, or scaler buffers. Up to 1 MiB host expansion
is separately an allocation from the guest's available Macintosh memory.

**S:** LC `rtl/pll/pll_0002.v:25-36` generates 65 and 32.5 MHz;
`MacLC.sv:153-161` connects memory/system clocks. In this configuration SDRAM is
16 bits wide at 65 MHz: **C** 130 MB/s pin-rate ceiling. The controller's
eight-clock command schedule (`rtl/sdram.v:241-249`) instead implies at most
about 8.125 million single-word transactions/s, or 16.25 MB/s useful 16-bit
words, before refresh, turnaround and arbitration. It is not a burst-bandwidth
guarantee.

**C:** one memory transaction per 1.9 MHz card CPU cycle is 1.9 million
transactions/s, 1.9 MB/s byte payload or 3.8 MB/s transferred 16-bit words if
each byte takes a full word access. It occupies about 23.4% of that ideal
eight-clock transaction capacity. Read/modify/write for a byte on a wider
interface can increase this. Cache/burst benefits require a coherent design;
host writes, self-modifying code and I/O side effects prevent assuming them.

**S:** `rtl/sdram.v:345-352` permits `req_eth` only when `!(oe || we)` and outside
floppy windows/guards. That is an idle-only port, not a card CPU deadline
contract. `MacLC.sv:2688-2740` also shares it with floppy transfers. A future
card requester needs bounded arbitration and preserved floppy service, rather
than renaming that port or removing Ethernet's whole shared path.

**C/E:** the fast card cycle is about 526 ns (normal about 980 ns); the actual
read-sampling phase can make the available window shorter. A 32.5 MHz fabric
tick is about 30.77 ns. CPU CE freezing must preserve bus phases and memory
effects. Extra stalls that change the original speed are a compatibility cost,
even when the program eventually runs. Fractional enables can give the right
average rate but introduce tick-sized jitter; exact card clock/divider and
paddle/disk timing remain missing inputs.

For a conditional external framebuffer at 560x384x4 and 60.15 Hz, frame scanout
alone is **C** 6.47 MB/s payload. Reading and rewriting one complete frame per
refresh would be about 12.93 MB/s before card/host traffic; 8 bpp doubles these
figures. During active pixels, 30.24 MHz at 4 bpp implies 15.12 MB/s, so line
buffers matter. These are load cases, not claims about Apple's renderer.
The existing LC framebuffer is already on chip; B does not charge these loads
to its SDRAM again.

LC's 64-bit DDRAM interface uses `clk_mem` at 65 MHz with `MAC_TV525=1`
(`MacLC.sv:29-34,159`): **C** 520 MB/s nominal interface ceiling. Without that
option it uses `clk_sys` at 32.5 MHz, giving 260 MB/s. Neither is guaranteed
physical DDR throughput or latency. The current TV and Ethernet clients and
framework scaler/HPS use must be included. A 4-8 KiB total
queue reservation is a sensible experiment parameter, not proof that a stalled
random instruction fetch can be hidden. For streamed data, required bytes are
at least `stream_bytes_per_second * longest_service_gap`; bound the gap first.
WOZ/flux worst-case data consumption has not been established, so no arbitrary
disk bandwidth figure is used as an acceptance guarantee.

## Small synthesis and simulation experiments to request next

These are specifications, not implemented sources or executed builds. Run
Analysis & Synthesis first in isolated projects; the user can run later full
fits. Use 5CSEBA6U23I7, Quartus 17.0.2, explicit clock constraints and a fixed
seed for comparisons. Record revision, all source/settings hashes, parameters,
resource reports, warnings, and elapsed time. Preserve upstream `sys`.

1. **Memory packing probe (first experiment).** Map 262,144x8 true dual-port
   RAM with one CPU R/W port and one synthetic host R/W port. Repeat as two
   131,072x8 arrays and as a single scheduled port. Preserve observable reads
   using checksum/status outputs so synthesis cannot delete the memory.
   Inspect inferred mode, read latency, byte writes, M10Ks and address decode
   ALMs. Expect roughly 256 blocks, not 205. Simulate simultaneous host/CPU
   accesses and explicitly arbitrate same-address writes. A separate simple
   dual-port scanout variant tests the different ownership case.
2. **CPU-only mapping.** After license and CPU-selection review, pin exactly one
   candidate 65C02 plus its ALU. Tie unused savestate ports inactive, drive
   observable address/data/control, and use external input data to retain the
   decoder. Compare a core-only map with CPU plus 128/256 KiB RAM to distinguish
   decoder cost from memory mux/placement effects. Do not substitute a full
   standalone Apple II build for this result. Validate bus cycles, decimal
   arithmetic, reset/IRQ/NMI and RDY/write behavior before reuse.
3. **Combined A harness mapping.** Add ordinary bank/protection controls and
   synthetic host accesses, explicitly marked as test controls until Gemini's
   map is recovered. Compare one versus two clock domains, same/different-byte
   conflicts, reset during requests and two speed enables. Measure the
   incremental map, not a sum of independently optimized top levels. Optional
   MiSTer shell fit follows as a user-run experiment with no LC attached.
4. **External-memory deadline simulation.** Exercise worst-case random card
   reads/writes at both speeds with host initialization bursts, saturated host
   traffic, refresh, floppy transfers and reset/abort. Compare current idle-only
   service against a proposed bounded schedule, then test DDR stalls similarly.
   Counters must record request-to-data worst case, missed sampling deadlines,
   underflow/overflow and lost/duplicate writes. Passing average bandwidth is
   insufficient. Freeze/card-halt semantics must follow captured protocol.
5. **Protocol-informed B delta.** Once actual Startup transactions exist, map
   their decode/bridge/control subset; replay them in simulation without
   software patches. Request a user-run full LC fit only after mapping,
   ownership and deadline tests. Require report/source correspondence and all
   intended timing constraints, not an arbitrary utilization threshold. Then
   add C's local peripherals one at a time, testing track changes and writeback.

The immediate useful result is the memory probe plus CPU-only resource report.
They can narrow the two largest numerical assumptions without waiting for a
complete LC integration or pretending a synthetic host is a Macintosh.

## Missing inputs and conditions that change the result

- Actual Gemini/PDS registers, access widths, memory layout, contention,
  firmware protection, halt/run/reset and interrupt protocol. Note #10's title
  and July 1991 date were verified in Apple's archived Technical Note #0
  [index](https://downloads.reactivemicro.com/Apple%20II%20Items/Documentation/Manuals/Apple%20II%20Technical%20Notes/Apple%20II%20Technical%20Note%20%230.htm),
  Apple IIe entry 10; its linked body was not retrieved in this task. No
  register map or hardware renderer was inferred from the index.
- Original Startup/Installer path, selected version and hashes, firmware
  payload layout, and initialization/display traces. Existing notes say the
  user has archived software; absence of a supplied path is not absent media.
  No software binary was required to finish this provisional resource report.
- One isolated same-device CPU/component map or fit report. The remote source
  establishes structure, not the numeric ranges; a map outside 500-1,500 CPU
  ALMs immediately updates the table.
- Installed MiSTer SDRAM size, free physical/guest address allocations, memory
  controller worst-case service measurements, and chosen upstream shell
  configuration. No unavailable path was searched around or software downloaded
  as a substitute for a reported local asset.
- Confirmed display depth, stride and hardware/software division. Required
  conversion or a second framebuffer can substantially increase logic/RAM;
  software-only rendering can remove much of that contingency.
- Whether first useful hardware must include external 5.25-inch drives and
  UniDisk 3.5, and exact media fidelity targets. Current scenario B stages them
  later; their original-card support remains a full-compatibility requirement.
- Real-hardware timing evidence. Existing notes report no original hardware;
  comparison needs an external contributor or preserved traces. No fit report
  can settle historical accuracy.

## Reproduction identifiers

All LC paths below are relative to `C:/Workspace/Git/MacLC_MiSTer`.
SHA256 values identify the inspected local files, not the sources of their build.

| File | SHA256 |
| --- | --- |
| `output_files/MacLC.fit.summary` | `d3429403e93470cacb013fe3e4bb3a7ae0df6d597788bb1ff1fcce5e73a1fe41` |
| `output_files/MacLC.fit.rpt` | `f8970e69253ee34560c4a554b2936d1d73b6d668650a06d2998c22e9cb9adbae` |
| `output_files/MacLC.sta.summary` | `ea135f5ea9f10bf284322342699dae2d7a5d879ab917e53099dfe4d7e9c40661` |
| `MacLC.qsf` | `8fb669fb74bc8a738e67ae149d79270291ad45c4da2843239563a02145466786` |
| `MacLC.sdc` | `626ea10b72ebf6bd12698cd87ceeff6d0d5a9351c63bf7334dd57db7ad4af474` |
| `rtl/sdram.v` | `953c6a255646ced9ce01cc5b0367bfe496e6fc24aa747d3135fc36d9315f2d04` |
| `rtl/vram_bram.sv` | `c504195bf96fb2f077c2bcbd83a93021cb402a5b6c2fa5582b7b2ca72e3139c9` |

Local references are relative to `C:/Workspace/Git/Apple-IIe-Card`:

| File | SHA256 |
| --- | --- |
| `local/references/Apple-IIe-Card-Owners-Guide.pdf` | `e3b20a4fa01fded9b23c6f895b8e45f7e008000caa015374eb189d7f6869014d` |
| `local/references/Apple-Macintosh-12-inch-RGB-Display-Specs-and-Pin-Assignments-TIL06175.pdf` | `d57437a4b96ef6b2d78bd9d0a88807bb517d569ca2ae1d78c8bc74daa5aec947` |

Remote HDL references are pinned to the full commit above; notable Git blob IDs:
CPU `f515d7734fb6a86860cfb8bcc53d94d9443498df`, ALU
`b0b5ec48bc5375cb65359609d1be1cb3f69652b3`, `apple2.v`
`8ab8f1ae0a3bb5df370325f9af6b63d1dfe24a13`, floppy controller
`13c7eb04504a5fb22ecf68fe526506b970e6d917`. References were inspected through
read-only GitHub tools; no implementation sources were copied into this checkout.
