# Keyboard and queue backpressure

2026-10-27. Original CODE 5/6 now retain queued events while the keyboard is
busy and reject new events when all queue entries are occupied. This extends
the [queued-event experiment](../card-event-buffer/REPORT.md) through the same
admitted type-3/type-5 events and original handler returns at `$284A`.

| Driver | Queue fixture | Positive | Guard control |
| --- | --- | --- | --- |
| CODE 5 | Initially empty | [pass](../../../../MacLC_MiSTer/tests/iie/fixtures/experiments/card-event-backpressure/results-5-48-retained.json) | [busy branch rejected](../../../../MacLC_MiSTer/tests/iie/fixtures/experiments/card-event-backpressure/control-5-48-retained.json) |
| CODE 5 | Full | [pass](../../../../MacLC_MiSTer/tests/iie/fixtures/experiments/card-event-backpressure/results-5-48-full.json) | [overwrite rejected](../../../../MacLC_MiSTer/tests/iie/fixtures/experiments/card-event-backpressure/control-5-48-full.json) |
| CODE 6 | Initially empty | [pass](../../../../MacLC_MiSTer/tests/iie/fixtures/experiments/card-event-backpressure/results-6-48-retained.json) | [busy branch rejected](../../../../MacLC_MiSTer/tests/iie/fixtures/experiments/card-event-backpressure/control-6-48-retained.json) |
| CODE 6 | Full | [pass](../../../../MacLC_MiSTer/tests/iie/fixtures/experiments/card-event-backpressure/results-6-48-full.json) | [overwrite rejected](../../../../MacLC_MiSTer/tests/iie/fixtures/experiments/card-event-backpressure/control-6-48-full.json) |

The RTL bench seeds keyboard `$D5` through a held PDS byte write after the
second ACK. It checks exactly one keyboard side-effect pulse for that seed
and no event writes. Both original drains per admitted event read live
offset `$09` as `$80` and return at the busy branch without touching entries
or advancing the consumer. The keyboard remains `$D5` through the finish.

Both indices initially equal 31. With an empty queue, the events populate
entry 31 with `$8000FF41` and entry 0 with `$8000FF42`; the producer advances
31 -> 0 -> 1 while the consumer stays at 31. With a full queue, all 32 distinct
payloads start valid. Both events take the occupied-entry branch; every entry
and both indices remain unchanged. Complete A5 worlds are checked before
`$25F4`, at each handler return and across later callbacks. Existing modeled
event records, buffering setup and low-memory activity fixtures are retained.
Zero-modifier read/modify/write checks preserve command `$88` and control `$EA`.

Each positive forwards 109 checked transactions, in addition to the bench's
seed write. Seven VBL/timer pairs, both pixel-gated ACKs, both card RTIs,
framebuffer/code/buffer comparisons, physical memory checks and drained
accounting pass: 18,052 CPU completions, 1,388 writes and 19,325 backend operations.

Empty-queue controls skip only the busy branch at `$2486-$2487` once a queued
entry exists. The resulting `$41` write is rejected before PDS forwarding,
after 66 transactions. Full-queue controls skip only the occupied-entry branch
at `$2718-$2719`; the overwritten entry and advanced producer are detected
before forwarding the second drain's status read, after 65 transactions.
Controls check the complete fault world, unchanged driver image and exact
skipped PC range. Four VBL/timer pairs and both ACKs precede rejection; no
event write or drained finish is claimed for controls.

Busy-to-ready recovery, card CPU consumption, concurrent queue filling and
real OS events/timing remain open. Production RTL, MacLC and sys are unchanged;
no Quartus build was run. Inputs and captures are hashed in the results;
generated files remain under ignored `local/experiments/card-event-backpressure/`.

```powershell
& 'C:/Users/Elle/.cache/codex-runtimes/codex-primary-runtime/dependencies/python/python.exe' -B ../MacLC_MiSTer/tests/iie/fixtures/experiments/card-event-backpressure/run.py --driver 5
```

Use `--driver 6`, `--full` or `--control` for the other bounded cases.
