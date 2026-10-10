# Bounded firmware-vector overlay

2026-10-24. The original `$2143-$2162` overlay diagnostic now executes on the
unchanged archived WDC CPU and returns X=`$00`. The isolated candidate stops
at SYNC `$204F`, after the caller's result check and before the controller test.
Prior candidates, original payloads, MacLC projects and upstream sys are preserved.

The diagnostic selects `$C082`, reads `$FFFA`, ORs `$80` into a `$C02B` read
and writes it to `$C028`. It compares `$FFFA` again. Equality leaves X=`$82`;
inequality clears `$C02B` bit 3 and returns X=`$00`. Exact original bytes from
both Startup forks are checked and hashed in [results.json](../../../../MacLC_MiSTer/tests/iie/fixtures/experiments/card-firmware-overlay/results.json).
The monitor also sets `$C02B` bit 7 before reading `$C028`, but this slice
implements only the diagnostic's write access.

[prepare.py](../../../../MacLC_MiSTer/tests/iie/fixtures/experiments/card-firmware-overlay/prepare.py) generates a separate candidate under ignored
`local/experiments/card-firmware-overlay/`. A completed `$C028` write with
bit 7 set latches `$C02B` bit 3. That bit selects independent backing for
the six CPU vector reads at `$FFFA-$FFFF`; clearing it restores the diagnostic
vectors. These bit effects and the physical mapping are explicit hypotheses,
not recovered complete hardware behavior. Other firmware ranges remain guarded.

The captured Conf-only uploads contain identical `$FFFA` bytes at both uploaded
vector sets. They cannot alone demonstrate the required inequality. This runner
therefore adds a separate candidate initialization through real PDS transactions
before CPU reset: six original monitor vector bytes, `$FB,$03,$62,$FA,$FA,$C3`,
are uploaded and read back at host context 1, index `$FFFA`, byte port `+$10`.
The candidate physical allocation is `$2FFFA-$2FFFF`, asserted empty in the
starting image. This is an additional preload, not the captured Conf upload
sequence or recovered original monitor placement. No successful read value is
synthesized: the CPU obtains both compared bytes through the native SDRAM path.

Four runs cover both original forks at clock phases 2/7 ns. Each passes 1,479
PDS transactions, 3,161 backend operations, 1,228 physical writes, 62 captures
and 831 CPU cycles. Checks require actual X=`$00`, two ordinary `$FFFA` reads
from `$23FFA/$2FFFA` returning `$00/$FB`, and the original final bit-3 clear.
All 256 KiB match independently specified final bytes; only the six preload
bytes and the final JSR return byte `$4B` extend the previous expected image.
Existing held-transaction, commit, ownership, contention, refresh and reset-drain
checks remain active. Binding/card Verilator lint passes with the existing
filename, unused-signal and unconnected-output exclusions. Disabling the overlay
takes the original equality/failure path with X=`$82` at RTS `$2162`.

The full local Apple-II archive is hash-checked; the CPU/ALU files are verified
byte-for-byte against its original sources. Its ordinary ROM decoder uses
`A[13:0]` and has no `$C028/$C02B` card decode to reuse. Original monitor bytes
are also hash-checked. This slice establishes neither normal firmware execution
nor original Macintosh Startup beyond the measured prefix. No Quartus build or
hardware claim follows.

Reusable artifacts are `prepare.py`'s twelve-file closure and the generated
`tb_binding.sv`, `stimulus0.txt`, `stimulus1.txt`, `expected0.hex`, `expected1.hex`
and capture traces in the ignored work directory. The next controller stage
starts at `$204F`; its JSR pushes `$2051`. The existing `$C0E8` trap remains
active, including the controller test's later BIT read. No evidence here assigns
trap suppression to `$C02B` bit 3; final composition must account for that read
explicitly without claiming the original Conf host flow handles it.

```powershell
& 'C:/Users/Elle/.cache/codex-runtimes/codex-primary-runtime/dependencies/python/python.exe' -B ../MacLC_MiSTer/tests/iie/fixtures/experiments/card-firmware-overlay/run.py
```
