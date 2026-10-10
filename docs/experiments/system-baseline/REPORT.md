# System baseline

2026-10-22. Original HDA inspected read-only; no software installed into it.

## Result

The supplied image really reports **System 7.1.2 / Finder 7.1.4**. With the
original LC ROM, supplied Egret firmware and 4 MiB RAM, a disposable copy reached
the Finder menu bar and Trash in MAME within 60 emulated seconds. This is a
limited cardless boot result, not a tested IIe Startup pairing or MacLC HDL result.

Apple lists stock 7.1.2 and 7.1.2P as unsupported on the original LC, unlike 7.1.
The observed boot therefore matters: do not reject this particular image merely
from the support matrix, or call it a verified stock LC installation. Its exact
distribution/modification provenance is unknown. **Original LC + this image +
unmodified Startup 2.2.1 remains unvalidated.** Startup is absent from the HDA
and was not launched. The user's chosen OS was preserved, not replaced with 7.1.

## Disk and installed software

Input: `local/hardfiles/Apple-II_100MB.hda`, 104906752 bytes (204896 sectors).
SHA256 before and after extraction, filesystem checking and guest execution:

`203650a0a9b840c4dfc290ef5600dcbac6d97b9a591d335ac1c99baa813008af`

Direct big-endian sector decoding confirms three APM entries. Rusty Backup's
`inspect` output only enumerates the filesystem partition, not all three entries.

| APM entry | Name / type | Start LBA | Sectors |
| --- | --- | ---: | ---: |
| 1 | Apple / Apple_partition_map | 1 | 63 |
| 2 | Macintosh / Apple_Driver43 | 64 | 32 |
| 3 | MacOS / Apple_HFS | 96 | 204800 |

DDR signature `ER`, 512-byte sectors; one driver at LBA 64, length 19 sectors,
OS type 1. HFS is exactly 100 MiB; no ProDOS partition. HFS volume name is
`Untitled`, boot-block signature `LK`, boot names `System` and `Finder`.
Primary MDB Finder-info word 0 at absolute byte 50268 is CNID 18; `bless show`
resolves it to `/System 7.1.2`. This folder contains the actual System and Finder.
HFS allocation blocks are 2048 bytes; 48610 are free (99553280 bytes).

| File in blessed folder | Data / resource bytes | `vers` 1 | Resource SHA256 |
| --- | ---: | --- | --- |
| System | 924 / 1121615 | 7.1.2 | `1545cc6c5d4ce6c8d3b3ccc11f6aebe856627e1b7a5b2b1b5e72b002336d6acc` |
| Finder | 0 / 453425 | 7.1.4 | `2d91bcf15305508ab1a0bf7a2b8e4bc881e0ed740bafbe3a3f89c3c9c534c2ff` |

Both `vers` 1 and 2 agree in each file. System `vers` 1 is at resource-fork byte
971522 (`07128000...`), Finder at 104392 (`07148000...`). Apple TIL15582,
PDF p. 2, independently lists this System/Finder combination for both 7.1.2 and
7.1.2P; the resource versions alone cannot distinguish those distributions.
ClosedCaption2's release metadata says `7.1.2p`; Apple Menu Options says 7.5 in
`vers` 2. These are component labels, not proof of the base installation's origin.

The complete catalog walk found 59 files and 10 directories including root.
No IIe Startup, ProDOS File System, IIe Prefs, PRODOS, BASIC.SYSTEM or System
Enabler is installed. Startup Items is empty. No A/ROSE or File Sharing Extension
is present. Actual addressing and sharing settings were not measured in the guest.

The Extensions folder contains these 14 files (versions below are resource
versions, not inferred from names):

| Extension | Version |
| --- | --- |
| 2020Patch | 1.0 |
| Bomb Shelter | 1.0 |
| Clipping Extension | 7.1.4 |
| Dragging Enabler | no `vers` resource |
| FixFindFile 1.1 | 1.1 (`vers` 128) |
| Forward Delete | 1.1.4 |
| Macintosh Drag and Drop | 1.1 |
| Option-Tab Program Switcher | v1.0 |
| OptionPageUp | 1.0.1 |
| Stack6000 | Stack6000 Init 0.9 |
| StickyClick | v1.2 StickyClick (`vers` 128) |
| System Update | 3.0 |
| Thread Manager 2.1 | 2.1 |
| Today's the Day | 1.0.1 |

This is a customized environment, not an extensions-free control. The inventory
preserves original Mac filenames as JSON escapes and records both fork hashes
for every file, including the three existing preference files.

Read-only `rb-cli fsck --checkonly` reports two InvalidClumpSize errors:
`drXTClpSiz` and `drCTClpSiz` are 204288, not multiples of 2048. Direct MDB
decoding confirms the values. The alternate MDB has a valid `BD` signature but
older counters and blessed CNID 0; it differs from the primary MDB. These findings
were not repaired and did not prevent the observed Finder screen. They do not
establish that the image is otherwise corrupt or that either caused a boot delay.

## Compatibility evidence

- [Apple KB8970](https://www.savagetaylor.com/TIL/KB008970.html), table header
  and LC row: LC supports 7.1, but neither 7.1.2 nor 7.1.2P. The LC needs no
  System Enabler. This is a support statement, not a claim that every customized
  7.1.2 image necessarily fails to execute.
- [Apple TIL15582](https://www.savagetaylor.com/TIL/TIL15582.pdf), PDF pp. 2-3:
  7.1.2 is the Power Macintosh 6100/7100/8100 release; 7.1.2P is for the
  Performa/LC/Quadra 630. Neither is a generic maintenance replacement for 7.1.
- [Apple TIL10807](https://savagetaylor.com/TIL/TIL10807.pdf), indexed article
  text rechecked: 2.2.1 is required for LC II/LC III/Performa 400 with 7.1/7.1P.
  It does not certify 7.1.2 or explicitly certify original LC + 2.2.1. Its note
  permits 2.2 on original LC. Thus original LC + 7.1 + 2.2.1 is a reasonable
  controlled experiment, not an already demonstrated pairing; that earlier
  recommendation must not silently change this task's OS. Direct PDF fetch failed.

The 2.2.1 archive was independently re-extracted with the existing tool. Its
401755-byte Startup resource fork and `vers` 1 match first-round measurements
(hash and version bytes in RUN.json). Its installer disk's 6.0.8 System remains
a separate asset; booting it would change the OS under test. No Startup resources
were patched. Original LC plus this HDA boots far enough to investigate Startup,
but stock software support and successful card discovery remain separate questions.

## Bounded execution

MAME 0.289 at `C:/Users/Elle/Downloads/mame0289b_x64/mame.exe`; machine `maclc`,
empty LC PDS slot, 4 MiB RAM, default Egret 341S0851. MAME XML confirms 4 MiB is
a supported LC configuration; 2 MiB is its default, so this result is not a 2 MiB
memory sufficiency test. It does not exercise the project's changed HDL host.

`C:/Workspace/Git/MacLC_MiSTer/releases/boot0.rom` is 524288 bytes. Its first
longword and recomputed 16-bit word sum both equal `350eacf0`; SHA1
`6bef5853ae736f3f06c2b4e79772f65910c3b7d4` matches MAME's original LC ROM.
SHA256 is `129391cc72f84c2b321709cad8281e30a45e50b3cf6e7afe7434c4d32c7b9d5b`.
The user supplied `local/Egret ADB/` after the initial missing-ROM audit. All
three 4352-byte files match MAME's expected SHA1s; all BIOS files were copied
into the task's ROM directory and the complete `maclc` ROM audit passed.

Only a disposable HDA copy was converted to an uncompressed CHD. Final CHS
6403/1/32 preserves exactly 204896 sectors. An earlier unused CHD with 3202/1/64
had trailing padding; it was never booted. No software installation or repair
was performed, including on the boot copy. Guest writes to the CHD were allowed.

Two cold process launches used the same disposable CHD/NVRAM, stopped at 20 and
60 emulated seconds. Both exited 0 in under six wall-clock seconds each.
20 seconds: patterned gray screen and pointer. 60 seconds: Finder menu bar and
Trash, no volume icon visible. No responsiveness or application launch was tested.
Host WMI/XInput access warnings were logged; host input was not validated.

Captures and logs remain under `local/experiments/system-baseline/`:
`capture/baseline20.png`, `capture/baseline60.png`, `mame20.log`, `mame60.log`.
RUN.json records capture/tool/Egret hashes and execution limits. Inventory rerun
and final independent SHA256 check confirm the supplied HDA remained unchanged.

## Reproduce and next capture

From repository root, after the task-local ROM files have been staged as above:

```powershell
$baseline = 'local/experiments/system-baseline'
$mameDir = 'C:/Users/Elle/Downloads/mame0289b_x64'
# Use a fresh destination name for each baseline; preserve prior captures.
Copy-Item -LiteralPath local/hardfiles/Apple-II_100MB.hda -Destination "$baseline/next-copy.hda"
& "$mameDir/chdman.exe" createhd -i "$baseline/next-copy.hda" -o "$baseline/next-copy.chd" -c none -chs 6403,1,32 -ss 512
& "$mameDir/mame.exe" maclc -rompath "$baseline/roms" -verifyroms
& "$mameDir/mame.exe" maclc -rompath "$baseline/roms" -hard "$baseline/next-copy.chd" -ramsize 4M -video none -sound none -nothrottle -seconds_to_run 60 -skip_gameinfo -cfg_directory "$baseline/next-cfg" -nvram_directory "$baseline/next-nvram" -snapshot_directory "$baseline/capture" -snapname next60 -noreadconfig -nowriteconfig
Get-FileHash local/hardfiles/Apple-II_100MB.hda
```

Static rerun: invoke `inspect_disk.py --rb <rb-cli.exe> --image <HDA> --work
<ignored extraction directory> --output <inventory.json>` with the bundled Python.
The helper reuses `../MacLC_MiSTer/tests/iie/fixtures/research/software-bringup/inspect_resources.py`'s resource
map reader. Its full string-list decoder is unsuitable for this System file and
raises IndexError; this helper reads only version payloads and selected metadata.

No boot asset is now missing. The next bounded experiment is an interactive
cardless launch from a disposable copy of the already extracted 2.2.1 floppy,
mounted as `.dc42`, while booting this HDA copy. Do not boot the floppy's System
6.0.8 or install into the supplied HDA. First verify the guest's 24-bit addressing,
sharing state and UI responsiveness. Record any changed extensions/preferences
only on a separately named experimental copy. Capture the original absent-card
dialog and preceding discovery accesses; no such trace is claimed here. For an
Apple-supported original-LC control, a verified 7.1 installation is the exact
additional OS input, subject to the user's choice; it is not required to preserve
or continue investigating the selected 7.1.2 image.

Apple-IIe-Card HEAD: `0cc0600ae13700b68d2935da888cc4a74e38b267`.
MacLC HEAD observed read-only during this task:
`07770d622facce6215dc98daa197511286817825` (different from first-round reports).
Only this task's tracked output directory and ignored local directory were written.
Existing checkout changes were preserved; no builds, source imports or commits.
