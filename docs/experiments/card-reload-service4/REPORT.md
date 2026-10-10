# Service 4 after callback reload

2026-10-26. Original CODE 1 and NetPrint callback reloads now compose with
original CODE 5/6 service 4 in one live PDS/native-memory session. PAGE1
80-column pixels change before the second ACK; both card RTIs pass.

| Driver | Ordinary characters | Alternate characters | Corrupt-cache control |
| --- | --- | --- | --- |
| CODE 5 | [pass](../../../../MacLC_MiSTer/tests/iie/fixtures/experiments/card-reload-service4/results-5-48.json) | [pass](../../../../MacLC_MiSTer/tests/iie/fixtures/experiments/card-reload-service4/results-5-c8.json) | [rejected](../../../../MacLC_MiSTer/tests/iie/fixtures/experiments/card-reload-service4/control-5-48.json) |
| CODE 6 | [pass](../../../../MacLC_MiSTer/tests/iie/fixtures/experiments/card-reload-service4/results-6-48.json) | [pass](../../../../MacLC_MiSTer/tests/iie/fixtures/experiments/card-reload-service4/results-6-c8.json) | [rejected](../../../../MacLC_MiSTer/tests/iie/fixtures/experiments/card-reload-service4/control-6-48.json) |

The [callback harness](../card-reload-callback/REPORT.md) supplies the original
installer and alert-driven bank 0 -> 1 -> 0 sequence. This candidate selects
PAGE1 modes `$48/$C8` and initializes main/aux cache pairs there. It retains
the framebuffer, A5 world, code and callback resources through service 1 and
the monitor's next real ID4 report; no snapshot is reloaded between services.

Original service 4 transforms its 168 source bytes with bit 7, updates main
cache addresses `$0650-$06F7` and invokes the renderer. The oracle independently
replaces those characters in its source page, checks the full framebuffer
and guards, and requires pixels to differ from the final callback image.
All 160 visible main cells clear their dirty flags; eight holes remain dirty.
Auxiliary cache data and pixels retain their previous source. Complete A5,
driver code, CODE 1 and converted-buffer comparisons pass before ACK.

Each positive case forwards 20 checked PDS transactions: six callback control
operations, five service-1 operations and nine service-4 operations. The
preloaded `$28` mask is read four times by original service 4. Card execution
returns through `$FBDF` and `$FB65`, restoring saved registers after each
service. Native-memory checks retain contention, exact-once accounting,
physical memory comparison and endpoint draining: 18,052 CPU completions,
1,388 writes and 19,325 backend operations.

The controls flip only main-cache data for logical `$0650` before rendering.
Exact dirty/data captures, the complete world with that single changed byte,
and the predicted corrupted framebuffer all match. The positive pixel oracle
then rejects the second ACK after 19 forwarded transactions; service 1 has
already completed. Neither control claims a second RTI or a drained finish.

Resource, allocation, settings and UI models remain inherited. Display mode,
cache fixtures, glyph snapshot and mask are injected; this is a host-resource
cache update, not a native RAM refresh. Event admission, live settings editing,
timed flashing, real QuickDraw output, switch-derived mode changes and full
Startup remain open. Production RTL, MacLC, sys and the hardware baseline are
unchanged. No Quartus build was run.

Sources and captures are hashed in each result. Generated files remain under
ignored `local/experiments/card-reload-service4/`. Run one bounded case:

```powershell
& 'C:/Users/Elle/.cache/codex-runtimes/codex-primary-runtime/dependencies/python/python.exe' -B ../MacLC_MiSTer/tests/iie/fixtures/experiments/card-reload-service4/run.py --driver 5
```

Use `--driver 6`, `--alternate` or `--control` for the other cases.
