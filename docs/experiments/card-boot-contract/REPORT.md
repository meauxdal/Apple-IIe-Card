# Boot service 2 contract

Original CODE 5/6 dispatch service 2 through `$1CBC` to `$1D66`. The complete
handler `$1D66-$1D89` is identical in both drivers. It reads two Macintosh
world fields and changes only saved A at A5-`$894`; it makes no Toolbox calls,
device-table accesses or PDS transactions before the dispatcher's ordinary ACK.

| A5-`$5814` byte | A5-`$86C` word low nibble | Saved A |
| --- | --- | --- |
| Nonzero | Any | `$C6` |
| Zero | 1 | `$C8` |
| Zero | Other | `$C0 OR nibble` |

The initial `MOVE.B #6,D0` is replaced by the settings-word load on the zero
flag path. In particular, an all-zero fixture returns `$C0`, not `$C6`.
The stored byte ignores the word's upper bits. These values are raw selection
bytes; this analysis does not assign them a user-interface or drive meaning.

The original settings routine scans type `$5000` into its selected-handle
pointer at A5-`$866`, then `$03B8-$03C3` follows that handle and copies its first
word to A5-`$86C`. Type `$5100` selects a different pointer at A5-`$862`.
The producer of byte A5-`$5814` is not established here. Its direct references
in the inspected drivers are the service-2 read and service-3 read/clear.
Live selection should preserve explicit fixture values until their producers
are qualified; no populated device table is needed merely to execute service 2.

Unmodified monitor `$FAB4` requests service 2. After RTI, `$FAB6` stores X in
zero-page `$00`, `$FAB8` stores returned A in `$01`, `$FABC` decrements `$01`,
and `$FABE` reads it into A before service 3 at `$FAC0`. Thus the zero-state
case with X=0 reaches service 3 with `$00=0`, `$01=$BF`, A=`$BF` and Y=5.
It has not read a boot sector or executed a disk backend.

Service 3 dispatches through `$1CC0` to `$1D8A`. Its next dependencies include
the same selection fields and saved A/P. Matching branches can request
`GetResource('STR ', $5101)`, update logical display `$0600` and set saved P's
zero bit; mismatch branches clear that bit. Those paths require separate
execution coverage and are not qualified by this static check.

[analyze.py](../../../../MacLC_MiSTer/tests/iie/fixtures/experiments/card-boot-contract/analyze.py) pins original resources against existing results,
checks exact dispatch/handler/producer/monitor bytes in both drivers, and
checks 96 branch-model cases. Two deliberate wrong-selection models differ
from the original branch oracle. [results.json](../../../../MacLC_MiSTer/tests/iie/fixtures/experiments/card-boot-contract/results.json) records windows,
field offsets and input hashes; generated cases remain under ignored
`local/experiments/card-boot-contract/`. This is static analysis, not guest
execution, boot success, physical slot routing or hardware timing evidence.

```powershell
& 'C:/Users/Elle/.cache/codex-runtimes/codex-primary-runtime/dependencies/python/python.exe' -B ../MacLC_MiSTer/tests/iie/fixtures/experiments/card-boot-contract/analyze.py
```
