# Isolated IRQ RTL service

2026-10-23. The recorded service checks pass through SYNC `$203A`, before JSR
`$2058`. [prepare-results.json](../../../../MacLC_MiSTer/tests/iie/fixtures/experiments/card-irq-service/prepare-results.json) pins the separate
executable and sources; [test-results.json](../../../../MacLC_MiSTer/tests/iie/fixtures/experiments/card-irq-service/test-results.json) records the
protocol test. This report uses those results without rerunning them.

`prepare.py` generates the [IRQ candidate](../card-irq-system/REPORT.md) and
service wrappers only under ignored `local/experiments/card-irq-service/`.
It compiles the actual WDC CPU, two-clock card platform and unchanged MacLC
SDRAM controller. The frozen baseline executable hash remains unchanged.
Verilator reports only the two expected controller `WIDTHEXPAND` warnings.

`test_service.py` imports the exact 256 KiB prelude snapshot, checks initial
status/vector reads and early EOF, replays 138 recorded original-host prefix
transactions, then drives the recovered Conf 200 helper's read, ACK, command
RMW and WAIT order against actual RTL responses. It observes 42 captures:
the first 39 match the prior trace and the final reports are 2, 0 and 1.
The service stops at `$203A`. The complete final memory dump matches the
expected image with only saved-return bytes `$01FB/$01FC` and counter
`$200A` adjusted from the prefix expectation.

This protocol test does not execute the original Macintosh program or test
upload; the snapshot supplies the prelude state. Separate
[live MAME evidence](../host-harness/RTL-BRIDGE.md) records 155 diagnostic
transactions with the original first 139 unchanged and an independent full
memory comparison. The blocking service pauses simulated clocks between
requests and advances 600 system cycles per request, so neither test proves
historical timing.

Generic SYNC opcode `$02` to NMI interception, temporary interrupt firmware
overlay, command bit 5 IRQ and Gemini register semantics remain hypotheses.
No live MacLC source, original CPU source or upstream sys is changed, and
these results do not establish safe integration or hardware accuracy.
