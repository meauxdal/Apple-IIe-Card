# Original settings reload and redraw

2026-10-26. Original CODE 5/6 `$0774-$07AC` now reload settings and redraw
80-column PAGE2 text through bank 0 -> 1 -> 0 in one MAME session. The
framebuffer, caches and lookup tables persist between settings changes.

| Driver | Ordinary characters | Alternate characters | Missing-redraw control |
| --- | --- | --- | --- |
| CODE 5 | [pass](../../../../MacLC_MiSTer/tests/iie/fixtures/experiments/card-glyph-bank-reload/results-5-4a.json) | [pass](../../../../MacLC_MiSTer/tests/iie/fixtures/experiments/card-glyph-bank-reload/results-5-ca.json) | [detected](../../../../MacLC_MiSTer/tests/iie/fixtures/experiments/card-glyph-bank-reload/control-5-4a.json) |
| CODE 6 | [pass](../../../../MacLC_MiSTer/tests/iie/fixtures/experiments/card-glyph-bank-reload/results-6-4a.json) | [pass](../../../../MacLC_MiSTer/tests/iie/fixtures/experiments/card-glyph-bank-reload/results-6-ca.json) | [detected](../../../../MacLC_MiSTer/tests/iie/fixtures/experiments/card-glyph-bank-reload/control-6-4a.json) |

The first pass uses the checked [bank producer](../card-glyph-bank-producer/REPORT.md)
and original CODE 1 lookup generation. The harness changes only the settings
word and supplies a return stack before each subsequent `$0774` call. It does
not write the bank byte, dirty flags, converted buffer or framebuffer again.

Original `$0778` calls the settings producer. `$077C-$0790` sets bit 0 in all
2,048 main and 2,048 auxiliary text-cache flag bytes, covering both pages.
`$0794-$07A0` fills 16,384 converted-buffer bytes with `$03`. `$07A4` dispatches
the renderer. Each pass draws 1,920 characters; the selected page's visible
flags clear while its holes and the unselected page retain dirty flags.

Independent font-derived oracles check all three complete framebuffers and
guards. Bank 1 changes pixels; returning to bank 0 restores the exact first
image. Complete A5 worlds, converted buffers and guards, settings, handles,
font header, code resources, modeled card control and return PC/SP/A5/A6 are
checked at every boundary. Instruction traces check all three settings loads,
the single nonzero-bank branch and 5,760 character draws.

The direct-call controls invoke `$035A` and `$0A7E` without `$0774` on the two
reloads. The bank byte still changes, but clean cells are skipped and the
framebuffer stays at bank 0. The bank-1 pixel oracle rejects that stale image;
only the first 1,920 characters are drawn. This demonstrates why the settings
producer alone is insufficient for a visible reload.

All four positive cases and both controls pass. Each takes roughly 8-12
seconds; MAME exits normally. Generated inputs, traces and captures stay in
ignored `local/experiments/card-glyph-bank-reload/`. Result files record source,
input and capture hashes.

Resource operations and the card control register remain modeled. Settings,
entry dispatch, allocation, geometry, cached text and glyph construction remain
fixtures. This does not qualify live PDS reload, the caller that selects this
entry, timed flashing, real QuickDraw, continuous startup or physical display
routing. No production RTL, MacLC, sys, CPU or Quartus changes.

Run one bounded case with `--driver 5` or `--driver 6`; add `--alternate` for
alternate characters or `--direct-control` for the missing-redraw control:

```powershell
& 'C:/Users/Elle/.cache/codex-runtimes/codex-primary-runtime/dependencies/python/python.exe' -B ../MacLC_MiSTer/tests/iie/fixtures/experiments/card-glyph-bank-reload/run.py --driver 5
```
