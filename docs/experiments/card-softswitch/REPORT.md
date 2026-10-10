# Bounded display-softswitch extension

2026-10-24. A separate generated candidate executes the original diagnostic
through SYNC `$2043`, before the `$2198` memory/banking test. The hardware stop
in the banking project remains unresolved. This slice does not depend on that
measurement, alter its frozen sources, or claim full Startup or display output.

Original Conf 1001 `$20C5-$20F5` writes eight display switches on, then off:
`$C00F,$C051,$C057,$C05F,$C00D,$C053,$C055,$C001`, followed by each preceding
even address. Original Conf 1000 `$300-$338` ACKs and waits for eight captures,
requires host `+$08 == $FF`, repeats eight times and requires `+$08 == $00`.
The runner checks the exact original bytes and records span/fork hashes in
[results.json](../../../../MacLC_MiSTer/tests/iie/fixtures/experiments/card-softswitch/results.json). No original uploaded bytes are changed.

[prepare.py](../../../../MacLC_MiSTer/tests/iie/fixtures/experiments/card-softswitch/prepare.py) extends the existing banking generator under ignored
`local/experiments/card-softswitch/`. These sixteen writes become held traps;
a display-state shadow updates once when each capture is created, so host
`+$08` includes the held access before ACK releases the CPU. Ordinary banking
updates still use CPU completion. The capture's address/data remain held for
service. Global and accepted card resets clear the shadow.

Only the aggregate `$FF/$00` requirements are recovered here. Individual
`+$08` bit assignments follow diagnostic order as an explicit candidate mapping;
intermediate byte checks validate that mapping's implementation, not hardware.
Status `$08` reuses the existing generic write-trap candidate encoding; Conf's
helper requires a nonzero status but does not establish its actual value.
The shadow's update-before-release timing is also a candidate mechanism.
No production project activates this extension.

[run.py](../../../../MacLC_MiSTer/tests/iie/fixtures/experiments/card-softswitch/run.py) passes both original Startup forks at system clock phases
2/7 ns through the actual WDC CPU, PDS adapter, native memory path and unchanged
SDRAM controller command model. Each expanded run checks 1,463 PDS transactions,
2,864 backend operations, 1,208 physical writes, 62 captures and 539 CPU cycles.
All 256 KiB match independently specified final bytes. The final JSR leaves
`$2042` on the stack and restores S to `$FD`. Every display-state transition is
read twice while held; a monitor rejects changes before release. Existing
ownership, physical-commit, contention, refresh, alias, held-AS and reset-drain
checks remain active. Binding/card Verilator lint passes with the existing
filename, unused-signal and unconnected-output exclusions.

A separate run replays only the recovered Conf aggregate reads after each
eight-stop group. Parameterized frozen-state and single-stuck-bit controls
fail that original `$FF` check with `$00` and `$7F`, respectively. Host helper
operations are replayed; no original Macintosh execution beyond `$203A`,
Quartus build, hardware validation or cleared CPU-source licensing is claimed.

Next diagnostic work starts at `$2198`: CPU `$C02B` bit 4 must select distinct
auxiliary zero-page storage, ordinary main/aux `$B000` must survive RAMRD/RAMWRT
changes, and `$C08B/$C083` must select independent main/aux language-card banks
at `$D000/$E000`. The present guard rejects these accesses. Later `$2143` needs
`$C028/$C02B` firmware-overlay behavior and `$FFFA` selection; `$2163` needs
the `$C0E0-$C0EF` controller softswitch/readback contract. Those semantics and
their final diagnostic report remain unimplemented.

```powershell
& 'C:/Users/Elle/.cache/codex-runtimes/codex-primary-runtime/dependencies/python/python.exe' -B ../MacLC_MiSTer/tests/iie/fixtures/experiments/card-softswitch/run.py
```
