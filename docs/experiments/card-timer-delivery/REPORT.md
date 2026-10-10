# Installed timer callback delivery

2026-10-26. Original CODE 1 timer `$489A` now runs after each of seven VBL
callbacks in the [live scheduling harness](../card-vbl-admission/REPORT.md).
Both callbacks use their originally installed pointers. The timer sets card
control bit 6 and the following VBL clears it through live PDS.

| Driver | Ordinary characters | Alternate characters | Missing-bit-set control |
| --- | --- | --- | --- |
| CODE 5 | [pass](../../../../MacLC_MiSTer/tests/iie/fixtures/experiments/card-timer-delivery/results-5-48.json) | [pass](../../../../MacLC_MiSTer/tests/iie/fixtures/experiments/card-timer-delivery/results-5-c8.json) | [rejected](../../../../MacLC_MiSTer/tests/iie/fixtures/experiments/card-timer-delivery/control-5-48.json) |
| CODE 6 | [pass](../../../../MacLC_MiSTer/tests/iie/fixtures/experiments/card-timer-delivery/results-6-48.json) | [pass](../../../../MacLC_MiSTer/tests/iie/fixtures/experiments/card-timer-delivery/results-6-c8.json) | [rejected](../../../../MacLC_MiSTer/tests/iie/fixtures/experiments/card-timer-delivery/control-6-48.json) |

Each original PrimeTime call supplies its actual A0 task record and D0=4.
The queue model checks no earlier delivery remains pending, records that
pointer, and delivers once after the VBL returns. A1 comes from the primed
record; the target comes from its installed callback field. Captures require
record `$2FF746`, target `$28489A`, and pending state 0 -> 1 -> 0 per delivery.
Elapsed-time scheduling and actual Time Manager queue operations are modeled.

The timer reads the saved world from A1+`$10`, finds the card pointer, sets
control bit 6 and restores the caller's A5. Distinct VBL and timer A5 sentinels,
registers, stack/return PC, A0/A1 and complete A5 worlds match. Every phase
checks control `$EA -> $AA -> $EA`: VBL clears bit 6, timer sets it. Index
`$BEEF`, bit 3 and other control bits are retained. Polling then consumes the
original pending flag only on calls 4 and 7, before stopping at event processing.

Positive cases forward 97 checked transactions, retaining both card RTIs,
full framebuffer/code/buffer comparisons, physical memory checks and drained
accounting: 18,052 CPU completions, 1,388 writes and 19,325 backend operations.
The controls skip only the fourth timer's original bit-set instruction.
Unchanged CODE 1, the exact skipped PC range, fourth delivery record, returned
context and full world are checked. The missing PDS handshake is rejected
before forwarding that phase's poll, after 61 transactions. Both card ACKs
and three complete timer handshakes precede the fault; no drained finish is
claimed for controls.

Callback delivery is injected after each VBL; this does not qualify the
requested delay, actual interrupt preemption or duplicate/late OS deliveries.
Device countdowns remain zero. Event processing, VBL/timer removal, live
settings editing and full Startup remain open. Existing display/resource/UI
fixtures are inherited. Production RTL, MacLC and sys are unchanged; no
Quartus build was run. Inputs and captures are hashed in the results; generated
files remain under ignored `local/experiments/card-timer-delivery/`.

```powershell
& 'C:/Users/Elle/.cache/codex-runtimes/codex-primary-runtime/dependencies/python/python.exe' -B ../MacLC_MiSTer/tests/iie/fixtures/experiments/card-timer-delivery/run.py --driver 5
```

Use `--driver 6`, `--alternate` or `--control` for the remaining bounded cases.
