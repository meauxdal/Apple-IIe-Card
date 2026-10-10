# Live original driver service

This candidate connects the injected original Startup 2.2.1 Macintosh driver
subset to the paced monitor continuation through actual RTL PDS transactions.
The first service request is not acknowledged by a replacement host handler.

2026-10-24: [run.py](../../../../MacLC_MiSTer/tests/iie/fixtures/experiments/card-runtime-bridge/run.py) passes original CODE 5 and CODE 6 at fast pacing,
2 ns clock phase. Each reaches `$FB63` after 17,920 CPU completions, 1,378 RAM
writes and 19,194 backend operations, with seven captures. The 960 main-text
bytes clear to `$A0`; corresponding auxiliary bytes remain zero. All 256 KiB
pass transport comparison against completed CPU writes; this is not an
independent architectural RAM oracle. [results.json](../../../../MacLC_MiSTer/tests/iie/fixtures/experiments/card-runtime-bridge/results.json) records
source, loaded-code, capture, instruction and bus hashes.

Two bounded controls pass: changing the returned service ID from 1 to 0 selects
the original ID0 path and fails the ID1 trace check; redirecting the ACK from
`+$0C` to unsupported `+$19` produces the candidate fault while CPU and capture
remain at `$C07D`. Failed development-run logs remain local.

```powershell
& 'C:/Users/Elle/.cache/codex-runtimes/codex-primary-runtime/dependencies/python/python.exe' -B ../MacLC_MiSTer/tests/iie/fixtures/experiments/card-runtime-bridge/run.py
```

[prepare.py](../../../../MacLC_MiSTer/tests/iie/fixtures/experiments/card-runtime-bridge/prepare.py) copies the pinned monitor-resume bench and retains
its CPU, native SDRAM, contention, capture, exact-once, held-AS, register-return,
text-clear and full-memory transport checks. At the first `$C07D` report it
waits for five requests from the Macintosh. Each read reply is sampled from PDS
read data at DTACK. Original instructions in CODE 5 or CODE 6 read status,
address and service data, execute service 1 and issue the ACK.

The bridge transfers offsets, widths and values through the bench's PDS
transactor, which rotates candidate aliases and function codes. It does not
exercise TG68 bus cycles or qualify the Macintosh MMU/function-code mapping.

The Macintosh environment remains an injected subset: original CODE at
`$200000`, a zeroed A5 world at `$300000`, card pointer, stack and low-memory
`$0260=0`, with interrupts masked by SR=`$2700`. This selects the original
handler's silent return. Complete guest-loaded CODE hashes match the original
resources at injection. After its actual
RTL ACK, the host subset receives idle status zero so it can return to the
dispatch polling loop. This bounds host execution; further host service is
not modeled. The card continues through RTI and original monitor execution
to the next service opcode at `$FB63` (`$02,$04`), before that service executes.

The monitor-resume candidate's preload, selected Cx/slot3 mapping, initial
display-switch harness service and remaining I/O assumptions still apply.
This does not execute complete Startup, normal upload, nonzero-volume sound,
Macintosh rendering or service 4. It does not establish physical-card behavior.
No sys changes or Quartus build are involved.

The next boundary is original service 4, whose handler depends on display state
and the populated Macintosh A5 rendering/cache world. It changes resource-local
data and transfers bytes through the original driver. Extending it requires
those dependencies; an ACK alone would omit original behavior.
