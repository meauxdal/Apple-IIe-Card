# Card-memory allocation audit and loader guard proposal

2026-10-23. The user confirms a 128 MiB MiSTer SDRAM module. The current MacLC
controller exposes only 23 word-address bits: 8M 16-bit words, or 16 MiB.
Larger physical capacity does not enlarge this controller's aperture. Input
word bit 23 is ignored; the row is forced to 12 bits, bank uses bits 21:20 and
column uses bit 22 plus bits 7:0. This audit pins MacLC `07770d6` and hashes all
inspected producers. MacLC and `sys` remain unchanged.

## Allocation finding

The candidate card store is word `$540000-$55FFFF`, byte `$A80000-$ABFFFF`,
256 KiB. All bounded retained producers avoid it:

| Producer | Physical word range |
| --- | --- |
| Host motherboard/SIMM RAM and mirrors, all supported configurations | `$000000-$4FFFFF` |
| CPU/overlay ROM and HPS ROM download, any incoming ioctl address | `$500000-$53FFFF` |
| CPU VRAM backing | `$580000-$5BFFFF` |
| Floppy window and committer, full 22-bit byte offsets | `$600000-$7FFFFF` |
| Floppy block readback and checksum scan | `$600000-$7FFFFF` |

There is one unbounded producer: `floppy_loader` accepts arbitrary nonzero
64-bit mounted file sizes before loading. It narrows sector count and uses a
24-bit file-word counter without a region limit. Geometry rejection happens
after loading and therefore cannot protect memory. A raw file of `$E80200`
bytes reaches file-word `$740000` (file byte offset `$E80000`), emits logical
SDRAM word `$D40000`, and aliases to physical `$540000`. The loader would
already have overwritten host memory after wrapping past `$7FFFFF`.

Therefore the gap is **not an unconditional reservation under the current
source**. It can become an experimental reservation under the pinned map after
an enforced loader region limit closes this producer. Normal supported floppy
sizes, including DC42 header/padding, stay clear; a filename or intended image
size is insufficient enforcement. No physical card bank/protection layout is
inferred by choosing a contiguous backing region.

`PRODUCERS.csv` records source ranges and hashes; `results.json` records exact
formula witnesses, checked intervals and the oversized-loader counterexample.
The sole instantiated SDRAM controller receives host CPU, floppy-window,
download and native inputs. The native client is floppy writeback; Ethernet
is absent. DDR pins are inactive. Initialization emits NOP/precharge/refresh/
mode commands without a RAM clear; the removed VRAM seeder is not a producer.
BRAM framebuffer scanout and block-device SCSI buffers do not address this
external SDRAM. The retained floppy offset widths conservatively cover the
full `$600000-$7FFFFF` span even though the documented map assigns 2 MiB per
drive. External-floppy removal does not reduce those existing signal widths.

## Isolated loader proposal

`loader-bounds.patch` changes only `rtl/floppy_sd.v` in an ignored scratch copy.
It is not applied to MacLC. The new `REGION_WORDS` parameter defaults to
`$100000` words (2 MiB), matching each nominal floppy slot in the pinned map.
The real internal loader's base remains `$600000`, so its proposed allocation
is `$600000-$6FFFFF`. This limit derives from that map, not the 128 MiB module.

The proposal rejects oversized or invalid-region mounts before any SDRAM write:

- 64-bit preflight checks reject invalid/empty regions, bases outside the
  controller aperture, base-plus-region overflow and files larger than payload
  capacity plus the 84-byte DC42 header. Large file-size high bits cannot be
  discarded by the existing narrower sector counter.
- After reading the first sector and recognizing the header, raw payloads must
  fit the region; DC42 files must contain a nonempty payload and file-minus-84
  must fit. Raw sizes just above capacity cannot disguise themselves within
  the possible header allowance. This check precedes all SDRAM writes.
- The base is frozen at mount. Only trailing bytes supplied beyond the file's
  EOF by its final block are skipped; valid payload is not truncated. Skipping
  padding is necessary for a full-capacity DC42 payload because its header
  shifts the final block beyond the region. Odd final bytes retain the existing
  whole-word write behavior while remaining within the region.
- Rejection uses the existing completion/media-status path: `done=1`, `size=0`,
  `is_dc42=0`, `raw_img=0`, format zero and loading/request low. MacLC drops old
  geometry on mount and these values leave it empty. No new error register or
  user-interface behavior is invented.

The patch keeps subsequent floppy committer/writeback logic unchanged. Its
parameter/base checks concern loader bounds; they do not supply card arbitration,
CDC, permissions or historical memory mapping.

## Executed verification

```powershell
C:/Users/Elle/.cache/codex-runtimes/codex-primary-runtime/dependencies/python/python.exe -B ../MacLC_MiSTer/tests/iie/fixtures/experiments/card-memory-allocation/run.py
```

The one-second runner pins baseline hashes, performs interval/alias checks,
generates the proposal, checks/applies it only in ignored scratch and executes
Icarus 12.0 against the actual proposed loader body:

- 20 complete mounts with a 1 KiB test region: raw/DC42 exact boundaries, odd
  sizes, header-only/short files, oversize rejection, last controller address,
  out-of-aperture bases, changing live base and 64-bit truncation cases.
- 15 real 2 MiB-region cases. First-block acceptance probes cover raw 400K,
  800K, 720K and 1.44MB, each DC42 form, an 800K DC42 with tags, and exact raw/
  DC42 capacity. Oversized raw/DC42 and the `$E80200` alias file reject without
  SDRAM writes. These large-image probes stop after the first accepted word;
  they are not complete image-stream regressions. Whole-region arithmetic and
  complete small-region cases establish the corresponding address boundaries.
- Zero-sized and greater-than-controller-aperture region parameters reject.
- A negative control disabling only the after-header check fails at word 512,
  address `$600200`, for the 1025-byte raw file in the 1 KiB region. It proves
  the tests detect an actual region escape rather than only checking metadata.
- Verilator 5.032 timing-aware lint passes without warnings. All live MacLC
  source hashes remain unchanged. Each subprocess has a 30-second timeout;
  simulation watchdogs independently bound the tests.

`loader-results.json` and `loader-patch-results.json` hash tested inputs and
record output. Simulator files, proposal source and logs remain ignored under
`local/experiments/card-memory-allocation`. No copied third-party source is
tracked. Hardware address/readback verification on the confirmed module, a
full supported-image loader regression and integration review remain necessary
before treating this as an installed reservation. Applying this guard would
change a pinned host source and require regenerating the dormant hookup patch;
that source change has not been made.
