# Host display-service mask readback

2026-10-24. This separate candidate adds byte readback of the host-written
`+$21` mask. Original CODE 5/6 execute their mask setup against live PDS RTL,
then service 1 and firmware continuation to `$FB63` pass. Service 4 and rendering
are not executed. [results.json](../../../../MacLC_MiSTer/tests/iie/fixtures/experiments/card-display-mask/results.json) records sources and traces.

Original driver `$02C4-$02D0` reads `+$21`, retains bits 0-1, sets bit 5 and
writes the byte back. `$0846-$0868` likewise preserves the low bits while
installing software-selected display enables; `$087A/$0888` explicitly enable
both pages during redraw. Thus the software expects a readable, writable mask,
not direct synthesis from completed IIe soft switches. Physical readback and
bit side effects remain unmeasured.

[prepare.py](../../../../MacLC_MiSTer/tests/iie/fixtures/experiments/card-display-mask/prepare.py) copies the pinned runtime bridge and host-register
module into ignored local storage. The candidate retains completed byte writes
to `+$21` and returns that byte on reads. Reset clears the latch; ACK writes
leave it unchanged. No mask bits are wired to trap eligibility, and existing
word-command semantics are unchanged. This qualifies readback only.

[run.py](../../../../MacLC_MiSTer/tests/iie/fixtures/experiments/card-display-mask/run.py) passes original CODE 5 with seed `$FC` -> `$20` and CODE 6
with seed `$FF` -> `$23`. The seeds are explicit bench inputs, supplied while
service 1 is already captured. The injected Macintosh executes only the original
mask setup prefix, then a debugger redirect resumes the original driver loop.
This does not execute full reset setup or reproduce its normal ordering. MAME's
trace records the redirection site as `$02D4`; no host `+$08` read from that
instruction occurs. The subsequent original service-1 path is checked through
return to `$281C`. A separate PDS read after ACK confirms mask persistence.

Both runs retain 17,920 CPU completions, 1,378 RAM writes, 19,194 backend
operations and seven captures through `$FB63`. The independent text-cell and
full-memory transport checks remain active. Injected A5/stack, SR=`$2700`,
zero sound volume, post-ACK idle status, preload, physical mapping and earlier
switch-service assumptions remain those of the runtime bridge.

[check_controls.py](../../../../MacLC_MiSTer/tests/iie/fixtures/experiments/card-display-mask/check_controls.py) replays recorded requests without a
Macintosh execution. Forced-zero readback fails the initial read check; clearing
the mask on ACK fails its final PDS read. Card/binding Verilator `-Wall` passes
with inherited exclusions. No sys edits, Quartus build or hardware test occurred.

Next: use the stored mask with original service 4, verify its 168 cache pairs,
and stop before `$0A7E` until the renderer's host state is established.

```powershell
& 'C:/Users/Elle/.cache/codex-runtimes/codex-primary-runtime/dependencies/python/python.exe' -B ../MacLC_MiSTer/tests/iie/fixtures/experiments/card-display-mask/run.py
& 'C:/Users/Elle/.cache/codex-runtimes/codex-primary-runtime/dependencies/python/python.exe' -B ../MacLC_MiSTer/tests/iie/fixtures/experiments/card-display-mask/check_controls.py
```
