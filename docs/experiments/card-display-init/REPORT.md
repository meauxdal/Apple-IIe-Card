# Original display initializer

2026-10-25. Original CODE 1 `$42D4-$42EE` now extracts PixMap rowBytes and calls
the original CODE 5/6 initializer through its driver entry. Both return to
CODE 1 `$42F2` with independently checked destination, cache pointers and
generated tables. This qualifies a bounded initializer with injected host
geometry and a modeled absent-resource response, not normal Macintosh setup.

[execute.lua](../../../../MacLC_MiSTer/tests/iie/fixtures/experiments/card-display-init/execute.lua) loads unchanged original resources into MAME's
Macintosh LC. The injected PixMap pointer chain supplies flagged rowBytes
`$C140` or `$C050`. The original AND `$3FFF` produces strides 320/80. Geometry
is 640x480, destination `$100000`, and depth is 4/1 for CODE 5/6 respectively.
Original width/height centering produces destinations `$103C14` and `$100F04`.
The driver sets cache pointers to A5-`$2812` and A5-`$3812`.

At original trap `$A81F`, a debugger boundary records and checks the actual
stack arguments: type `EDEF`, ID `$0A2E`, and saved current resource file `$5678`.
The selected file is `$1234`. The harness models a NIL result, removes the six
argument bytes and resumes at the following original instruction. The original
code restores `$5678`, tests NIL and skips the optional resource-handle path.
The supplied, hash-checked Startup resource fork contains no `EDEF` resources;
this does not establish the contents of a real runtime resource context.
No Resource Manager or memory-manager trap implementation is claimed.

[run.py](../../../../MacLC_MiSTer/tests/iie/fixtures/experiments/card-display-init/run.py) passes both drivers. It compares the complete 23,625-byte A5
world against an independent expected image, including all 24 row offsets
`row * 16 * stride` and all 128 seven-bit-to-two-bit-pixel expansion entries.
All 1,024 HGR offset entries are checked against Apple II address order, including
64 zero holes. The 4,096-byte table at CODE 5 `$669C` or CODE 6 `$5378` is the
only permitted driver-resource mutation. Loaded originals and unchanged final
CODE 1 are checked byte-for-byte.

Instruction traces check the original PixMap helper, driver jump-table entry,
one resource boundary, 960 offset writes, 64 hole writes, 24 row writes and
128 pixel-table writes. D3-D7, A6 and SP are restored at return. The negative
control changes only a disposable CODE 1 mask from `$3FFF` to `$FFFF`; the
independent world oracle rejects the resulting flagged stride `$C140`.
[results.json](../../../../MacLC_MiSTer/tests/iie/fixtures/experiments/card-display-init/results.json) records source and output hashes. Guest assets
and emulator outputs remain in ignored local storage.

Next: compose this initialized state with the live service-4 cache experiment,
execute the original mode-selection/cache setup, and qualify renderer output
before allowing service-4 ACK. The caller's earlier PixMap construction,
real resource context, populated display mode, normal upload and physical
display integration remain open. No RTL, MacLC, sys, CPU or Quartus changes.

```powershell
& 'C:/Users/Elle/.cache/codex-runtimes/codex-primary-runtime/dependencies/python/python.exe' -B ../MacLC_MiSTer/tests/iie/fixtures/experiments/card-display-init/run.py
```
