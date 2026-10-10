# Original CODE 5 artifact color

2026-10-25. Original CODE 5 passes full hires and 40/80-column mixed rendering
on PAGE1 and PAGE2. A separate software-derived decoder regenerates all 2,048
words of its artifact-color table, then predicts complete framebuffers without
using that table for expected pixels. This extends the
[monochrome experiment](../card-hires-mono/REPORT.md) with injected memory;
there is no live PDS refresh or service ACK.
Source baseline: `66234171aec48de5856e13161343a9fe50e2fe42`.

[artifact.py](../../../../MacLC_MiSTer/tests/iie/fixtures/experiments/card-hires-color/artifact.py) reconstructs the table at CODE 5 `$44E4-$54E3` as a
phase-normalized four-bit waveform latch with 32 bytes of hold/replace rules.
Each 11-sample input initializes a solid state from its first sample, advances
eight times with four-sample lookahead and emits the final four palette indices.
The two alternating patterns swap gray indices before palette mapping.
All 2,048 regenerated words match the original bytes. These rules were
inferred from the original software mapping: this is representation equivalence,
not independent evidence of physical NTSC or Macintosh CLUT behavior.

[run.py](../../../../MacLC_MiSTer/tests/iie/fixtures/experiments/card-hires-color/run.py) and [execute.lua](../../../../MacLC_MiSTer/tests/iie/fixtures/experiments/card-hires-color/execute.lua) run original CODE 1 lookup
generation, original CODE 5 HGR conversion and original `$0A7E` dispatch.
Two raw pages cover all 256 byte values and include blank, solid and alternating
rows. Expected colors come from the independently computed delayed bitstream
and fixed decoder, with four-pixel groups and zero-clamped edge neighborhoods.
The fixtures exercise 232 distinct renderer windows across both pages and
12 palette indices in full hires. Mixed text retains the previously qualified
40/80-column glyph and shading rules.

All six cases match whole 640x480 four-bit framebuffers, both 64-byte guards,
30,848-byte converted buffers/guards, complete 23,625-byte A5 worlds, dirty maps
and raw images. Initialized CODE 5 and original CODE 1 remain unchanged.
Traces count 7,680 conversion iterations and 160/192 graphics-row iterations.
Execution returns to `$290000`, SP=`$3F0000`, A5=`$300000`.

Evidence and exact input/output hashes:

| Composition | PAGE1 | PAGE2 |
| --- | --- | --- |
| Full hires | [mode $20](../../../../MacLC_MiSTer/tests/iie/fixtures/experiments/card-hires-color/results-20.json) | [mode $22](../../../../MacLC_MiSTer/tests/iie/fixtures/experiments/card-hires-color/results-22.json) |
| Mixed, 40-column text | [mode $24](../../../../MacLC_MiSTer/tests/iie/fixtures/experiments/card-hires-color/results-24.json) | [mode $26](../../../../MacLC_MiSTer/tests/iie/fixtures/experiments/card-hires-color/results-26.json) |
| Mixed, 80-column text | [mode $3C](../../../../MacLC_MiSTer/tests/iie/fixtures/experiments/card-hires-color/results-3c.json) | [mode $3E](../../../../MacLC_MiSTer/tests/iie/fixtures/experiments/card-hires-color/results-3e.json) |

The [control](../../../../MacLC_MiSTer/tests/iie/fixtures/experiments/card-hires-color/control-results.json) flips bit `$1000` in artifact-table entry
zero (`$FFFF -> $EFFF`) in a disposable initialized CODE 5 copy. The fixed
pixel oracle rejects the rendered result; the model and original resource are
unchanged. This directly checks sensitivity to a wrong artifact palette index.
Each bounded case takes about seven seconds. Guest assets and traces remain
in ignored `local/experiments/card-hires-color/`.

Geometry, raw memory, dirty maps, allocation and mode are injected. Mixed
80-column cases use modes `$3C/$3E` to retain this single-hires conversion path;
the separate double-hires renderer/table is unqualified. QuickDraw glyphs
remain modeled. Live refresh, service ACKs, continuous initialization, timed
flashing and physical RGB/CLUT output remain open. No production RTL, MacLC,
sys, CPU source or Quartus changes. Next: bind hires refresh to these checked
renderers; qualify double-hires separately.

Run each case separately. Select `--page2`, `--mixed 40` or `--mixed 80` as
needed; omit `--mixed` for full hires:

```powershell
& 'C:/Users/Elle/.cache/codex-runtimes/codex-primary-runtime/dependencies/python/python.exe' -B ../MacLC_MiSTer/tests/iie/fixtures/experiments/card-hires-color/run.py
& 'C:/Users/Elle/.cache/codex-runtimes/codex-primary-runtime/dependencies/python/python.exe' -B ../MacLC_MiSTer/tests/iie/fixtures/experiments/card-hires-color/run.py --control
```
