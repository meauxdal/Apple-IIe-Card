# Original callback installation and invocation

2026-10-26. Original CODE 1 now installs the reload callback in a NetPrint
device descriptor. Original `CNmc` 6400 then invokes it after its alert path,
producing selector 4 without a harness-supplied selector or callback pointer.
Bank 0 -> 1 -> 0 pixels and live PDS control updates pass before service-1 ACK.

| Driver | Ordinary characters | Alternate characters | Wrong-entry control |
| --- | --- | --- | --- |
| CODE 5 | [pass](../../../../MacLC_MiSTer/tests/iie/fixtures/experiments/card-reload-callback/results-5-4a.json) | [pass](../../../../MacLC_MiSTer/tests/iie/fixtures/experiments/card-reload-callback/results-5-ca.json) | [rejected](../../../../MacLC_MiSTer/tests/iie/fixtures/experiments/card-reload-callback/control-5-4a.json) |
| CODE 6 | [pass](../../../../MacLC_MiSTer/tests/iie/fixtures/experiments/card-reload-callback/results-6-4a.json) | [pass](../../../../MacLC_MiSTer/tests/iie/fixtures/experiments/card-reload-callback/results-6-ca.json) | [rejected](../../../../MacLC_MiSTer/tests/iie/fixtures/experiments/card-reload-callback/control-6-4a.json) |

[resources.py](../../../../MacLC_MiSTer/tests/iie/fixtures/experiments/card-reload-callback/resources.py) extracts original `CNmc` 6400 and `ALRT` 6440
from the hash-checked 2.2.1 fork. Original CODE 1 `$4D62` requests the resource's
`$068D` descriptor size, finds its settings handle, stores `$49D8` at descriptor
`+$08` and calls the original device initializer. The allocator supplies guarded,
zeroed storage; the installer and device code populate it.

The harness enters original NetPrint `$0662`, which selects alert `$1928`.
Original CODE 1 loads and centers that alert resource. Original NetPrint then
sets D1=`$04` at `$0698`; `$03B2-$03BA` reads the installed callback pointer
and jumps through it. The checked selector sequence is `$09` during device
initialization, then `$07,$11,$12,$04` for each alert/reload. Original CODE 1
and the initialized display-driver table select `$0774` in CODE 5/6.

The complete descriptor and guards, centered alert bytes and guards, unchanged
device code, resource handles and settings are checked. Allocation, resource,
alert and callback-target argument captures pass. The three full framebuffer
oracles, A5 worlds, converted buffers, code checks and caller register/stack
checks remain active before ACK. Original service 1 then executes through live
PDS and returns to polling. Card RTI restores execution through `$FB63`; native
memory retains 17,920 CPU completions, 1,378 writes, 19,194 backend operations,
contention, exact-once, transport and drained-endpoint checks.

The controls redirect only a disposable display driver's reload entry to the
settings producer. Original callback invocation still returns with bank `$80`,
but unchanged pixels fail the bank-1 oracle after ten live transactions. No
host ACK is forwarded. Each positive case checks 11 live transactions.

NewPtrClear, GetResource, HNoPurge/HPurge, cursor visibility and Alert remain
modeled; Alert returns button 1. Device-init callback `$09`'s A5 `+$29A` routine
is modeled with a zero result. The active-device pointer is explicitly zero,
so callback `$11/$12` executes the original absent-device hook paths. Existing
settings lock/copy/unlock models remain. Settings changes, resource/slot
bindings, display/glyph fixtures and the NetPrint notification entry are
injected. Network/Chooser events, real UI, live settings editing, service 4
after reload and continuous startup remain open.

All four positive cases and both controls pass. Sources, inputs and captures
are hashed in the result files; generated files remain under ignored
`local/experiments/card-reload-callback/`. No production RTL, MacLC, sys, CPU
or Quartus changes. Run one bounded case with `--driver 5` or `--driver 6`;
add `--alternate` or `--control`:

```powershell
& 'C:/Users/Elle/.cache/codex-runtimes/codex-primary-runtime/dependencies/python/python.exe' -B ../MacLC_MiSTer/tests/iie/fixtures/experiments/card-reload-callback/run.py --driver 5
```
