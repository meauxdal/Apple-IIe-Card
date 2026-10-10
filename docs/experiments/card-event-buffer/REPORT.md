# Queued keyboard events

2026-10-27. Original CODE 5/6 now execute the keyboard queue path after
[live event admission](../card-event-live/REPORT.md). Type 3 on poll 4 wraps
producer and consumer indices from 31 to 0; type 5 on poll 7 advances both
to 1. Original `$25F4` drains each queued character through `$2480` before
the handler returns at `$284A`.

| Driver | Queue wrap and drains | Missing-valid-bit control |
| --- | --- | --- |
| CODE 5 | [pass](../../../../MacLC_MiSTer/tests/iie/fixtures/experiments/card-event-buffer/results-5-48.json) | [rejected](../../../../MacLC_MiSTer/tests/iie/fixtures/experiments/card-event-buffer/control-5-48.json) |
| CODE 6 | [pass](../../../../MacLC_MiSTer/tests/iie/fixtures/experiments/card-event-buffer/results-6-48.json) | [rejected](../../../../MacLC_MiSTer/tests/iie/fixtures/experiments/card-event-buffer/control-6-48.json) |

The fixture enables buffering at A5-`$87A`, starts both indices at 31 and
fills all 32 entries with distinct nonzero payloads whose valid bits are clear.
The original enqueue stores `$8000FF41` in entry 31, then `$8000FF42` in entry 0.
Full-world captures before `$25F4` check valid bits, payloads, indices and
untouched entries. Complete handler-return captures check that the consumer
clears each valid bit and advances its index. Neither event uses the direct
`$2730` write path.

Each event reads live keyboard status twice. The first drain finds an empty
entry; the second sends the newly queued byte to offset `$18`. RTL checks
exactly one keyboard side-effect pulse per held PDS write and latch values
`$41`, then `$42`. Original `$25F4` also performs read/modify/write at offsets
`$20` and `$0D`. Zero modifiers preserve command `$88`; injected low-memory
activity (`$174=1`, `$178/$17C/$180=0`) selects the bit-7 set path and preserves
control `$EA`. Other modifier/activity combinations remain unqualified.

Positive cases forward 111 checked transactions. All seven VBL/timer pairs,
both pixel-gated ACKs, both card RTIs, full framebuffer/code/buffer comparisons,
physical memory checks and drained accounting pass: 18,052 CPU completions,
1,388 writes and 19,325 backend operations.

Controls skip only the original valid-bit set at `$271A-$271D`. The unchanged
driver image, skipped PC range and complete queued world are checked. The
fault is rejected before forwarding the second drain's status read, after
65 transactions and four VBL/timer pairs. Both ACKs precede the fault; no
keyboard write or drained finish is claimed for controls.

The event source and OS scheduling remain modeled. Busy/full queues, other
messages/modifiers, card CPU consumption and polling after `$284A` remain open.
Production RTL, MacLC and sys are unchanged; no Quartus build was run. Inputs
and captures are hashed in the results; generated files remain under ignored
`local/experiments/card-event-buffer/`.

```powershell
& 'C:/Users/Elle/.cache/codex-runtimes/codex-primary-runtime/dependencies/python/python.exe' -B ../MacLC_MiSTer/tests/iie/fixtures/experiments/card-event-buffer/run.py --driver 5
```

Use `--driver 6` or `--control` for the other bounded cases.
