# Startup discovery trace

2026-10-22. Unmodified installed Startup 2.2.2d1 calls SNextTypeSRsrc and gets
`smNoMoresRsrcs` (-344, D0.W=$FEA8). Its discovery routine returns zero, saves a
zero card base and selects absent-card message 5. This closes the missing runtime
observation in [startup-runtime](../startup-runtime/REPORT.md), for a cardless LC.
It does not establish card-present identity, declaration ROM or Gemini behavior.

## Measured path

Clean disposable guest, MAME 0.289 maclc, 4 MiB RAM, empty PDS, original LC ROM
and staged Egret firmware. The source HDA remains SHA256
`5e6b04f58dcf631748baf655d0f5d398d6ecb6729f42226f00dfd378c15f2e60`.
Installed Startup resource fork remains SHA256
`5674f658f77e333a91c309f477e2cfbc703c781cc5f914545974fe44d2ecce8c`.
Repository HEAD is `0cc0600ae13700b68d2935da888cc4a74e38b267`, with existing
research changes preserved. [RESULTS.json](../../../../MacLC_MiSTer/tests/iie/fixtures/experiments/startup-discovery/RESULTS.json) records input, ROM,
tool, script and evidence hashes. All supplied Egret variants are hashed;
that inventory alone does not identify which BIOS MAME selected.

The same Startup Items copy and single Return at frame 3600 dismiss the
previously observed old Network Extension modal. The search occurs at screen
frame 3677. An 85-emulated-second run exits 0 in 10.35 wall seconds. The frame
4800 capture was visually checked: original absent-card dialog, CurApName
`IIe Startup`. No guest instruction or discovery result was patched.

| Observation | Value |
| --- | --- |
| Live Slot Manager handler, from low-memory $5B8 | $00A06E16 |
| Startup CODE 2 base | $0038CD68 |
| CODE 2 identity | All 2576 bytes in RAM equal the extracted original resource |
| Host identity fields at A5-$13BE / A5-$1024 | mach=$0013, processor=3 (LC/68020) |
| Search call / return offset | CODE 2 $998 / $99A |
| Parameter-block address | $003944E2 |
| D0 on return | $0000FEA8; interpret low word as signed OSErr |
| Discovery caller resumes | CODE 2 $780, D0=0 |
| Absent dialog call | CODE 2 $790, D1=5, saved base=0 |
| Conf dispatcher call, CODE 2 $7DC | No hit |

Parameter-block input is category=$000A, cType=$0015, DrSW=1, DrHW=0,
TBMask=1, slot/ID/extDev=0. Apple documents mask bit 0 as ignoring DrHW and
selector $15 as SNextTypeSRsrc, which searches enabled sResources. Its documented
failure is -344, requested sResource not found ([Inside Macintosh: Devices,
printed pp. 2-38/39, PDF pp. 160/161](https://www.vintageapple.org/inside_r/pdf/Devices_1994.pdf#page=160)).

The ROM visits these three candidate type records, in this order, at its
comparison instruction $00A065CA. No record matches the requested type:

| SRT record | Raw four-byte key | Category / cType / DrSW / DrHW |
| --- | --- | --- |
| $436C | $000E0000 | $0001 / $0000 / $0000 / $0000 |
| $4354 | $00A60001 | $0003 / $0001 / $0001 / $001A |
| $433C | $00F00000 | $000A / $0004 / $0000 / $0018 |

On failure, spsPointer becomes $433C, spParamData becomes 4, and ID becomes $F0;
slot and extDev remain zero. These are failure-path outputs, not a found card.
In particular, a nonzero returned pointer does not establish discovery success.
The complete pre/post parameter blocks are in RESULTS.json.

The instruction trace follows the ROM's $FEA8 return, Startup's nonzero-error
branch at $99C, zero result at $9B6 and absent dialog branch at $786. Thus this
run fails before the alternate-base logic or Conf execution. Four read/write
watchpoints cover 256 bytes each at $FEE00000, $50FC0000, $00E00000 and $00FC0000
from frame 3000 through capture; none fires. These are monitored MAME program
space windows, not a measurement of physical PDS cycles or a complete bus trace.
Earlier boot enumeration and other address aliases are outside that observation.

## Reproduce and limits

From the repository root:

```powershell
& ../MacLC_MiSTer/tests/iie/fixtures/experiments/startup-discovery/run.ps1 -RunName another-capture
& 'C:/Users/Elle/.cache/codex-runtimes/codex-primary-runtime/dependencies/python/python.exe' -B ../MacLC_MiSTer/tests/iie/fixtures/experiments/startup-discovery/analyze.py --run another-capture --output local/experiments/startup-discovery/another-capture/results.json
```

The runner refuses reuse, starts from the supplied HDA, preserves both forks,
uses separate CHD/configuration/NVRAM and checks the original hash afterward.
The analyzer verifies original live CODE 2 bytes, pre/post PB, executed failure
branches, table records, absent-dialog selection and armed-window observations.
Raw RAM, guest instruction trace and screenshot remain ignored under
`local/experiments/startup-discovery/verified/`.

Instrumentation uses MAME's [debugger API](https://docs.mamedev.org/luascript/ref-debugger.html).
Set both debugger focus and visible_cpu to maincpu: focus alone leaves console
expressions in another CPU's context. Breakpoint output must be read from
consolelog; it is not automatically copied to standard output. Earlier probe
runs established those instrumentation details and are excluded from the result.
The ROM comparison address and Startup offsets are specific to these inputs.

Next bounded investigation: trace the LC ROM's boot-time construction of its
slot resource table and determine how the card-specific entry would be supplied
or enabled. The [ROM follow-up](../slot-identity/REPORT.md) now identifies its
build/delete/probe path. A card-present trace or verified card decode evidence remains needed
to validate that behavior. Forging a matching sResource would bypass this gate,
not prove original-card recognition. Diagnostic CPU execution and real SDRAM
integration remain separate gates; neither was attempted here.
