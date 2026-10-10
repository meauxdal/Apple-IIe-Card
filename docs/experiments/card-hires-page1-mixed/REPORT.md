# Live PAGE1 mixed hires and service-4 continuation

2026-10-26. This extends the frozen [live hires modes](../card-hires-live-modes/REPORT.md)
with PAGE1 mixed 40/80-column text in both original drivers. All four live
cases and the corrupted-pixel control pass. No production RTL, MacLC, sys,
CPU source or Quartus changes.

| Driver/composition | Mode | Original host with modeled PDS | Live RTL |
| --- | --- | --- | --- |
| CODE 5, mixed 40-column | `$24` | [pass](../../../../MacLC_MiSTer/tests/iie/fixtures/experiments/card-hires-page1-mixed/host-check-5-24.json) | [pass](../../../../MacLC_MiSTer/tests/iie/fixtures/experiments/card-hires-page1-mixed/results-5-24.json) |
| CODE 5, mixed 80-column | `$3C` | [pass](../../../../MacLC_MiSTer/tests/iie/fixtures/experiments/card-hires-page1-mixed/host-check-5-3c.json) | [pass](../../../../MacLC_MiSTer/tests/iie/fixtures/experiments/card-hires-page1-mixed/results-5-3c.json) |
| CODE 6, mixed 40-column | `$34` | [pass](../../../../MacLC_MiSTer/tests/iie/fixtures/experiments/card-hires-page1-mixed/host-check-6-34.json) | [pass](../../../../MacLC_MiSTer/tests/iie/fixtures/experiments/card-hires-page1-mixed/results-6-34.json) |
| CODE 6, mixed 80-column | `$3C` | [pass](../../../../MacLC_MiSTer/tests/iie/fixtures/experiments/card-hires-page1-mixed/host-check-6-3c.json) | [pass](../../../../MacLC_MiSTer/tests/iie/fixtures/experiments/card-hires-page1-mixed/results-6-3c.json) |

[prepare.py](../../../../MacLC_MiSTer/tests/iie/fixtures/experiments/card-hires-page1-mixed/prepare.py) seeds PAGE1 with the existing varied text fixture.
After the first service RTI, the original monitor clears main text; its
independent 960-cell check remains at the final boundary. Auxiliary cells are
checked as zero before injection and against the varied fixture at the final
boundary; the monitor does not clear the injected auxiliary bytes. The generated
bench retains full-memory transport, contention, exact-once and drain checks.
Guest instruction bytes are unchanged. The original service-4 handler updates
168 dirty/data pairs for main `$0650-$06F7`, including 80 visible cells in
text rows 20 and 21. Auxiliary text is unchanged.

[run.py](../../../../MacLC_MiSTer/tests/iie/fixtures/experiments/card-hires-page1-mixed/run.py) checks all 9,248 host transactions, including the three
service-4 mask reads. Both ACKs require complete framebuffer/guard, A5 world,
raw image, dirty-map, converted-buffer and code checks. The second snapshot
includes all 168 cache pairs and the 80 additional text draws. The renderer
also repeats its hires conversion scan and 160 graphics rows. With visible
dirty bits already clear, the second scan clears the delayed bit beyond each
converted row while preserving visible graphics. Both card RTIs, restored
registers/stack and the original host return remain required.

The [control](../../../../MacLC_MiSTer/tests/iie/fixtures/experiments/card-hires-page1-mixed/control-results.json) corrupts a visible service-4 pixel immediately
before the second snapshot. The pixel oracle rejects it after 9,247 checked
transactions with exactly one ACK forwarded. The first refresh and ACK pass.
All 163 distinct recorded input/output hashes verify across the five runs.
All four positive runs record MAME shutdown timeout after validated guest
return; pixel/world checks, both ACKs/RTIs and successful RTL drain pass.

Short preflight checks pass: Icarus compiles all four configurations and
binding Verilator `-Wall` passes with inherited exclusions. The text oracle
matches the four previously recorded original PAGE1 mixed framebuffers.
[check-host.py](../../../../MacLC_MiSTer/tests/iie/fixtures/experiments/card-hires-page1-mixed/check-host.py) executes original CODE 1/5/6 with modeled PDS
replies; all four cases pass both pixel/world snapshots and return at
`$20281C`, SP=`$3F0000`. Their recorded instruction traces confirm 168 cache
pair writes, 80 additional text draws and both graphics passes. These host
checks do not qualify live RTL, native memory or card RTIs.

[check-rtl.py](../../../../MacLC_MiSTer/tests/iie/fixtures/experiments/card-hires-page1-mixed/check-rtl.py) separately feeds precomputed transactions through
the actual PDS/native-memory RTL. The [CODE 5 mixed-40 check](../../../../MacLC_MiSTer/tests/iie/fixtures/experiments/card-hires-page1-mixed/rtl-check-5-24.json)
passes all 9,248 replies, both card RTIs, final main-text clearing, auxiliary
fixture retention and transport/drain checks. The live results above also
qualify concurrent host pixel checks and ACK gating for all four cases.

Geometry, allocation, mode, firmware, RAM fixtures, glyph construction and
runtime pause policy retain the parent boundaries. QuickDraw, physical
display routing, timed flashing and continuous initialization remain open.
Generated sources and captures stay under ignored
`local/experiments/card-hires-page1-mixed/`.

Run the four live cases and control sequentially, allowing about five to ten
minutes. The runner stops on the first failure:

```powershell
& ./../MacLC_MiSTer/tests/iie/fixtures/experiments/card-hires-page1-mixed/run-all.ps1
```
