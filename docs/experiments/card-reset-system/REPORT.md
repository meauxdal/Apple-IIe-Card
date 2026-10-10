# Deferred card CPU reset

2026-10-24. A separate generated candidate replaces the sampled card's
drained-only reset guard with deferred reset. Recognized commands latch a
pending request and their restart policy. New CPU and host-register requests
stop; an accepted CPU memory operation retains its response/completion path.
CPU, interrupt, banking and capture state reset only after the arbiter is idle
and the CPU response has completed. Native memory, ownership and mailboxes
remain alive throughout. Byte `$80` with mask `$FC` restarts; word `$0802`
leaves the CPU stopped until a later restart command.

This is a bounded integration policy for the recovered commands, not a claim
about Gemini reset timing. [prepare.py](../../../../MacLC_MiSTer/tests/iie/fixtures/experiments/card-reset-system/prepare.py) checks the sampled closure
against its recorded hashes and generates only its own ignored files. Earlier
candidates, guest assets, MacLC and sys remain unchanged.

## Verification

[run.py](../../../../MacLC_MiSTer/tests/iie/fixtures/experiments/card-reset-system/run.py) passes 36 runs: nine reset cases, both rate selections and
system clock phases 2/7 ns, using PDS strobes, actual WDC CPU, shared arbiter,
CDC mailboxes, native ownership and unchanged SDRAM controller. Cases cover:

- An accepted read/write before its request crosses into the memory domain.
- A native read in progress, including a byte write's merge read.
- A posted native write ACK before physical CAS.
- A committed write whose response has not returned to the CPU.
- A response held for the next CPU sampling tick.
- An unreleased `$C07D` trap with no accepted CPU memory operation.

Memory-clock pauses hold the requested stage while a real PDS reset command
arrives. The monitor checks the stage at the command side effect, not just at
test initiation. Held-response cases use an eightfold longer sampling interval
to leave room for that command; other cases use the nominal 1.02/1.9 MHz
schedule. These pauses and rates are test controls, not electrical timing tests.

Every accepted target completes once before reset. An unreleased trap completes
zero times. No new CPU work enters while pending; a following host status read
is backpressured during held-response drain and then receives the new reset
capture. Word reset stays stopped for twenty system clocks before a separate
restart. Replacing program bytes at that capture verifies that execution uses
fresh memory responses. The old instruction's subsequent store never occurs.

All runs compare all 256 KiB against independently constructed images, including
the committed target byte, its preserved neighbor and one fresh restart store.
Backend requests/replies, CPU requests/responses, physical writes, early ACKs
and reset commits match exactly. Host/floppy contention, refresh, private data,
held bus bundles and native rearm monitors remain active.

[regression.py](../../../../MacLC_MiSTer/tests/iie/fixtures/experiments/card-reset-system/regression.py) runs one original diagnostic case per invocation.
Fork 0 at normal rate and fork 1 at fast rate, both phase 2, pass through SYNC
`$2043`, retain all 62 ordered captures, 1,208 physical writes and full-memory
comparisons. Normal mode uses twenty extra empty-status polls; fast mode uses
none. This is two selected regressions, not the full diagnostic matrix.

[check_controls.py](../../../../MacLC_MiSTer/tests/iie/fixtures/experiments/card-reset-system/check_controls.py) rejects both deliberate faults: resetting
before drain and reopening CPU admission while reset is pending. Binding/card
Verilator `-Wall` passes with the existing filename/unused/unconnected exclusions.
Default-rate full-bench lint has only the two existing SDRAM width warnings;
its copy omits redundant nested defparams unsupported by Verilator 5.032.
All executions use Icarus. Results JSON files record outcomes and input hashes.

This resets the card CPU, not the SDRAM controller or complete MacLC system.
Cold reset, controller reinit, global producer admission and asynchronous pin
qualification remain separate work. No worst-case latency, hardware success,
full Startup, source reuse permission or physical timing is established.
No Quartus build was run.

```powershell
& 'C:/Users/Elle/.cache/codex-runtimes/codex-primary-runtime/dependencies/python/python.exe' -B ../MacLC_MiSTer/tests/iie/fixtures/experiments/card-reset-system/run.py --fast 0
& 'C:/Users/Elle/.cache/codex-runtimes/codex-primary-runtime/dependencies/python/python.exe' -B ../MacLC_MiSTer/tests/iie/fixtures/experiments/card-reset-system/run.py --fast 1
& 'C:/Users/Elle/.cache/codex-runtimes/codex-primary-runtime/dependencies/python/python.exe' -B ../MacLC_MiSTer/tests/iie/fixtures/experiments/card-reset-system/regression.py --fast 0 --fork 0
& 'C:/Users/Elle/.cache/codex-runtimes/codex-primary-runtime/dependencies/python/python.exe' -B ../MacLC_MiSTer/tests/iie/fixtures/experiments/card-reset-system/regression.py --fast 1 --fork 1
& 'C:/Users/Elle/.cache/codex-runtimes/codex-primary-runtime/dependencies/python/python.exe' -B ../MacLC_MiSTer/tests/iie/fixtures/experiments/card-reset-system/check_controls.py
```
