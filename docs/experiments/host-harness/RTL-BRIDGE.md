# Original Startup driving live RTL

2026-10-23. Unmodified LC ROM and installed Startup 2.2.2d1 execute through
139 diagnostic transactions against the assembled RTL platform. The actual
archived WDC CPU produces all 39 expected captures and stops at $202F before
the unsupported NOP/interrupt path. Independent comparison passes every byte
of final 256 KiB memory. [rtl-bridge-results.json](../../../../MacLC_MiSTer/tests/iie/fixtures/experiments/host-harness/rtl-bridge-results.json)
records the measured run and hashes.

## Boundary and limits

The existing Lua register adapter still handles ROM discovery and the 787650
Startup prelude transactions. At the first diagnostic poll it transfers its
complete candidate memory and control state to the RTL service. The RTL runs
PDS strobes, host registers, WDC CPU, shared memory, two clock-domain mailboxes,
native ownership and the unchanged MacLC SDRAM controller with a command-level
chip model. No py65 processor supplies responses in this run. Original upload
transactions are tested separately against RTL by the host/system harnesses;
the live run imports the prelude's exact memory snapshot.

The persistent service returns values produced by RTL, with one outstanding
host transaction and explicit stop/error replies. There is no diagnostic
success queue, guest patch or physical hardware execution. Blocking stdin
pauses simulated time between requests, and the service advances 600 system
cycles before each PDS access. This tests software ordering and transaction
semantics, not historical CPU speed, bus timing or real-time cosimulation.
Register aliases, bank mapping, trap/release rules and synthetic $A5 replies
remain the explicit candidate assumptions of the component reports.

The analyzer reconstructs the complete ROM probe/prelude and exact handoff,
compares every live diagnostic transaction with the independent software
contract, checks capture address/direction/data, verifies compiled RTL source
hashes, and compares final physical memory. It accounts for the measured WDC
SP=$FD versus py65's SP=$FF; only the expected stack locations differ.
Startup does not complete Conf or boot Apple II software in this run.

## Isolated IRQ extension

`rtl-irq-bridge-01` executes the same original host against the separately
compiled [IRQ candidate](../card-irq-system/REPORT.md). It passes Conf's actual
IRQ helper, completes 155 diagnostic transactions and 42 captures, then stops
at `$203A` before JSR `$2058`. The original first 139 transactions and 39
captures match the frozen baseline. The three new CPU reports are 2, 0 and 1.

`analyze_irq_bridge.py` checks the recovered helper's ACK, WAIT and command
RMW order against observed bus values, the caller's control-bit change, final
capture data, source/generated hashes and all 256 KiB of memory. Three checked
interrupt stack bytes and `$200A=1` are the only additional memory effects.
[irq-bridge-results.json](../../../../MacLC_MiSTer/tests/iie/fixtures/experiments/host-harness/irq-bridge-results.json) records the measured result.
This extends the live software proof; generic opcode `$02` NMI interception,
interrupt firmware overlay and command bit 5 remain explicit hypotheses.
The original baseline executable and boundary remain independently testable.

```powershell
& $py -B ../MacLC_MiSTer/tests/iie/fixtures/experiments/card-irq-service/prepare.py
& ../MacLC_MiSTer/tests/iie/fixtures/experiments/host-harness/execute.ps1 -RunName rtl-irq-bridge-02 -IRQBridge
& $py -B ../MacLC_MiSTer/tests/iie/fixtures/experiments/host-harness/analyze_irq_bridge.py --run rtl-irq-bridge-02 --output ../MacLC_MiSTer/tests/iie/fixtures/experiments/host-harness/irq-bridge-results.json
```

## Reproduction

The measured run is `rtl-bridge-01`. Source HDA SHA256 remains unchanged:
`5e6b04f58dcf631748baf655d0f5d398d6ecb6729f42226f00dfd378c15f2e60`.
Raw traces, dumps, compiled simulation and guest bytes remain under ignored
`local/`. Prepare requires the already extracted, hash-checked local CPU sources.
Choose a new run name when repeating:

```powershell
$py = 'C:/Users/Elle/.cache/codex-runtimes/codex-primary-runtime/dependencies/python/python.exe'
& $py -B ../MacLC_MiSTer/tests/iie/fixtures/experiments/card-rtl-service/prepare.py
& $py -B ../MacLC_MiSTer/tests/iie/fixtures/experiments/host-harness/test_rtl_bridge_server.py
& ../MacLC_MiSTer/tests/iie/fixtures/experiments/host-harness/execute.ps1 -RunName rtl-bridge-02 -RTLBridge
& $py -B ../MacLC_MiSTer/tests/iie/fixtures/experiments/host-harness/analyze_rtl_bridge.py --run rtl-bridge-02 --output ../MacLC_MiSTer/tests/iie/fixtures/experiments/host-harness/rtl-bridge-results.json
```

The runner uses a disposable disk copy, an 85-emulated-second MAME bound and
the existing file-service deadlines. The RTL service adds a cycle watchdog
and explicit unsupported-execution boundary. The original
[Python bridge](BRIDGE.md) remains independently reproducible.
