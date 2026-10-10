# Admitted events over live PDS

2026-10-26. The [timer continuation](../card-timer-delivery/REPORT.md) now
continues original CODE 5/6 polling at `$2846` through event processing and
returns at `$284A`. Polls 4 and 7 admit types 3 and 5 respectively. Their
original offset-`$18` writes reach the live RTL keyboard latch as `$41`, then
`$42`, with exactly one keyboard side-effect pulse per held PDS transaction.

| Driver | Types 3 and 5 | Missing-write control |
| --- | --- | --- |
| CODE 5 | [pass](../../../../MacLC_MiSTer/tests/iie/fixtures/experiments/card-event-live/results-5-48.json) | [rejected](../../../../MacLC_MiSTer/tests/iie/fixtures/experiments/card-event-live/control-5-48.json) |
| CODE 6 | [pass](../../../../MacLC_MiSTer/tests/iie/fixtures/experiments/card-event-live/results-6-48.json) | [rejected](../../../../MacLC_MiSTer/tests/iie/fixtures/experiments/card-event-live/control-6-48.json) |

The modeled `$A031` event source checks D0=`$FFF7` and A0=`$2FF720`, then
supplies a complete 16-byte record with message `$0000FF41` or `$0000FF42`,
fixed time/location and zero modifiers. The fixture sets low-memory bit 7
at `$15D` and clears the two buffering words at A5-`$874` and A5-`$87A` after
installation; the event-provider pointer remains zero. Original `$24AA` and
`$2650` execute from the admitted poll without a direct-call substitution.
The full A5 world, event record, stack, return PC, A5/A6 and unchanged driver,
CODE 1, framebuffer and conversion buffer are checked. The continuation stops
at `$284A`, before subsequent polling work.

Positive cases forward 99 checked transactions. Seven installed VBL/timer
pairs retain their cadence and control-bit handshakes. Both pixel-gated card
ACKs, both card RTIs, physical memory comparisons and drained accounting pass:
18,052 CPU completions, 1,388 writes and 19,325 backend operations.

Controls skip only `$2730-$2733`, the first event's original write instruction.
The unchanged driver image, skipped PC range, completed event world and return
state are checked. The missing write is rejected before forwarding the next
PDS request, after 64 transactions and four complete VBL/timer handshakes.
Both ACKs precede the fault; controls do not claim a drained finish.

Real OS event production, timing/preemption, other messages/modifiers,
buffering, card CPU consumption and subsequent polling remain unqualified.
Inherited display/resource/UI fixtures and zero device countdowns remain.
Production RTL, MacLC and sys are unchanged; no Quartus build was run.
Inputs and captures are hashed in each result. Generated files remain under
ignored `local/experiments/card-event-live/`.

```powershell
& 'C:/Users/Elle/.cache/codex-runtimes/codex-primary-runtime/dependencies/python/python.exe' -B ../MacLC_MiSTer/tests/iie/fixtures/experiments/card-event-live/run.py --driver 5
```

Use `--driver 6` or `--control` for the other bounded cases.
