# Original Applesoft prompt and idle input

Original monitor execution now continues from `$F1D2 -> $D43C` through prompt
output and 260 completed empty-keyboard reads in the original 40-column input
loop. The endpoint is `$C27D`, before its next seed increment. No firmware
bytes, card CPU registers or initial RAM bytes are patched.

| Fixture | CODE 5 | CODE 6 |
| --- | --- | --- |
| slot6 | [pass](../../../../MacLC_MiSTer/tests/iie/fixtures/experiments/card-monitor-prompt/results-5-slot6-init.json) | [pass](../../../../MacLC_MiSTer/tests/iie/fixtures/experiments/card-monitor-prompt/results-6-slot6-init.json) |
| override | [pass](../../../../MacLC_MiSTer/tests/iie/fixtures/experiments/card-monitor-prompt/results-5-override-init.json) | [pass](../../../../MacLC_MiSTer/tests/iie/fixtures/experiments/card-monitor-prompt/results-6-override-init.json) |
| Missing prompt store | [rejected](../../../../MacLC_MiSTer/tests/iie/fixtures/experiments/card-monitor-prompt/control-5-slot6-init-store.json) | [rejected](../../../../MacLC_MiSTer/tests/iie/fixtures/experiments/card-monitor-prompt/control-6-slot6-init-store.json) |
| Missing seed carry | [rejected](../../../../MacLC_MiSTer/tests/iie/fixtures/experiments/card-monitor-prompt/control-5-slot6-init-seed.json) | [rejected](../../../../MacLC_MiSTer/tests/iie/fixtures/experiments/card-monitor-prompt/control-6-slot6-init-seed.json) |

The [cold-start fixture](../card-monitor-post-match/REPORT.md) remains checked
at its original `$F1D2` checkpoint, including RAM sizing, tokenizer, vectors,
NEW pointers, banner and initialized stack. At that boundary, CH/row are 0/1
and the text base is `$0480`. Original `$D43C` emits CR, advances to row 2 and
prints `$DD` (`]`) at main `$0500`. Original cursor preparation writes `$60`
to `$0501`, then `$C27B` writes `$FF`; `$FD28` changes `$07F8` to `$62`.
Both complete 1,024-byte main/aux text banks match the checkpoint with only
those final main-bank changes. Cursor column/row 1/2, base `$0500`, original
input/output vectors `$FD1B/$FDF0` and the input stack are checked.

The original path goes through `$D52E`, `$FD6A`, `$FD75`, `$FD35`, `$FD28`,
`$FD0C`, `$FD1B` and `$C267`. Each of `$C27D/$C27F/$C28C/$C28F` completes
260 times. All 260 `$C000` reads return the empty latch value `$00`.
The original `$4E/$4F` seed advances `$0000 -> $0104`, including one original
high-byte carry through `$C281-$C287`. Its normal `$40` mask does not request
a cursor toggle on that carry. The key-received tail `$C291-$C29B`, alternate
80-column routine `$C83B` and post-input service opcode `$FD78` do not execute.
This qualifies a bounded idle observation, not timed cursor flashing.

No additional host service is requested. All inherited original BS3/resource,
guarded framebuffer, host-world, CODE and live PDS checks remain active:
five opcode services, 264 transactions, 56 register records, 25 saves/returns
and five RTI contexts. The Macintosh framebuffer retains its prior checked
image; these new prompt checks concern CPU text memory, not a new Macintosh
render or physical display. Each positive drains native memory with 62
captures, 32,111 CPU completions, 2,466 committed writes and 34,146 backend
operations, including the full 256 KiB completed-store transport comparison.

The store control suppresses only the candidate's main `$0500` write after
the fifth service return. The original store instruction completes, but the
backing-memory oracle rejects the absent prompt before input entry completes
or any true idle read occurs. The carry control suppresses only `$004F`
writes after input entry. Original polling and carry instructions execute;
the oracle rejects actual `$0004` instead of `$0104` after all 260 polls.
Both retain the complete inherited host/resource/framebuffer checks. They
claim neither a drained endpoint nor successful prompt/seed completion.

The candidate changes add bounded observation and control-only write
suppression. Empty polling requires no keyboard-strobe change; real arrival,
the `$C29B` write-clear path and service 6 remain next work. Initializer
snapshots, modeled Resource Manager traps, firmware preload, explicit external
ROM fill and capture-gated host scheduling retain the inherited limits.
Physical routing, normal uploads and full Startup remain unqualified.
Production RTL, MacLC and sys are unchanged; no Quartus build was run.

Icarus and binding Verilator `-Wall` pass with inherited filename, unused-signal
and unconnected-output exclusions. [`verify.py`](../../../../MacLC_MiSTer/tests/iie/fixtures/experiments/card-monitor-prompt/verify.py) checks all eight
records, every current source/capture hash, Python syntax and ASCII/whitespace.
Generated variant sources are retained in each ignored run's `inputs/` folder.

```powershell
& 'C:/Users/Elle/.cache/codex-runtimes/codex-primary-runtime/dependencies/python/python.exe' -B ../MacLC_MiSTer/tests/iie/fixtures/experiments/card-monitor-prompt/run.py --driver 5 --profile slot6
```

Use `--driver 6`, `--profile override`, or slot6 `--prompt-control store` and
`--prompt-control seed` for the remaining cases.
