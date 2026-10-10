# Live keyboard arrival and CPU write-clear

2026-10-28. Original CODE 5/6 character writes now create busy strobes in an
isolated card candidate. A synthetic card CPU consumer reads and clears each
character through a completed `$C010` write. Both drivers pass with native
memory contention; missing-clear controls reject the next host drain.

| Driver | Host arrival and CPU consumption | Missing-clear control |
| --- | --- | --- |
| CODE 5 | [pass](../../../../MacLC_MiSTer/tests/iie/fixtures/experiments/card-keyboard-arrival/results-5-48.json) | [rejected](../../../../MacLC_MiSTer/tests/iie/fixtures/experiments/card-keyboard-arrival/control-5-48.json) |
| CODE 6 | [pass](../../../../MacLC_MiSTer/tests/iie/fixtures/experiments/card-keyboard-arrival/results-6-48.json) | [rejected](../../../../MacLC_MiSTer/tests/iie/fixtures/experiments/card-keyboard-arrival/control-6-48.json) |

This derives from [keyboard recovery](../card-keyboard-recovery/REPORT.md),
with the [strobe candidate's](../card-keyboard-strobe/REPORT.md) software-derived
behavior applied locally: host writes store `{1, character[6:0]}`; completed
`$C010` accesses clear bit 7 in either direction. Original firmware contains
both `STA $C010` and `BIT $C010`; physical behavior remains unmeasured.

The original fourth event queues `$41` while the bench-seeded latch is busy
`$D5`. After transaction 70 the CPU executes an experiment-local 18-byte
`LDA $C000; STA $0200; STA $C010; LDA $C000; STA $0201; JMP $FB65`
overlay once and reads `$D5`, then `$55`.

During the seventh event, original `$2480` sees ready and sends queued `$41`
to PDS offset `$18`. RTL checks the unchanged low host byte, one side-effect
pulse and the resulting busy latch `$C1`. Before releasing that transaction's
response, the bench runs the same CPU consumer and checks samples `$C1/$41`,
exactly two completed keyboard reads and one completed `$C010` write. Original
host code then queues `$42`, sees ready in `$25F4`, sends `$42` and repeats the
CPU checks with `$C2/$42`. Both queue indices finish at 1.

Consumption is deliberately scheduled between each accepted host write and its
response release. This bounds the test without changing original host code or
forcing another callback. It does not qualify asynchronous consumption timing,
a busy second drain deferred to a later callback, or normal monitor input.

Each positive forwards 111 checked PDS transactions and exactly three keyboard
write pulses, including the seed. All seven VBL/timer pairs, both pixel-gated
ACKs, both RTIs, full host-world/framebuffer/code/cache comparisons and drained
native accounting pass: 18,121 CPU completions, 1,394 writes and 19,391 backend
operations. Every synthetic consumer checks entry context, unchanged X/Y/S,
the two physical RAM samples and return to the held `$FB65` boundary.

Controls preserve seed consumption but suppress clear after the first real
host arrival. The CPU still completes its `$C010` write and reads `$C1/$C1`.
The next original status read returns `$80` at transaction 106. The runner
rejects it before releasing that response: only `$41` has been forwarded,
`$42` remains queued and no drained finish is claimed. Both ACKs and all seven
callback pairs precede rejection.

The overlay ledger records replacement/original bytes and image hashes. Shared
baseline and original firmware hashes remain unchanged. Host/clear collision
priority, eight-bit payloads, real OS timing, frontend reset policy and physical
PDS wiring remain unqualified. Production RTL, MacLC and sys are unchanged;
no Quartus build was run. Generated files are isolated under ignored
`local/experiments/card-keyboard-arrival/`.

```powershell
& 'C:/Users/Elle/.cache/codex-runtimes/codex-primary-runtime/dependencies/python/python.exe' -B ../MacLC_MiSTer/tests/iie/fixtures/experiments/card-keyboard-arrival/run.py --driver 5
```

Use `--driver 6` or `--control` for the other bounded cases.
