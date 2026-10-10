# Original reload caller with live PDS

2026-10-26. Original CODE 1 selector 4 now reaches the CODE 5/6 settings
reload through the original initialized driver table. Bank 0 -> 1 -> 0
redraws pass while a real paced-card service report remains pending. Original
service 1 then ACKs, returns to polling and restores card execution through RTI
to the next service boundary at `$FB63`.

| Driver | Ordinary characters | Alternate characters | Wrong-entry control |
| --- | --- | --- | --- |
| CODE 5 | [pass](../../../../MacLC_MiSTer/tests/iie/fixtures/experiments/card-reload-caller/results-5-4a.json) | [pass](../../../../MacLC_MiSTer/tests/iie/fixtures/experiments/card-reload-caller/results-5-ca.json) | [rejected](../../../../MacLC_MiSTer/tests/iie/fixtures/experiments/card-reload-caller/control-5-4a.json) |
| CODE 6 | [pass](../../../../MacLC_MiSTer/tests/iie/fixtures/experiments/card-reload-caller/results-6-4a.json) | [pass](../../../../MacLC_MiSTer/tests/iie/fixtures/experiments/card-reload-caller/results-6-ca.json) | [rejected](../../../../MacLC_MiSTer/tests/iie/fixtures/experiments/card-reload-caller/control-6-4a.json) |

Original driver `$0040-$0048` replaces a poisoned A5-`$85A` pointer with the
resource base plus `$04`. Original CODE 1 `$49D8` with D1=`$04` selects `$49F2`,
which jumps to wrapper `$46E2`. Its indirect `JSR $1C(A0)` reaches resource
`+$20`, then `$0774`. This pointer offset is essential: wrapper `$477C` uses
`$20(A0)` and selects the different resource `+$24` entry.

Static original CODE 1 evidence also shows `$4DFA-$4DFE` installing `$49D8` as
a callback, and `$15E6-$15EC` calling `$46E2` when A5-`$11DE` is nonzero.
Callback installation, its upstream invocation and that flag path are not
executed here. The harness supplies selector 4, changed settings and a return
stack at each reload boundary.

[prepare.py](../../../../MacLC_MiSTer/tests/iie/fixtures/experiments/card-reload-caller/prepare.py) extends the pinned native-memory monitor bridge.
Before host execution, the bench seeds control `+$0D` with `$A1`. Original
`BFINS` reads that byte through actual PDS RTL and writes `$A2`, preserving
the upper six bits and installing profile 2. The two later reloads each read
and write `$A2`. All six control transactions preserve the pending `$C07D`
service-1 capture, status, data, capture count and CPU completion count.

The original reload marks both text caches dirty, resets the converted buffer
and renders. The independent font oracle checks all three full framebuffers
and guards before forwarding the original service-1 ACK. Complete A5 worlds,
code, settings, handles, converted buffers and guards, return PC/SP/A5/A6 and
all 32 bits of D3-D7/A2-A4 pass. Traces check the initializer, both selector
and indirect-call paths, all settings loads and 5,760 character draws.

Each positive case checks 11 concurrent host transactions. Original service 1
returns at `$20281C`, SP=`$3F0000`. The native-memory test retains 17,920 CPU
completions, 1,378 RAM writes, 19,194 backend operations, one restored RTI,
contention, exact-once accounting, full-memory transport and drained endpoint
checks. The independent main-text clear and auxiliary retention checks pass.

The controls change only a disposable driver's `+$20` jump to `$035A`, omitting
invalidation and rendering. The caller still returns and the bank word becomes
`$8000`, but pixels remain at bank 0. Both controls fail the bank-1 pixel oracle
after ten transactions, before any host ACK is forwarded.

Resource lock/unlock and BlockMove remain modeled. Settings, display geometry,
allocation, cached text, glyph construction and earlier monitor-switch service
remain fixtures. The PDS transactor does not qualify TG68 cycles or physical
routing. Callback invocation, live settings editing, continuous startup,
service-4 composition after reload, timed flashing and real QuickDraw remain
open. No production RTL, MacLC, sys, CPU or Quartus changes.

Each case takes roughly 10-20 seconds and records source/input/capture hashes.
Positive cases exit MAME normally; rejected controls terminate at the withheld
ACK. Captures stay under ignored `local/experiments/card-reload-caller/`.
Run one case with `--driver 5` or `--driver 6`; add `--alternate` or `--control`:

```powershell
& 'C:/Users/Elle/.cache/codex-runtimes/codex-primary-runtime/dependencies/python/python.exe' -B ../MacLC_MiSTer/tests/iie/fixtures/experiments/card-reload-caller/run.py --driver 5
```
