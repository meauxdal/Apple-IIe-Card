# Original monochrome hires and mixed rendering

2026-10-25. Unchanged CODE 6 passes full hires and 40/80-column mixed rendering
on PAGE1 and PAGE2. This is a bounded Macintosh renderer experiment with
injected raw memory and cache allocation, without live PDS refresh or service
ACKs. Baseline: `e7b93e713167b3fd596c4c8e3f3da48c94128002`.

[run.py](../../../../MacLC_MiSTer/tests/iie/fixtures/experiments/card-hires-mono/run.py) composes pinned initializer and modeled QuickDraw glyph
snapshots. [execute.lua](../../../../MacLC_MiSTer/tests/iie/fixtures/experiments/card-hires-mono/execute.lua) runs original CODE 1 `$4300` and `$43D0`
to generate lookup tables, then original CODE 6 `$0A7E` to dispatch rendering.
All generated tables are checked within the complete A5 world. CODE 1 and
the initialized CODE 6 image remain unchanged. Execution returns to the harness
at `$290000`, SP=`$3F0000`, A5=`$300000`.

Two independent 8 KiB raw pages contain defined patterns at the 7,680 visible
Apple II addresses per page, with holes zero. The oracle computes address order
from scanline/column coordinates. It expands each byte's low seven bits, least
significant bit first, and models bit 7's one-output-pixel delay with carry from
the preceding byte. It does not consume the driver's offset or expansion
tables. The original converter clears 7,680 selected-page dirty bits; its 512
holes and the unselected page remain dirty.

All 30,848 bytes of converted buffers and guards match, including row flags,
padding, lookahead into the next physical byte and `$EDDE` row tails. The
selected page converts all 192 rows. Full hires draws 192 rows; mixed modes
draw 160 graphics rows and four text rows, containing 160 or 320 characters.
Only the corresponding visible text-cache dirty bits clear. Both pages use
defined main/aux text patterns and the previously checked glyph state.

Whole 640x480 monochrome framebuffers, both 64-byte guards, complete 23,625-byte
A5 worlds, raw images, dirty maps and code images are checked. Traces count
all 7,680 conversion iterations and 160/192 graphics-row iterations. Each
bounded case takes about seven seconds; original assets and traces remain in
ignored `local/experiments/card-hires-mono/`.

Evidence and input/output hashes:

| Composition | PAGE1 | PAGE2 |
| --- | --- | --- |
| Full hires | [mode $30](../../../../MacLC_MiSTer/tests/iie/fixtures/experiments/card-hires-mono/results-30.json) | [mode $32](../../../../MacLC_MiSTer/tests/iie/fixtures/experiments/card-hires-mono/results-32.json) |
| Mixed, 40-column text | [mode $34](../../../../MacLC_MiSTer/tests/iie/fixtures/experiments/card-hires-mono/results-34.json) | [mode $36](../../../../MacLC_MiSTer/tests/iie/fixtures/experiments/card-hires-mono/results-36.json) |
| Mixed, 80-column text | [mode $3C](../../../../MacLC_MiSTer/tests/iie/fixtures/experiments/card-hires-mono/results-3c.json) | [mode $3E](../../../../MacLC_MiSTer/tests/iie/fixtures/experiments/card-hires-mono/results-3e.json) |

The [negative control](../../../../MacLC_MiSTer/tests/iie/fixtures/experiments/card-hires-mono/control-results.json) shifts the destination by one
byte in mode `$3E`. The independent pixel/guard oracle rejects the result;
original code, raw memory and the normal expected image remain unchanged.

The raw images, dirty maps, allocations and mode byte are injected. QuickDraw
glyphs remain modeled. This does not qualify live 8 KiB refresh, service ACKs,
continuous initialization, CODE 5 artifact color, double-hires, timed flashing
or physical output. No RTL, MacLC, sys, CPU source or Quartus changes.
Next: recover an independent CODE 5 artifact-color oracle and bind hires
conversion/rendering to the live refresh path.

Run each case separately. Add `--page2`, select `--mixed 40` or `--mixed 80`,
or omit `--mixed` for full hires:

```powershell
& 'C:/Users/Elle/.cache/codex-runtimes/codex-primary-runtime/dependencies/python/python.exe' -B ../MacLC_MiSTer/tests/iie/fixtures/experiments/card-hires-mono/run.py
& 'C:/Users/Elle/.cache/codex-runtimes/codex-primary-runtime/dependencies/python/python.exe' -B ../MacLC_MiSTer/tests/iie/fixtures/experiments/card-hires-mono/run.py --mixed 80 --page2 --control
```
