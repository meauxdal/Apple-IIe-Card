# Original glyph ordering and inversion

2026-10-25. Original CODE 2 `$0340-$04D0` now executes with explicit QuickDraw,
allocation and Resource Manager models. The original character loops and 1,024
inverse-row writes pass; this does not qualify real QuickDraw font selection or
text rendering. The preceding [PAGE2 experiment](../card-display-page2/REPORT.md)
remains unchanged.

[run.py](../../../../MacLC_MiSTer/tests/iie/fixtures/experiments/card-display-glyph/run.py) verifies the supplied Startup resource fork against its existing
inventory, extracts FONT `$6488` into ignored storage, and checks unchanged CODE
2 against that fork. The font has characters `$20-$9F`, height 8, ascent 7,
seven-pixel advances and 82-byte source rows. The original routine requests
family `$00C9`, size 8, plain face and mode zero. FONT `$6488` matches
`$00C9 * 128 + 8`; choosing it directly is a harness assumption.

The routine installs a two-byte-row bitmap at A5-`$2412`, with bounds
`(top=0,left=0,bottom=2048,right=16)`, and requests a 16x1024 port. It draws
`$80-$9F`, then `$20-$7F`, at x=7 and baselines `7 + slot * 8`. These 128 calls
fill the first 2,048 bytes. Original GetResource requests FONT `$6481`, which
the supplied fork lacks. The modeled NIL result selects `$047A-$04BC`, copying
the first 128 glyphs to the second bank with each word XOR `$01FC`. The mask
covers the seven glyph columns and preserves the surrounding columns.

[execute.lua](../../../../MacLC_MiSTer/tests/iie/fixtures/experiments/card-display-glyph/execute.lua) intercepts the original trap instructions. It supplies
a fixed port/allocation, models bitmap setup and clearing, and draws directly
from the supplied font's bitmap, location and bearing tables. A separate Python
oracle decodes entire source rows as integers and builds the expected 4,096-byte
image by character order. The whole 23,625-byte A5 world matches, including
surrounding sentinels and the bitmap descriptor. The loaded CODE 2 and FONT
memory copies remain unchanged. D3/D5-D7, A3/A4/A6 and the caller stack are
restored. Instruction evidence checks all 1,024 original inverse stores and
excludes the optional-font drawing branch.

The negative control changes only a disposable CODE 2 inversion mask from
`$01FC` to `$03FC`. The oracle rejects exactly 1,024 changed bytes in the second
bank. Both cases complete in about 11 seconds together. Input/output hashes,
run directories and image hashes are in [results.json](../../../../MacLC_MiSTer/tests/iie/fixtures/experiments/card-display-glyph/results.json). Guest
resources, images and traces remain under ignored
`local/experiments/card-display-glyph/`.

This is a candidate glyph image and an execution check of original ordering,
descriptor setup and inversion. QuickDraw traps do not execute in ROM; the
model omits font substitution, clipping, port lifecycle and memory management.
Absence of FONT `$6481` in this fork does not prove absence in a live resource
context. No renderer, RTL, MacLC, sys, CPU source or Quartus changes were made.

Next: bind this explicitly modeled glyph state to CODE 5/6 text rendering and
check pixels independently. Qualify real QuickDraw output and the optional-font
branch separately before treating the glyph initializer as recovered end to end.

```powershell
& 'C:/Users/Elle/.cache/codex-runtimes/codex-primary-runtime/dependencies/python/python.exe' -B ../MacLC_MiSTer/tests/iie/fixtures/experiments/card-display-glyph/run.py
```
