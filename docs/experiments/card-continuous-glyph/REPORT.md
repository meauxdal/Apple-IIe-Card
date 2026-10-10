# Continuous glyph and driver initialization

Both original CODE 5/6 now render the live card prompt using glyphs built by
real QuickDraw in the same Macintosh session. The glyph buffer remains in its
original application A5 world through driver initialization and rendering.
No initializer world, initialized driver or glyph bitmap is loaded into it.

A disposable system disk launches original Startup 2.2.1. After discovery, the
harness calls unchanged CODE 2 `$0340` in the live application context. Real
QuickDraw, font/resource lookup, allocation and port restoration execute.
The 4,096-byte glyph image matches the font oracle with blank space and solid
inverse-space. Both complete CODE 2 captures equal the original resource.

The harness allocates a private code/framebuffer block through the Macintosh
Memory Manager and supplies geometry. Original driver `$004A` initializes its
destination and row tables with real Resource Manager calls. Original CODE 1
`$4300` builds lookup tables. Polling and live display services then reach the
prompt with the same native-memory and pause/drain checks as the
[polling experiment](../card-poll-display/REPORT.md).

The complete final glyph buffer, 1,024 cache data bytes, framebuffer and guards
pass independent comparisons. The expected host boot-message overlays remain
explicit. The card runs until 260 empty keyboard reads, followed by accepted
read/write pause probes. Card/binding Icarus and Verilator checks pass.

| Driver | Evidence |
| --- | --- |
| CODE 5 | [pass](../../../../MacLC_MiSTer/tests/iie/fixtures/experiments/card-continuous-glyph/results-5-slot6-init-key41.json) |
| CODE 6 | [pass](../../../../MacLC_MiSTer/tests/iie/fixtures/experiments/card-continuous-glyph/results-6-slot6-init-key41.json) |

This is continuous selected-routine execution, not a complete Startup launch.
Discovery continuation, code loading, geometry, boot settings and initial
cache clearing remain harness inputs. Firmware is still preloaded, and the
later boot-resource operations retain their model. Normal uploads and the full
original initialization/caller sequence remain open. MacLC and sys are unchanged.

```powershell
& 'C:/Users/Elle/.cache/codex-runtimes/codex-primary-runtime/dependencies/python/python.exe' -B ../MacLC_MiSTer/tests/iie/fixtures/experiments/card-continuous-glyph/run.py --driver 5
```
