# Two-clock card platform

2026-10-23. The standalone platform now passes original-upload and diagnostic
traffic through PDS strobes, host registers, actual WDC CPU, shared-memory
arbiter, clock-domain mailboxes, native ownership and the unchanged MacLC
`rtl/sdram.v`. This prepares a source-complete integration endpoint; no MacLC
top level, MiSTer pins, sys files, guest bytes or Quartus build are changed.

## Verification

[run.py](../../../../MacLC_MiSTer/tests/iie/fixtures/experiments/card-platform/run.py) resolves every source in [card_platform.qip](../../../../MacLC_MiSTer/tests/iie/fixtures/experiments/card-platform/card_platform.qip),
checks all twelve files exist, and elaborates that exact closure with a testbench
and the external SDRAM controller. Original ignored CPU sources remain local;
their reuse permission is unresolved. [results.json](../../../../MacLC_MiSTer/tests/iie/fixtures/experiments/card-platform/results.json) records all
input hashes, including the QIP, generated stimulus/memory images and actual
controller source.

Four runs cover both original Startup forks at system/memory clock periods
14/10 ns and 22/10 ns, with system phase offsets 1 ns and 3 ns. These are
simulation ratios, not selected production frequencies. Each run passes:

- 1325 original upload/reset and measured diagnostic PDS transactions, rotating
  all three candidate aliases, upper/lower byte strobes, words and FC1/FC5.
- All read values, 39 captures matching the measured MAME contract, and all
  256 KiB of final memory. The unchanged capture digest is
  77f7eb7ce43f16cb5d66b8491b8c1783e21a0259ee4551c784e6dbe8e1e45246.
- 250 CPU cycles to $202F before NOP/IRQ, 2580 completed adapter operations and
  1192 physical SDRAM writes. Every native write ACK precedes its physical
  write; no adapter response precedes physical commit and native rearm.
- Held-AS deduplication, no-strobe waiting, five unclaimed cycles, unsupported
  +22 error without DTACK, and one accepted stream read drained across host
  reset without acknowledging the abandoned cycle.

Macintosh host reads and floppy-window reads compete periodically in the
memory domain while the actual controller performs refresh. Returned BEEF/CAFE
values remain private to their consumers. A separate system-domain floppy
requester alternates D00D/0DF0 addresses, changes its live address after mailbox
acceptance, and holds REQ/ACK for 2..8 system clocks. Returned data remains
stable and private during the hold. Completed requests equal physical floppy
reads exactly, rejecting duplicate requests or responses.

| System/memory period | Host reads | Floppy windows | Mailbox reads | Refreshes | Largest adapter latency |
| --- | ---: | ---: | ---: | ---: | ---: |
| 14/10 ns | 5112 | 1845 | 2564 | 699 | 48 memory clocks |
| 22/10 ns | 7131 | 2590 | 2463 | 977 | 45 memory clocks |

Both forks produce the same counts. These observed maxima describe the
scheduled simulation traffic; they are not admission or worst-case bounds.
Native address/data/write direction stay frozen through ownership and ACK
drain. No ACK reaches both clients. Final checks drain both mailboxes, native
ownership and the adapter before comparing memory.

Platform-only Verilator `-Wall` passes with explicit filename, intentionally
unconnected output and unused-signal exclusions and uniform timescale. Full
testbench lint has only the two existing width warnings in unchanged
`sdram.v:361,448`; the runner rejects any additional warning. Icarus executes
all four bounded runs.

## Integration limits

The controller is unchanged and modeled at its SDRAM command pins using BL=1,
CL=2 and behavioral `altddio_out`. This is not a physical SDRAM, FPGA timing,
metastability or JEDEC timing qualification. Clock-domain reset must be
coordinated and quiescent as required by the mailbox. The host-reset test
resets the PDS adapter while keeping accepted card/backend work alive; it does
not test arbitrary cold resets during an outstanding memory write.

Card memory uses the candidate reserved region at word address $540000; the
test allocates 128K words there. This does not prove the complete MacLC host
allocator reserves that region. Native host/window/private floppy addresses
are distinct test allocations.

PDS aliases, status encoding, firmware layout, trap release and synthetic read
replies retain the component hypotheses. Error is exposed without inventing a
BERR wire or timeout. FC7 and odd bus addresses remain unclaimed. Native MacLC
address decode, response muxing and actual host/card boot remain untested here.
Full interrupts, display generation, normal execution and the later diagnostic
body remain outside the $202F boundary.

The existing card-system harness must have generated its ignored stimulus and
expected-memory files first; missing resources fail directly.

```powershell
& 'C:/Users/Elle/.cache/codex-runtimes/codex-primary-runtime/dependencies/python/python.exe' -B ../MacLC_MiSTer/tests/iie/fixtures/experiments/card-platform/run.py
```
