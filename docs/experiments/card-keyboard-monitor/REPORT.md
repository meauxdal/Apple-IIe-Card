# Original monitor keyboard routine and deferred host drain

2026-10-28. Original Monx `$C83B-$C849` now consumes the live keyboard latch
through its original `LDA $C000; BPL; STA $C010; RTS` path. Both Macintosh
drivers pass immediate and deferred host-drain fixtures with native memory
contention. Missing-clear controls reject the next original host status read.

| Fixture | CODE 5 | CODE 6 |
| --- | --- | --- |
| Immediate consumption | [pass](../../../../MacLC_MiSTer/tests/iie/fixtures/experiments/card-keyboard-monitor/results-5-48.json) | [pass](../../../../MacLC_MiSTer/tests/iie/fixtures/experiments/card-keyboard-monitor/results-6-48.json) |
| Immediate missing-clear | [rejected](../../../../MacLC_MiSTer/tests/iie/fixtures/experiments/card-keyboard-monitor/control-5-48.json) | [rejected](../../../../MacLC_MiSTer/tests/iie/fixtures/experiments/card-keyboard-monitor/control-6-48.json) |
| Deferred second drain | [pass](../../../../MacLC_MiSTer/tests/iie/fixtures/experiments/card-keyboard-monitor/results-5-48-deferred.json) | [pass](../../../../MacLC_MiSTer/tests/iie/fixtures/experiments/card-keyboard-monitor/results-6-48-deferred.json) |
| Deferred missing-clear | [rejected](../../../../MacLC_MiSTer/tests/iie/fixtures/experiments/card-keyboard-monitor/control-5-48-deferred.json) | [rejected](../../../../MacLC_MiSTer/tests/iie/fixtures/experiments/card-keyboard-monitor/control-6-48-deferred.json) |

The [arrival fixture](../card-keyboard-arrival/REPORT.md) supplies candidate
host-write strobe creation and completed-access clearing. A test-only caller
at `$FB65` selects internal ROM, calls unchanged `$C83B`, records its return
and a second `$C000` sample, restores external ROM selection and returns to the
held boundary. No routine bytes are changed. The caller overlay ledger pins
the replaced bytes, complete images and original decoded firmware.

Each positive executes the routine for seeded `$D5`, then original host
characters `$41/$42`. It checks samples `$D5/$55`, `$C1/$41`, `$C2/$42`, exactly
two completed keyboard reads and one completed original `$C010` write per
call, one increment of the original `$4E/$4F` seed, preserved X/Y/S and restored
ROM selection. The final instruction trace checks the original polling,
clear and return path. A/P changes are retained for later boundary checks.
All three calls enter with busy set; empty-latch polling and seed carry are
not exercised.

In the immediate fixture, CPU consumption precedes each host-write response.
The original seventh event drains `$41`, queues `$42` and drains it immediately.
In the deferred fixture, transaction 106 first captures live busy `$80` while
`$41` remains unconsumed. The bench then runs the original CPU routine and
releases that captured busy response. Original `$25F4` therefore retains valid
`$42` at queue entry 0 through event and scheduler completion. An explicit
later host caller invokes original `$2480`; transaction 111 sees ready and
transaction 112 sends `$42`. Full retained and drained host worlds, the return
stack and unchanged CODE are checked. This later call is deliberately
scheduled; it does not establish another OS callback's delivery.

The positives retain both pixel-gated ACKs, both monitor RTIs, seven VBL/timer
pairs, complete host/cache/framebuffer comparisons and drained native-memory
accounting: 18,212 CPU completions, 1,403 writes and 19,485 backend operations.
They forward 111 immediate or 112 deferred PDS transactions and
exactly three keyboard write pulses, including the seed. Controls suppress
only the candidate clear effect for real characters. The original clear
instruction still completes and the second sample remains `$C1`. Immediate
controls reject transaction 106; deferred controls preserve queued `$42` and
reject transaction 111 before releasing its busy response. No drained control
finish is claimed.

Results hash inputs and captures. Generated variant inputs are copied into
each run's `inputs/` directory so immediate and deferred evidence coexist.
[`verify.py`](../../../../MacLC_MiSTer/tests/iie/fixtures/experiments/card-keyboard-monitor/verify.py) passes all eight records' input/capture hashes,
Python syntax, ASCII/whitespace and card/binding Verilator `-Wall`, with the
inherited filename, unused-signal and unconnected-output exclusions.
Files remain under ignored `local/experiments/card-keyboard-monitor/`.
The caller overlay, initializer snapshots, modeled OS events and explicit host
schedule do not qualify full monitor input entry, physical strobe semantics,
collision priority, asynchronous timing or full Startup. Production RTL,
MacLC and sys are unchanged; no Quartus build was run.

```powershell
& 'C:/Users/Elle/.cache/codex-runtimes/codex-primary-runtime/dependencies/python/python.exe' -B ../MacLC_MiSTer/tests/iie/fixtures/experiments/card-keyboard-monitor/run.py --driver 5 --deferred
```

Use `--driver 6`, omit `--deferred`, or add `--control` for the other cases.
