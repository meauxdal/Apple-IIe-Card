# Five original display-switch services

2026-10-25. Original Startup 2.2.1 CODE 5/6 now service all five monitor reset
switches through live PDS: `$C00E,$C001,$C055,$C054,$C000`. The card reaches its
first service-1 report at `$C07D`, held without ACK or RTI. This extends the
[80STORE-on experiment](../card-store80-switch/REPORT.md); rendering remains open.

[prepare.py](../../../../MacLC_MiSTer/tests/iie/fixtures/experiments/card-display-switches/prepare.py) retains the pinned mask-readback sources, original
firmware preload and candidate `$E0` display-switch status. The host continues
its original polling loop after each handler; there is no additional host PC
redirect. Admission of the next poll waits for the matching card capture.
This barrier does not qualify physical host/card timing.

The original `$135E` dispatcher selects these handlers. The host mode column
is the low byte at A5-`$972`, after each handler returns:

| Switch | Handler | Host mode | A5-`$978` | Control `+$0D` |
| --- | --- | --- | --- | --- |
| `$C00E` | `$1630` | `$00` | unchanged zero | unchanged `$03` |
| `$C001` | `$15B2` | `$01` | `$00080001` | `$03` -> `$01` |
| `$C055` | `$1AC0` | `$03` | `$00080001` | `$01` -> `$01` |
| `$C054` | `$1A92` | `$01` | `$00080001` | `$01` -> `$01` |
| `$C000` | `$1584` | `$00` | `$00080001` | `$01` -> `$01` |

Each handler ACKs before updating mode. Changed modes select a longword from
the original table at `$0B5C`, then BFINS reads and writes the low two bits of
host control. Table entries for modes 0/1/2/3 are `$00080001,$00080001,$000A0001,
$00080001`: PAGE2 under 80STORE retains the page-1 selection. All five executed
paths adjust the return stack to resume polling without calling the renderer.
This establishes those original-software paths under the injected host state.

[run.py](../../../../MacLC_MiSTer/tests/iie/fixtures/experiments/card-display-switches/run.py) passes CODE 5 and 6 at fast pacing, 2 ns phase. Each run has
1,392 card CPU completions, 111 physical RAM writes, 1,457 backend operations
and seven captures including reset. One service opcode and NMI execute; five
receiver-register writes complete before the held service-ID write. No RTI
executes. Intermediate completed card latches check 80STORE and both PAGE2
transitions; final ALTCHAR, PAGE2 and 80STORE are clear, with control `$01`.

All 28 Macintosh transactions and the uncondensed original instruction path
are checked. Ten pre-poll snapshots and the final 23,625-byte A5 world match
independent expected images. The final host PC is `$20281C`, stack `$3F0000`.
Loaded and final CODE hashes match the originals. Exact-once, physical-commit,
contention, drain and the full 256 KiB completed-store transport comparison
remain active; that comparison is not an architectural RAM oracle.
[results.json](../../../../MacLC_MiSTer/tests/iie/fixtures/experiments/card-display-switches/results.json) records input and output hashes.

The negative control changes the two `$C055` poll responses from actual `$E0`
to `$08`. Original dispatch enters slot-device route `$0B10`, reads the held
address and stops without entering `$1AC0` or issuing its ACK. Verilator
card/binding `-Wall` passes with inherited exclusions. Trace loop compression
is disabled using MAME's documented
[noloop flag](https://docs.mamedev.org/debugger/execution.html#trace).

Next: execute and qualify original driver initialization at `$004A`. It derives
the render destination from A5-`$1094` and geometry, sets cache pointers, looks
up `EDEF` resource `$0A2E`, and builds row/pixel tables from stride A5-`$888`.
CODE 1 `$42D4-$42EE` obtains that stride from the selected PixMap and calls the
driver initializer. Recover that populated host state before rendering service 4.

Injected CODE/A5/stack, zero sound volume, firmware preload, candidate routing
and status remain limitations. Normal upload, rendering, hardware timing and
the hardware freeze remain unqualified. No MacLC, sys, CPU or Quartus changes.

```powershell
& 'C:/Users/Elle/.cache/codex-runtimes/codex-primary-runtime/dependencies/python/python.exe' -B ../MacLC_MiSTer/tests/iie/fixtures/experiments/card-display-switches/run.py
```
