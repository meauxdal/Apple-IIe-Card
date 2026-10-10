# Card CPU RTL experiment

2026-10-23. Actual archived WDC RTL executes the original uploaded diagnostic
through the opcode-fetch boundary at $201D, before executing the $C0E8 store.
Both original Startup forks pass at three response-delay settings. No guest
instructions or third-party sources are modified. No MacLC, sys or Quartus
changes are made.

## Result

[run.py](../../../../MacLC_MiSTer/tests/iie/fixtures/experiments/card-cpu-rtl/run.py) verifies the existing archive/fork hashes, extracts CPU/ALU
sources into ignored local storage, uploads through the existing Python stream
model, and runs Icarus 12.0. [results.json](../../../../MacLC_MiSTer/tests/iie/fixtures/experiments/card-cpu-rtl/results.json) records inputs/results.
The extracted `apple2.v` guides ordinary RAM selection; the standalone machine,
video pipeline, fixed ROM and Saturn expansion are excluded.

Each run completes 162 CPU bus cycles and generates 29 semantic captures:
reset vector, C07D read/write, eight display stores, C0E9 write/read and eight
display/report pairs. Captures derive from real CPU bus operations, not a status
queue. The expected ordered address/direction/bank/data/status tuples agree
with the Python diagnostic contract through this boundary. Captures are delayed
0, 1002 or 2004 clocks, with other accesses delayed by 0, 0..7 or 0..14 clocks.
The three totals are 166, 29648 and 59130 simulation clocks. Ordered capture
digests are identical across all six runs.

Bus address/data/direction/SYNC remain stable until completion. Six full-memory
comparisons permit exactly the sixteen display stores and four JSR stack writes;
final expected bytes are specified independently of the write monitor. Reset
cancels a held display write even with ready asserted, restores banking, and
restarted execution commits that write once. A separate test checks 29 ordinary
bank selections, uncommitted soft-switch stability over 1002 clocks, and the
language-card read/prewrite/write-enable sequence.

The RTL CPU resets S to 00 and performs three reset stack reads, yielding FD.
Both JSRs use 01FD/01FC and restore FD; the final return bytes are 20/1C.
The instruction-level py65 harness starts S at FF, so its literal stack
addresses differ. This experiment does not change either CPU's reset policy.

Verilator 5.032 lint reports no errors; only deliberately unconnected output
and multiple-module/source-filename warnings occur.

## Interface and limits

[card_cpu_bus.sv](../../../../MacLC_MiSTer/tests/iie/fixtures/experiments/card-cpu-rtl/card_cpu_bus.sv) presents a held byte transaction:
`valid`, 16-bit CPU `address`, 17-bit ordinary main/aux `ram_address`, `write`,
`write_data`, `sync` and `vector_pull`. A rising edge with `valid && ready`
samples `read_data` or completes one write and advances the CPU. Consecutive
ready edges are separate transactions even if addresses are identical. Memory
must assert ready only when the write is committed. Reset suppresses valid
immediately and cancels the CPU transaction; an external adapter must discard
any old response. Already committed writes remain committed.

The wrapper stops CE while awaiting completion. IRQ/NMI sampling therefore
also stops; interrupt timing under waits is not validated. `halted` exposes
WAI/STP; WAI wakeup needs an independent tick policy before production use.
There is no real-time 1.02/1.9 MHz scheduling, clock crossing or silicon timing
claim. Decimal behavior, interrupt entry, all opcodes and dummy-cycle accuracy
need separate qualification.

`iie_banking` covers RAMRD/RAMWRT, ALTZP, 80STORE/PAGE2/HIRES selection and
ordinary language-card control. It follows the archived implementation's reset
policy, including initial language-card write enable. Card firmware protection,
host contexts, Cx ROM selection, keyboard/status reads and video are excluded.
The test maps FFFA..FFFF to uploaded context-1 offsets 3FFA..3FFF; this is the
existing candidate mapping, not hardware evidence.

The testbench supplies candidate trap statuses and A5/17 read data and releases
captures after a bounded delay. It does not execute Conf, test register ACK or
address-read releases, or join MAME to RTL. Active display trap selection and
Gemini semantics remain unresolved.

The archive revision is c701e64099d633a26cb1de002edfae07fb16a8fa. CPU/ALU carry
Jamie Blanks copyright notices without an explicit reuse grant; apple2.v also
has unresolved reuse permission. Sources and original payloads remain ignored,
unchanged, with hashes in results. This is an experiment, not a cleared source
dependency for a distributable core.

```powershell
& 'C:/Users/Elle/.cache/codex-runtimes/codex-primary-runtime/dependencies/python/python.exe' -B ../MacLC_MiSTer/tests/iie/fixtures/experiments/card-cpu-rtl/run.py
```
