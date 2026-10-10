# Live service-4 rendering and return

2026-10-25. Original Startup 2.2.1 CODE 5/6 now render the live service-4 cache
update in mode-zero lores, ACK the card and complete its second RTI. Both the
4-bit indexed and 1-bit framebuffer outputs match independent pixel images.
This is a bounded mode case with transplanted initializer snapshots, not normal
Startup or a complete Macintosh display implementation.

[prepare.py](../../../../MacLC_MiSTer/tests/iie/fixtures/experiments/card-service4-render/prepare.py) extends the pinned service-4 cache experiment in a
separate directory. It checks and loads original-execution snapshots from the
[initializer](../card-display-init/REPORT.md) and the final host mode word from
the [five display switches](../card-display-switches/REPORT.md). Original `$07AE`
normalizes mode zero and takes the unchanged-mode return before the original
mask prefix and runtime dispatch. Mode changes and their cache/mask setup do
not execute. Initializer tables are retained; original resources are checked
before overlay. No original guest file is modified.

The real ID4 report drives the original handler's 168-byte source transform and
cache transfer. Original renderer `$0A7E` dispatches to CODE 5 `$4360` or CODE 6
`$4146`, clearing and drawing 160 visible dirty cells. Eight memory-hole entries
remain dirty. The original handler then sets A5-`$892=9` and requests its ACK.

[run.py](../../../../MacLC_MiSTer/tests/iie/fixtures/experiments/card-service4-render/run.py) intercepts that request before forwarding it to RTL. It checks
every byte of the 640x480 framebuffer and 64-byte guards on both ends. An
independent Apple II row/column mapping selects the visible source bytes; each
cell becomes 14x16 pixels using the original fixed color-index or monochrome
pattern tables. Original table bytes are checked against the oracle constants.
This compares stored pixel indices/bits, not a recovered RGB CLUT or video output.
All untouched pixels retain the seeded `$5A` pattern.

Before ACK, the full 23,625-byte A5 world and complete mutated driver resource
must match expected images. Allowed code changes are the initializer's HGR
table and the handler's source-field OR `$80`. The original trace checks all
168 source writes, 160 dirty clears and 160 cell-renderer calls. Only after
these checks pass does the transactor forward the original second ACK.

Both positive runs finish with the host at polling PC `$20281C`, SP=`$3F0000`.
The card completes its second NMI/RTI with A/X/Y, flags and stack restored and
stops before the next opcode at `$FB65`. The candidate stop is qualified by two
completed receiver returns so it cannot block pending NMI entry at that address.
At fast pacing, 2 ns phase, each run has 18,052 CPU completions, 1,388 physical
RAM writes and 19,325 backend operations. All eight captures are accounted for;
none remains held. Native-memory contention, drain, exact-once, transport and
the independent 960 main/960 auxiliary text-cell checks remain active.

The negative control moves the injected destination by one byte. The independent
pixel comparison rejects it after 15 forwarded transactions; the second ACK
never reaches RTL. Card/binding Verilator `-Wall` passes with inherited
exclusions. [results.json](../../../../MacLC_MiSTer/tests/iie/fixtures/experiments/card-service4-render/results.json) records source and output hashes.

The initializer's absent-resource response, snapshot transplant, injected
geometry/CODE/A5/stack, zero sound volume, harness-serviced earlier switches,
candidate ROM/slot routing and poll-admission barrier remain model boundaries.
Normal upload, live initialization ordering, mode-change setup, text/hires/mixed
renderers, physical display routing and the hardware freeze remain open. No
MacLC, upstream sys, CPU source or Quartus changes were made.

Next: qualify populated mode changes and the text/hires renderer paths, then
replace the snapshot boundary with continuous original initialization.

```powershell
& 'C:/Users/Elle/.cache/codex-runtimes/codex-primary-runtime/dependencies/python/python.exe' -B ../MacLC_MiSTer/tests/iie/fixtures/experiments/card-service4-render/run.py
```
