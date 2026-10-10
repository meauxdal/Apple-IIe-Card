# Original runtime service dispatch

2026-10-24. Original Startup 2.2.1 CODE 5 and CODE 6 now execute the first
monitor service through their Macintosh dispatch loop in MAME's LC 68020.
This is an injected driver subset, not complete Startup execution or hardware
evidence. Original CODE bytes are unchanged; [results.json](../../../../MacLC_MiSTer/tests/iie/fixtures/experiments/card-runtime-dispatch/results.json)
records input hashes, instruction offsets and host transactions.

## Recovered path

Offsets include the four-byte CODE resource header. Both drivers execute the
same path from `$281C`: status `$E0` selects the `$2C26` jump to `$135E`.
Captured address `$C07D`, masked by `$7F`, selects `$1576`, then `$1C9A`.
That routine reads the captured data at host `+$0C`, saves it at A5-`$88F`,
and dispatches values below 8 through `$1CB4 + ID*4`.

Service 1 selects `$1CB8`, which jumps to `$1D28`. The handler reads Macintosh
low memory `$0260` and masks it with 7. A zero result branches directly to
RTS at `$1D5E`. The dispatcher then clears `+$0C` at `$1CAE`, returns through
`$136A` and reenters `$281C`. No 6502 saved-register update occurs on this path.

For a nonzero low-memory value, static disassembly instead shows
GetResource(`'snd '`, A5-`$876`) and sound-related Toolbox calls. That branch
is not executed or qualified here. Thus an unconditional synthetic ACK is not
a recovered implementation of service 1 for every Macintosh configuration.

## Bounded execution

[execute.lua](../../../../MacLC_MiSTer/tests/iie/fixtures/experiments/card-runtime-dispatch/execute.lua) loads each original resource at Macintosh RAM
`$200000`, zeroes an explicit A5 world at `$300000`, sets its card pointer,
sets `$0260=0`, supplies SP=`$3F0000`, masks interrupts with SR=`$2700`,
and starts at resource `$281C`.
MAME executes the original instructions; no handler instructions or Toolbox
results are substituted. A modeled card tap supplies pending status `$E0`,
captured address `$C07D` and service data 1. After the original ACK it supplies
idle status zero. These responses are model inputs, not measured PDS behavior.

[run.py](../../../../MacLC_MiSTer/tests/iie/fixtures/experiments/card-runtime-dispatch/run.py) passes both driver runs and an ID0 selection control. Every
run checks the complete ordered instruction path through return to `$281C`,
the complete loaded resource hash, service latch and restored stack pointer.
The ID0 control follows its
separate no-op handler and never executes the ID1 handler. Before ACK, both
ID1 runs produce exactly:

| Access | Offset | Value |
| --- | --- | --- |
| byte read | `+$01` | `$E0` |
| byte read | `+$01` | `$E0` |
| word read | `+$04` | `$C07D` |
| byte read | `+$0C` | `$01` |
| byte write | `+$0C` | `$00` |

The MAME run is bounded to 51 emulated seconds and a 20-second process timeout;
the three runs completed in about 15 seconds wall time. Traces and raw guest
bytes remain ignored under `local/experiments/card-runtime-dispatch/`.

```powershell
& 'C:/Users/Elle/.cache/codex-runtimes/codex-primary-runtime/dependencies/python/python.exe' -B ../MacLC_MiSTer/tests/iie/fixtures/experiments/card-runtime-dispatch/run.py
```

This establishes original runtime dispatch and its zero-volume ACK behavior
within the injected state. It does not establish original Startup's populated
A5 world, sound execution, upload, physical mapping, timing or a live CPU/host
bridge. The next integration boundary is to connect this executed host subset
to the paced card candidate's real service capture, preserving the explicit
Macintosh low-memory condition and stopping at the next unsupported service.
No sys edits, Quartus build, commits or pushes were performed.
