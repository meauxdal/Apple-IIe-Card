# Saved-register return contract

Original Startup 2.2.1 service 4 returns Y=`$09`, selecting nine banner bytes.
The current monitor candidate instead restores its locally latched Y=`$00`.
That fixture boundary produces 256 copies when execution continues past `$FB65`.

[analyze.py](../../../../MacLC_MiSTer/tests/iie/fixtures/experiments/card-saved-register-return/analyze.py) checks original CODE 5/6 and Monx 2606/2607 against
existing input hashes, verifies the instruction windows and derives both
dispatch tables. [results.json](../../../../MacLC_MiSTer/tests/iie/fixtures/experiments/card-saved-register-return/results.json) records exact checked bytes,
register mappings, banner stores and input hashes. No live execution is claimed.

| CPU register address | State | A5 offset | Write table / handler | Read table / handler |
| --- | --- | --- | --- | --- |
| `$C078` | A | `-$894` | `$1562 / $1C5E` | `$19BE / $1C2E` |
| `$C079` | X | `-$893` | `$1566 / $1C6A` | `$19C2 / $1C36` |
| `$C07A` | Y | `-$892` | `$156A / $1C76` | `$19C6 / $1C3E` |
| `$C07B` | stacked P | `-$891` | `$156E / $1C82` | `$19CA / $1C46` |
| `$C07C` | SP | `-$890` | `$1572 / $1C8E` | `$19CE / $1C4E` |

The original receiver saves A/X/Y at `$D01C/$D01F/$D022`, derives SP with
TSX at `$D025` and stores it at `$D026`, then copies stacked P through
`$D029-$D02E`. It reports the service at `$C07D`. Each host write handler
reads captured data from PDS `+$0C`, stores its A5 byte, then clears `+$0C`.
After service ACK, receiver `$D052-$D065` reads those five addresses again:
SP restores the stack, P replaces its stacked byte, and Y/X/A precede RTI.
The original host read handlers supply each A5 byte through PDS `+$19`.

For these addresses, original `$135E/$17BA` masks the captured address with
`$7F` and indexes four-byte jump entries at `$1382/$17DE`, respectively.
Service ID dispatch `$1C9A` selects `$1CC4` for ID 4 and jumps to `$1EBC`.
After its cache/renderer call, `$1EE0` executes `MOVE.B #9,(-$892,A5)` and
returns. The later `$C07A` read therefore supplies the changed Y, rather than
requiring every register to retain its interrupted value.

Monx 2606 `$FB60` calls `$FC58`, then executes service 4 at `$FB63`.
The loop `$FB65-$FB6C` loads `$FF09,Y`, stores `$040E,Y`, decrements Y and
branches while nonzero. Starting at 9 copies `$FF12..$FF0A` to `$0417..$040F`.
In ascending screen order, original bytes `C1 F0 F0 EC E5 A0 AF AF E5` are
`Apple //e` with bit 7 set. Starting at 8 omits the final character. Starting
at zero performs 256 stores and wraps some source addresses into low memory;
this analyzer leaves those low-memory data bytes unknown. Both static controls
differ from the nine-byte oracle.

The monitor-entry generator locally implements `$C078-$C07C` using
`service_regs`, bypassing this Macintosh exchange. Existing service-4 rendering
correctly checks its bounded local-latch fixture; its all-register-preserved
return cannot establish original service-4 return semantics. Qualify the five
write/read captures, original handlers and response release before promoting
the normal banner expectation. Physical card routing and timing remain open.

Generated control traces remain under ignored
`local/experiments/card-saved-register-return/`. No guest assets, earlier
experiments, production RTL or shared documentation were changed.

```powershell
& 'C:/Users/Elle/.cache/codex-runtimes/codex-primary-runtime/dependencies/python/python.exe' -B ../MacLC_MiSTer/tests/iie/fixtures/experiments/card-saved-register-return/analyze.py
```
