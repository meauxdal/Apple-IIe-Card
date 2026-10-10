# Machine and resource budget

## Target

Original LC: 68020 at 16 MHz nominal, V8/Ariel, Egret/ADB, ASC sound, VIA,
SCC serial/LocalTalk, one internal SuperDrive, one SCSI hard disk, IIe Card in PDS.
Host RAM starts at 2 MiB; expansion choice remains open because the application
and optional card memory expansion share host RAM. Serial/LocalTalk is a required
hardware goal, not a claim that the LC implementation already implements SDLC.

Macintosh display is restricted to 512x384, 1/2/4/8 bpp with 256 KiB VRAM.
Apple's LC specifications confirm 8 bpp with 256K and 16 bpp with 512K.
Retain the required IIe display path: TIL06175 confirms 560x384 for the LC with
the IIe Card. Proposed 4 bpp and original software programming remain unverified.
Do not assume it is an independently generated Apple II video output.

Card: 65C02 at 1.02 or 1.9 MHz, 256 KiB physical RAM, 128 KiB Apple II address
banks, firmware in write-protected card memory, and up to 1 MiB host RAM use.
External Apple 5.25 drives and joystick/paddles belong to the card. Apple's specs
support two Platinum Apple 5.25 drives and an optional white UniDisk 3.5; whether
to include the latter initially remains open.

Proposed exclusions: PDS Ethernet, CD-ROM, extra SCSI targets, BlueSCSI vendor
extensions, and MT32-pi guest extensions. These are destination changes only.

## Measured LC resources

Source: C:/Workspace/Git/MacLC_MiSTer/output_files/MacLC.fit.summary and .fit.rpt.
Successful fitter run dated 2026-10-10 14:57:30 as recorded in the report;
Quartus 17.0.2, device 5CSEBA6U23I7. Source/configuration equivalence to current
HEAD is not established. Fitter success alone does not establish timing closure.
Report SHA256: 911c2dedb6e5ae0e65bf0297de97199cc97562a9e82945d065fd11c1959b17d5.

| Resource | LC measured | Remaining |
| --- | ---: | ---: |
| ALMs | 32,832 / 41,910 | 9,078 |
| M10Ks | 533 / 553 | 20 |
| DSP blocks | 57 / 112 | 55 |
| PLLs | 5 / 6 | 1 |

vram_fb comprises two 196,608 x 8 simple dual-port, dual-clock memories. The
fitter RAM table assigns 192 M10Ks to each: 384 total for 384 KiB. At the same
packing, two 131,072 x 8 memories require 128 each: 256 total. Estimated savings
are 128 blocks, reducing total use to 405 and leaving 148. This is an estimate,
not a measured destination fit. Other feature-removal savings are unquantified.

A 256 KiB card RAM in similarly packed BRAM would require another 256 blocks,
exceeding that 148-block remainder. Even 128 KiB would consume about 128 blocks,
leaving only 20 before card logic/buffers. Plan for external SDRAM/DDR for card
memory; physical capacity, latency, arbitration, and timing must be measured.

512x384x8 uses 196,608 bytes; proposed 560x384x4 uses 107,520 bytes. These packed
display sizes do not define physical VRAM capacity or the CPU's address map.

The stripped host's October 22 fit (`MacLC.fit.summary`) reports 22,899 ALMs,
482 RAM blocks, 45 DSPs and four PLLs. That leaves 19,011 ALMs and 71 RAM blocks
for the current experimental SDRAM-backed card. The separate
[MacLC_IIe project](experiments/maclc-iie-build/REPORT.md) now fits at 24,080
ALMs, 482 RAM blocks, 45 DSPs and four PLLs. All reported timing-summary checks
pass; hardware validation remains open.
The older figures above remain a historical measurement.

## VRAM correctness gate

The current mirror is scanout storage, not authoritative guest VRAM. CPU reads
use SDRAM; writes mirror only visible columns after SDRAM write acknowledgement.
addrController_top.v uses a 1024-byte guest row stride and packs columns by the
current words_per_line. addrDecoder.v exposes $F40000-$FBFFFF (512 KiB).
There is no mirror depth guard on the packed 18-bit address.

Before shrinking: establish stock-VRAM probing, aperture aliases/missing address
lines, V8 configuration bits, offscreen contents, row layout, and mode-switch
behavior. Apply physical capacity consistently to CPU reads/writes and scanout;
bound mirror accesses and reconstruct/resynchronize it when layout changes.
Check ROM detection and QuickDraw depths, byte strobes, padding, both display
paths, and return-to-Mac contents. Do not merely lower DEPTH or hide 16 bpp in OSD.

## Integration seams

- PDS bus: MacLC.sv card select/data/ack mux, DTACK/VPA/bus-error handling,
  addrController_top.v pds_claim, and pseudo-VIA slot IRQ. Existing Ethernet
  address decode is not evidence of the IIe Card's decode or interrupt wiring.
- Memory: preserve the floppy requester on the shared Ethernet/floppy SDRAM
  port. Card CPU/host accesses need explicit completion and ownership rules;
  add host-RAM access only if evidence establishes DMA rather than software copy.
  SDRAM also serves host CPU/ROM, disk and sound traffic. DDR currently carries
  Ethernet and optional TV traffic; remove clients before assigning new regions.
- Card clock/control: recover reset, halt/run, speed selection, banking,
  write protection, status and handshake behavior before choosing a clock domain.
- Host services: recover how Startup services keyboard/mouse, sound, SmartPort,
  serial, expansion RAM, and display. Determine hardware versus 68020 software
  work from original code/traces; do not invent a hardware accelerator.

## Milestones

1. Unmodified IIe Startup recognizes and initializes a minimal card model on the
   LC host. Record software hashes/version and bus accesses. Pass card checks,
   memory/firmware setup and observed control handshakes without patching Startup.
   Reach a stable initialization boundary; a BASIC prompt is a later milestone.
2. Boot Apple II software with correct 65C02, banking, firmware and storage behavior.
3. Match card display, sound, input, drives and period peripherals against hardware.
4. Continue/restart/quit through Apple's Option Panel and restore Macintosh state.

Next bounded step: obtain the chosen Startup/Installer images and Note #10;
inspect 68k resources/code and any bundled 65C02 firmware, then capture the first
card-detection/initialization transactions. Produce an evidence table of address,
width, direction, value, ordering, status and completion behavior. Implement only
that proven protocol after the LC baseline licensing gate is cleared.
