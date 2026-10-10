# Original input buffer and key echo

Original execution now continues beyond service 6 at `$FD7A`, stores the
input byte at `$0200`, follows the output vector and re-enters input at
`$C267`. Firmware, initial RAM and CPU registers remain unchanged.

| Fixture | CODE 5 | CODE 6 |
| --- | --- | --- |
| Raw 41, slot6 | [pass](../../../../MacLC_MiSTer/tests/iie/fixtures/experiments/card-monitor-key-echo/results-5-slot6-init-key41.json) | [pass](../../../../MacLC_MiSTer/tests/iie/fixtures/experiments/card-monitor-key-echo/results-6-slot6-init-key41.json) |
| Raw 41, override | [pass](../../../../MacLC_MiSTer/tests/iie/fixtures/experiments/card-monitor-key-echo/results-5-override-init-key41.json) | [pass](../../../../MacLC_MiSTer/tests/iie/fixtures/experiments/card-monitor-key-echo/results-6-override-init-key41.json) |
| Raw 15, slot6 | [pass](../../../../MacLC_MiSTer/tests/iie/fixtures/experiments/card-monitor-key-echo/results-5-slot6-init-key15.json) | [pass](../../../../MacLC_MiSTer/tests/iie/fixtures/experiments/card-monitor-key-echo/results-6-slot6-init-key15.json) |
| Raw 7F, slot6 | [pass](../../../../MacLC_MiSTer/tests/iie/fixtures/experiments/card-monitor-key-echo/results-5-slot6-init-key7f.json) | [pass](../../../../MacLC_MiSTer/tests/iie/fixtures/experiments/card-monitor-key-echo/results-6-slot6-init-key7f.json) |
| Missing buffer store | [rejected](../../../../MacLC_MiSTer/tests/iie/fixtures/experiments/card-monitor-key-echo/control-5-slot6-init-key41-buffer.json) | [rejected](../../../../MacLC_MiSTer/tests/iie/fixtures/experiments/card-monitor-key-echo/control-6-slot6-init-key41-buffer.json) |
| Missing echo store | [rejected](../../../../MacLC_MiSTer/tests/iie/fixtures/experiments/card-monitor-key-echo/control-5-slot6-init-key41-echo.json) | [rejected](../../../../MacLC_MiSTer/tests/iie/fixtures/experiments/card-monitor-key-echo/control-6-slot6-init-key41-echo.json) |

The complete [key-input checkpoint](../card-monitor-key-input/REPORT.md)
passes before release, including original CODE 5/6 service 6, all saved
registers, guarded host framebuffers, prompt state and the full host world.
A separate trace records the continuation. Its two CPU strobe reads and
single clear remain scoped to the original key-consumption tail; subsequent
`$C000` output-status reads are not keyboard-consumption checks.

| Raw key | Original continuation | Final CH/CV, X |
| --- | --- | --- |
| 41 | `$FD7A -> $FD84`, stores C1, echoes C1 at `$0501` | 2/2, 1 |
| 15 | Z selects `$FD7C`, reads underlying A0 space, stores/echoes A0 | 2/2, 1 |
| 7F | Returned 88 backs up, takes empty-line `$FD71 -> $FD67`, emits CR and a new prompt at `$0580` | 1/3, 0 |

Each case checks one original `$0200` write, preserves the remaining 255
buffer bytes and compares both complete 1 KiB text banks. Ordinary input
places the next cursor at `$0502`; empty-line delete places it at `$0581`.
Both paths update `$07F8` to 31, retain seed `$0105` and the cleared keyboard
latch, and reach `$C267` with SP=EF and internal Cx ROM selected.

Positives retain six services/RTIs, 30 saves/returns, 67 register records and
314 original-CODE PDS requests. With the scheduled key delivery and 16 inherited
prelude requests, each completes 331 PDS requests and 73 captures. Drained
CPU/write/backend totals are 32687/2503/34737 for 41, 32699/2503/34748 for 15,
and 33072/2531/35143 for 7F. The full 256 KiB memory transport comparison passes.

Controls suppress only the completed buffer or echo store after the preserved
key checkpoint. Both retain the original CPU write intent and branch trace,
then fail the corresponding backing-memory assertion. They complete all host
transactions but do not claim a drained endpoint or final echo result.

Icarus and binding Verilator `-Wall` pass with the inherited exclusions.
[`verify.py`](../../../../MacLC_MiSTer/tests/iie/fixtures/experiments/card-monitor-key-echo/verify.py) checks twelve records, source/capture hashes, Python
syntax and ASCII/whitespace. Generated sources remain in each ignored run's
`inputs/` directory.

Next qualify live rendering of the changed prompt/text memory. Current host
framebuffer checks preserve the earlier matched image; they do not render this
new echo. Initializer snapshots, modeled resource traps, firmware preload,
explicit external ROM fill and capture-gated polling retain inherited limits.
Host key delivery remains bench-scheduled. Physical strobe timing, OS input,
normal uploads and full Startup remain open. Production RTL, MacLC and sys are
unchanged; no Quartus build was run.

```powershell
& 'C:/Users/Elle/.cache/codex-runtimes/codex-primary-runtime/dependencies/python/python.exe' -B ../MacLC_MiSTer/tests/iie/fixtures/experiments/card-monitor-key-echo/run.py --driver 5 --key 41
```

Use `--driver 6`, `--profile override`, slot6 `--key 15` / `--key 7f`, or
ordinary slot6 `--echo-control buffer` / `--echo-control echo` for other cases.
