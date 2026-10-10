# Interactive RTL host service

2026-10-23. [card_rtl_service.sv](../../../../MacLC_MiSTer/tests/iie/fixtures/experiments/card-rtl-service/card_rtl_service.sv) exposes the complete
experimental card platform to a blocking stdin/stdout transport. It drives
actual PDS strobes through the host registers, WDC CPU, CDC mailbox, native
adapter and unchanged MacLC SDRAM controller with a command-level memory model.
The service does not contain a diagnostic status queue.

## Protocol

[prepare.py](../../../../MacLC_MiSTer/tests/iie/fixtures/experiments/card-rtl-service/prepare.py) resolves the twelve platform QIP source paths and
compiles `local/experiments/card-rtl-service/service.vvp`. Launch it using WSL
`vvp` with `+image=<wordhex>` and `+dump=<wordhex>` absolute WSL paths. The image
contains 131072 little-endian 16-bit words representing the full 256 KiB
candidate store. Loading this snapshot bypasses upload transactions only for
this service run; earlier RTL tests separately execute the original uploads.

After quiescent controller initialization and coordinated cold reset, four PDS
writes set index=$4000, control=0, mask=$FC and command=$80. The service prints
`READY` and flushes stdout. Each input line contains five decimal integers:

```text
sequence write width offset value
```

Sequences start at 1 and advance once per completed request. Write is 0/1,
width is 8/16, byte offsets are base-relative and word offsets must be even.
Byte values are right-justified. Output markers are:

```text
CAP status_hex address_hex write_decimal data_hex
REPLY sequence_decimal value_decimal
STOP sequence_decimal pc_hex
ERROR reason [details]
```

All markers are flushed immediately. CAP records real captured CPU accesses.
REPLY echoes a write's value or returns the read value. Once the CPU reaches
$202F, the next byte status read at +01 drains the backend, dumps all card
memory, prints STOP and exits. Unsupported requests and candidate faults print
ERROR and exit. Early stdin EOF exits. Icarus may also print its normal finish
line; consumers should select the defined markers.

The service advances 600 system cycles before each request, rotates the three
candidate PDS aliases, and holds AS after completion. Blocking stdin pauses
all simulated clocks between calls. This scheduling is an arbitrary service
policy; neither wall time nor the simulated request gaps establish historical
host/card timing. There is no competing host/floppy traffic in this service;
the standalone platform tests cover that separately.

## Verification

[test_service.py](../../../../MacLC_MiSTer/tests/iie/fixtures/experiments/card-rtl-service/test_service.py) tests a genuinely interactive two-request
pipe through Windows Python/WSL, including first-line flushing and early EOF.
It then replays all 139 recorded original-host diagnostic transactions,
checking every reply and all 39 captures. Request 140 receives STOP at $202F.
The dumped 256 KiB matches the independently checked platform memory exactly:
SHA256 0c3b81523f6684bc0e121de389b20c2aafb6ecaeaf66484f81ac8637b5114420.
Invalid sequence and unsupported-register error paths also pass.

[prepare-results.json](../../../../MacLC_MiSTer/tests/iie/fixtures/experiments/card-rtl-service/prepare-results.json) records source hashes, including
QIP dependencies and unchanged external SDRAM RTL. Full service lint permits
exactly the two existing SDRAM width warnings; any additional warning fails
preparation. [test-results.json](../../../../MacLC_MiSTer/tests/iie/fixtures/experiments/card-rtl-service/test-results.json) records test and snapshot
hashes. Original guest assets and CPU sources remain ignored; CPU reuse
permission remains unresolved.

This test replays a recorded host trace. It does not itself execute original
Macintosh code; the MAME transport is a separate caller. Physical mapping,
Gemini semantics, silicon timing, CDC timing constraints and complete card
behavior retain the documented experimental limits. No guest instructions,
MacLC/sys sources or physical pin wiring are modified.

```powershell
& 'C:/Users/Elle/.cache/codex-runtimes/codex-primary-runtime/dependencies/python/python.exe' -B ../MacLC_MiSTer/tests/iie/fixtures/experiments/card-rtl-service/prepare.py
& 'C:/Users/Elle/.cache/codex-runtimes/codex-primary-runtime/dependencies/python/python.exe' -B ../MacLC_MiSTer/tests/iie/fixtures/experiments/card-rtl-service/test_service.py
```
