# Service 4 with glyph bank 1 retained

2026-10-26. The [service-4 continuation](../card-reload-service4/REPORT.md)
now also passes with glyph bank 1 selected when ID4 arrives. Original callback
reloads use settings 0 -> 1 -> 1; the repeated reload preserves the bank-1
image. No display snapshot is reloaded between callback and service 4.

| Driver | Ordinary characters | Alternate characters | Corrupt-cache control |
| --- | --- | --- | --- |
| CODE 5 | [pass](../../../../MacLC_MiSTer/tests/iie/fixtures/experiments/card-reload-service4-bank/results-5-48.json) | [pass](../../../../MacLC_MiSTer/tests/iie/fixtures/experiments/card-reload-service4-bank/results-5-c8.json) | [rejected](../../../../MacLC_MiSTer/tests/iie/fixtures/experiments/card-reload-service4-bank/control-5-48.json) |
| CODE 6 | [pass](../../../../MacLC_MiSTer/tests/iie/fixtures/experiments/card-reload-service4-bank/results-6-48.json) | [pass](../../../../MacLC_MiSTer/tests/iie/fixtures/experiments/card-reload-service4-bank/results-6-c8.json) | [rejected](../../../../MacLC_MiSTer/tests/iie/fixtures/experiments/card-reload-service4-bank/control-6-48.json) |

The oracle requires the retained bank word `$8000`, checks bank-1 pixels and
proves they differ from a bank-0 render of the same source. Original ID4
updates 168 main-cache pairs, redraws 160 visible cells and leaves eight
dirty holes. Full framebuffer/guards, A5 world, driver/CODE 1 and converted
buffers pass before the second ACK. The first callback image differs from
the two identical bank-1 callback images; the ID4 image differs again.

Positive cases retain all 20 PDS checks, both card RTIs and drained native
memory accounting: 18,052 CPU completions, 1,388 writes and 19,325 backend
operations. Both controls validate the exact single-byte cache fault and its
predicted bank-1 pixels, then block the second ACK after 19 transactions.

The inherited injected display/settings state and resource/UI models remain.
Live settings editing, timed flashing, real QuickDraw, switch-derived modes
and full Startup remain open. No production RTL, MacLC, sys or Quartus changes.
Inputs and captures are hashed in the results; generated files are ignored.

```powershell
& 'C:/Users/Elle/.cache/codex-runtimes/codex-primary-runtime/dependencies/python/python.exe' -B ../MacLC_MiSTer/tests/iie/fixtures/experiments/card-reload-service4-bank/run.py --driver 5
```

Use `--driver 6`, `--alternate` or `--control` for the other bounded cases.
