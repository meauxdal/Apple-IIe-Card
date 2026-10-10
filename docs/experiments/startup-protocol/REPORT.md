# Startup discovery and control

2026-10-22. Static analysis of unmodified IIe Startup 2.2.1 at repository HEAD
`0cc0600ae13700b68d2935da888cc4a74e38b267`. No guest execution, card emulation,
build, disk modification, shared-file edit or MacLC checkout access was performed.

The original program now supplies a bounded host transaction specification for
discovery, Conf setup, RAM testing, diagnostic upload and cooperative checks.
[transactions.md](transactions.md) records addresses, widths, order, expected
responses and failure branches. [evidence.json](../../../../MacLC_MiSTer/tests/iie/fixtures/experiments/startup-protocol/evidence.json) contains resource
identities, descriptor fields, resolved jump targets and every B-relative Conf
instruction site. These constrain an implementation; they do not establish
Gemini's electrical decode, side effects or timing.

## Discovery and bases

CODE 2 $970 searches once with Slot Manager selector $15, SNextTypeSRsrc.
Its 56-byte parameter block is zeroed, then set to category $000A, cType $0015,
DrSW=1, DrHW=0, spTBMask=1, starting slot/ID/extDev=0. Mask bit 0 excludes DrHW
from comparison; the search considers enabled sResources. The field layout and
selector are verified against Apple's [Inside Macintosh: Devices, Slot Manager,
pp. 2-23 and 2-38/39](https://vintageapple.org/inside_r/pdf/Devices_1994.pdf).
The routine uses the returned slot byte, not the returned structure pointer.
There is no direct B-relative hardware probe in this discovery routine. This
does not locate the sResource's producer or prove an on-card declaration ROM.

For a nonzero slot s, the literal instructions at $9D0-$9DC compute
`ROR32((((s | 0xF0) << 4) | s), 12)` (word shift, byte OR). For valid slot
nibbles this is `0xF0000000 | (s << 24) | (s << 20)`: slot E gives $FEE00000,
slot A gives $FAA00000. Successful search with slot zero produces $FEE00000
only when Gestalt `mach` is $13 (Mac LC). Search error always returns zero,
including on LC. CODE 2 $796 saves the result at A5-$1236; zero selects absent
card message 5 before later base overrides. The message call resolves to CODE 1
$355A via CODE 0's A5+$AA jump entry.

CODE 2 $7AC-$7F0 then selects $50FC0000 in either of these cases:

- `mach == $13` and `SysEnvirons.processor != 3`.
- `mach != $13`, Gestalt `sltc` succeeds, and its returned bitmap is zero.

Otherwise the discovered base remains. CODE 2 $546-$54A populates the
SysEnvRec at A5-$107E; its processor word is A5-$1078. Apple's
[Gestalt Manager, pp. 1-28/29 and 1-64](https://leopard-adc.pepas.com/documentation/mac/pdf/Operating_System_Utilities/Gestalt_Manager.pdf)
identifies processor 3 as 68020, machine 19 as LC and `sltc` as the NuBus
connector bitmap. Thus a normally identified stock LC/68020 retains its
discovery base; $50FC0000 is conditional, not its unconditional initial base.
The Gestalt wrapper is CODE 1 $6272, resolved from A5+$1DA; the discovery
caller does not check the `mach` query result before using the response word.

The $50FC0000 path also calls CODE 1 $4184 (A5+$D2): save/install low-memory
handlers and clear a bit through the pointer at $CEC while interrupts are
masked. It is host setup, not a card register write. Its hardware purpose
remains unresolved. Conf itself contains no explicit SR interrupt masking.

These are actual *software address expressions*, not proof that all candidate
regions alias in hardware. Low-24-bit projections of $FEE00000 and $50FC0000
are $E00000 and $FC0000 respectively; neither projection establishes the
host MMU/FC3/PDS physical address. The first-round LC II documentation's
$FE000000 physical mapping must not be substituted for the application's
$FEE00000 constant. A trace must retain full logical addresses and the host's
decoded physical addresses separately.

## Conf sequence and limits

CODE 2 $7F2 calls its $004 dispatcher. GetResource('Conf',1000), HLock and an
indirect call pass the saved base. Missing Conf 1000 skips the test entirely;
a nonzero returned word selects message 42 with the diagnostic number through
CODE 1 $35B8. Finding a dialog or a successful return alone is not a gate pass.

Conf 1000 first writes zero to +$0D, word $0802 to +$20, reads a word at +$04,
then writes zero to +$0C. It tests RAM with +$0D bit 3 set, then clear. Each
selection writes 65536 words of $FFFF, reads 65536 bytes at each of +$10 and
+$11, then repeats for zero. Every stream begins with a read of +$08 and word
index reset at +$1C. A mismatch returns 1. The patterns establish neither
address uniqueness nor independence between selections: mirrors or a broken
incrementer could evade constant-pattern checks. Host instruction counts are
not physical RAM capacity measurements.

The diagnostic upload writes Conf 1001 to *both* byte ports, +$10 then +$11,
with bit 3 clear and index $2000. It then sets bit 3 and uploads Conf 1002,
1003 and 1004 via +$10 to indices $5000, $7FFA and $3FFA, clearing bit 3
on exit. Descriptor destination/count words are little endian; the host
byte-swaps them before using them. No readback is done by these Conf upload
helpers. Logical 65C02 addresses and physical bank assignments are left to
the firmware task; host indices do not settle them.

Writes $FC to +$21 and $80 to +$20 precede a wait/word-read loop looking for
$FFFC at +$04. Each unsuccessful comparison writes zero to +$0C and retries.
The wait helper samples +$01 as a byte, accepts any nonzero value and returns
that sample in D2.B. Its first read is not tested. Its loop permits 1001
tested reads, plus that first read, before returning 2. Repeated nonzero status
with the wrong address can keep the outer loop running indefinitely.

The remaining host checks use $88/$98 at +$20, bit changes at +$0D/+$20,
zero writes at +$0C and expected status/data sequences; the exact sequence is
in the transaction table. Correlating Conf 1001's $C07D accesses with these
checks supports a handshake interpretation. It does not prove that +$0C is
a direct $C07D alias, that +$04 is always a trapped address, or that +$01
contains IRQ/reset/halt bits. Those are unresolved side effects, not register
definitions. No timing, DTACK, bus-error, lane or interrupt behavior was measured.

Three error-path details materially limit what an eventual run can prove:

- Conf $042 sends any upload-helper failure to $0FE, which clears D0 and
  returns success after cleanup, skipping the CPU checks.
- Helpers $148, $2B8, $2DC and $3E6 do not directly test WAIT's D0; most
  instead compare its D2 status byte. Some intermediate waits in $148 have
  no result check before the next access.
- Conf $0FA reads the final +$0C byte into D0, then $0FE immediately overwrites
  D0 with zero. The diagnostic's final byte does not determine the returned
  problem number. Do not patch this behavior or treat it as a validated result.

All Conf exits write word $0802 at +$20. They do not uniformly restore every
modified control bit. Preserve error cleanup exactly when comparing a model.

## Evidence and reproduction

Inputs were freshly extracted from the supplied archive using rb-cli; all
generated guest bytes/full disassemblies remain ignored under
`local/experiments/startup-protocol/`. The resource fork matches the first-round
inventory exactly. The stale first-round claim that Note #10 was unavailable
is superseded by card-architecture's recovered note; the note supplies no PDS
register map. Selected v1.0 windows in that report corroborate the $FEE00000
constant and access offsets, but do not resolve the 2.2.1 conditional paths.
No additional 1.0 extraction or version-equivalence assumption was needed.

| Input | SHA256 |
| --- | --- |
| `local/software/Apple-IIe-Card-221-image.sit` | `ecb99f5450de3b39f363ee23072730e497e1ed0b51c367f60462d9cd01437c92` |
| Extracted `v221/Apple IIe Card 2.2.1.image` (1474644 bytes) | `5b180cb6d959b44106ecdc1fa9c5ec6e06ddf5f96edfaefa6ad3658355a69537` |
| Extracted `app221/IIe Startup.rsrc` (401755 bytes) | `04eaa7546e7fa426f9c07dea5f193de75fb172d83d29dd362d1954b3385266c9` |
| `local/experiments/startup-protocol/rb/rb-cli.exe` | `a009fa4d5c9b6388c0dc56174d27fdda67df47ea2f4a501537add470bc65113a` |
| `C:/Users/Elle/Downloads/mame0289b_x64/unidasm.exe` | `5d27d3c7bc349d63d3511d86d9eb30ce348eb4f0e61f2bd2609f87aa5a5a98e0` |

From the repository root, with supplied rb-cli unpacked in the location above:

```powershell
$sp = 'local/experiments/startup-protocol'
$rb = "$sp/rb/rb-cli.exe"
$py = 'C:/Users/Elle/.cache/codex-runtimes/codex-primary-runtime/dependencies/python/python.exe'
$ud = 'C:/Users/Elle/Downloads/mame0289b_x64/unidasm.exe'
& $rb archive extract local/software/Apple-IIe-Card-221-image.sit "$sp/v221" --format raw
& $rb get-binhex "$sp/v221/Apple IIe Card 2.2.1.image" '/IIe Startup' "$sp/Startup221.hqx"
& $rb archive extract "$sp/Startup221.hqx" "$sp/app221" --format raw
& $py ../MacLC_MiSTer/tests/iie/fixtures/experiments/startup-protocol/analyze.py "$sp/app221/IIe Startup.rsrc" $ud --scratch "$sp/evidence-code" --output "$sp/evidence.json"
& $ud "$sp/evidence-code/CODE_2.bin" -arch m68020
& $ud "$sp/evidence-code/Conf_1000.bin" -arch m68020
```

The helper reuses `../MacLC_MiSTer/tests/iie/fixtures/research/software-bringup/inspect_resources.py`, refuses
an unexpected fork hash, invokes the supplied m68020 disassembler and resolves
CODE 0 jump entries with the four-byte CODE header accounted for. Linear
disassembly includes data/header bytes; the findings follow explicit routine
entries/call targets, not those incidental decodes. Output identity and access
sites were reproduced; this is static validation, not execution validation.

## Next bounded observation

On the separate baseline task's verified disposable guest, record `mach`,
SysEnvirons.processor, Slot Manager PB before/after $A06E, result D0 and the
saved base immediately before CODE 2 $7F2. Do not forge search success. For
card-present work, capture every instruction in the table, both the initial
and tested status reads, full logical/physical addresses and each split bus
cycle. Correlate +$04=$FFFC with actual 65C02 activity before assigning meaning.
Capture Conf resource presence and final byte independently of its return word.

Static work is complete for this bounded host path. Remaining prerequisites for
hardware conclusions are an observed host/card trace or verified Gemini decode
documentation and a card model/hardware implementing actual CPU behavior. Normal
firmware transformation/entry, Option Panel control and runtime service dispatch
remain outside this task; no detection or diagnostic success is claimed here.
