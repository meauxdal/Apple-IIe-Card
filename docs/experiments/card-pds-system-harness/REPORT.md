# PDS-to-card RTL experiment

2026-10-23. [card_pds_candidate.sv](../../../../MacLC_MiSTer/tests/iie/fixtures/experiments/card-pds-system-harness/card_pds_candidate.sv) connects the existing
PDS adapter to host registers, actual archived WDC CPU, candidate trap service
and shared-memory arbiter. Six simulations pass using both original forks and
three committed-memory delay settings. No MacLC/sys source or guest bytes are
modified; this is a same-clock experimental assembly.

## Verified path

[run.py](../../../../MacLC_MiSTer/tests/iie/fixtures/experiments/card-pds-system-harness/run.py) consumes the existing card-system stimulus and expected memory
files. Each contains 1325 host transactions: original uploads/reset setup and
139 transactions from original Conf diagnostic execution in MAME. The test
drives AS, UDS, LDS, R/W, FC, address and data through the PDS adapter, rather
than bypassing it with normalized register transactions.

Every transaction rotates through the candidate aliases 80000000, 80E00000 and
00E00000. Byte offsets select upper/lower strobes on the corresponding even bus
address; words select both. FC1/FC5 alternate. Claim appears with AS before
strobes, no request appears without strobes, and held AS for 3..7 clocks after
DTACK creates no duplicate request. Read data and DTACK stay stable until AS
release. One clock with AS high rearms the adapter.

Every run compares all read values, all 39 captures against measured MAME
diagnostic results, and all 256 KiB of final memory. The capture digest is
77f7eb7ce43f16cb5d66b8491b8c1783e21a0259ee4551c784e6dbe8e1e45246.
The CPU completes 250 cycles and stops before the NOP/IRQ sequence at $202F.
Each run records 2580 backend operations and 1192 committed word stores.
[results.json](../../../../MacLC_MiSTer/tests/iie/fixtures/experiments/card-pds-system-harness/results.json) records hashes and the 111473/119075/127250-clock
run totals. Memory acceptance and completion are delayed; writes change the
memory model only at completion.

Five nonclaimed cycles test a native window, alias endpoints, odd bus addresses
and FC7 interrupt acknowledge. Claim, DTACK and error stay inactive and no
register request is issued. This establishes the card's lack of participation;
the actual MacLC native response mux is not instantiated here.

A claimed unsupported +22 read reaches the host once and returns adapter error
with DTACK withheld. Error remains exposed while AS is low. This wrapper does
not drive a Macintosh BERR signal or invent an error timeout; the eventual
MacLC hookup must choose the bus-error policy explicitly. FC7 and malformed
odd-address cycles are unclaimed, not acknowledged as register errors.

One additional accepted word stream read is interrupted by host reset. It
drains both memory lane reads and the host response, increments index once,
produces no DTACK and rearms after AS high. Original uploads then reset the
stream index normally. Host reset resets only the PDS adapter; the accepted
host/backend transaction remains alive. System cold reset must flush the card
and external backend together. Card CPU reset still follows candidate register
commands; it is not silently coupled to the PDS adapter's host-reset input.

## Limits and reproduction

All clocks are simulated as one clock; no asynchronous LC capture, CDC, real
1.02/1.9 MHz schedule, native SDRAM wiring, Quartus fit or hardware boot is
validated. Aliases, word lanes, memory mapping, statuses, trap release and
synthetic read replies retain the hypotheses documented by the component
reports. The WDC CPU sources remain ignored with unresolved reuse permission.

Verilator `-Wall` passes with explicit DECLFILENAME, PINCONNECTEMPTY and
UNUSEDSIGNAL exclusions for existing experimental dependencies and a uniform
timescale. All remaining warnings are fatal.

The existing card-system harness must have generated its local stimulus and
expected images first; missing resources are reported directly.

```powershell
& 'C:/Users/Elle/.cache/codex-runtimes/codex-primary-runtime/dependencies/python/python.exe' -B ../MacLC_MiSTer/tests/iie/fixtures/experiments/card-pds-system-harness/run.py
```
