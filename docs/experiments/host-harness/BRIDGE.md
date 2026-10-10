# Original Startup diagnostic execution

2026-10-23. The original LC ROM and installed Startup 2.2.2d1 execute through
139 diagnostic transactions after the unchanged 787657 ROM-probe/prelude
transactions. The original uploaded diagnostic executes through keyboard and
vertical-blank reports, stopping at $202F before the unsupported NOP/IRQ path.
[bridge-results.json](../../../../MacLC_MiSTer/tests/iie/fixtures/experiments/host-harness/bridge-results.json) records hashes and capture details.

This is MAME host execution joined to the Python candidate CPU/card adapter.
It is not RTL, physical Gemini behavior, complete diagnostics or a bootable card.
The stream geometry, register aliases, status encoding, release semantics,
keyboard and vertical-blank controls retain the hypotheses in [REPORT.md](REPORT.md).

## Service boundary

The original Lua stream adapter handles discovery and the complete prelude.
At the first diagnostic status read it publishes all 256 KiB of candidate
memory plus index, control and the observed reset/run writes. A persistent
Python service imports that state and runs the existing DiagnosticCard.
Each later Macintosh register transaction has one sequenced request/response.
CPU execution suspends at captures until the corresponding host action; no
status-success queue is supplied. Unknown operations stop the run explicitly.

The service uses atomically published files, one outstanding transaction,
a 10000-request limit and a 180-second wall-clock deadline. Lua bounds each
reply wait to 15 seconds. Neither file-service duration nor instruction-level
py65 execution establishes historical timing. There is no concurrent MAME/RTL
memory access: the Python store becomes authoritative at the handoff.

The original Conf ordering reaches all supported stages, including its immediate
ACK after the final display address read. That ACK must allow CPU execution to
reach the following report even without an intervening status poll. Diagnostics
produce 16 display writes and the keyboard reports $A0/$80/$20/$00, followed by
vertical-blank reports $80/$00. Conf requests another status sample at the
unsupported boundary; it receives no validated continuation or success result.

## Verification and reproduction

`test_bridge_server.py` checks the full-memory handoff size/state, actual original
diagnostic handshake, duplicate/out-of-order rejection and persistent transport.
`analyze_bridge.py` independently reconstructs the complete probe/prelude,
compares its ordered trace and handoff memory, replays every diagnostic
transaction, and reproduces the final unsupported request and CPU state.
The measured original HDA hash is unchanged:
`5e6b04f58dcf631748baf655d0f5d398d6ecb6729f42226f00dfd378c15f2e60`.
Original guest assets and raw traces stay ignored under `local/`.

From the repository root, choose a new run name:

```powershell
$py = 'C:/Users/Elle/.cache/codex-runtimes/codex-primary-runtime/dependencies/python/python.exe'
& $py -B ../MacLC_MiSTer/tests/iie/fixtures/experiments/host-harness/test_bridge_server.py
& ../MacLC_MiSTer/tests/iie/fixtures/experiments/host-harness/execute.ps1 -RunName diagnostic-bridge-02 -DiagnosticBridge
& $py -B ../MacLC_MiSTer/tests/iie/fixtures/experiments/host-harness/analyze_bridge.py --run diagnostic-bridge-02 --output ../MacLC_MiSTer/tests/iie/fixtures/experiments/host-harness/bridge-results.json
```

The measured run is `diagnostic-bridge-01`. Without `-DiagnosticBridge`, the
existing runner retains its original first-status-read stopping behavior.
