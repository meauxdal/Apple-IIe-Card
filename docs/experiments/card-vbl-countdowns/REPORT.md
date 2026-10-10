# Live VBL device countdowns

The installed original CODE 1 VBL now executes nonzero device countdowns,
expiration reloads and handler dispatch between the existing live PDS timer
handshakes. Both Macintosh drivers retain the original reload/render/service-4
checks, two card RTIs and fourth/then-every-third polling admission.

| Driver | Ordinary characters | Alternate characters | Missing callback |
| --- | --- | --- | --- |
| CODE 5 | [pass](../../../../MacLC_MiSTer/tests/iie/fixtures/experiments/card-vbl-countdowns/results-5-48.json) | [pass](../../../../MacLC_MiSTer/tests/iie/fixtures/experiments/card-vbl-countdowns/results-5-c8.json) | [detected](../../../../MacLC_MiSTer/tests/iie/fixtures/experiments/card-vbl-countdowns/control-5-48.json) |
| CODE 6 | [pass](../../../../MacLC_MiSTer/tests/iie/fixtures/experiments/card-vbl-countdowns/results-6-48.json) | [pass](../../../../MacLC_MiSTer/tests/iie/fixtures/experiments/card-vbl-countdowns/results-6-c8.json) | [detected](../../../../MacLC_MiSTer/tests/iie/fixtures/experiments/card-vbl-countdowns/control-6-48.json) |

Eight seeded countdowns are `0,1,2,3,4,7,$FFFF,$8000`, with reloads
`0,0,1,2,3,7,$FFFF,$8000`. Original `$48F6-$492C` probes all eight slots on
each of seven callbacks. Zero remains disabled, a one-shot expires once,
positive reloads repeat, and high-bit values decrement without expiring in
this interval. Complete host-world comparisons check every countdown and
reload word after each callback and subsequent timer/poll.

The thirteen expected handler calls have slot order `1 / 2 / 3,2 / 4,2 /
3,2 / 2 / 5,4,3,2`. Each checks D1's slot command, D2, A0, A3 and stack
address `$3DFFD0`. Synthetic handler entries at pointer `+$20` clobber D2/D3;
the original code restores the loop index and caller's saved registers.
Trace checks require exactly 56 countdown probes and exact callback order.
Full handler-buffer comparisons reject changes outside the six-byte stubs.

Positive cases forward 97 checked PDS transactions and retain all timer
delivery/control checks, full framebuffer/code/buffer comparisons and drained
native accounting: 18,052 CPU completions, 1,388 committed writes and 19,325
backend operations. Card memory still passes the full 256 KiB comparison.

Controls skip only original JSR `$4926-$4929` for slot 4 on callback 4.
The checked PC pair is `$284926->$28492A`; original CODE 1 is unchanged.
All countdown, reload, host-world, register, other-handler and fourth timer
checks still pass. The missing callback oracle rejects the fourth poll before
forwarding it, after 63 transactions. This is a verification failure, not
an error detected by original guest software; no drained control finish is
claimed.

Device table initialization and handler bodies are modeled. Actual device
installation, peripheral work and elapsed OS timing remain open. Callback
delivery, Resource Manager/UI and display initializer fixtures retain the
[timer experiment's](../card-timer-delivery/REPORT.md) limits. Production RTL,
MacLC and sys are unchanged; no Quartus build was run. Results pin input and
capture hashes; generated files remain under ignored
`local/experiments/card-vbl-countdowns/`.

```powershell
& 'C:/Users/Elle/.cache/codex-runtimes/codex-primary-runtime/dependencies/python/python.exe' -B ../MacLC_MiSTer/tests/iie/fixtures/experiments/card-vbl-countdowns/run.py --driver 5
```

Use `--driver 6`, `--alternate` or `--control` for the remaining cases.
