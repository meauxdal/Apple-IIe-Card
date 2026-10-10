# Original double-hires renderers

2026-10-26. Both original CODE 5/6 renderers pass full and mixed double-hires
on PAGE1/PAGE2 with injected main/aux images. There is no PDS refresh or ACK
in this experiment. No production RTL, MacLC, sys, CPU or Quartus changes.

| Driver | Full PAGE1 | Full PAGE2 | Mixed PAGE1 | Mixed PAGE2 |
| --- | --- | --- | --- | --- |
| CODE 5 | [pass](../../../../MacLC_MiSTer/tests/iie/fixtures/experiments/card-double-hires/results-5-28.json) | [pass](../../../../MacLC_MiSTer/tests/iie/fixtures/experiments/card-double-hires/results-5-2a.json) | [pass](../../../../MacLC_MiSTer/tests/iie/fixtures/experiments/card-double-hires/results-5-2c.json) | [pass](../../../../MacLC_MiSTer/tests/iie/fixtures/experiments/card-double-hires/results-5-2e.json) |
| CODE 6 | [pass](../../../../MacLC_MiSTer/tests/iie/fixtures/experiments/card-double-hires/results-6-28.json) | [pass](../../../../MacLC_MiSTer/tests/iie/fixtures/experiments/card-double-hires/results-6-2a.json) | [pass](../../../../MacLC_MiSTer/tests/iie/fixtures/experiments/card-double-hires/results-6-2c.json) | [pass](../../../../MacLC_MiSTer/tests/iie/fixtures/experiments/card-double-hires/results-6-2e.json) |

[run.py](../../../../MacLC_MiSTer/tests/iie/fixtures/experiments/card-double-hires/run.py) predicts each 560-bit row as seven low auxiliary bits followed
by seven low main bits per byte pair, least-significant bit first. Bit 7 has
no pixel effect. The varied images include solid, alternating and differing
bank patterns. Original CODE 1 lookup generation and original `$0A7E` dispatch
run before the selected renderer; guest instruction bytes are unchanged.

CODE 5's 2,048-word table at `$9440-$A43F` uses the earlier reconstructed
waveform latch with a palette permutation. All regenerated words match the
original. The fixed permutation maps single-hires palette indices 0-15 to
`0,4,5,6,7,13,9,11,2,10,3,1,12,8,14,15`. This is software representation
equivalence inferred from original bytes, not physical NTSC or CLUT evidence.
CODE 6 emits the inverted interleaved bitstream directly. Mixed modes use the
previously checked 80-column main/aux glyph model.

Each case compares the complete framebuffer and guards, both guarded raw
images, both converted pages and guards, the complete A5 world and dirty map.
The selected page consumes both dirty bits for 7,680 visible byte pairs;
512 holes and the unselected page retain their dirty flags. Traces verify
7,680 conversion iterations and 160/192 graphics rows. Initialized driver
code and original CODE 1 remain unchanged. Execution returns at `$290000`,
SP=`$3F0000`, A5=`$300000`.

The [table control](../../../../MacLC_MiSTer/tests/iie/fixtures/experiments/card-double-hires/control-5-table.json) flips one palette bit in a disposable
CODE 5 table entry. Swapped raw banks are rejected by the pixel oracle for
[CODE 5](../../../../MacLC_MiSTer/tests/iie/fixtures/experiments/card-double-hires/control-5-banks.json) and [CODE 6](../../../../MacLC_MiSTer/tests/iie/fixtures/experiments/card-double-hires/control-6-banks.json). Each bounded
case takes about seven seconds; results pin inputs and captured outputs.

Geometry, mode, allocation, raw RAM, dirty flags and glyph construction remain
injected. Timed flashing, QuickDraw, physical display routing and continuous
initialization remain open. The separate [live continuation](../card-double-hires-live/REPORT.md)
binds paired PDS/native-memory refresh to these renderers.

Run a case with `--driver 5` or `--driver 6`; add `--page2` and/or `--mixed`:

```powershell
& 'C:/Users/Elle/.cache/codex-runtimes/codex-primary-runtime/dependencies/python/python.exe' -B ../MacLC_MiSTer/tests/iie/fixtures/experiments/card-double-hires/run.py --driver 5
```
