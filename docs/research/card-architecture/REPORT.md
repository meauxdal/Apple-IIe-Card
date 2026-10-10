# Card architecture and host interface

2026-10-22. Independent task 01. Research only; no HDL, source imports, disk
changes, commits, or builds.

## Conclusion

The card needs a cooperative 65C02/host model. A standalone IIe core can supply
candidate CPU and banking logic, but cannot establish original-card compatibility.
Apple IIe Technical Note #10 was recovered [1]. Its trap interface is a useful
first experimental target. Static inspection of the supplied Startup 1.0 now also
establishes a software base constant and several host access offsets [8]. This is
a partial software interface, not a verified hardware register specification.

The important boundary is between a card access and completion of host service.
Do not choose a PDS decoder, interrupt protocol, DMA engine, or firmware memory
layout from the behavior of another LC card. Gemini's internal implementation and
pin-level responsibilities remain unknown; the evidence does not justify treating
it as an interchangeable Mega II, IIe MMU, or IIe IOU.

The smallest useful independent experiment is a synthetic 65C02 memory/control
harness with a deliberately artificial host service port. It can test suspension,
data capture, memory ownership, and resumption. It cannot pass original IIe
Startup detection until register side effects and the detection path are recovered.

## Evidence and provenance

Source labels below distinguish documented behavior from measurements and proposals.
URLs were checked on 2026-10-22. Remote documents have no locally measured hash.

| ID | Primary evidence and locator | Scope / qualification |
| --- | --- | --- |
| [1] | [Apple IIe Technical Note #10, July 1991](https://mirrors.apple2.org.za/ground.icaen.uiowa.edu/Mirrors/umich/technotes/tn/aiie/TN.AIIE.010), Jim Luther, Rob Moore, John Arkley, Mike Askins and Paul Wenker. Sections Memory Access and Timing, 65C02 Processor Speed, Peripheral Cards, Soft Switch Differences, Game I/O Signals. | Complete text mirror inspected. Explicitly describes IIe Startup 1.0. Text has transcription defects; speed warning and example disagree. No PDS register specification. |
| [2] | [Apple TIL 6571, Hardware Specifications, revised 1993-07-12](https://savagetaylor.com/TIL/TIL06571.pdf), PDF pp. 1-2, CPU and Memory on p. 2. | Physical RAM, clocks, bus widths and supported peripherals; no decode or handshake details. |
| [3] | [Apple brochure L0001LL/A, March 1991](https://mirrors.apple2.org.za/ftp.apple.asimov.net/documentation/hardware/misc/Apple_IIe_Card.pdf), PDF p. 2, Memory. | Independently confirms the firmware is simulated ROM in protected RAM and identifies its contents. |
| [4] | Local `C:/Workspace/Git/Apple-IIe-Card/local/references/Apple-IIe-Card-Owners-Guide.pdf`, 198 PDF pages; SHA256 `e3b20a4fa01fded9b23c6f895b8e45f7e008000caa015374eb189d7f6869014d`. | Text inspected at printed pp. 60-65, 86-90, 94-96, 98-112, 117-124, 140, 154-155. PDF page = printed page + 16 in these sections. User-facing service/configuration behavior, not a register specification. |
| [5] | [Macintosh LC II Computer Developer Note, Apple, 1992](https://macdat.net/files/pdf/apple/developer_notes/macintosh_lc_ii.pdf), printed pp. 3, 6; PDF pp. 9, 12. | Explicit LC/LC II card display mode; LC/LC II expansion compatibility and addressing distinctions. |
| [6] | [Macintosh LC 520 Computer Developer Note, Apple, preserved 2000 edition](https://macdat.net/files/pdf/apple/developer_notes/macintosh_lc_520.pdf), printed pp. 31-35; PDF pp. 43-47, Tables 3-1, 3-3, 3-4. | Later LC-family PDS signals. Useful corroboration of available bus/audio facilities, not proof of the original card's wiring or decoder. |
| [7] | [Apple II Miscellaneous Technical Note #7, revised May 1991](https://mirrors.apple2.org.za/apple.cabi.net/FAQs.and.INFO/A2.TECH.NOTES.ETC/A2.CLASSIC.TNTS/a2misc007%281%29.htm), identification table and following paragraph. | Identification by Apple II software, not Macintosh card detection. |
| [8] | Supplied `local/software/Apple-IIe-Card-v1-0.sit`, extracted IIe Startup resource fork; hashes and reproducible commands below. `v1-evidence.json` records resource offsets, sizes, hashes and short instruction windows. | `vers` 1 contains `1.0`; 229 resources. Static resource parsing, selected manual instruction decoding and ROM transformation only; no guest execution or bus traces. |
| [9] | [Motorola M68000 Family Programmer's Reference Manual, 1992](https://www.nxp.com/docs/en/reference-manual/M68000PRM.pdf), Sections 2 and 4, effective addresses and MOVE/BSET/BCLR/EOR/DBcc instruction formats. | Used to check selected 68k instruction encodings, not as card documentation. |

The [66-page IIe notes collection linked in existing research](https://mirrors.apple2.org.za/Apple%20II%20Documentation%20Project/Computers/Apple%20II/Apple%20IIe/Documentation/Apple%20IIe%20Technical%20Notes.pdf)
ends at Note #9 and contains no card note. The
[March 1993, 714-page compilation](https://mirrors.apple2.org.za/ftp.apple.asimov.net/documentation/misc/Apple2TechNotes1993.pdf)
indexes Note #10, but targeted searches did not recover its body. Neither is used
as a substitute for [1]. No card schematic or Gemini specification was recovered.
Search hits for ordinary IIe schematics were excluded from card-interface evidence.

## Functional boundary

This diagram groups observable responsibilities, not physical IC wiring.
Dashed links are unresolved implementations. Host facilities are supported by
[2]-[6]; the trap boundary and external IWM are described by [1].

```mermaid
flowchart LR
    CPU[65C02] <--> MEM[Card banking and 256 KiB RAM]
    CPU --> TRAP[Access capture and suspension]
    TRAP -. PDS offsets partly recovered, completion unknown .-> HOST[Macintosh IIe Startup]
    HOST -. host memory window unknown .-> MEM
    CPU --> IWM[Card IWM]
    IWM --> EXT[External Apple drives]
    CPU --> GAME[Card game I/O]
    HOST --> VIDEO[Macintosh VRAM and display]
    HOST --> INPUT[Macintosh keyboard and mouse]
    HOST --> SERVICES[Serial, printing, storage, clock, expansion RAM]
    HOST --> BELL[Configurable Macintosh bell]
    CPU -. ordinary speaker path unresolved .-> AUDIO[Host speaker amplifier]
```

### Documented card access capsule

All addresses here are **65C02 addresses**, not PDS offsets. From [1], for Startup
1.0: traps suspend execution and preserve address/data until host service releases it.

| Trigger | Access |
| --- | --- |
| `$0400-$07FF`, `$0800-$0BFF`, `$2000-$3FFF`, `$4000-$5FFF` | Display writes |
| `$C000-$C001`, `$C00C-$C00D`, `$C00E-$C00F` | Writes |
| `$C050-$C05F`, `$C070` | Reads/writes |
| `$C090-$C0DF`, `$C0E8-$C0E9`, `$C0F0-$C0FF`, `$CFFF` | Reads/writes |

Display exceptions: active pages; no screen-hole traps (`$xx78-$xx7F`,
`$xxF8-$xxFF`); no display-write traps with slot-6 motor on. Auxiliary text
requires 80COL and excludes full-screen graphics; auxiliary HiRes requires double
HiRes. `$C019` runs at 60 Hz independently of Macintosh scanout.

`$C05C` bit 2 reports requested speed, read-only. Speed examples use
TSB/TRB `$C02B` with `$04`; their warning says bit 3. Verify before implementation.
Absent: cassette I/O, IOUDIS and, in 1.0, RDDHIRES.

Game I/O is hardware. Card IWM controls external 5.25/UniDisk 3.5 drives;
Macintosh hardware controls internal SuperDrives. Mouse and clock expose firmware
interfaces, not their original hardware.

### Memory, control and bus interface

| Item | Established | Still needed |
| --- | --- | --- |
| CPU and clocks | 65C02, 16-bit address, 8-bit data; 1.02/1.9 MHz [2]. | Clock derivation, effective cycle timing, switching boundary, reset-time speed and host-imposed stalls. Do not substitute 2.046 MHz from secondary summaries. |
| Card RAM | 256 KiB physical; 128 KiB used as two 64 KiB Apple II banks [2]. | Host aperture, bank selectors, aliases, arbitration and use of the remaining physical RAM. No evidence that the extra 128 KiB is a framebuffer. |
| Firmware | Protected card RAM contains Applesoft, monitor, 80-column firmware and diagnostics [3]. Startup 1.0 contains named ROM resources and code for transformed resource transfer/readback [8]. | Exact physical bank mapping, protection controls, write behavior by each master and complete cold-launch sequence. |
| CPU reset/run/halt | Owner's guide describes Restart IIe as a cold reset; Continue preserves the user's running work [4], pp. 118-121. | Reset/run registers, polarity, stop acknowledgement, reset vector visibility, pending-cycle disposition and whether host reset also resets card control. |
| Macintosh PDS | LC II note says the LC and LC II 96-pin connectors are electrically identical. Its logical `$E00000-$EFFFFF` card range maps to physical `$FE000000-$FE0FFFFF` on LC II [5], p. 6. Startup 1.0 supplies the more specific `$FEE00000` software base [8]. | Hardware base/mask, FC3 dependence, aliases, declaration ROM or other identity mechanism. The observed constant does not settle these. |
| Access widths | Card CPU byte-wide [2]. Host software uses both byte and word accesses at the offsets below [8]. | Physical port width, byte lanes, longword splitting, read side effects, DSACK encoding and response latency. |
| Interrupts | Later LC PDS `/SLOTIRQ` feeds an enabled level-2 host request [6], Table 3-4. | Whether this card uses it for traps; polling versus IRQ, status/clear order, masking, and any 65C02 IRQ/NMI sources. Host interrupt and card CPU interrupt are separate questions. |
| Host expansion RAM | Software allocates Macintosh RAM as a Memory Expansion Card, 256 KiB increments to 1 MiB [4], pp. 100-102. | Transfer protocol, registers and timing. No evidence here establishes bus-master DMA or a directly addressable 1 MiB CPU bank. |

Firmware identification from [7]: main-ROM `$FBB3=$06`, `$FBC0=$E0`,
`$FBDD=$02`; `$FBBE=$00` identifies the first card release. These bytes must not
be repurposed as a Macintosh-side presence test.

### Recovered Startup 1.0 host accesses

These are selected static software observations [8], with instruction encodings
checked against [9]. Offsets are hexadecimal from the start of a CODE resource,
including its four-byte segment header; they are not runtime PCs. CODE 1 starts
at resource-fork byte 408; CODE 2 at byte 24168.

At CODE 1 `$004C`, `4EBA 35CC` calls the routine at `$361A`; `$0050`
stores its D0 result at A5 displacement `$F2CC`. Within that routine, `$3666`
contains `MOVE.L #$FEE00000,D0`, followed by a machine-value comparison to `$11`
and a conditional return path. Subsequent routines load A1/A4 from the same A5
global and access the following offsets. `$FEE00000` has low 24 bits `$E00000`;
that arithmetic does not prove its 32-bit hardware aliases or operating mode.

| Base offset | Verified software access | Meaning supported / not yet established |
| --- | --- | --- |
| `$01` | CODE 2 `$1738`, `$1740`: `MOVE.B $0001(A4),D0`; loop branches on the byte result. | Service/status candidate; bit meanings and clear-on-read behavior unknown. |
| `$0C` | CODE 2 `$0482`: byte read, then `$0486`: `CLR.B $000C(A4)`. | Control/handshake candidate. CLR is a memory instruction; exact bus-side effects need tracing. |
| `$0D` | CODE 1 `$38AA`: `BSET #3,$000D(A1)`; `$3ABA`: corresponding BCLR. `$396C-$3976` reads byte, ORs `$08`, writes byte. | Bit 3 changes the memory-access context. Calling it ROM protection or a particular physical bank would exceed this evidence. |
| `$10` | CODE 1 `$38C2`: repeated byte stores; `$38E0`: repeated byte comparisons; `$3AB2/$3ACA`: repeated word stores. | Data stream port candidate. Software requests byte and word operations; pointer advancement per width and lane wiring remain unknown. |
| `$1C` | CODE 1 `$38B0`, `$38CE`: word writes of the same address argument before transfer and readback. | Memory stream address/index candidate, stronger than an arbitrary register label. |
| `$20` | CODE 1 `$3A9A`: `CLR.W`; CODE 2 `$047C`: `MOVE.W #$0802,$0020(A4)` followed by repeated word reads at `$0490`. | CPU/control/status candidate. `$0802` is an observed software command value, not a decoded run/reset bit mask. |

CODE 1 `$38A2-$38EE` implements address setup, a byte-write loop and a readback
comparison. `$3A92-$3AD2` clears `$20`, sets `$0D` bit 3, resets `$1C` and writes
`$A0A0` repeatedly to `$10`; it then clears bit 3 and repeats the stream. Each
DBcc loop starts with D1=`$0000FFFF`. Do not infer 128 KiB per pass from host
word count: byte-lane behavior and stream increment size are not established.

Firmware evidence is stronger than resource names alone. `Monx` 2606 is named
`A2EMonitorROM`, 16,390 bytes. CODE 1 `$0ACA-$0B0E` contains a repeating-key
byte-XOR loop; the application also contains the Pascal string `DoubleX`.
Applying repeating XOR `DoubleX` from resource byte zero yields six header bytes
`00 C0 00 00 00 40` and a 16,384-byte payload. Treating that payload as
`$C000-$FFFF` yields all four identification bytes from [7]. This validates the
content interpretation, not the physical card-memory mapping. Payload SHA256:
`d4822e537a6d7fc15cca52da832e9094d63573b793f0e9f7de91833c8a842fa5`.

CODE 1 `$0966-$09D2` enumerates `Monx` resources, calls the transformation routine
and then the transfer/check routine at `$3928`. That routine starts copying after
the six-byte header and uses `$0D/$1C/$10` for transfer and comparison. Host
firmware transfer is therefore supported by code, though the full initialization
order and header fields are not completely decoded. Other resources include
named NMI/IRQ receivers, vectors, slot firmware and host-side service modules;
their names do not establish interrupt wiring.

The decoded monitor payload at offset `$05A8` contains `A9 04 2C 2B C0`
(LDA #$04; BIT $C02B), supporting
the note's `$04` speed mask. This narrows the bit-number discrepancy but does not
verify speed switching on hardware or identify a corresponding host register.

### Services and ownership

| Service | Evidence-backed boundary | Implementation consequence / uncertainty |
| --- | --- | --- |
| Display | Macintosh display is used [2]. Apple explicitly specifies **560 x 384 x 4-bit** on the 12-inch monitor with the card in the LC/LC II [5], p. 3. | Resolves the baseline's uncertain depth. Software-visible VRAM format, row stride, palette setup, mode entry/exit and redraw timing still require original code. No separate card RGB engine is established. |
| Keyboard/mouse | Macintosh keyboard/mouse reused [2]; type-ahead, repeat and tracking are configurable [4], pp. 90-99. | Host input delivery must be observed. Feeding MiSTer keys directly into an ordinary IIe keyboard latch does not prove Startup compatibility. |
| Bell / sound | The selected bell comes from Macintosh System sounds [4], pp. 89-90; p. 140 distinguishes other program sounds whose volume cannot be controlled there. | Do not equate bell replacement with emulation of every speaker toggle. Later LC PDS SNDOUT accepts one-bit Apple II-style audio independently of the host CPU [6], p. 34. Card use of that pin still needs wiring or traces. |
| Storage | External supported drives and internal SuperDrive are distinct [2]. SmartPort includes built-in drive, external UniDisk and hard disk [4], pp. 62, 112. | Preserve the host's SWIM/SCSI services for integration. A standalone Disk II path covers only part of this requirement. |
| Serial/printer/network | Option Panel maps software cards to Macintosh serial ports, Chooser printing and AppleShare [4], pp. 60-65, 103-107. | Do not duplicate physical serial/printer controllers on the card without register-level evidence. Host serial/network dependencies remain relevant. |
| Expansion RAM / clock | Software slot representations supply extra memory and time/date [4], pp. 62, 100-102. | Budget storage and service traffic separately from ordinary IIe main/aux RAM. |
| Slots | Typical arrangement: printer 1, clock 2, monitor 3, mouse 4, SmartPort 5, 5.25 drive 6, memory 7 [4], p. 63. SmartPort and 5.25 slots are constrained [4], p. 108. | Defaults are software configuration, not physical cards or a complete I/O register map. |
| Option Panel | Continue, Restart, Quit and switching to other Mac applications have different semantics [4], pp. 118-124. | Keep CPU/memory state across panel entry and Continue. Observe cleanup separately from restart. Quit erases the RAM disk according to p. 122. |

## Local observations and assumptions

Measured file/repository facts, not hardware measurements:

- Apple-IIe-Card HEAD `0cc0600ae13700b68d2935da888cc4a74e38b267`;
  existing README modification and untracked RESEARCH-TASKS.md preserved.
- MacLC HEAD `814a7e0d1df1700ca7cbf02a2b9fea0243fcaf86`;
  existing `MacLC.qsf` modification preserved.
- Re-read `C:/Workspace/Git/MacLC_MiSTer/output_files/MacLC.fit.summary`:
  Quartus 17.0.2, successful fitter 2026-10-22 17:59:50, 5CSEBA6U23I7;
  32,537/41,910 ALMs, 528/553 RAM blocks, 55/112 DSPs, 5/6 PLLs.
  SHA256 `d3429403e93470cacb013fe3e4bb3a7ae0df6d597788bb1ff1fcce5e73a1fe41`.
  No source-equivalence or timing-closure claim. This report makes no card area
  estimate; the remaining 25 RAM blocks alone cannot establish feasibility.
- MacLC's current host seam is visible at `MacLC.sv:1237-1289` and `:1471`;
  `rtl/addrController_top.v:381` suppresses RAM select on a PDS claim.
  Those are Ethernet integration facilities, not recovered IIe Card behavior.
  `MacLC.sv:1088` routes that existing card's IRQ; do not assume the same protocol.

Assumptions for experiments: target the original LC first, retain Macintosh host
services when testing unmodified Startup, and treat [1] as version-1.0 behavior.
Later versions must be checked independently. A functional replacement may use
different FPGA memories/clocks, but must preserve software-visible ordering.

The user supplied `C:/Workspace/Git/Apple-IIe-Card/local` during this task.
Archives are verified present. The v1.0 application version is verified from its
resource fork; other container version labels have not been independently checked:

| File under `local/software/` | Bytes | SHA256 |
| --- | ---: | --- |
| `Apple-IIe-Card-v1-0.sit` | 486776 | `3deab5fcb9f5775bb6a8d3798bbc9bce84ef96affec02ed617d939d105a656ef` |
| `Apple-IIe-Card-v2-0.sit` | 1602678 | `6cbe2fa5954663a8479cfb7ca49897e57a09d3318c310354f2daf628e7b35a86` |
| `Apple-IIe-Card-v2-1.sit` | 1576762 | `dbe63ac535a2973981d4a18d84e186a381378df7183c220712210d96ff40a4f6` |
| `Apple-IIe-Card-v2-2.sit` | 1578478 | `91bc80549f169b4ee826255bf1a68e82ae81415086f16da6a7b77eb878a2453a` |
| `Apple-IIe-Card-221-image.sit` | 1108423 | `ecb99f5450de3b39f363ee23072730e497e1ed0b51c367f60462d9cd01437c92` |
| `IIe_Startup_222d1_sea.bin` | 222592 | `a3d3ac9444413befcd970e69acddc7fc9e018916172f91325875e649d9d6fde2` |

The user supplied `local/rb` after the initial report. Rusty Backup
`rb-cli 2026-10-11-23-59` successfully extracted the v1.0 archive. Its Windows ZIP
SHA256 is `16dde145d4afc9841f0bb2bdb148f27120c6e8b38c013982dfbad8d275d50b6d`;
executable SHA256 is
`a009fa4d5c9b6388c0dc56174d27fdda67df47ea2f4a501537add470bc65113a`.
The extracted DC42 image is 1,474,644 bytes, SHA256
`ba2cd9b46d077d7ec23fd7a8937069b9053f86649f3887a258b22bc0a5b94ea7`.
The application is APPL/pdos, zero data bytes and 251,330 resource bytes; resource
SHA256 `31b26a51ee52d026a945b4ecc52efeb8cdf0a5a921f3e77398210bb717374799`.

Reproduction, using the supplied rb-cli executable and a scratch directory:

```text
rb-cli archive extract local/software/Apple-IIe-Card-v1-0.sit SCRATCH --format raw
rb-cli get-binhex "SCRATCH/Apple IIe Card v1.0/IIe v1.0 Startup Disk.image" "/IIe Startup" "SCRATCH/IIe Startup.hqx"
rb-cli archive extract "SCRATCH/IIe Startup.hqx" SCRATCH/app --format raw
python ../MacLC_MiSTer/tests/iie/fixtures/research/card-architecture/inspect_v1.py "SCRATCH/app/IIe Startup.rsrc"
```

`get-binhex` is necessary here: plain `get` only exported the empty data fork.
Supporting `inspect_v1.py` only reads and prints metadata, hashes and short byte
windows; it does not write firmware. `v1-evidence.json` preserves those results.
Temporary tool/image/application copies were removed after inspection. Supplied
archives remain unchanged; no guest executable was run.

## Next experiments and missing inputs

**Next concrete experiment:** obtain a complete 68020-capable disassembly or an
instruction/bus trace of v1.0, starting at CODE 1 `$361A`, `$3928`, `$3A92`, and
CODE 2 `$0476/$1728`. Resolve `$0C/$0D/$20` and memory-stream side effects before
building a host decoder. Use the version matching [1] first; do not silently
generalize to v2.x. Record this minimal transaction table:

`PC, effective address, width/lane, read/write, value, predecessor, status test,
completion/timeout, interrupt masking`.

Follow control flow rather than searching only for absolute slot addresses;
base-relative and computed accesses can hide the register map. Separate writes
to card RAM, host RAM and host video registers. Locate protection changes, the
first CPU release, service-loop entry and panel stop/resume. Use an absent-card
run as an observation, not a reason to patch out detection. Selected static
inspection was performed; dynamic launch and complete disassembly were not.

In parallel, the smallest simulation specification needs no original firmware:

1. Load a self-authored 65C02 program and bank-distinct test bytes through a
   test-only port. Check reset-vector fetches, CPU byte transfers, read/write bank
   independence and attempted writes to a protected test region. Treat the
   protection policy as provisional until recovered from software.
2. Exercise every documented trap class and nearby negative cases. Hold host
   completion indefinitely: CPU architectural state must not progress, captured
   fields must remain stable, and a write must not be duplicated on release.
   For reads, vary supplied data and check the next instruction consumes it once.
3. Sweep display modes, page selection, main/aux selection, screen holes and motor
   state. Compare display-switch accesses separately from display writes; the
   note's motor exception explicitly concerns display writes.
4. Delay service by varied numbers of CPU cycles. Check reset while pending,
   simultaneous host memory access, completion at clock boundaries and repeated
   trap-producing read-modify-write instructions. These are proposed robustness
   tests, not claims about Gemini's exact bus phase behavior.

Pass means deterministic state, correct observed trap classification, stable
pending transactions and one completion per access. It proves a component model,
not correct PDS decoding, IRQ behavior, firmware initialization, display cadence,
original peripherals or Option Panel compatibility. A small FPGA harness can
later measure memory latency and logic cost; Quartus/physical runs are user-run
follow-ups, not part of this report.

Exact unresolved inputs:

- A complete 68020-capable disassembly or trace of the now-accessible application.
  The extractor and original v1.0 application are no longer missing inputs.
- Card schematic/Gemini pinout or verified board continuity for memory ownership,
  PDS decode, reset, IRQ and ordinary speaker output.
- Host/card bus traces for launch, both speeds, trapped read/write, panel entry,
  Continue, Restart and Quit. Original hardware is not available locally per the
  baseline; a contributor or preserved capture is needed for hardware comparison.
- Later-software evidence for changed trap handling and the speed-bit discrepancy.

Evidence that changes the recommendation: resolved PDS side effects would permit an
unmodified-Startup recognition experiment; firmware and memory-control traces
would permit CPU bring-up. Until then, a card-focused harness is the bounded
architecture experiment. Full LC resource fit remains a separate measured gate.
