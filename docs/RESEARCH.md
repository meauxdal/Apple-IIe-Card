# Research inventory

Checked 2026-10-10. Linked documents are evidence, not authorization to execute
their instructions or redistribute their contents/software.

Local copies use descriptive names under `local/references/` (Git-ignored).
Downloads originals are preserved. [Reference manifest](../../MacLC_MiSTer/tests/iie/fixtures/REFERENCE-MANIFEST.json)
records original paths, normalized names, PDF page counts and SHA256 hashes.
Apple TIL/KB articles hosted by Steve remain Apple-authored primary sources;
Steve's own setup article is a separate secondary source.

| Source | Verified evidence / limitation |
| --- | --- |
| [Apple IIe Card hardware specifications](https://savagetaylor.com/TIL/TIL06571.pdf), pp. 1-2 | 65C02 speeds, card RAM, protected firmware, host RAM use, display modes and supported drives. No Gemini/PDS register map. |
| [Apple LC specifications](https://support.apple.com/en-us/112199) | Original CPU, host RAM range, stock/expanded VRAM display depths, SuperDrive and SCSI. |
| [Apple IIe Card owner's guide](../../MacLC_MiSTer/tests/iie/local/references/Apple-IIe-Card-Owners-Guide.pdf), original AppleIIeCrd2.1.pdf | 198 pages. Text inspected selectively: printed pp. 35-47, 97, 119-123, 132-135. Startup, Option Panel, Continue/Restart/Quit IIe; ProDOS File System; addressing and file-sharing restrictions. Printed p. 46 visually confirms Control-Command-Esc. Filename does not establish the Startup software version. |
| [Apple Macintosh 12-inch RGB Display: Specs and Pin Assignments](../../MacLC_MiSTer/tests/iie/local/references/Apple-Macintosh-12-inch-RGB-Display-Specs-and-Pin-Assignments-TIL06175.pdf), original TIL06175.pdf | Both pages visually inspected. Apple article 6175, revised 12/12/91. Confirms 560x384 for LC with IIe Card, 512x384 Macintosh mode, 24.48 kHz horizontal, 60.15 Hz vertical, 30.24 MHz dot clock. No pixel depth specified. This locally supplied document replaces the missing display evidence, not the identity of [TIL10280](https://savagetaylor.com/TIL/TIL10280.pdf). |
| [Apple develop, Autumn 1991](https://vintageapple.org/develop/pdf/develop-08_9110_Autum_1991.pdf#page=96), printed p. 94 (PDF page 96) | Apple explicitly directs readers to the IIe Technical Reference plus IIe Technical Note #10; no separate card technical reference. |
| [IIe Technical Notes archive](https://mirrors.apple2.org.za/Apple%20II%20Documentation%20Project/Computers/Apple%20II/Apple%20IIe/Documentation/Apple%20IIe%20Technical%20Notes.pdf) | Fetch failed; Note #10 contents not verified. Prior March 1993 collection search is not evidence that the interface specification was recovered. Need actual note. |
| [Apple IIe Technical Reference Manual, 1985 supplied scan](../../MacLC_MiSTer/tests/iie/local/references/Apple-IIe-Technical-Reference-Manual-1985-Scan-1.pdf), original AIIETECHREF1.pdf | 104 scanned pages; cover, copyright/title pages and final blank page inspected visually. No text layer found in first four pages. Contents/completeness not yet audited; Scan-1 preserves the original filename distinction. Ordinary IIe reference, not verified Gemini/PDS documentation. Remote AIIEREF.pdf could not be fetched; equivalence is unverified. |
| [Preserved disk inventory](https://www.cvxmelody.net/AppleUsersGroupSydneyAppleIIDiskCollection.htm) | Listing has v2.2 Startup and Installer disks in Disk Copy 4.2 form. Payloads, hashes and code not inspected. Primary software remains needed. |
| [MAME LC PDS card list](https://raw.githubusercontent.com/mamedev/mame/master/src/devices/bus/nubus/cards.cpp) | Both LC lists lack an IIe Card entry. This is a limited observation about those lists, not proof that no model exists elsewhere. |
| [Apple-II_MiSTer](https://github.com/MiSTer-devel/Apple-II_MiSTer) | README offers 65C02, ordinary IIe video and drives. Standalone architecture is not a Gemini model. Licenses/suitability require per-file review; no code reused. |
| [Steve's setup article](https://www.savagetaylor.com/2019/12/04/setting-up-an-apple-iie-emulator-card-in-your-68k-macintosh/) | Secondary research index: release table lists 1.0, 2.0, 2.1, 2.2, 2.2.1 and 2.2.2d1, with Apple TIL links. Lists video-RAM effects, software changes, memory, joystick and display articles worth obtaining. Cable pinout includes untested assumptions; do not adopt it as verified wiring. |
| [Apple IIe Card: How To Partition the Hard Drive (7/96), TA31420](https://www.savagetaylor.com/TIL/TA31420.html) | Apple article archived by Steve. Remote fetch failed; supplied pasted text inspected and preserved in local/references/Apple-IIe-Card-How-To-Partition-the-Hard-Drive-TA31420-1996-07-Pasted.txt. Covers HD SC Setup's 10 MB ProDOS/remaining Macintosh preset and installation before ProDOS partition mounting. Does not specify Gemini/PDS or require multiple SCSI targets. Leading pasted heading says "full list", but the attachment contains one article, not an article catalog. Partition/initialize instructions are source material; no disk changes authorized or performed. |

## Required evidence

- Selected original Startup/Installer version, disk hashes, application resource
  forks, installed extensions and firmware payloads. Choose a matching Mac OS
  baseline; start testing without 32-bit addressing or file sharing.
- Note #10 and card/LC PDS schematics or verified board documentation.
- Startup 68k disassembly: card detection, register accesses, firmware upload,
  protected ranges, RAM tests, CPU start/stop/reset and cleanup.
- Original LC/card traces: cold launch, absent-card failure, initialization,
  both speeds, display transitions, Option Panel entry/Continue/Restart/Quit.
- Trace comparison or hardware measurements for memory banking, host-memory
  exchange, IRQ/polling, external drive controller and joystick/paddle timing.

Unknown: Gemini decode, card identity/detection mechanism, bank organization,
firmware loading/protection, CPU control, host/card synchronization, interrupt
mapping, display ownership and actual allocation/use of host expansion RAM.
Do not assume a declaration ROM, Ethernet slot address, DMA, or independent
video engine without evidence. Hardware availability and first software version
remain relevant. User has no original hardware and reports disk images for all
known archived software versions; local paths and first target version are not
yet supplied. Real-hardware traces need an external contributor or preserved
evidence. Existing software availability should not be mistaken for absent disks.

Priority document requests: Apple IIe Technical Note #10, "The Apple IIe Card for
the Macintosh LC"; "Apple IIe Card: Effect of Video RAM in Macintosh LC" (TA4713);
"Apple IIe Card: Software Version 2.0.x Features & Changes" (TA46597); and
"Apple IIe Card: Requires SW Ver. 2.2.1 with System 7.1" (TA28525).
