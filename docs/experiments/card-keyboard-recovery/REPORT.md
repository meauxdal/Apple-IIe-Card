# CPU keyboard consumption and host recovery

2026-10-27. A synthetic card CPU consumer now clears a seeded keyboard strobe
between the [backpressure experiment's](../card-event-backpressure/REPORT.md)
fourth and fifth VBL callbacks. Original CODE 5/6 subsequently observe ready
status and drain the retained queue during the seventh admitted event.

| Driver | CPU consumption and host recovery | Missing-clear control |
| --- | --- | --- |
| CODE 5 | [pass](../../../../MacLC_MiSTer/tests/iie/fixtures/experiments/card-keyboard-recovery/results-5-48.json) | [rejected](../../../../MacLC_MiSTer/tests/iie/fixtures/experiments/card-keyboard-recovery/control-5-48.json) |
| CODE 6 | [pass](../../../../MacLC_MiSTer/tests/iie/fixtures/experiments/card-keyboard-recovery/results-6-48.json) | [rejected](../../../../MacLC_MiSTer/tests/iie/fixtures/experiments/card-keyboard-recovery/control-6-48.json) |

The test-only 18-byte overlay at `$FB65` executes `LDA $C000`, `STA $0200`,
`BIT $C010`, `LDA $C000`, `STA $0201`, then `JMP $FB65`. A bench-controlled
boundary release permits this sequence once after host transaction 70.
The consumer reads `$D5`, completes one `$C010` read, then reads `$55`.
Native RAM samples, both keyboard reads, the completed clear access and the
six-instruction tail are checked. Entry registers match the original second
RTI; X/Y/S remain unchanged and the bench retains the resulting A/P for later
boundary checks.

The overlay uses an experiment-local image. Its ledger records original and
replacement bytes plus base, consumer-image and decoded firmware hashes.
The original firmware resource and shared baseline image retain their pinned
hashes. This is a synthetic consumer, not continued original monitor input.

The fourth event queues `$41` while live status is `$80`. After CPU consumption,
the seventh event reads status zero, drains entry 31 through original `$2480`,
queues `$42` at entry 0 and drains it through original `$25F4`. Both indices
finish at 1. Full A5 worlds, queued snapshots, pixels, driver/CODE 1 and
conversion buffers match. Exactly three keyboard write pulses occur: bench
seed `$D5`, original drain `$41`, original drain `$42`.

Each positive forwards 111 checked host transactions. All seven VBL/timer
pairs, both pixel-gated ACKs, both card RTIs, physical memory comparisons and
drained accounting pass: 18,075 CPU completions, 1,390 writes and 19,347 backend
operations. Native contention and paced CPU completion checks remain active.

Controls suppress only the candidate's strobe-clear effect during the consumer.
The same two keyboard reads and one clear access complete, but both samples
remain `$D5`. The seventh event's live status read returns `$80`; it is rejected
after transaction 104, before the host drain receives a response or any event
write is forwarded. All seven callback pairs and both ACKs precede rejection;
controls do not claim a drained finish.

Host-write strobe semantics remain unqualified: this candidate stores the host
byte unchanged, so `$41/$42` do not set busy. Automatic strobe creation, CPU
consumption of those events, `$C010` writes and normal monitor keyboard service
remain open. Real OS events/timing are still modeled. Production RTL, MacLC and
sys are unchanged; no Quartus build was run. Inputs and captures are hashed in
the results; generated files remain under ignored
`local/experiments/card-keyboard-recovery/`.

```powershell
& 'C:/Users/Elle/.cache/codex-runtimes/codex-primary-runtime/dependencies/python/python.exe' -B ../MacLC_MiSTer/tests/iie/fixtures/experiments/card-keyboard-recovery/run.py --driver 5
```

Use `--driver 6` or `--control` for the other bounded cases.
