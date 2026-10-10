# Startup 2.2.1 firmware and memory

2026-10-22. Static binary experiment at Apple-IIe-Card revision
`0cc0600ae13700b68d2935da888cc4a74e38b267`. No guest execution, hardware
measurement, HDL changes, or Quartus build. Existing changes preserved.

The original resources now yield a reproducible upload inventory, diagnostic,
and reset entry. A5 initialization establishes the key rather than assuming it
from Startup 1.0. The principal unresolved result is a twelve-byte resource
shortfall in the disk firmware. Physical memory wiring, protection boundaries,
and successful execution remain unverified.

## Inputs and reproduction

Input is `local/software/Apple-IIe-Card-221-image.sit`, 1108423 bytes, SHA256
`ecb99f5450de3b39f363ee23072730e497e1ed0b51c367f60462d9cd01437c92`.
Rusty Backup extracts `Apple IIe Card 2.2.1.image`, 1474644 bytes, SHA256
`5b180cb6d959b44106ecdc1fa9c5ec6e06ddf5f96edfaefa6ad3658355a69537`.
The HFS `/IIe Startup` has **zero data-fork bytes** and 401755 resource-fork
bytes; resource-fork SHA256 is
`04eaa7546e7fa426f9c07dea5f193de75fb172d83d29dd362d1954b3385266c9`.
`vers` 1 identifies 2.2.1. This is the installer application's original resource
fork, not an application recovered from the separate SSW 7.1.2 hardfile.

Run from the repository root:

```powershell
& ../MacLC_MiSTer/tests/iie/fixtures/experiments/firmware-memory/reproduce.ps1
```

[reproduce.ps1](../../../../MacLC_MiSTer/tests/iie/fixtures/experiments/firmware-memory/reproduce.ps1) reuses the first-round
`../MacLC_MiSTer/tests/iie/fixtures/research/software-bringup/inspect_resources.py` without editing it.
[inspect_firmware.py](../../../../MacLC_MiSTer/tests/iie/fixtures/experiments/firmware-memory/inspect_firmware.py) reconstructs initialized A5 data,
decodes descriptors, exports available payloads, and records hashes.
[metadata.json](../../../../MacLC_MiSTer/tests/iie/fixtures/experiments/firmware-memory/metadata.json) contains fork offsets, names, lengths, raw and
decoded hashes, payload hashes, descriptor fields, A5 copy/relocation offsets,
and input/tool hashes. Its `payload_sha256` hashes only available bytes, including
the short resource discussed below. `length_delta` is available minus declared.
All extracted forks, firmware, and disassembly remain under ignored
`local/experiments/firmware-memory/`. No firmware image is a tracked deliverable.

All CODE locators below include the four-byte resource segment header. Conf
1000 begins at offset zero. These are resource offsets, not loaded Macintosh
PCs. 65C02 locators are logical CPU addresses under the stated mapping. Linear
disassembly includes data; entry-point decoding and call targets were checked
where relied upon.

## A5 initialization and transform

CODE 0 declares `$5960` bytes below A5, `$2E8` above, jump-table size `$2C8`,
and jump-table offset `$20`. Its last jump-table entry selects CODE 7.
CODE 1 `$598E` calls A5+`$2E2` before entering application main through the
runtime startup path at `$57A2`.

CODE 7 `$004-$048` initializes the region starting at A5-`$595E`:

- Header at `$1AE`: size `$595E`, format version 1, reserved word 0,
  packed-data displacement `$14`, relocation displacement `$23C`.
- `$16A` zeroes that region; `$05E-$102` expands sparse copy records from
  `$1C2` through `$3E9`. The first record copies eight bytes from `$1C4`
  to A5-`$595E`: Pascal length 7 followed by `DoubleX`.
- `$10E-$156` relocates three longwords at A5-`$11C`, -`$118`, -`$10C`.
  None touches the key. The helper records these offsets and leaves exported
  world pointers unrelocated because the runtime A5 address is unknown.

CODE 1 `$588-$58E` supplies the key address to `$6A4-$6E6`. That routine gets
the resource-handle size, XORs **every resource byte**, including its descriptor,
with successive key characters, and wraps after character 7. Each resource
starts again with `D`. Decoding all ten Monx resources independently produces
consistent descriptors. The key is therefore verified for 2.2.1, not borrowed
from the first-round 1.0 result.

## Monx upload inventory

Decoded descriptors are six bytes: a little-endian logical-address word,
host destination word, and byte count. The logical-address interpretation of
the first word agrees with payload references and resource names; the uploader
does not use that word. Host destinations below are values written to `base+$1C`
with `base+$0D` bit 3 set. They are **not physical byte offsets**.

| ID / name | Logical address | Host destination | Declared bytes | Host end |
| --- | --- | --- | ---: | --- |
| 2606 A2EMonitorROM | `$C000` | `$0000` | 16384 | `$3FFF` |
| 2607 D1 NMI-IRQ Rcvr | `$D000` | `$5000` | 102 | `$5065` |
| 2608 D2 NMI-IRQ Rcvr | `$D000` | `$9000` | 102 | `$9065` |
| 2609 D1 INTCX | `$C3FA` | `$43FA` | 423 | `$45A0` |
| 2610 D2 INTCX | `$C3FA` | `$83FA` | 423 | `$85A0` |
| 2611 D1 Vectors | `$FFFA` | `$7FFA` | 6 | `$7FFF` |
| 2612 D2 Vectors | `$FFFA` | `$BFFA` | 6 | `$BFFF` |
| 5632 disk firmware | `$C800` | `$F000` | 2048 | `$F7FF` |
| 5120 PFI Bank 0 | `$D400` | `$5400` | 9472 | `$78FF` |
| 5121 PFI Bank 1 | `$D400` | `$9400` | 9472 | `$B8FF` |

Resource-map enumeration order is the table order. CODE 1 `$550-$5C6` uses
indexed resource enumeration, transforms each handle, calls `$450C`, releases
it, then disposes a temporary 256-byte allocation. `$4532-$454A` tracks a
destination's 32-byte region: bitmap byte = descriptor[3], bit = descriptor[2]
shifted right five. All ten starts are distinct in this bitmap. This is upload
deduplication bookkeeping, **not a hardware write-protection bitmap**.

`$4550-$4576` preserves the control byte while setting bit 3, reads `+$08`,
writes the byte-swapped destination word to `+$1C`, then performs exactly count
byte stores to `+$10`. `$457A-$45B8` reads `+$08` six times, resets `+$1C`, and
compares the same count of byte reads at `+$10`. A mismatch returns `$0A2E`.
There is no descriptor-length check in this routine. Do not collapse the six
reads or replace the byte stream with an assumed physical-memory memcpy.

**Disk resource anomaly:** Monx 5632 is 2042 bytes including its descriptor;
only 2036 payload bytes exist against a count of 2048. Thus this static call
path would read twelve bytes past the resource payload during upload and
readback. Their runtime contents depend on handle allocation and cannot be
recovered from the resource fork alone. Do not pad them, use following resource
bytes, or report a complete 2048-byte firmware hash. The available payload hash
is `cf700294f3d2ebf43d92e41da911d51cbe1315eb9286b7059b703ed45ca1e138`.
The declared ten-resource total is 38438 bytes; only 38426 are resource-backed.
Whether an earlier runtime operation enlarges/replaces that handle needs a
trace; no such operation appears between transform and this upload call.

Monitor payload SHA256 is
`c92e4db8d40298b759d756a23e51e8d99086cb625e4fbe8074c8c9b2a6bad554`.
This differs from the first-round 1.0 monitor hash. All other individual hashes
are in metadata; no firmware bytes need to be copied into documentation.

Additional configuration-dependent uploads occur after Monx loading. CODE 1
`$22A-$468` loads CNmc configuration, then may upload 256 CNxx bytes to
`$C000 + slot*$100` and 2048 C8xx bytes to `$C000 + slot*$800`, through `$4466`.
CNxx source selection can add `(slot-1)*$100` for multi-slot resources. These
are host destinations with bit 3 set, distinct from their CPU-visible slot
addresses. Flags and active preferences choose the resources; no single final
card-memory image is justified without those inputs. Several C8xx resources are
shorter than the fixed 2048-byte transfer; selected runtime handle contents also
need capturing rather than padding from resource lengths. `$4AC-$4B6` first fills
host `$4000-$FFFF` with alternating `$00,$EA` bytes using `$44D2/$44E6`.

## Diagnostic, vectors, and final entry

Conf 1000 `$4A2-$4E2` uploads the following unencoded descriptors. `+$08` is
read before each destination setup; streaming counts use DBRA(count-1).

| Resource | Descriptor logical address | Host destination | Bytes | Context / port |
| --- | --- | --- | ---: | --- |
| Conf 1001 | `$2000` | `$2000` | 575 | bit 3 clear, first `+$10`, then `+$11` |
| Conf 1002 | `$D000` | `$5000` | 6 | bit 3 set, `+$10` |
| Conf 1003 | `$FFFA` | `$7FFA` | 6 | bit 3 set, `+$10` |
| Conf 1004 | `$FFFA` | `$3FFA` | 6 | bit 3 set, `+$10` |

This is 1168 streamed bytes, not 599: Conf 1001 is sent twice. Its SHA256
(excluding descriptor) is recorded in metadata. Conf 1002 is an NMI handler
at logical `$D000` that reports 2 through `$C07D` then executes RTI.
Both diagnostic vector resources contain little-endian NMI/reset/IRQ targets
`$D000,$2000,$2003`.

Host sequence Conf 1000 `$046-$076`: byte `$FC` to `+$21`, byte `$80` to
`+$20`, poll `+$01` with the `$5E4` bounded helper; read captured word `+$04`
until it equals `$FFFC`, clearing `+$0C` between attempts. Then byte `$88` to
`+$20`, clear `+$0C`, and byte 3 to `+$0D`. The outer address-search loop
itself has no retry bound if polling succeeds but the address never matches.
These are observed writes consistent with reset-vector synchronization;
precise reset/run bit polarity remains unmeasured.

Diagnostic CPU entry `$2000` jumps to `$200B`. It reports via `$C07D`, tests
display-store traps and `$C0E8/$C0E9`, keyboard accesses, VBL, interrupt response,
banking and IWM registers. `$202F` contains `$02,$00`; an ordinary w65c02
disassembler labels it NOP, but this firmware uses opcode `$02` in its host
service path. Do not delete it or claim execution from linear disassembly.
IRQ entry `$2003` increments `$200A`, reports through `$C07D`, and RTIs.
The main sequence waits for that increment, ends by reporting X, then loops
at `$2055`. Banking, vector and IWM subtests return X=`$80,$82,$81` on failure;
X=0 follows success. Host-side checks return separate diagnostic numbers.

Normal Monx 2611/2612 replace the vectors with `$D000,$FA62,$D003` in two
contexts. The monitor's own last six bytes instead encode `$03FB,$FA62,$C3FA`.
Both reset-vector sources select **`$FA62`**, whose first instruction is CLD
and whose following calls initialize monitor state. This establishes the
intended final reset entry, not a measured first executed opcode. The two
102-byte NMI/IRQ receivers at logical `$D000` differ by bank-sensitive state
handling; they save registers and report/service through `$C078-$C07D`.

## Memory layout and protection: evidence limits

Observed host access contexts are `+$0D` bit 3 clear/set and two adjacent byte
ports `+$10/+$11`. Conf `$528-$5E2` writes `$FFFF` and zero using 65536 word
stores per pattern/context, then verifies each byte port with 65536 byte reads.
The arithmetic is consistent with two 64 KiB lanes per context and two contexts
covering 256 KiB, but constant-pattern tests cannot establish nonaliasing, lane
increment rules, or physical bank size. This remains a candidate layout.

With bit 3 set, descriptors establish a shared monitor region at host
`$0000-$3FFF`, D1 firmware/vector storage in `$4000-$7FFF`, D2 in
`$8000-$BFFF`, and configurable slot storage above `$C000`. D1/D2 are resource
names; do not identify them with CPU main/aux or a specific DRAM address bit
without a mapping trace. In particular, CPU `$FFFC` appears as host `$3FFC`,
`$7FFC`, or `$BFFC` depending on firmware context. Host addresses are not a
linear CPU aperture.

The uploaded diagnostic directly exercises main/aux differences at zero page
and `$B000` (`$2198-$21DC`), then distinct language-card `$D000` banks and
`$E000` main/aux storage using `$C008/$C009`, `$C002-$C005`, `$C083/$C08B`
(`$21DE-$223E`). These are software expectations of independent storage,
not a recovered complete physical decoder.

Protection has one especially useful executable test: `$20F6` selects `$C082`,
reads `$E000`, complements and writes it, then loops forever on a mismatch.
After reporting through `$C07D`, it attempts to restore the original value,
then loops forever if that write reads back equal. Thus the first phase expects
a successful write and the second expects an ineffective write. Conf 1000
`$33A-$362` sets then clears host `+$0D` bit 4 around successive acknowledgments
and waits; this is a concrete protection-control candidate to correlate in a
trace. It does not prove the full protected range or distinguish discarded
writes from writes reaching hidden underlying RAM in the protected phase.
`$2143` also compares `$FFFA` across a `$C028` access and changes `$C02B` bit 3.
The exact protected physical ranges and master-specific write inhibits are
**not recovered**. Neither host bit 3 nor the duplicate bitmap proves them.

Apple's [IIe Technical Note #10](https://mirrors.apple2.org.za/ground.icaen.uiowa.edu/Mirrors/umich/technotes/tn/aiie/TN.AIIE.010),
Memory Access and Timing, independently documents that trapped accesses suspend
the CPU until host service. Its scope is Startup 1.0; the 2.2.1 diagnostic's
explicit handshakes are the evidence used here for this version.

## Reset and cleanup boundaries

- Conf 1000 always exits through `$100`, writing word `$0802` to `+$20` on
  both success and diagnostic-error paths. Upload helper `$4DC` clears
  `+$0D` bit 3 before returning. Diagnostic cleanup does not erase its uploads.
- CODE 1 `$15D6-$15E2` invokes `$4666` when the fresh-start flag is set.
  The selected CODE 5/6 driver table is based at resource `$004`; its +`$0C`
  entry jumps to `$450`. Both drivers use the same reset sequence there:
  word `$0802` to `+$20`, clear/ack `+$0C`, 1001 reads of `+$20`, software
  state reset, bit 3 clear, a bounded screen-memory fill, byte `$80` to
  `+$20`, wait for captured `$FFFC`, then byte `$88` and clear `+$0C`.
  This connects the final vectors to the intended normal CPU reset.
- Driver `$51A` is a separate path: word `$0800`, acknowledge, 1001 control
  reads, reset software state/slot handlers, then byte `$88`. It lacks the
  `$FFFC` search. Driver `$552-$57C` selects paths according to state bits.
  Preserve these distinctions before assigning UI Restart/Continue semantics.
- CODE 1 `$301A` is application teardown. At `$30B0` it calls `$467E`, which
  clears word `+$20`, then writes word `$A0A0` 65536 times with bit 3 set and
  again with it clear, resetting `+$1C` for each pass. This is a destructive
  memory cleanup intent across both contexts, not an Option Panel pause.
  `$30B4` restores a saved Macintosh trap hook through `$45DC`; subsequent
  code releases host resources. Actual lane coverage still depends on hardware.

## Bounded result and next capture

The reproduction helper completed successfully; regenerated descriptor lengths,
hashes, A5 packed-stream boundary and reset-entry disassembly were checked.
Git ignore confirms decoded firmware stays local. No dynamic result is claimed:
this checkout has no established runnable card model or original-card trace.

Next capture should snapshot the decoded Monx 5632 handle, its allocation size
and twelve following bytes immediately before CODE 1 `$4572`, then log each
upload's context, pointer, byte lane, value and completion. Capture CPU reset
fetches `$FFFC/$FFFD`, the transition to `$FA62`, and the diagnostic's main/aux
and language-card checks. Use bank-distinct patterns to resolve aliases, and
inspect both ROM readback and underlying RAM after write attempts. Until then,
use the descriptor metadata as a replay specification, not a physical RAM image
or a completed original-Startup compatibility test.
