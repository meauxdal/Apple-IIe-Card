# Service 4 cache-transfer contract

2026-10-24. [analyze.py](../../../../MacLC_MiSTer/tests/iie/fixtures/experiments/card-service4-contract/analyze.py) checks unchanged CODE 5/6 bytes against
the runtime-dispatch hashes and records this static contract in
[results.json](../../../../MacLC_MiSTer/tests/iie/fixtures/experiments/card-service4-contract/results.json). No service-4 execution or rendering is claimed.

Both drivers dispatch ID4 through `$1CC4` to `$1EBC`. The handler sets bit 7
in its 168 source bytes at resource `$1E14-$1EBB`, then calls `$057E` with
A2 pointing to those bytes, D2=`$A8`, D3=`$0650`. These are logical display
addresses, not an immediate card-memory upload.

For this address, `$057E` first reads host byte `+$21` and tests bit 5.
If set, it writes 168 dirty/data pairs to Macintosh main display cache
A5-`$4372` through A5-`$4223`: byte 1 followed by the corresponding transformed
source byte. The logical range is `$0650-$06F7`; page-2 and hires ranges do
not overlap it. The source includes screen-memory holes; it is a contiguous
168-byte transfer, not 168 visible text cells.

A cache update sets D7, causing `$0766-$0770` to clear A5-`$97C` and call
renderer `$0A7E`. That renderer reads A5-`$974` and selects further routines
with populated display/cache dependencies. After `$057E` returns, the handler
sets A5-`$892=9`, then returns for the dispatcher's ACK. Original CODE is
intentionally modified; future execution checks must allow the 168 source
bytes to change after checking the initial resource hash.

The live bridge's pinned host-register RTL supports writes to `+$21` but
rejects reads. This is the first concrete integration boundary. Recover its
display-status readback and rendering-state initialization before extending
the live service. Returning zero would skip the main cache update and cannot
qualify normal service-4 behavior. No RTL, sys or earlier candidates changed.

The separate [mask-readback candidate](../card-display-mask/REPORT.md) now
implements the software's stored-byte readback expectation and executes the
original mask setup prefix. The register is a host-programmed display-service
mask; its trap effects and physical behavior remain unqualified.

```powershell
& 'C:/Users/Elle/.cache/codex-runtimes/codex-primary-runtime/dependencies/python/python.exe' -B ../MacLC_MiSTer/tests/iie/fixtures/experiments/card-service4-contract/analyze.py
```
