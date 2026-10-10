# Live service-4 cache update

2026-10-25. Original Startup 2.2.1 CODE 5/6 now dispatch the card's real service
4 and update the Macintosh display cache. Both stop at renderer entry `$0A7E`;
no service-4 ACK or RTI occurs. [results.json](../../../../MacLC_MiSTer/tests/iie/fixtures/experiments/card-service4-cache/results.json) records the checked
source, bus, instruction, memory and resource hashes.

[prepare.py](../../../../MacLC_MiSTer/tests/iie/fixtures/experiments/card-service4-cache/prepare.py) extends the pinned mask-readback candidate. The WDC CPU
continues through original `$02,$04` at `$FB63`; the D1 receiver reports ID4 at
`$C07D`. After service 1, the Macintosh continues through its original polling
loop without another PC injection or synthetic idle status. Every read is
returned from actual PDS data at DTACK. Host admission for the next poll waits
until the second capture; this does not qualify real host/card timing.

The original handler transforms its 168 source bytes at `$1E14-$1EBB`, reads
the stored `+$21` mask four times, and writes 168 dirty/data pairs to
A5-`$4372` through A5-`$4223`. Its call to `$0A7E` triggers a debugger stop and
memory snapshots. The saved Macintosh PC is `$200A7E`, SP=`$3EFFF0`. The trace
records the boundary instruction before breakpoint processing; it does not
execute. The post-render flag write at `$1EE0` and dispatch ACK do not occur.

[run.py](../../../../MacLC_MiSTer/tests/iie/fixtures/experiments/card-service4-cache/run.py) passes both drivers at fast pacing, 2 ns phase. CODE 5 uses
mask `$20`, CODE 6 `$23`, established by their original setup prefix. Each run
has 18,018 CPU completions, 1,387 physical RAM writes, 19,296 backend operations
and eight captures. Two NMI services and only the first RTI execute. The card
remains held at `$C07D`, status `$E0`, data 4.

All 23,625 bytes of the explicit A5 world are compared against an independent
expected image: the card pointer, service-ID latch, 336 cache bytes and zeros
elsewhere. A seeded A5-`$97C=$5A5A` must clear before renderer entry. The complete
loaded CODE resource is checked before execution, then compared byte-for-byte
afterward with only the expected source-field OR `$80` allowed. The independent
960 main/960 auxiliary text-cell checks and 256 KiB completed-store transport
comparison remain active; the latter is not an architectural RAM oracle.

[check_controls.py](../../../../MacLC_MiSTer/tests/iie/fixtures/experiments/card-service4-cache/check_controls.py) clears the mask before service 4. The
original code then skips cache/rendering, executes `$1EE0` and attempts the
second ACK at `$1CAE`. The host tap's guard prevents that ACK from reaching
RTL. Missing renderer entry, four actual zero-mask reads and the original
instruction path reject this control. Card/binding Verilator `-Wall` passes
with inherited exclusions. All emulator outputs remain in ignored run storage.

The Macintosh still uses injected CODE/A5/stack state, SR=`$2700`, zero sound
volume and a debugger redirect after the mask-setup prefix. This executes
neither normal reset setup nor its original ordering. Firmware preload,
candidate ROM/slot routing, harness-serviced earlier display switches and the
PDS transactor's aliases/function codes remain model boundaries. Mask trap
effects, normal upload, physical timing and the hardware freeze remain open.
No CPU source, sys or Quartus changes were made.

Next: recover the original renderer initialization and host display-switch
service. The zeroed A5 mode/pointer state is not sufficient evidence to let
`$0A7E` run or acknowledge service 4.

```powershell
& 'C:/Users/Elle/.cache/codex-runtimes/codex-primary-runtime/dependencies/python/python.exe' -B ../MacLC_MiSTer/tests/iie/fixtures/experiments/card-service4-cache/run.py
& 'C:/Users/Elle/.cache/codex-runtimes/codex-primary-runtime/dependencies/python/python.exe' -B ../MacLC_MiSTer/tests/iie/fixtures/experiments/card-service4-cache/check_controls.py
```
