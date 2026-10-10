# Original key consumption and live service 6

Original monitor execution now consumes a key after the qualified 260-read
idle checkpoint, executes unchanged `$C291-$C29B`, returns to `$FD78` and runs
service 6 through original Macintosh CODE 5/6. The sixth RTI stops at `$FD7A`
before the returned status selects an echo/input-buffer branch. No firmware,
card CPU registers or initial card RAM bytes are patched.

| Fixture | CODE 5 | CODE 6 |
| --- | --- | --- |
| Raw 41, slot6 | [pass](../../../../MacLC_MiSTer/tests/iie/fixtures/experiments/card-monitor-key-input/results-5-slot6-init-key41.json) | [pass](../../../../MacLC_MiSTer/tests/iie/fixtures/experiments/card-monitor-key-input/results-6-slot6-init-key41.json) |
| Raw 41, override | [pass](../../../../MacLC_MiSTer/tests/iie/fixtures/experiments/card-monitor-key-input/results-5-override-init-key41.json) | [pass](../../../../MacLC_MiSTer/tests/iie/fixtures/experiments/card-monitor-key-input/results-6-override-init-key41.json) |
| Raw 15, slot6 | [pass](../../../../MacLC_MiSTer/tests/iie/fixtures/experiments/card-monitor-key-input/results-5-slot6-init-key15.json) | [pass](../../../../MacLC_MiSTer/tests/iie/fixtures/experiments/card-monitor-key-input/results-6-slot6-init-key15.json) |
| Raw 7F, slot6 | [pass](../../../../MacLC_MiSTer/tests/iie/fixtures/experiments/card-monitor-key-input/results-5-slot6-init-key7f.json) | [pass](../../../../MacLC_MiSTer/tests/iie/fixtures/experiments/card-monitor-key-input/results-6-slot6-init-key7f.json) |
| Missing strobe | [rejected](../../../../MacLC_MiSTer/tests/iie/fixtures/experiments/card-monitor-key-input/control-5-slot6-init-key41-strobe.json) | [rejected](../../../../MacLC_MiSTer/tests/iie/fixtures/experiments/card-monitor-key-input/control-6-slot6-init-key41-strobe.json) |
| Missing clear | [rejected](../../../../MacLC_MiSTer/tests/iie/fixtures/experiments/card-monitor-key-input/control-5-slot6-init-key41-clear.json) | [rejected](../../../../MacLC_MiSTer/tests/iie/fixtures/experiments/card-monitor-key-input/control-6-slot6-init-key41-clear.json) |

All [prompt](../card-monitor-prompt/REPORT.md), cold-start, original BS3,
resource, host-world, CODE and earlier pixel checks remain. The initial CPU
trace is closed at the same idle boundary, preserving the original 260 empty
reads, seed `$0104`, cursor and complete text-bank checks. A separate trace
captures the subsequent original input path.

Delivery is one real byte PDS write at offset `$18`, with the CPU held at the
measured idle boundary until that write completes. The pinned
[keyboard candidate](../card-keyboard-monitor/REPORT.md) supplies host-write
strobe creation, completed `$C010` write clearing and write admission. These
are composed explicitly; the new host producer is bench-scheduled, not an OS
event callback. Each delivery creates busy and exactly one keyboard-write pulse.

The original loop increments the seed to `$0105` and reads the busy key twice.
`$C295` restores underlying `$A0` at `$0501`; `$C297` restores X; `$C29B` clears
the latch. The checked stack sequence runs `$EC -> $EF -> $F0 -> $F2 -> $F4`
through the original pops, flag restoration and returns. `$FEC5` restores ROM
selection before `$FD78`. Complete main/aux text banks retain the prompt and
banner, with the cursor cell restored and no echo yet.

Original service 6 at CODE `$1F38` supplies these checked register exchanges:

| PDS value | Saved A/P | Returned A/P |
| --- | --- | --- |
| 41 | C1 / 25 | C1 / 25 |
| 15 | 95 / A4 | 95 / A6 |
| 7F | FF / 25 | 88 / 25 |

Original branch traces, all five saved registers, unchanged non-target status
bits, X/Y/SP and the complete host world are checked before ACK and through
the saved-register receiver. Macintosh polling continues in the same MAME
session. Before-ACK and final guarded framebuffers equal the earlier matched
image; no new prompt render is claimed. The `$FD7A` fetch visible before NMI
is checked separately from the post-RTI boundary; `$FD84/$FD47` do not execute.

Each positive has six opcode services, six RTIs, 30 saves/returns, 67 register
records and 314 original-CODE PDS transactions. The separate delivery record
accounts for one key write; with 16 inherited reset/switch prelude requests,
the endpoint completes 331 PDS requests. Native accounting drains with 73
captures, 32,321 CPU completions, 2,478 committed writes and 34,353 backend
operations. The full 256 KiB completed-store transport comparison passes.

The strobe control suppresses only host-arrival bit 7: the accepted write and
pulse remain, but latch `$41` is rejected before CPU release. The clear control
suppresses only the completed `$C010` effect: both original reads and cursor
restoration pass, but busy `$C1` is rejected immediately after the original
write. Each retains 264 completed guest transactions plus delivery and prelude,
281 total, and all prior host/prompt checks. Neither claims a drained endpoint
or service-6 completion. Control MAME processes are stopped before capture hashes
are recorded.

Icarus and binding Verilator `-Wall` pass with inherited filename, unused-signal
and unconnected-output exclusions. [`verify.py`](../../../../MacLC_MiSTer/tests/iie/fixtures/experiments/card-monitor-key-input/verify.py) checks all twelve
records, current source/capture hashes, Python syntax and ASCII/whitespace.
Generated sources are preserved in each ignored run's `inputs/` directory.

Next execute the returned `$FD7A` branch, input-buffer update and echo. Initializer
snapshots, modeled Resource Manager traps, firmware preload, explicit external
ROM fill and capture-gated polling retain the inherited limits. Physical strobe
semantics, collision priority, OS input timing, prompt rendering, normal uploads
and full Startup remain unqualified. Production RTL, MacLC and sys are unchanged;
no Quartus build was run.

```powershell
& 'C:/Users/Elle/.cache/codex-runtimes/codex-primary-runtime/dependencies/python/python.exe' -B ../MacLC_MiSTer/tests/iie/fixtures/experiments/card-monitor-key-input/run.py --driver 5 --profile slot6 --key 41
```

Use `--driver 6`, `--profile override`, slot6 `--key 15` / `--key 7f`, or
ordinary slot6 `--key-control strobe` / `--key-control clear` for other cases.
