# LC ROM card discovery

2026-10-22. The original LC ROM supplies the IIe Card's slot resource. Boot
creates slot 0, ID $EF, deletes it, then conditionally restores it after a
hardware probe. In unmodified cardless MAME the probe fails and the entry stays
deleted. This explains [Startup's later -344 search result](../startup-discovery/REPORT.md)
and locates the stock LC identity producer in the host ROM. It does not prove
card-present operation or a Gemini implementation.

## Identity and lifecycle

LC ROM `local/experiments/system-baseline/roms/maclc/350eacf0.rom`, 524288 bytes,
SHA256 `129391cc72f84c2b321709cad8281e30a45e50b3cf6e7afe7434c4d32c7b9d5b`.
Addresses below use the observed ROM mapping at $00A00000.

| ROM location | Meaning |
| --- | --- |
| $A7EC8A | Directory ID $EF points to $A7F22E |
| $A7F22E | Card resource: type entry points to $A7F24E, name to $A7F28A |
| $A7F24E | Category=$000A, cType=$0015, DrSW=1, DrHW=1 |
| $A7F28A | `CPU_AppleII_AppleIIe_FeatureCard` |
| $A7ECA2 | Board resource ID 1's PrimaryInit entry points to $A7EDEC |
| $A7EDEC | Execution block searches for `DAF!`, then jumps past the marker |
| $A4B970 / $A4B974 | Marker / PrimaryInit routine entry |

Measured in MAME 0.289 maclc, 4 MiB RAM, empty PDS, fresh configuration/NVRAM
and a CHD derived directly from the supplied HDA. No Startup Items copy or key
input is needed for this ROM-stage observation. A 20-emulated-second run takes
about three wall seconds and exits 0. Original HDA SHA256 before/after is
`5e6b04f58dcf631748baf655d0f5d398d6ecb6729f42226f00dfd378c15f2e60`.
No guest results, memory or instructions were patched by the instrumentation.

- Frames 309-311: $A060A0 builds 30 records from the ROM's slot-0 directory.
  At frame 311, record $4614 has key $00EF0000, the exact type tuple above,
  source $A7F22E and flags=0 (enabled).
- Frame 315: execution enters $A4B974. At frame 316, $A4B9E0-$A4B9E8 deletes
  slot-0 ID $EF using Slot Manager selector $31. The deletion is observed at
  $A06726; table compaction has moved the card record to $4354.
- $A4BC88-$A4BCA2 searches enabled resources for category $000A/type $0015,
  ignoring both driver fields. It returns $FEA8. $A4BCA4-$A4BCCE then looks for
  a category-1 board resource in slot $E; that also returns $FEA8. A found board
  skips this fallback probe.
- $A4BCD0 calls the hardware helper at $A4BEB0. Its failed result branches
  from $A4BCD4 to $A4BD10. The conditional slot-0 ID $EF reinsertion using
  selector $0A at $A4BCEE is not executed.
- At frame 1000 the table has three valid records, matching the later Startup
  capture's resource types. The IIe entry is absent.

Apple identifies selector $31 as SDeleteSRTRec and $0A as InsertSRTRec;
spParamData=0 enables a restored entry ([Inside Macintosh: Devices, printed
pp. 2-52 through 2-55](https://www.vintageapple.org/inside_r/pdf/Devices_1994.pdf#page=174)).
The successful reinsertion branch's PB clears slot, spsPointer, spRefNum and
spParamData, and sets ID=$EF. This branch is statically recovered, not executed
in the cardless run. No on-card declaration ROM is required by this recovered
stock LC fallback path; other Macintosh models remain outside this result.

## Hardware probe contract

The ROM helper temporarily enters 32-bit mode, masks interrupts, saves the bus
error vector at $8 and installs $A4BF0E. It uses base $FE000000 directly. It
restores the vector, SR and prior address mode before returning final CMP.W
condition codes. [Apple's memory utilities](https://dev.os9.ca/techpubs/mac/Memory/Memory-181.html)
describe temporary address-mode switching for slot drivers.

With I0 the initial index, the ordinary successful instruction path is:

| Order | Instruction-level operation | Expected observation |
| --- | --- | --- |
| 1 | Read word B+$1C into D1 | I0 |
| 2 | Read word B+$10 into D0 | Data ignored |
| 3 | Increment D1.W; compare word B+$1C | I0+1 modulo 65536 |
| 4 | If equal, read three more words B+$10 | Data ignored |
| 5 | Read word B+$1C into D2 | I0+4 modulo 65536 |
| 6 | Restore host state; add 3 to D1.W; CMP.W D1,D2 | Z=1 accepts |

There are no card writes in this helper and no initial index reset. A candidate
register model therefore needs observational word index readback and one index
increment per stream word read to satisfy the ordinary path. These are software
expectations; lane assignment, memory mapping and actual hardware side effects
remain unmeasured.

In the captured cardless run, MMU32Bit changes 0 -> 1 -> 0. Vector $8 changes
$A026F0 -> $A4BF0E -> $A026F0. The effective base in A3 is $FE000000. MAME
program-space watchpoints observe exactly three 16-bit reads:

| Address after MAME masking | Returned word |
| --- | --- |
| $8000001C | 0 |
| $80000010 | 0 |
| $8000001C | 0 |

The first index comparison fails, so the remaining three stream reads are
skipped. Final D1.W=4, D2.W=0, Z=0. The temporary bus-error handler is never
entered. Zero reads are an emulator observation, not a real absent-card bus
response measurement. MAME's [LC map](https://raw.githubusercontent.com/mamedev/mame/mame0289/src/mame/apple/maclc.cpp)
uses mask $80FFFFFF, explaining $FE00001C -> $8000001C. This does not establish
the relationship to Startup's separate 24-bit-mode $FEE00000 base or hardware
PDS cycle splitting. The bus-error recovery branch is statically visible but
was not exercised.

The early mismatch does not directly force failure: D2 was initialized to zero,
and the helper still adds 3 and compares. [probe_model.py](../../../../MacLC_MiSTer/tests/iie/fixtures/experiments/slot-identity/probe_model.py) models
this arithmetic for all 65536 initial indices at fixed word steps 0, 1 and 2.
Step 1 passes every initial value, including wraparound. Steps 0 and 2 each
falsely accept only I0=$FFFC: the early mismatch leaves D2=0 while D1 wraps to
zero. This is a synthetic counterexample, not a measured card fault. Preserve
the ROM behavior and include that case when evaluating a model; a probe pass
alone cannot prove a working incrementer.

## Reproduce and next seam

```powershell
& ../MacLC_MiSTer/tests/iie/fixtures/experiments/slot-identity/run.ps1 -RunName next-boot
& 'C:/Users/Elle/.cache/codex-runtimes/codex-primary-runtime/dependencies/python/python.exe' -B ../MacLC_MiSTer/tests/iie/fixtures/experiments/slot-identity/analyze.py --run next-boot --output local/experiments/slot-identity/next-boot/results.json
```

[RESULTS.json](../../../../MacLC_MiSTer/tests/iie/fixtures/experiments/slot-identity/RESULTS.json) records input/tool/script/evidence hashes and parsed
events. The analyzer passes checks for ROM pointers/type/name, build/delete
lifecycle, exact observed reads, failed branch, restored vector/mode and final
table. Raw disassembly, RAM and traces remain ignored under
`local/experiments/slot-identity/`; the final run is `verified-final`.
Earlier `probe1`, `probe2` and `verified` runs are exploratory evidence.

Next: extend an isolated host-register candidate with word reads at +$10 and
index readback at +$1C; exercise the recovered boot probe and existing Startup
streams together. Original ROM and Startup execution against that model must
then distinguish behavioral discovery success from a forged resource entry.
The physical decode, 24-bit alias, data lanes, timing and full Gemini behavior
still need independent evidence. No MacLC/sys edits, CPU imports, synthesis,
Quartus builds or production integration were performed.
