# Original host diagnostic tail

2026-10-24. `diagnostic_tail.py` implements a reusable bus replay of Conf
`$300-$338` and its caller at `$0E6-$106`. Exact instruction spans match both
original Startup forks. This is a recovered host contract, not Macintosh CPU
execution or a card-status producer.

The softswitch helper ACKs and waits eight times, checks `+$08 == $FF`, then
ACKs and waits eight more times and checks zero. Any timeout or aggregate
mismatch returns 15. The caller waits for one final report, reads `+$0C`, then
unconditionally clears D0. Every final data byte therefore returns zero. A
final WAIT timeout returns 2; all exits issue word `$0802` to `+$20`.

`run.py` passes 1,038 cases: exact transaction order, every nonzero status,
every final report byte, every wrong aggregate value, and all seventeen timeout
positions. Timeout cases include a nonzero discarded first sample and verify
the 1,001 subsequent zero samples and cleanup. `results.json` records source,
fork and instruction-span hashes.

The final host return cannot qualify the remaining CPU memory tests. RTL tests
must check actual X, branches, bank ownership and final bytes independently.
Connecting this replay to live RTL remains integration work. Frozen candidates,
MacLC and sys are unchanged; no Quartus build is involved.

```powershell
& 'C:/Users/Elle/.cache/codex-runtimes/codex-primary-runtime/dependencies/python/python.exe' -B ../MacLC_MiSTer/tests/iie/fixtures/experiments/card-host-tail/run.py
```
