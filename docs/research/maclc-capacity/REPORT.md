# MacLC capacity and integration options

Task 05, inspected 2026-10-22. MacLC was read only. No builds, implementation,
guest-media changes, source imports, commits or pushes were performed.

## Conclusion

Keep MacLC as the integration reference and measure a separate reduced LC
configuration before choosing it. The newest fit leaves 9,373 estimated ALMs,
25 M10Ks, 57 DSP blocks and one PLL. It is **not timing closed**: the slow
1100 mV, -40 C HDMI setup check fails by 0.084 ns. Successful fitting and flow
completion do not override that result.

The dominant memory allocation is the 384-M10K scanout mirror. Preserve it for
the first integration experiments. Optional TV, CD-ROM and the second SCSI disk
account for 54 M10Ks in this fit; their removal is a useful experiment, but even
that attribution would leave only 79 blocks before adding the card. Plan to
measure external card RAM rather than assume an all-BRAM card fits.

Shrinking the mirror to 256 KiB could save an estimated 128 blocks at its current
packing. It is a separate correctness project: guest VRAM lives in SDRAM, the
mirror contains only writes selected by the current display layout, and the
present video generator has no 560-pixel mode. A smaller DEPTH alone neither
models stock LC VRAM nor establishes Apple IIe Card display compatibility.

## Evidence and baseline correspondence

All local paths below are under `C:/Workspace/Git/MacLC_MiSTer/`, abbreviated
`LC/`. Line numbers refer to this inspection. `fingerprints.csv` records SHA256
hashes of the reports, configuration and directly relevant source files.

- MacLC HEAD: `814a7e0d1df1700ca7cbf02a2b9fea0243fcaf86`, committed
  2026-10-22 17:37:54 -0400. `git status --short` reports only ` M MacLC.qsf`.
  Its diff adds a blank line and removes the final newline; the final partition
  assignment is unchanged. No tracked HDL or SDC modifications were present.
- [Flow report](C:/Workspace/Git/MacLC_MiSTer/output_files/MacLC.flow.rpt:38):
  start 17:40:03, compilation through assembler completed 18:00:18; TimeQuest
  report dated 18:01:04. Times are copied from the reports, not independently
  authenticated. Quartus Prime 17.0.2 Build 602 Lite, revision `MacLC`, top
  `sys_top`, device `5CSEBA6U23I7`, final timing models, seed 4.
- [Fitter summary](C:/Workspace/Git/MacLC_MiSTer/output_files/MacLC.fit.summary:1):
  successful at 17:59:50 on 2026-10-22. The source table in
  `LC/output_files/MacLC.map.rpt:608` names this checkout, including generated
  `build_id.v` and the Egret ROM hex. The used local non-db files found in that
  table had no modification timestamp later than compilation start.
- Flow settings and fitted hierarchy agree with current QSF: `USE_ASC_AUDIO=1`
  and `MAC_TV525=1`; ASC, TV, Ethernet, CD and two SCSI disk targets are present.
  `LC/MacLC.qsf:51,78,116,389` supplies seed, macros and device.
- The newest reports under `LC/scratch/` are dated October 10. They cannot
  certify the October 22 netlist. The October 10 totals in the shared
  feasibility note describe another fit and were not used here.

Correspondence is strongly consistent, not proven bit for bit. The new build
has no inspected contemporaneous source-hash manifest or full archived input
snapshot. Current hashes, clean tracked HDL, matching settings and timestamps
cannot exclude an intervening edit-and-restore, an ignored input change or a
different tool environment. Hardware stability of this exact RBF was not tested.

## Measured resources

Source: `LC/output_files/MacLC.fit.rpt:5479` and `.fit.summary`.

| Resource | Capacity | Used | Arithmetic remainder |
| --- | ---: | ---: | ---: |
| ALMs needed, Quartus estimate | 41,910 | 32,537 | 9,373 |
| M10K blocks | 553 | 528 | 25 |
| DSP blocks | 112 | 55 | 57 |
| Fractional PLLs | 6 | 5 | 1 |
| Global clock networks | 16 | 12 | 4 |
| Dedicated logic registers, primary + secondary | 167,640 | 31,064 | 136,576 |
| Block memory payload bits, as reported | 5,662,720 | 4,264,704 | 1,398,016 |
| Block memory implementation bits | 5,662,720 | 5,406,720 | 256,000 |

These are complete sys_top totals, including the MiSTer shell; do not add a
second shell budget. The shell outside emu accounts for 51 of the 528 M10Ks.
The summary's 31,166 registers include another 102 I/O registers. Register and
ALM headroom are coupled, not independently allocatable budgets. Quartus places
36,144 ALMs physically (86%) and estimates 4,402 recoverable by denser packing,
with 795 unavailable. 4,046/4,191 LABs are partly or completely used (97%). Thus
9,373 is not a count of empty placed ALMs or a routing guarantee.

Twenty-five free M10Ks provide 31.25 KiB of raw bits, or 25 KiB at the observed
1,024 x 8 layout. The apparent 1.398 Mbit payload remainder is not free BRAM:
packing has already allocated 528 whole blocks. Altera's
[Cyclone V SE capacity table](https://docs.altera.com/r/docs/683375/current/cyclone-v-device-handbook-volume-1-device-interfaces-and-integration/embedded-memory-capacity-in-cyclone-v-devices)
independently lists 553 M10Ks for A6; its
[M10K port configuration table](https://docs.altera.com/r/docs/683375/current/cyclone-v-device-handbook-volume-1-device-interfaces-and-integration/m10k-blocks-mixed-width-configurations)
includes the 1K x 8/10 configurations. Actual allocation here comes from the fit.

### Large hierarchies and memories

These are **current inclusive attributions**, not measured removal savings.
Parents include children; never add a parent to its child. ALMs are the fitter's
fractional estimates before rounding. Source: `.fit.rpt:6922` onward.

| Hierarchy beneath sys_top | ALMs | Logic registers | M10Ks | DSPs | Fit line |
| --- | ---: | ---: | ---: | ---: | ---: |
| emu, whole host | 25,645.5 | 19,652 | 477 | 22 | 6979 |
| emu/dataController | 12,858.8 | 7,349 | 59 | 12 | 6991 |
| dataController/ncr5380 | 7,900.3 | 3,765 | 57 | 8 | 7066 |
| ncr5380/cdrom_target | 5,748.1 | 2,178 | 17 | 8 | 7067 |
| cdrom_target/cd_audio, included above | 2,959.0 | 1,214 | 9 | 8 | 7068 |
| ncr5380/target[0], boot disk | 1,167.9 | 923 | 24 | 0 | 7197 |
| ncr5380/target[1], second disk | 605.9 | 513 | 16 | 0 | 7210 |
| dataController/Egret | 2,306.1 | 378 | 0 | 0 | 6994 |
| dataController/SWIM | 1,242.6 | 1,717 | 2 | 0 | 7223 |
| dataController/SCC | 663.4 | 672 | 0 | 4 | 7218 |
| emu/TG68K | 3,322.4 | 1,240 | 2 | 6 | 7294 |
| emu/pds_enet | 885.3 | 1,632 | 0 | 0 | 7262 |
| emu/crt_tv | 888.3 | 2,279 | 16 | 2 | 7301 |
| emu/crt_filter | 143.2 | 115 | 5 | 0 | 7314 |
| emu/vram_fb | 190.2 | 13 | 384 | 0 | 7321 |
| emu/icache | 68.2 | 63 | 3 | 0 | 7239 |
| ascal, MiSTer scaler | 1,993.8 | 4,351 | 42 | 23 | 6932 |

RAM-table details (`.fit.rpt:10207` onward):

- Scanout: two 196,608 x 8, simple dual-port, dual-clock memories, 192 M10Ks
  each (`:10270-10271`). Together they store 393,216 bytes, not two frames.
- Boot disk: two 8,192 x 8 ring buffers (8 blocks each) and two 4,096 x 8
  Toolbox buffers (4 each). Second disk: two 8,192 x 8 buffers (16 total).
  CD: four 2,048 x 8 buffers (8 blocks), audio frame RAM (8), blob RAM (1).
- TV canvas: 512 x 96 line RAM (5 blocks); 1,024 x 110 capture FIFO (11).
  Deflicker: 640 x 48 rows (5). DDR frame storage is external and absent from
  these M10K counts.
- Other retained memories include scaler storage (42 blocks), two OSD buffers
  (4 each), Ariel palette copies (1 each), ASC FIFO (1), cache (3), floppy loader
  (2), SD writer (3), SWIM write decoders (2), CPU register-file copies (2), and
  shadowmask LUT (1). These totals reconcile to 528 M10Ks.
- V8 line storage and Egret internal/PRAM arrays also use MLABs; zero M10Ks
  does not mean zero FPGA cost. The V8 line buffer is attributed 507.3 ALMs
  within its 658.3-ALM video hierarchy (`:7256-7257`).

## Timing audit

`LC/output_files/MacLC.sta.rpt:130` lists both `sys/sys_top.sdc` and `MacLC.sdc`
as loaded OK. `.sta.summary` contains 50 summary checks for each of four models:
slow/fast 1100 mV at -40/100 C. Exactly one summary entry has negative slack:

| Check | Slack | Endpoint TNS | Evidence |
| --- | ---: | ---: | --- |
| Slow -40 C HDMI setup | -0.084 ns | -0.321 ns | `.sta.summary:205-207` |
| Slow 100 C HDMI setup | +0.043 ns | 0 | `.sta.summary:5-7` |
| Slow -40 C native video setup | +0.474 ns | 0 | `.sta.summary:209-211` |
| Slow -40 C memory-clock setup | +2.619 ns | 0 | `.sta.summary:213-215` |

`.sta.rpt:4981` explicitly reports Critical Warning 332148, timing requirements
not met. The aggregate HDMI domain result does not identify the failing
register pair; a fresh detailed path report is needed. The other three models'
minimum summary slacks are +0.043, +0.075 and +0.125 ns. None is a card budget.

Relevant contracts to preserve and recheck after integration:

- Nominal clocks: main PLL 65/32.5 MHz memory/system; reconfigurable native video
  PLL; TV PLL 27 MHz; framework HDMI and audio PLLs. Current STA derives about
  65.01/32.51, 25.18, 27, 148.54 and 24.58 MHz respectively. Runtime video
  reconfiguration still requires checks at every supported profile.
- `LC/MacLC.sdc:97-98`: setup 2/hold 1 for TG68 kernel-internal paths only.
  `:121-122`: setup 2/hold 1 into `periph_din_reg`. Neither applies to new card
  paths by default. The CPU-to-SDRAM request is registered and deliberately
  lacks a multicycle relaxation.
- `:161-226,292` onward: native/TV asynchronous crossings, capture FIFO Gray
  delay/skew bounds, mailbox constraints and synchronizer-head cuts. These
  depend on the enabled hierarchy. Preserve CDC protocols, not blanket cuts.
- `:344-357`: PDS-to-DDR command/response payloads have 30 ns maximum delay
  constraints and hold cuts, with handshake-head false paths. Reusing this
  bridge requires preserving its payload-stability/handshake contract.
- `:277-289`: inverted generated SDRAM clock; DQ input min/max 2.5/6.5 ns;
  command/address/write output min/max -0.8/2.0 ns. Preserve both timing legs
  of the registered request path and the external-pin checks.
- `.sta.rpt:1607-1616`: no illegal/unconstrained clocks, but 10 unconstrained
  input ports/129 paths and 52 output ports/89 paths. Lists at `:1647-1721`
  include HDMI, I2C, USER_IO and partially constrained SD interfaces. These
  require interface-specific review; their existence neither proves a core
  failure nor establishes complete board-level timing coverage.

The existing `LC/scripts/check_tv525_timing.tcl` is a useful **user-run**
post-fit gate for the current TV-enabled baseline. Its October 10 reports are
stale for this fit. `scripts/check_project_settings.tcl` explicitly requires
`MAC_TV525=1`; it must not be reused unchanged to validate a TV-free variant.
No Quartus tools or gate scripts were run during this task.

## Integration seams and constraints

| Function | Existing seam | Required protection or missing evidence |
| --- | --- | --- |
| Host transactions | `LC/MacLC.sv:1237-1297,1471`; card select, 16-bit read data, UDS/LDS, R/W, AS and explicit card ACK | Define the IIe card's actual decode and widths from software/hardware evidence. Card select has priority over generic slot-space completion; preserve VPA, DTACK and bus-error ordering. Ethernet's decode is not a Gemini specification. |
| RAM ownership | `LC/rtl/addrController_top.v:381`, `selectRAM = selectRAM_dec & ~pds_claim` | Card claims must suppress ordinary RAM access throughout the cycle. Check unmapped accesses, byte strobes, back-to-back cycles and reads held waiting for ACK. |
| Interrupt | `LC/MacLC.sv:1088,1653`; `rtl/pseudovia.sv` slot-status bit 5 feeds masked slot summary/IFR bit 1 | Reusable host wiring only. Verify the real card's interrupt source, polarity, masking and clearing before connecting it. Do not infer it from the Ethernet comment. |
| Card RAM in SDRAM | `LC/MacLC.sv:2729-2748,3113`; `rtl/sdram.v:121-136,331-352` | The so-called Ethernet port is shared with floppy SD writeback. Preserve request/ACK turnaround and stable bundles. This requester is lowest priority and starts only without CPU demand, floppy window/guard or higher-priority work. No proven bounded card latency. |
| Card RAM in DDR | `LC/MacLC.sv:30-43,637-704`; core DDR port plus existing CDC/arbiter | TV and Ethernet already own regions/traffic. Allocate disjoint addresses, retain request acceptance/read-valid semantics, and quantify HPS/framework contention. Removing both clients creates a seam, not a prebuilt card memory controller. |
| Clock/reset/run control | Main PLL and `clk_sys`; existing synchronized lock/reset logic | A system-clock enable can avoid another PLL if card timing permits; fractional-enable jitter and peripheral timing remain unverified. If a separate domain is necessary, handshake complete transactions and synchronize reset release. Host reset and card reset need their actual semantics recovered. |
| Display | V8 pixel-clock scanout mirror, Ariel palette, existing native RGB into MiSTer | Reuse the host display path only after determining Startup's framebuffer/timing contract. No proven independent Apple II video output. Preserve host image, palette, depth and redraw behavior across Option Panel return. |

The SDRAM auxiliary port exports no byte-mask input. An 8-bit card memory model
needs a specified lane layout, paired-byte operation or serialized read-modify-
write; it cannot assume arbitrary masked writes already exist. Ethernet DMA's
host-address translation is also not evidence that the IIe card performs DMA.
Use host software copies unless recovered behavior establishes otherwise.

Bandwidth alone is insufficient. A byte access every 1.9 MHz cycle is only
1.9 MB/s, but implies approximately 526 ns between cycles; at 1.02 MHz it is
980 ns. Whether the card may wait is unresolved. The existing lowest-priority
port provides no fixed-latency guarantee under host cache misses and floppy
activity. Measure maximum service gap, not just average throughput.

## Scanout versus guest VRAM

`LC/rtl/addrDecoder.v:184-188` exposes `$F40000-$FBFFFF`, a 512 KiB aperture.
CPU VRAM reads/writes map into SDRAM (`addrController_top.v:213-216,279`).
`vram_bram.sv:29-69` is scanout storage with CPU read output tied to zero;
`MacLC.sv:2196-2205` leaves that CPU read port disconnected.

The write mirror (`addrController_top.v:223-242`) uses a 1,024-byte guest row
stride and `line * words_per_line + column` packed addressing. Only columns
visible under the current mode are mirrored, once SDRAM write completion rises.
The result is truncated to 18 bits and there is no explicit DEPTH/visible-height
guard. Offscreen guest writes and later layout changes therefore need tests
even at the existing depth; a mode-change redraw is currently an assumption.

Apple confirms stock 256K VRAM supports 512x384x8 and expanded 512K supports
512x384x16 ([LC specifications](https://support.apple.com/en-us/112199), video
memory table). Separately, Apple's [TIL 6175](https://www.savagetaylor.com/TIL/TIL06175.pdf),
page 1, specifies 560x384 with the IIe Card, without specifying depth. The current
`maclc_v8_video.sv:89-109` selects 512- or 640-wide timing; there is no 560-wide
case. Comment labels are unreliable: monitor case 1 actually assigns 640x870.

For capacity only: 512x384x8 = 196,608 bytes and hypothetical 560x384x4 =
107,520 bytes. Neither defines physical VRAM addressing. Two 131,072 x 8
mirror lanes would store 256 KiB and, at observed packing, use 256 M10Ks:
128 fewer, leaving 153 at the present baseline or 207 after the 54-block
optional-function attribution. A byte-wide 256 KiB card RAM would require
another 256 blocks at that packing. These are arithmetic scenarios, not fits;
denser custom packing has different logic/port costs and was not measured.

Before any shrink, establish physical capacity/probe behavior, aliases or absent
address lines, V8 configuration bits, supported card depth/stride/timing and
offscreen persistence. Apply physical VRAM semantics consistently to SDRAM and
scanout, bound all mirror accesses, and specify reconstruction when layout
changes. Hiding 16 bpp in OSD does not enforce guest-visible behavior.

## Retained host versus reduced original LC

Retaining the host minimizes simultaneous behavioral changes and preserves a
comparison point. A separate reduced configuration can keep TG68K, V8/Ariel,
Egret/ADB, ASC, VIA, SCC, SWIM/internal SuperDrive, one SCSI disk and the MiSTer
shell while removing the following. Runtime OSD disabling does not establish
synthesis savings. Keep `sys` upstream; configure or disconnect from project
files and host logic rather than making project-specific edits there.

| Candidate | Current attribution | Dependencies and compatibility cost |
| --- | --- | --- |
| Optional TV path | 21 M10Ks, 2 DSPs, one PLL; about 1,194.9 ALMs across crt_tv, filter, DDR bridge/arbiter and PDS CDC | `MAC_TV525` controls elaboration. Removal loses buffered 480i/deflicker; retain native video, HDMI scaling and the DDR path still needed by Ethernet. Current PDS CDC disappears only with the corresponding clock-path change. Actual fit delta unmeasured. |
| CD-ROM, CD audio/changer | 17 M10Ks, 8 DSPs, 5,748.1 attributed ALMs | CD instance in `rtl/ncr5380.sv:715`; remove compile-time target, bus responses, PCM mixing and dedicated HPS slot clients together. Lost CD/media/changer services; retain NCR5380 and boot disk handshakes. Actual delta unmeasured. |
| Second SCSI disk | 16 M10Ks, 605.9 ALMs | `ncr5380.sv:165,820` uses DEVS=2/generate. Retain correct target bus reduction, HPS slot mapping and one boot disk. Lost second disk; a ProDOS partition can reside on the retained disk. Actual delta unmeasured. |
| Ethernet | 0 M10Ks, 885.3 ALMs | Remove PDS Ethernet, HPS transport, DDR storage and DMA requester. Preserve the floppy branch of `eth_port_arb`; do not remove the controller port with its old Ethernet name. Lost network service; original LC has one PDS slot occupied by the IIe Card. |
| BlueSCSI vendor services | No isolated delta; boot disk includes 8 Toolbox-buffer M10Ks | `ncr5380.sv:820` enables Toolbox on disk 0; inspect `scsi.v` generate/command dependencies before disabling. Standard SCSI reads/writes must remain. Eight blocks are a buffer attribution, not a measured removal result. CD changer removal overlaps the CD row. |
| MT32-pi extensions | mt32pi subtree: 93.4 ALMs, 159 registers, no M10Ks | Remove guest extension, PCM mixing and LCD overlay dependencies. Preserve SCC serial/LocalTalk goal and ASC sound. Surrounding mux/mixer delta unmeasured. |
| Smaller scanout mirror | Estimated 128 M10Ks saved at 256 KiB | High correctness risk described above. Not an initial feature-removal experiment. |

TV + CD + second disk have disjoint attributed memories totaling 54 M10Ks.
The resulting hypothetical 474/553 use is not a new fit. Their combined DSP
attribution is 10 blocks and TV accounts for one PLL. ALM differences must be
measured after optimization and placement; do not subtract rounded subtrees to
promise a card budget. Optional framework YC/ALSA macros also exist in QSF,
but removing them changes output services and is not needed for the first test.
Do not remove Egret, ASC, SCC or floppy merely because their hierarchies cost
resources: they belong to the selected machine/compatibility goal.

## User-run experiments and acceptance gates

Run in a separately preserved configuration/checkout with licensing resolved
before distributing imported sources. Snapshot HEAD, diff, used source and
generated-input hashes, tool version, QSF/SDC and all reports per run. Hold seed
and optimization settings fixed for attribution; repeat placement seeds only
after selecting a candidate and resolving a timing sensitivity. Do not deploy
over the only known working RBF or write to the original guest disks.

1. **Baseline timing audit, no design change.** On the current fitted database,
   run `quartus_sta -t scripts/check_tv525_timing.tcl` from LC in the user's
   terminal. It writes new scratch reports. Obtain the slow -40 C HDMI failing
   start/end registers, check all corners, SDRAM pins, reset recovery/removal,
   Gray skew/delay, exceptions and unconstrained ports. Confirm the SDC sentinel
   completed. Acceptance: classify/resolve the actual timing failure; do not
   relax the clock to make the report pass. Archive hashes with the result.
2. **First differential build: omit MAC_TV525 only.** User runs a full compile
   from a separate configuration and records ALMs/registers/M10Ks/DSPs/PLLs,
   hierarchy and all-corner timing. Expected candidate memory recovery is 21
   blocks and one PLL; measured delta decides. Use a gate adapted to native-only
   hierarchy, since the current settings/TV gate expects TV. Check cold boot,
   repeated warm restart, native 512x384 at all depths, supported VGA profiles,
   HDMI scaling, ASC, ADB and floppy mount/read/write. Preserve byte-masked VRAM
   writes and SDRAM request timing. This isolates savings without a VRAM change.
3. **Reduced-host increments.** Separately compile out CD/audio/changer, then
   set one disk target, then remove Ethernet, then vendor/MT32 extensions.
   Record each actual delta; compare to attributions, not to an invented total.
   Check SCSI bus reset/selection, read/write and pseudo-DMA; internal SuperDrive
   GCR/MFM reads and writeback to disposable media; ROM cold/warm boot; serial,
   ASC and ADB. Preserve SD-slot routing and the floppy auxiliary SDRAM requester.
4. **External-memory latency test before card integration.** On the selected
   host, reserve a verified non-overlapping card RAM region and add an instrumented
   synthetic requester at 1.02/1.9 MHz demand. Test standalone random byte-lane
   patterns plus simultaneous host RAM misses, SCSI traffic, floppy read/write,
   sound and display. Log every request/ACK, maximum service gap, data integrity
   and starvation. Acceptance depends on the recovered card wait-state contract;
   the provisional 526 ns figure is a diagnostic target, not an invented card
   requirement. Test DDR separately if SDRAM arbitration cannot meet it.
5. **VRAM change only after protocol evidence.** First simulate full aperture,
   high-address probes/aliases, byte lanes, padding/offscreen writes and repeated
   layout/depth changes. Then user-build the stock-VRAM variant with matching
   guest and scanout behavior. Gate original Startup/Option Panel display
   transitions, 560x384 requirements, return-to-Mac image/palette and ROM/OS
   depth enumeration. A smaller fitted array alone is not acceptance.

## Missing inputs and decision

No missing local input prevents this resource audit. The following prevent a
stronger integration/fit claim:

- A contemporaneous source/input manifest for the October 22 build, fresh
  detailed timing gate output, and hardware checks for that exact RBF.
- Verified Gemini address/decode/control/IRQ behavior and original Startup
  accesses. The software is reportedly available; its local path and selected
  version remain unresolved in the shared inventory. This task did not search
  unrelated user storage or download replacement software.
- Original-card display setup, depth, stride, offscreen and VRAM-probe behavior;
  real LC/card traces or a trustworthy preserved equivalent. TIL 6175 alone
  does not supply these.
- Small card/component synthesis results and the card memory concurrency,
  byte-enable and wait-state requirements. These determine whether 25 or 79
  free M10Ks are enough for control/buffers while card RAM stays external.
- Exact SDRAM module size/part and DDR reservation agreed for a hardware test,
  measured worst-case service latency and acceptance software/media hashes.

Continue with retained-host timing diagnosis and the TV-free differential fit.
Prefer a reduced LC if those measured removals supply the card's measured logic
and buffer needs while machine checks pass. If external-memory latency or host
fit remains unresolved, use a card harness to establish the disputed subsystem;
it will not demonstrate original Mac software compatibility. Arithmetic alone
does not choose the host or prove fit.
