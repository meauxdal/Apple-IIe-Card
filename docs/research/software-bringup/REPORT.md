# Original software and initialization

Task 02, inspected 2026-10-22. Static research; no guest execution or FPGA build.

## Conclusion

Use **System 7.1 with unmodified IIe Startup 2.2.1**, per the user's OS choice.
The complete 2.2.1 installer image and five other Startup releases are locally
available and were unpacked and version-checked. The 2.2.1 disk itself contains
System **6.0.8**, not 7.1; a separate 7.1 boot installation remains necessary.

The software supplies a useful early test sequence: Slot Manager discovery,
host-driven card RAM tests, upload of a short 65C02 diagnostic, CPU/handshake
tests, then firmware upload and normal operation. This can localize failures
before Apple II disk boot. No patched Startup or substitute standalone IIe ROM
is needed to design these experiments. Passing them remains unmeasured.

The highest-value next experiment is a bounded, cardless launch under the chosen
7.1 installation, with the discovery routine and its failure path traced. Then
test the original diagnostic against a card model. A card-only harness can replay
these transactions, but cannot establish original Macintosh compatibility.

## Local evidence and inventory

Repositories inspected: Apple-IIe-Card `0cc0600ae13700b68d2935da888cc4a74e38b267`;
MacLC_MiSTer `814a7e0d1df1700ca7cbf02a2b9fea0243fcaf86`. Existing shared changes
were preserved. All writes for this task are in this report's directory.

Sources are under `C:/Workspace/Git/Apple-IIe-Card/local/software/`. Archive
contents and application `vers` resources were checked, rather than trusting
filenames. [ASSETS.json](../../../../MacLC_MiSTer/tests/iie/fixtures/research/software-bringup/ASSETS.json) records SHA256, lengths, nine extracted disk
image identities, all six application resource-fork identities, and tool hashes.

| Archive | Bytes | Verified contents |
| --- | ---: | --- |
| Apple-IIe-Card-v1-0.sit | 486776 | One 1.0 Startup disk; application reports 1.0 |
| Apple-IIe-Card-v2-0.sit | 1602678 | 2.0 Startup and Installer disks; separate 2.0.1 patch disk and Read Me; Startup reports 2.0; patch not applied |
| Apple-IIe-Card-v2-1.sit | 1576762 | 2.1 Startup and Installer disks; Startup reports 2.1 |
| Apple-IIe-Card-v2-2.sit | 1578478 | 2.2 Startup and Installer disks; Startup reports 2.2 |
| Apple-IIe-Card-221-image.sit | 1108423 | One installer-style disk, application reports 2.2.1 |
| IIe_Startup_222d1_sea.bin | 222592 | MacBinary-wrapped self-extractor; enclosed application reports 2.2.2d1 |
| _Apple_II_Blank_Disk_Images.zip | 47425 | 143360-byte DOS-order, 819200/1474560/33553920-byte ProDOS-order images, README and AppleDouble sidecars; no bootability claim |

All extracted `.image` files have Disk Copy layout sizes consistent with their
headers. Ordinary images contain 1474560 data bytes plus the 84-byte header;
the patch image includes additional tag bytes. Disk checksums were not separately
recomputed. No source disk image was mounted writable or changed.

Selected disk: `Apple IIe Card 2.2.1.image`, 1474644 bytes, SHA256
`5b180cb6d959b44106ecdc1fa9c5ec6e06ddf5f96edfaefa6ad3658355a69537`.
Its root contains IIe Startup, IIe Script, Installer, Read Me, PRODOS,
BASIC.SYSTEM, Apple HD SC Setup, TeachText, Desktop and a blessed System Folder.
That folder contains ProDOS File System. System's `vers` 1 is 6.0.8. This matches
Apple's [2.2.1 installer inventory, TIL13423 / TA30209](https://savagetaylor.com/TIL/TIL13423.pdf),
24 September 1993. Do not boot that disk and describe the run as System 7.1.

MacLC's `releases/` also contains `boot0.rom` (524288 bytes), `Disk605.dsk` and
`BlueSCSI Toolkit for MiSTer.dsk` (819200 bytes each). The two disks have HFS
signatures and volume names `System Tools` and `Untitled`, respectively. Their
OS/application versions were not inferred from their names. Their hashes are
in ASSETS.json. MacLC README.md:16,40-50,121 reports 6.0.8/7.1/7.5.5 boots and
specifies the LC ROM; those are project reports, not new boot measurements.

## Pairing and clean baseline

Apple's [TIL10807 / TA28525](https://savagetaylor.com/TIL/TIL10807.pdf), revised
6 July 1994, specifies 2.2.1 for System 7.1/7.1P on LC II, LC III and Performa
400 machines. It identifies version mismatch as a cause of errors 1-4, 10019,
defective-card messages and partial displays. Its explicit model list does not
include original LC; 2.2.1 on original LC/7.1 is the conservative experiment
choice, not a compatibility result measured here.

Apple's [TIL08086 / TA46597](https://savagetaylor.com/TIL/TIL08086.pdf), revised
31 May 1994, explicitly pairs 2.1 with 6.0.8 and **7.0.1**, and excludes 2.0
with 7.0. This corrects the secondary index's 2.1/7.1 table. Keep 2.1/6.0.8 as
a later control if needed. [TIL17390 / TA33463](https://savagetaylor.com/TIL/TIL17390.pdf),
20 March 1995, says 2.2.2d1 addresses LC 575/Performa 575 startup and adds no
functionality. There is no initial original-LC reason to prefer it.

**Prefer 2.2.1, and never share IIe Prefs between 2.2.1 and 2.2.2d1** (measured on the MacLC core, 2026-11-28). On the core, 2.2.1 is the most stable release. It may lack some final bugfixes, but 2.2.2d1 has at least one known bug that 2.2.1 doesn't. A IIe Prefs file written by one of these versions breaks the other. The card launches, but a cold start stops at the `]` prompt instead of autobooting slot 6 (PR#6 still boots), so it looks like an HDL regression. A bisect of MacLC builds A31-A34 chased this before the Prefs mismatch turned out to be the cause. When switching versions, start without inherited IIe Prefs (search order below).

These Apple TIL facts were verified from indexed Apple-authored article text;
direct PDF fetches for these articles failed. They were not visually audited.

Prepare a disposable copy of a known-good LC-compatible 7.1 installation using
the unmodified 2.2.1 Installer. Record System/Finder versions, ROM hash, RAM and
VRAM configurations, core revision, extensions and preference-file hash. Restart
after installation. Keep 24-bit addressing and File Sharing off; use no A/ROSE
or unrelated extensions. Preserve the installed ProDOS File System and the
PRODOS/BASIC.SYSTEM companions for subsequent storage tests.

The local owner's guide, printed pp. 27-31,37,100-102,135,155, supports installation,
restart, ProDOS file visibility and these addressing/sharing constraints. It
identifies expansion memory as Macintosh RAM, allocated in 256K steps up to
1024K. Its application-memory advice is not an FPGA memory requirement.
Measured 2.2.1 `SIZE` -1 is flags `$5840`, preferred 614400 bytes (600 KiB),
minimum 460800 bytes (450 KiB). Record actual free memory; do not silently
change application resources or assume that 2 MiB host RAM suffices under 7.1.

Apple's [TIL11362](https://savagetaylor.com/TIL/TIL11362.pdf), revised 5 January
1995, documents A/ROSE and stale IIe Prefs causing defective-card reports and
freezes. A dialog alone does not identify faulty card HDL. On the disposable
baseline, begin without inherited IIe Prefs. The guide, pp. 73-75, gives the
search order: System Folder, its Preferences folder, then the application folder.

## Binary findings

The selected application has an empty data fork and a **401755-byte resource
fork**, SHA256
`04eaa7546e7fa426f9c07dea5f193de75fb172d83d29dd362d1954b3385266c9`.
An ordinary data-only export loses the executable. Rusty Backup `get-binhex`
preserved both forks; `archive extract --format raw` produced the resource fork.
[resources-2.2.1.json](../../../../MacLC_MiSTer/tests/iie/fixtures/research/software-bringup/resources-2.2.1.json) inventories all 277 resources with
fork offsets, IDs, lengths and hashes; these are measured bytes, not guesses.

| Resource | Bytes | Finding / use |
| --- | ---: | --- |
| CODE 0 | 728 | Segment/A5 metadata; not an instruction stream |
| CODE 1 `Main` | 26716 | Firmware-resource loading, upload/readback and error reporting |
| CODE 2 `Init` | 2598 | Discovery, configuration test dispatch and display setup |
| CODE 5/6 `A2eDRVR4` / `A2eDRVR1` | 42050 / 30166 | Distinct driver resources; names alone do not establish complete mode selection |
| Conf 1000 `ConfTest` | 1534 | 68k card diagnostic, called by CODE 2 |
| Conf 1001 | 581 | Six-byte descriptor plus 575-byte 65C02 diagnostic |
| Monx 2606 `A2EMonitorROM` | 16390 | Encoded firmware candidate; do not treat its first 16384 bytes as a raw ROM |
| CNxx / C8xx / CNmc | multiple | Named slot firmware and Macintosh service resources, including SmartPort, mouse, serial, Slinky and AppleShare |

Static offsets below are hexadecimal offsets **within the resource payload**,
including each CODE resource's four-byte segment header. They are not runtime
PCs. Relocatable segments require a measured load address. Apple's
[Segment Manager, pp. 7-3 to 7-7](https://developer.apple.com/library/archive/documentation/mac/pdf/Processes/Segment_Manager.pdf)
describes CODE segments/A5 and warns that jump-table formats vary.

- **Recognition:** CODE 2 `$970-$9E0` invokes the Slot Manager trap `$A06E` with
  selector `$15`. CODE 2 `$792-$7AA` saves the returned base at A5-`$1236`;
  a zero return selects message 5. Candidate base construction includes
  `$FEE00000` at `$9BC`; another conditional path stores `$50FC0000` at `$7E6`.
  Capture the actual path before assigning aliases or declaring a register map.
  Consulting Slot Manager does not prove that the card contains a declaration ROM.
- **Absent message:** STR# 128, index 5 says
  `You must have an Apple IIe Card installed to run this application`.
  Index 42 is the defective-card message with a problem number. CODE 2 `$004-$056`
  loads Conf 1000 and calls it with the saved base. A nonzero result selects
  error index `$2A` (42) and includes the returned diagnostic number.
- **RAM test:** Conf 1000 `$000-$03A` writes word `$0802` at base+`$20`, changes
  bit 3 at base+`$0D`, and calls `$528` twice. `$528-$5E2` tests `$FF` and `$00`
  patterns using word writes to +`$10`, byte reads from +`$10` and +`$11`, word
  writes to +`$1C` and reads from +`$08`. Its loops use `$7FFF` DBRA counters and
  two transfers per iteration. Preserve access widths and apparently unused
  reads. Bank meaning and increment rules need tracing; byte counts alone do
  not prove physical capacity or aliases.
- **Diagnostic upload:** Conf 1000 `$45E-$524` uses six-byte resource descriptors,
  byte-swaps the destination and count words, writes the destination at +`$1C`,
  and streams bytes through +`$10` or +`$11`. Conf 1001's destination is `$2000`
  and count is 575. Its first instruction is `JMP $200B`; code there accesses
  `$C07D`, followed by tests using `$C0E9`, `$C0E8` and `$C0A0`.
- **Early CPU/control observation:** Conf 1000 `$046-$06A` writes `$FC` to
  +`$21` and `$80` to +`$20`, repeatedly calls `$5E4`, and compares a word read
  at +`$04` with `$FFFC`. `$5E4` performs byte reads at +`$01`, with a bounded
  DBRA wait. Later code changes +`$20` to `$88` and continues diagnostics.
  These operations are observed in the binary; reset/run/step bit meanings
  remain hypotheses. This sequence can require CPU behavior before normal ROM
  upload. Conf 1003/1004 contain six vector bytes `00 D0 00 20 03 20`, transferred
  to descriptor destinations `$7FFA` and `$3FFA`; their logical bank mapping
  remains unverified.
- **Firmware upload:** CODE 1 `$550-$5C6` enumerates Monx resources, calls an XOR
  transform at `$6A4-$6E6` using a Pascal-style repeating key at A5-`$595E`, then
  calls `$450C`. `$454C-$45B6` sets bit 3 at +`$0D`, writes a byte-swapped
  destination to +`$1C`, streams count bytes from resource offset 6 to +`$10`,
  resets the address and compares byte readback. A mismatch returns `$0A2E`.
  Recover the initialized key and trace transformed descriptors before recording
  firmware addresses/hashes. Firmware protection behavior is not established.

The 2.2.2d1 fork has 276 resources and 400928 bytes. Comparing payload hashes
against 2.2.1 found all five Conf resources, all ten Monx resources, all nine
CNxx resources and all eight C8xx resources identical. All eight CODE resources
differ. This narrows useful version comparisons; it does not prove identical
runtime behavior. [resources-2.2.2d1.json](../../../../MacLC_MiSTer/tests/iie/fixtures/research/software-bringup/resources-2.2.2d1.json) records evidence.

## Reproduce extraction and inspect code

Tools supplied by the user: `local/rb/rb-cli-windows-x64-2026-10-11-23-59.zip`,
reporting `rb-cli 2026-10-11-23-59`, and
`C:/Users/Elle/Downloads/mame0289b_x64/unidasm.exe` (supports `m68020`, `w65c02`).
Their hashes are in ASSETS.json. Tool help and the supplied Rusty Backup source
ZIP's README.md:452-472 document fork-preserving archive handling. No tool
installation, download, or implementation-source import occurred.

From the repository root, after unpacking rb-cli.exe into a task-local work
directory, the decisive commands are:

```powershell
$rbTask = '../MacLC_MiSTer/tests/iie/fixtures/research/software-bringup/work/rb-cli.exe'
$taskOut = '../MacLC_MiSTer/tests/iie/fixtures/research/software-bringup/work'
& $rbTask archive extract local/software/Apple-IIe-Card-221-image.sit "$taskOut/v221" --format raw
& $rbTask get-binhex "$taskOut/v221/Apple IIe Card 2.2.1.image" '/IIe Startup' "$taskOut/Startup221.hqx"
& $rbTask archive extract "$taskOut/Startup221.hqx" "$taskOut/app221" --format raw
python ../MacLC_MiSTer/tests/iie/fixtures/research/software-bringup/inspect_resources.py "$taskOut/app221/IIe Startup.rsrc" --json "$taskOut/resources.json" --export "$taskOut/code"
& C:/Users/Elle/Downloads/mame0289b_x64/unidasm.exe "$taskOut/code/CODE_2.bin" -arch m68020
& C:/Users/Elle/Downloads/mame0289b_x64/unidasm.exe "$taskOut/code/Conf_1000.bin" -arch m68020
& C:/Users/Elle/Downloads/mame0289b_x64/unidasm.exe "$taskOut/code/Conf_1001.bin" -arch w65c02 -skip 6 -basepc 0x2000 -count 80
```

Use the bundled Python path if `python` is not installed. The small supplied
[inspector](../../../../MacLC_MiSTer/tests/iie/fixtures/research/software-bringup/inspect_resources.py) reads resource maps, versions, string lists
and hashes; optional export is only to the explicitly selected directory.
Linear disassembly also decodes headers/data: follow calls and branch targets,
then confirm execution dynamically. Temporary extracted software and full
disassemblies were removed after inspection; source archives remain intact.

## Bounded capture experiment

1. Boot the clean 7.1 copy with no IIe Card. Record a Finder screenshot and
   identity manifest. Begin capture immediately before launching 2.2.1. Stop
   at its first refusal or diagnostic result. Repeat from the same clean state.
2. Resolve loaded CODE 2 `$970` and `$792`, Conf dispatch `$004`, and the message
   routine in CODE 1 `$355A`. Break there; capture registers, A5, stack, Slot
   Manager parameter block before/after, return base, error index and number.
   A wrong display or memory refusal may precede card failure; record the actual
   order rather than forcing message 5.
3. Watch the discovered base region over at least offsets `$00-$21`, initially
   stopping on each access. Log full logical address and the host's decoded
   address, direction, width/byte enables, value, issuing PC, function code,
   assertion/completion time, DTACK/VPA/BERR and IRQ state where available.
   Group split host transfers without losing their individual bus cycles.
4. With a future card model, stop separately at RAM-test entry/return, descriptor
   transfer, the `$FFFC` compare, diagnostic result, Monx transformation/upload,
   and first normal firmware instruction. Capture RAM snapshots before and after
   upload; correlate transformed resource hashes with card memory. Do not return
   canned success values to claim compatibility.
5. Add card CPU address/data/RW, opcode-fetch indication, reset, enable/halt,
   bank/protection state and completed memory transactions to the same timeline.
   Capture the diagnostic at `$2000/$200B` as well as the later firmware entry.
   The ordinary reset vector is `$FFFC/$FFFD`; see WDC's
   [65C02 datasheet, section 3.11, p. 10](https://www.westerndesigncenter.com/wdc/documentation/w65c02s.pdf).
   That reference does not establish the card's exact CPU variant or pin wiring.

MAME's debugger provides CPU-specific breakpoints, watchpoints, `save`, `dasm`
and `trace`. Use `:maincpu`, not an assumed default CPU. A short trace such as
`trace launch.tr,maincpu,noloop` preserves polling iterations; stop it explicitly.
See the primary [breakpoint](https://docs.mamedev.org/debugger/breakpoint.html),
[watchpoint](https://docs.mamedev.org/debugger/watchpoint.html),
[memory](https://docs.mamedev.org/debugger/memory.html) and
[execution](https://docs.mamedev.org/debugger/execution.html) documentation.
This is a proposed use of the available tools, not an executed MAME test.

MacLC's existing `verilator/mame/tap.lua` logs frame, PC, address, data and mask;
`trace.dbg` explicitly selects maincpu. Its `run_mame.sh` has macOS-specific paths
and changes into the other checkout, so do not run it unchanged here. Any capture
must write task-local output and operate on disposable guest media. A MAME
cardless result establishes software behavior in that model, not card timing.

For FPGA comparison, MacLC `MacLC.sv:1388-1398` deliberately acknowledges empty
slot space with `$FFFF` because of TG68 bus-error limitations; earlier comments
at :1156 describe different intended handling. Its instruction trace in
`verilator/sim_main.cpp:441-507` and optional messages at `MacLC.sv:1480-1488`
are not complete bus traces. Compare actual discovery accesses and exception
handling before interpreting a MacLC launch failure as a Gemini failure.

## Incremental observable gates

| Gate | Required evidence | Insufficient evidence |
| --- | --- | --- |
| Clean host | Identified 7.1/ROM/software; stable Finder before/after cardless refusal | Unidentified prebuilt disk |
| Recognition | Trace reaches Conf dispatch with a valid discovered base; absent-card control still fails correctly | Suppressed dialog or forged Slot Manager answer |
| Host RAM access | Original Conf RAM loops complete, with correct widths, address progression and bank isolation | One constant pattern reading back |
| First 65C02 execution | Original uploaded diagnostic executes at its observed entry, exchanges expected status/data, and Conf returns success | Toggling a CPU enable signal |
| Firmware | Monx transforms, destinations, counts and readback match captured bytes; original initialization completes | Finding a ROM-named resource |
| Apple II without media | Unmodified Startup reaches BASIC; a short BASIC computation and text write work | Framebuffer displaying a fabricated prompt |
| Apple II boot | Known bootable ProDOS media assigned to SmartPort slot 5 drive 1 loads and runs; record image hash and I/O trace | Mounting a blank image or testing a standalone IIe core |
| Return/continue | Control-Command-Esc opens Option Panel; Continue preserves a BASIC variable/program and execution state | Returning to a newly reset BASIC prompt |
| Restart/quit | Restart IIe reinitializes and applies slot changes; Quit IIe restores Finder, input and display; relaunch works | One successful cold launch |

Owner's guide pp. 39,71-72 explicitly provides BASIC when no startup disk is
found. Pages 46-47,116-120 define Option Panel, Continue and Restart IIe; p. 40
defines Quit IIe. Page 112 and the selected disk's Read Me place the SmartPort
startup device in slot 5 drive 1. A built-in ProDOS floppy can exercise this
path before external 5.25-drive support. An HFS disk containing Apple II files
is not automatically Apple II boot media. Keep the blank-image ZIP separate.

Normal/fast speed, expansion memory, serial, mouse, sound, 5.25 drives and
AppleShare remain later compatibility gates, not declared unnecessary features.
The host software and resource inventory must inform hardware resource budgets:
do not duplicate software services in FPGA without evidence. This task measures
software bytes and static loops, not ALMs, RAM-block allocation or CPU overhead.

## Missing inputs and remaining uncertainty

- **System 7.1 media:** exact local path to the chosen bootable installation,
  ROM pairing and extensions. None of the identified kit disks supplies 7.1.
  The user supplied software/tool paths and selected 7.1; guest boot was not run.
- **Original-card evidence:** the user previously reported no physical card.
  Hardware bus traces or a contributor are still needed for timing and protocol
  confirmation. Do not equate a model agreeing with itself with preservation.
- **Static follow-up:** recover the A5 initialization/key, transformed Monx
  descriptors, final CPU entry and cleanup paths. The required bytes are now
  available; this is further analysis, not an absent software dependency.
- **Interface follow-up:** resolve the actual discovery base/aliases, control
  bits, memory increments/banks, protected firmware ranges, handshake/interrupt
  semantics and display-mode changes. The binary observations above constrain
  experiments without assigning an invented Gemini map.
- **Documents:** Note #10 and verified board/interface documentation were not
  present in the local reference inventory inspected for this task. No claim
  here depends on recovering a PDS register specification from that note.

Local owner's guide source: `local/references/Apple-IIe-Card-Owners-Guide.pdf`,
198 PDF pages, SHA256
`e3b20a4fa01fded9b23c6f895b8e45f7e008000caa015374eb189d7f6869014d`.
Printed pages used above correspond to PDF pages +16. Relevant pages were read
in full; printed pp. 135 and 155 were also rendered and visually checked.
No new resource-fit or timing-closure conclusion is made.
