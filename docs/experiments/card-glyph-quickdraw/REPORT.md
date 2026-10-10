# Original glyph construction with real QuickDraw

Unmodified Startup 2.2.1 CODE 2 `$0340-$04D0` now executes with real Macintosh
QuickDraw, Font Manager, Memory Manager and Resource Manager services. No trap
is replaced. A disposable copy of the supplied system disk boots the original
LC ROM and launches Startup with its original resources.

After original discovery returns, the harness invokes the glyph routine in
that live application context. This is a scheduled invocation, not normal
Startup completion. Both complete CODE 2 captures match the original resource.
The caller stack, A5 and A6 restore. All 128 DrawChar calls and 1,024 original
inverse stores execute. The original source disk remains unchanged.

The complete 4,096-byte result matches the font-derived oracle except for the
two expected corrections: space is blank, and inverse-space is solid within
the original seven-column mask. Every other glyph matches the earlier model.
This resolves the modeled boxed-space appearance. The result does not establish
continuous initialization in the live-card renderer or normal firmware upload.

[Results and source/capture hashes](../../../../MacLC_MiSTer/tests/iie/fixtures/experiments/card-glyph-quickdraw/results.json).

```powershell
& 'C:/Users/Elle/.cache/codex-runtimes/codex-primary-runtime/dependencies/python/python.exe' -B ../MacLC_MiSTer/tests/iie/fixtures/experiments/card-glyph-quickdraw/run.py
```
