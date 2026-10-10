# Live paired double-hires refresh

2026-10-26. This extends the frozen [PAGE1 mixed bridge](../card-hires-page1-mixed/REPORT.md)
with paired PDS/native-memory hires refresh and the separately checked
[double-hires renderers](../card-double-hires/REPORT.md). All eight combined
live cases and the shifted-auxiliary control pass. No production RTL, MacLC,
sys, CPU or Quartus changes.

| Driver/mode | Original host with modeled PDS | RTL with precomputed transactions | Combined live |
| --- | --- | --- | --- |
| CODE 5 full PAGE1 `$28` | [pass](../../../../MacLC_MiSTer/tests/iie/fixtures/experiments/card-double-hires-live/host-check-5-28.json) | Compile pass | [pass](../../../../MacLC_MiSTer/tests/iie/fixtures/experiments/card-double-hires-live/results-5-28.json) |
| CODE 6 full PAGE1 `$28` | [pass](../../../../MacLC_MiSTer/tests/iie/fixtures/experiments/card-double-hires-live/host-check-6-28.json) | Compile pass | [pass](../../../../MacLC_MiSTer/tests/iie/fixtures/experiments/card-double-hires-live/results-6-28.json) |
| CODE 5 full PAGE2 `$2A` | [pass](../../../../MacLC_MiSTer/tests/iie/fixtures/experiments/card-double-hires-live/host-check-5-2a.json) | Compile pass | [pass](../../../../MacLC_MiSTer/tests/iie/fixtures/experiments/card-double-hires-live/results-5-2a.json) |
| CODE 6 full PAGE2 `$2A` | [pass](../../../../MacLC_MiSTer/tests/iie/fixtures/experiments/card-double-hires-live/host-check-6-2a.json) | Compile pass | [pass](../../../../MacLC_MiSTer/tests/iie/fixtures/experiments/card-double-hires-live/results-6-2a.json) |
| CODE 5 mixed PAGE1 `$2C` | [pass](../../../../MacLC_MiSTer/tests/iie/fixtures/experiments/card-double-hires-live/host-check-5-2c.json) | [pass](../../../../MacLC_MiSTer/tests/iie/fixtures/experiments/card-double-hires-live/rtl-check-5-2c.json) | [pass](../../../../MacLC_MiSTer/tests/iie/fixtures/experiments/card-double-hires-live/results-5-2c.json) |
| CODE 6 mixed PAGE1 `$2C` | [pass](../../../../MacLC_MiSTer/tests/iie/fixtures/experiments/card-double-hires-live/host-check-6-2c.json) | Compile pass | [pass](../../../../MacLC_MiSTer/tests/iie/fixtures/experiments/card-double-hires-live/results-6-2c.json) |
| CODE 5 mixed PAGE2 `$2E` | [pass](../../../../MacLC_MiSTer/tests/iie/fixtures/experiments/card-double-hires-live/host-check-5-2e.json) | Compile pass | [pass](../../../../MacLC_MiSTer/tests/iie/fixtures/experiments/card-double-hires-live/results-5-2e.json) |
| CODE 6 mixed PAGE2 `$2E` | [pass](../../../../MacLC_MiSTer/tests/iie/fixtures/experiments/card-double-hires-live/host-check-6-2e.json) | [pass](../../../../MacLC_MiSTer/tests/iie/fixtures/experiments/card-double-hires-live/rtl-check-6-2e.json) | [pass](../../../../MacLC_MiSTer/tests/iie/fixtures/experiments/card-double-hires-live/results-6-2e.json) |

[prepare.py](../../../../MacLC_MiSTer/tests/iie/fixtures/experiments/card-double-hires-live/prepare.py) adds separate auxiliary hires fixtures and guarded
host storage to the original held monitor bridge. Original mode setup enables
paired refresh. Each of 8,192 PDS word reads returns main in the high byte and
auxiliary in the low byte, refreshing 16,384 raw bytes on the selected page.
Mixed cases also read 1,024 main/aux text words. The unselected host page stays
zero. Original guest instruction bytes are unchanged.

[run.py](../../../../MacLC_MiSTer/tests/iie/fixtures/experiments/card-double-hires-live/run.py) requires complete framebuffer/guard, main/aux raw image,
converted-buffer, dirty-map, A5 world and code checks before each ACK. PAGE1
mixed service 4 updates 168 main-text cache pairs and redraws 80 cells. Other
cases preserve selected display data through service 4. The selected page's
512 dirty holes retain both bank flags. Both card RTIs, restored execution,
full-memory transport, exact-once, contention and drain checks remain active.
Original main-text clearing and auxiliary fixture retention stay independently
checked at the final card boundary.

[check-host.py](../../../../MacLC_MiSTer/tests/iie/fixtures/experiments/card-double-hires-live/check-host.py) passes all eight original host cases with modeled
PDS replies; complete snapshots and host return `$20281C`, SP=`$3F0000` pass.
Saved traces confirm paired refresh, conversion/row counts and PAGE1 mixed
updates. [check-rtl.py](../../../../MacLC_MiSTer/tests/iie/fixtures/experiments/card-double-hires-live/check-rtl.py) passes actual native-memory RTL for CODE 5
mixed PAGE1 and CODE 6 mixed PAGE2 through both RTIs and drain. All four mode
configurations compile; binding Verilator `-Wall` passes with inherited
exclusions. The combined live cases also pass concurrent pixel checks and
ACK gating. Full PAGE1/PAGE2 cases check 8,222/8,223 transactions; mixed
PAGE1/PAGE2 check 9,248/9,247. Both RTIs and successful RTL drain pass in all
eight cases. CODE 5 mixed PAGE1 exits MAME normally; the other seven record
shutdown timeout after validated guest return.

The [combined control](../../../../MacLC_MiSTer/tests/iie/fixtures/experiments/card-double-hires-live/control-results.json) shifts auxiliary refresh by one
byte. Its image/guard oracle rejects the result before the first ACK, with
zero ACKs forwarded. All 259 distinct recorded input/output hashes verify
across the nine combined runs.

Mode, geometry, allocation, firmware, raw RAM and glyph construction remain
injected. The normalized double-hires trap input, bank-flag producer, runtime
switch-derived mode changes, timed flashing, QuickDraw, continuous
initialization and physical display routing remain open. Generated sources
and captures stay under ignored `local/experiments/card-double-hires-live/`.

Run eight combined cases and the control sequentially, allowing roughly
10-20 minutes. The runner stops on the first failure:

```powershell
& ./../MacLC_MiSTer/tests/iie/fixtures/experiments/card-double-hires-live/run-all.ps1
```
