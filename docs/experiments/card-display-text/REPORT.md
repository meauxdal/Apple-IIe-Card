# Original 40-column PAGE2 text

2026-10-25. Original CODE 5/6 now render all 960 PAGE2 text cells using the
checked [modeled glyph snapshot](../card-display-glyph/REPORT.md). Both complete
services 1 and 4 against live card RTL/native memory, with whole framebuffer
and host-world comparisons before either ACK. Baseline:
`e7b93e713167b3fd596c4c8e3f3da48c94128002`.

[prepare.py](../../../../MacLC_MiSTer/tests/iie/fixtures/experiments/card-display-text/prepare.py) extends the isolated
[PAGE2 bridge](../card-display-page2/REPORT.md). It loads only the 4,096-byte
glyph region from the pinned snapshot, composes the checked initializer state,
and executes unchanged CODE 1 `$4300-$43CE` before host dispatch. That original
routine generates 256 four-byte and 256 eight-byte lookup entries. Independent
bit/pixel expansion checks both tables as part of the complete A5 world.
CODE 1 remains unchanged at both service boundaries.

The injected mode word is `$0042`: text, 40 columns, PAGE2, ordinary character
set. Original `$07AE` detects the change from mode zero, runs `$081A` and
refreshes all 1,024 page bytes through live indexed PDS/native memory. A separate
RAM fixture supplies `(index * 37 + (index // 256) * 11 + 61) & 255` at main
`$0800-$0BFF`, covering all 256 byte values in visible cells. It is installed
at the held first service-1 report, with no outstanding CPU memory operation.
The original runtime hold/resume and pending-report checks remain active.

This mode selects mask `$10/$13`, without the lores page-comparison expansion
to `$30/$33`. All visible dirty bits clear and 64 memory holes remain dirty.
The later service-4 report transforms its original 168-byte payload but leaves
the page-1 cache and displayed PAGE2 pixels unchanged under this mask. All
1,053 host transactions, including every returned page byte, are checked.

[run.py](../../../../MacLC_MiSTer/tests/iie/fixtures/experiments/card-display-text/run.py) independently maps Apple text bytes to characters and expands
the font-derived glyph rows into screen pixels. It does not use the driver's
character mapping or lookup tables to construct expected pixels. Both formats
double each seven-pixel glyph horizontally and each row vertically. CODE 5
uses black/white nibbles and shade `$3` for the fixed flashing-character
background; CODE 6 uses monochrome bits. Full 640x480 framebuffers and both
64-byte guards match at both ACK boundaries. The complete 23,625-byte A5 world,
unchanged glyphs, lookup tables and permitted driver mutations also match.
Trace checks count all 960 dirty clears and character-renderer calls.

Both positive runs at fast pacing, 2 ns phase have 18,052 CPU completions,
1,388 physical RAM writes and 20,349 backend operations. Both card RTIs restore
A/X/Y, flags and stack. The card stops before `$FB65`; the host returns to
polling at `$20281C`, SP=`$3F0000`. Inherited native contention, drain, exact-once,
transport and independent main/aux text-clear checks remain active. The
transport shadow is not an independent architectural RAM oracle. Card/binding
Verilator `-Wall` passes with inherited exclusions.

The negative control flips one pixel bit in the injected glyph for `@`.
The independent framebuffer oracle rejects the first rendered image after
1,045 forwarded transactions, with zero ACKs forwarded. Original guest code
and the expected glyph image remain unchanged. Evidence and input/output hashes
are in [CODE 5](../../../../MacLC_MiSTer/tests/iie/fixtures/experiments/card-display-text/results-5.json), [CODE 6](../../../../MacLC_MiSTer/tests/iie/fixtures/experiments/card-display-text/results-6.json) and
[control](../../../../MacLC_MiSTer/tests/iie/fixtures/experiments/card-display-text/control-results.json). Guest assets and emulator outputs remain in
ignored `local/experiments/card-display-text/`.

QuickDraw drawing remains modeled; glyph initialization does not run
continuously with rendering. Injected geometry/mode, absent-resource modeling,
candidate routing, earlier harness-serviced switches and the poll-admission
barrier remain boundaries. This does not qualify 80-column text, alternate
characters, timed flashing, hires/mixed modes, real switch-derived mode changes
or physical display integration. No MacLC, sys, CPU source, production RTL or
Quartus changes were made.

Next: qualify 80-column text and alternate-character/flash selection, then
hires/mixed modes. Qualify real QuickDraw output and continuous initialization
separately. Run each bounded case separately:

```powershell
& 'C:/Users/Elle/.cache/codex-runtimes/codex-primary-runtime/dependencies/python/python.exe' -B ../MacLC_MiSTer/tests/iie/fixtures/experiments/card-display-text/run.py --driver 5
& 'C:/Users/Elle/.cache/codex-runtimes/codex-primary-runtime/dependencies/python/python.exe' -B ../MacLC_MiSTer/tests/iie/fixtures/experiments/card-display-text/run.py --driver 6
& 'C:/Users/Elle/.cache/codex-runtimes/codex-primary-runtime/dependencies/python/python.exe' -B ../MacLC_MiSTer/tests/iie/fixtures/experiments/card-display-text/run.py --driver 5 --control
```
