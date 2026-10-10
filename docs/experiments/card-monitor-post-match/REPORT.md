# Monitor matching return through Applesoft cold start

Original CODE 5/6 and the original monitor now continue from the matching BS3
return at `$FA9B` through `$E000 -> $F128` Applesoft initialization. No monitor
bytes or card CPU registers are patched. The complete fixture stops before
`$F1D2` jumps into immediate mode at `$D43C`; a separate endpoint retains the
earlier stop before the first `$C000` RAM-sizing probe.

| Fixture | CODE 5 | CODE 6 |
| --- | --- | --- |
| Before C000 probe | [pass](../../../../MacLC_MiSTer/tests/iie/fixtures/experiments/card-monitor-post-match/results-5-slot6.json) | [pass](../../../../MacLC_MiSTer/tests/iie/fixtures/experiments/card-monitor-post-match/results-6-slot6.json) |
| Cold initialization, slot6 | [pass](../../../../MacLC_MiSTer/tests/iie/fixtures/experiments/card-monitor-post-match/results-5-slot6-init.json) | [pass](../../../../MacLC_MiSTer/tests/iie/fixtures/experiments/card-monitor-post-match/results-6-slot6-init.json) |
| Cold initialization, override | [pass](../../../../MacLC_MiSTer/tests/iie/fixtures/experiments/card-monitor-post-match/results-5-override-init.json) | [pass](../../../../MacLC_MiSTer/tests/iie/fixtures/experiments/card-monitor-post-match/results-6-override-init.json) |
| Wrong E000 mapping | [rejected](../../../../MacLC_MiSTer/tests/iie/fixtures/experiments/card-monitor-post-match/control-5-slot6-routing.json) | [rejected](../../../../MacLC_MiSTer/tests/iie/fixtures/experiments/card-monitor-post-match/control-6-slot6-routing.json) |
| Wrong display-switch status | [rejected](../../../../MacLC_MiSTer/tests/iie/fixtures/experiments/card-monitor-post-match/control-5-slot6-init-switch.json) | [rejected](../../../../MacLC_MiSTer/tests/iie/fixtures/experiments/card-monitor-post-match/control-6-slot6-init-switch.json) |

All 183 main-memory sizing probes from `$0900` through `$BF00` run their
original complement/write/compare/restore sequence. Checks independently
require ascending pages, both write values and restored page bytes. The
complete fixture additionally executes the `$C000` read/write/read probe,
checks failure of that write comparison and derives `$C000` as the memory
limit. Cold/warm vectors, the copied tokenizer with updated text pointer,
NEW's program and variable pointers, saved reset marker and stack state
are checked. These are candidate-memory results, not original-card capacity
measurements.

The complete fixture composes the previously qualified
[display-switch candidate](../card-display-switches/REPORT.md): display writes
report `$E0`, replacing this inherited monitor fixture's `$08`. Its pinned
candidate source supplies the exact status change. The original `$C000`
handler at CODE `$1584` adds four PDS transactions and one ACK, with unchanged
mode zero, host world and CODE. The five reset switches remain bench-serviced;
this does not compose their original Macintosh handlers into reset.

Each complete positive checks five opcode services, 264 live PDS transactions,
56 register records, 25 saved/returned registers and five RTI contexts. All
inherited resource, guarded framebuffer, banner and host-world checks remain.
Native accounting drains with 62 captures, 27,431 CPU completions, 2,140
committed writes and 29,414 backend operations; the full 256 KiB transport
comparison passes. Before-C000 positives retain 260 transactions, 61 captures,
27,129 CPU completions, 2,097 writes and 29,072 backend operations.

The E000 control changes only the candidate's `$E000` physical route from
`$22000` to `$26000`. The oracle rejects `$00` instead of the original JMP
opcode `$4C`, after all five host services and returns, before any Applesoft
instruction completes. The status control restores `$08`: original polling
selects `$2028C6 -> $200B10`, the slot-device path, instead of `$1584`. It stops
at that dispatch with 262 transactions and no sixth ACK. Full host state,
CODE, resource and pixels still match. Any MAME read issued after the saved
terminal boundary is fenced from PDS. Controls claim neither a drained
endpoint nor subsequent CPU execution.

Initializer snapshots, Resource Manager trap results, capture-gated host
polling, firmware preload and explicit external-ROM fill retain the
[matching fixture's](../card-boot-service3-live-match/REPORT.md) limits.
Keyboard arrival, prompt output, sustained execution, normal uploads, OS
timing, physical memory/display routing and full Startup remain open.
Production RTL, MacLC and sys are unchanged; no Quartus build was run.

Icarus runs and binding Verilator `-Wall` pass with the inherited filename,
unused-signal and unconnected-output exclusions. Every result pins source and
capture hashes. Mode-dependent generated sources are copied into each run's
ignored `inputs/` directory before hashing, so later modes preserve evidence.

```powershell
& 'C:/Users/Elle/.cache/codex-runtimes/codex-primary-runtime/dependencies/python/python.exe' -B ../MacLC_MiSTer/tests/iie/fixtures/experiments/card-monitor-post-match/run.py --driver 5 --profile slot6 --finish-init
```

Use `--driver 6`, `--profile override`, omit `--finish-init` for the earlier
endpoint, or add slot6 `--routing-control` or `--finish-init --switch-control`.
