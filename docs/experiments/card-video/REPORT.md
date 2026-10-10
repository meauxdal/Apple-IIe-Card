# Card display trap decode

2026-10-24. [card_trap_decode.sv](../../../../MacLC_MiSTer/tests/iie/fixtures/experiments/card-video/card_trap_decode.sv) implements the documented
display-write and I/O access eligibility from Apple IIe Technical Note 10 for
Startup 1.0. It is separate from the frozen diagnostic candidates, which match
only four display addresses. No MacLC, sys, original guest or archived sources
are changed.

The component covers both text/lores and HiRes pages, main/aux qualification,
80COL, the auxiliary full-graphics exclusion, double HiRes, screen holes, and
slot-6 motor suppression of display writes. Motor state does not suppress I/O
traps. Invalid transactions and display reads never request a display trap.
I/O reads and writes follow the complete documented table.

[run.py](../../../../MacLC_MiSTer/tests/iie/fixtures/experiments/card-video/run.py) passes 14 mode profiles, each sweeping all 65,536 addresses,
both banks and both directions: 3,670,016 valid classifications and the same
number of invalid-transaction checks. Expected address sets enumerate visible
120-byte blocks separately from the RTL bit comparisons. The profiles cover
both pages, both display classes, independent text/HiRes pages, auxiliary mode
restrictions, disabled display and motor-on I/O. Verilator `--lint-only -Wall`
passes without exclusions. [results.json](../../../../MacLC_MiSTer/tests/iie/fixtures/experiments/card-video/results.json) records the inputs,
expected-set hashes and per-profile counts.

The evidence is the [architecture capsule](../../research/card-architecture/REPORT.md)
and [trap model](../trap-model/REPORT.md), which inspected the original note.
The note describes Macintosh host display service; it does not establish a
separate card raster engine. Screen holes retain the prior model's literal
low-seven-bit $78-$7F interpretation, including HiRes; silicon behavior is
unverified. Later Startup versions are not qualified by this test.

The caller supplies resolved active pages and the selected physical bank.
This module does not decode PAGE2/80STORE, mixed-mode row visibility or mode
transitions. Independent inputs permit combinations that are not valid hardware
modes; the tests establish eligibility for those inputs, not mode legality.
The outputs classify accesses only: they do not capture requests, encode PDS
status, commit writes, release the CPU or render pixels. Original host redraw,
VRAM layout, palette/mode setup and live integration remain open. No Quartus
build or hardware validation is claimed.

```powershell
& 'C:/Users/Elle/.cache/codex-runtimes/codex-primary-runtime/dependencies/python/python.exe' -B ../MacLC_MiSTer/tests/iie/fixtures/experiments/card-video/run.py
```
