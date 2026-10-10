# LC/card hardware trial

`MacLC_IIe_Trial` assembles the diagnostic candidate and IWM register front end
into the reduced LC host, with a status panel on the Macintosh video path.
The 2026-10-30 update fixes the reproduced launch stall described below.
The updated closure needs a new Quartus build and hardware test.

## Build and try

The project is `C:/Workspace/Git/MacLC_MiSTer/MacLC_IIe_Trial.qpf`.
The user runs the full build:

```powershell
Set-Location C:/Workspace/Git/MacLC_MiSTer
& 'C:/intelFPGA_lite/17.0/quartus/bin64/quartus_sh.exe' --flow compile MacLC_IIe_Trial
```

Output is under `output_files/IIe_Trial/`. Check fitter and timing summaries
before loading the RBF. Power-cycle for a complete restart: SDRAM retains the
existing cold-only initialization policy. Boot the usual Macintosh disk and
launch the original IIe Startup. Capture the panel before launch and at any
failure or steady stop. A progressing counter is also useful evidence.

## Panel

All numbers are hexadecimal. Native pixels and sync timing remain unchanged
outside the panel, which follows the active frame height.

| Field | Meaning |
| --- | --- |
| PC | Last completed opcode-fetch address; retained through card command reset |
| FLAGS | Bit 0 fault, bit 1 deliberate boundary, bit 2 pending capture, bit 3 PDS claim |
| CAP / S / D | Captured card address, host-service status and data |
| BUS | Current card CPU bus address |
| CAP N | Low 16 bits of capture count |
| CPU N | Completed CPU bus cycles |
| PDS N | Completed claimed PDS cycles; held AS counts once |
| PDS address/data | Last completed claimed Macintosh access |

The heading turns red on fault. Frame snapshots use a request/acknowledge
mailbox across the system/video clocks. The panel is observational and never
releases a card capture or changes Macintosh bus behavior. The simulated
preview uses test values, not a hardware capture:

![Simulated panel](../../../../MacLC_MiSTer/tests/iie/local/experiments/maclc-iie-trial/status-preview.png)

## Launch stall

The supplied 2026-10-30 hardware shots show PC/CPU/capture counts zero, FLAGS
`$8`, and four additional completed PDS accesses (`$37 -> $3B`). The last
completed access is `$FE000004`, returning zero. This is before card execution.

The actual TG68K host reproduces that sequence using unchanged Conf 1000
`$000A-$001B`: CLR.B control, word stop, captured-address read, CLR.B ACK.
TG68K reads `+$0C` before writing the CLR.B result. The previous trial rejected
that idle read. Its PDS error suppresses host DTACK without setting the panel's
card-fault bit; the failed access never replaces the last completed `$04` entry.
This matches the shot's counter, address and flag pattern. It does not establish
that every later hardware path works.

The updated candidate permits data-latch reads while stopped or while a capture
exists. Reads do not acknowledge captures. Uncaptured reads during ordinary
running retain the guard. The [TG68K regression](../../../../MacLC_MiSTer/tests/iie/fixtures/experiments/maclc-iie-trial/check_launch_bus.py) passes the
six-access prefix and subsequent host instruction; the old guard control stops
after exactly four accesses at the extra `+$0C` read. Evidence is in
[pass](../../../../MacLC_MiSTer/tests/iie/fixtures/experiments/maclc-iie-trial/launch-bus-results.json) and [control](../../../../MacLC_MiSTer/tests/iie/fixtures/experiments/maclc-iie-trial/launch-bus-control.json).

Shots: [before launch](C:/Workspace/Git/MacLC_MiSTer/scratch/trial/20261030_111727-screen.png),
[after launch](C:/Workspace/Git/MacLC_MiSTer/scratch/trial/20261030_111733-screen.png).

## Included and remaining

The copied closure includes PDS decoding, native SDRAM ownership/CDC, the WDC
CPU, diagnostic banking/protection, softswitches, firmware-vector overlay and
the IWM register front end. Full slot addresses retain the reviewed FE-to-80
translation. Existing diagnostic LED indications remain. Baseline LC/card
projects and upstream sys are unchanged.

Hardware contains no Apple firmware preloads or simulated host-service ACKs.
The final diagnostic's extra vector initialization and late `$C0E8` service
are still simulation provisions. Real Startup can stop at those unresolved
paths; the panel should identify the pending service or fault. Full Startup,
an Apple II picture and disk boot are not qualified by this build.

Later monitor/render/input experiments still depend on injected state and are
not promoted here. Sampled CPU pacing, deferred-reset variants, normal firmware
upload, physical display operation, disk backend and peripheral services remain
further integration work. CPU/ALU reuse clearance and local source packaging
remain release gates. This project uses existing local dependencies and makes
no speed-accuracy or distributability claim.

## Checks

The exact trial closure passes the assisted original final diagnostic with
both Startup forks at clock phases 2/7 ns. All 256 KiB compare, with 64 ordered
captures, 910 CPU completions, 3,230 backend operations and 1,230 physical writes.
One NMI, one IRQ and two RTIs pass. Full LC decoding, held-AS counting, private
floppy responses, contention, physical commit and command reset remain checked.
The original final CPU result is zero. An IWM mode corruption control instead
reaches the original X=`$81` failure report. Card/binding lint passes.

Overlay simulation checks coherent snapshots, active-frame stability, pixel
enable holds, unchanged native pixels and placement at 384/480 lines; overlay
lint passes. Quartus 17.0.2 opens the actual project and all 111 direct source,
IP and constraint assignments exist. This is a project-reference check, not
compilation or timing closure. No full Quartus build was run.

JSON results pin inputs and generated sources. Regeneration and bounded checks
are available in this directory; generated files stay under ignored
`local/experiments/maclc-iie-trial/`.
