# Original VBL callback and polling admission

2026-10-26. Original CODE 1 now installs its VBL callback after the live
reload/service-4 sequence. Seven injected callback deliveries drive original
CODE 5/6 polling admission on calls 4 and 7. No event handler is executed.

| Driver | Ordinary characters | Alternate characters | Missing-flag control |
| --- | --- | --- | --- |
| CODE 5 | [pass](../../../../MacLC_MiSTer/tests/iie/fixtures/experiments/card-vbl-admission/results-5-48.json) | [pass](../../../../MacLC_MiSTer/tests/iie/fixtures/experiments/card-vbl-admission/results-5-c8.json) | [rejected](../../../../MacLC_MiSTer/tests/iie/fixtures/experiments/card-vbl-admission/control-5-48.json) |
| CODE 6 | [pass](../../../../MacLC_MiSTer/tests/iie/fixtures/experiments/card-vbl-admission/results-6-48.json) | [pass](../../../../MacLC_MiSTer/tests/iie/fixtures/experiments/card-vbl-admission/results-6-c8.json) | [rejected](../../../../MacLC_MiSTer/tests/iie/fixtures/experiments/card-vbl-admission/control-6-48.json) |

Original `$42BC/$42BE` stores the saved A5 world. Original `$485A` initializes
the cadence counter to 3, clears the pending word and installs callback
`$48AE` plus timer `$489A`. VInstall and InsTime captures check actual A0/D0
arguments and the complete installed world. Their queue operations are modeled.
Each delivery reads the callback address from that installed task record.

The callback counter follows 2,1,0,2,1,0,2. Its negative transition sets the
low byte of A5-`$8AC` to `$FF`; this first occurs on call 4, then every three
calls. Each delivery reloads the VBL count to 1 and invokes modeled PrimeTime
with the original timer record and D0=4. Full-world, saved-register and stack
checks pass after every callback. Eight device countdowns are explicitly zero.

The initial fixture seeds card control `$EA` and index `$BEEF` after the
second card RTI. The first callback clears control bit 6 to `$AA`; subsequent
callbacks retain `$AA`. Each original save/restore sequence reads and writes
index `$BEEF` and takes the set-bit-3 control branch. All operations pass
through live PDS. Original polling reads idle status zero, then either waits
at `$2832` or consumes the pending word and increments A5-`$8BC`, stopping at
`$2846` before event processing. Only calls 4 and 7 take that admission path.

Positive cases check 83 forwarded transactions, both earlier card RTIs and
the original drained native-memory accounting. Retained framebuffer, driver
code, CODE 1 and converted buffers match the pre-scheduler captures. The
controls skip only the fourth callback's original flag-setting instruction.
Its complete world matches that precise fault; the expected flag check
rejects the first poll request for that callback after 55 transactions.
Both card ACKs have already completed; controls do not claim a drained finish.

This establishes a bounded scheduling path, not timed text flashing. The
inspected CODE 5 text path uses fixed `$F3333333/$3333333F` masks at
`$3F56/$3F80`; the glyph-bank byte remains settings-derived. No temporal flash
producer is established here. Real VBL/Time Manager scheduling, timer callback
delivery, active device countdowns, event processing, task removal and full
Startup remain open. Display/settings/resource/UI fixtures are inherited.
Production RTL, MacLC and sys are unchanged; no Quartus build was run.

Inputs and captures are hashed in the results. Generated files remain under
ignored `local/experiments/card-vbl-admission/`. Run one bounded case:

```powershell
& 'C:/Users/Elle/.cache/codex-runtimes/codex-primary-runtime/dependencies/python/python.exe' -B ../MacLC_MiSTer/tests/iie/fixtures/experiments/card-vbl-admission/run.py --driver 5
```

Use `--driver 6`, `--alternate` or `--control` for the remaining cases.
