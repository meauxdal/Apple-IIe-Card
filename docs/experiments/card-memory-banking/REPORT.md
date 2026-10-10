# Bounded diagnostic memory banks

2026-10-24. A separate generated candidate executes the original `$2198-$223E`
memory test and stops at SYNC `$2046`, before the firmware-overlay test.
The actual CPU returns X=`$00`; reaching the next PC alone is not counted as
success. The unresolved banking hardware stop does not gate this simulation.
Frozen candidates, guest bytes, MacLC projects and upstream sys are unchanged.

The original diagnostic writes `$80` to auxiliary `$0000`, sets CPU `$C02B`
bit 4, writes/reads `$81`, clears bit 4 and requires `$80` again. It also checks
independent main/aux `$B000`, both language-card `$D000` banks and main/aux
`$E000`. [run.py](../../../../MacLC_MiSTer/tests/iie/fixtures/experiments/card-memory-banking/run.py) checks the exact original diagnostic bytes in both
forks and records their hashes in [results.json](../../../../MacLC_MiSTer/tests/iie/fixtures/experiments/card-memory-banking/results.json). The original
monitor is separately hash-checked; it does not establish a physical address
for the alternate zero-page context.

[prepare.py](../../../../MacLC_MiSTer/tests/iie/fixtures/experiments/card-memory-banking/prepare.py) preserves the previous generator and extends only a
new ignored variant under `local/experiments/card-memory-banking/`:

- A CPU `$C02B` shadow preserves read/modify/write values; bit 4 selects a
  separate byte only for auxiliary `$0000`. Its physical byte `$30000` is an
  explicit candidate allocation, asserted zero in the frozen starting image.
  Other auxiliary zero-page/stack accesses with bit 4 set are guarded. A full
  alternate zero-page/stack mapping and physical hardware location are unknown.
- Ordinary main/aux selection uses the existing RAMRD/RAMWRT logic. CPU
  `$C083/$C08B` select the existing language-card mapping; this candidate opens
  only the tested `$D000/$E000` addresses with the corresponding RAM read/write
  enables. Other high-memory guards remain. The previous firmware/protection
  and NMI hypotheses are preserved.
- `$C02B` changes occur on CPU completion. Reset clears the new shadow.
  Bits other than bit 4 have no new effects assigned here.

Four actual-CPU/native-SDRAM runs pass, covering both original Startup forks at
clock phases 2/7 ns. Each checks 1,463 PDS transactions, 3,088 backend operations,
1,220 physical writes, 62 captures and 773 completed CPU cycles. All 256 KiB
match independently specified final bytes, including the distinct values below.
The final JSR leaves `$2045` on the stack and S returns to `$FD`. Existing held
transactions, committed writes, contention, refresh, aliases and reset-drain
checks remain active. Binding/card Verilator lint passes with the existing
filename, unused-signal and unconnected-output exclusions.

| Candidate physical byte | Final value |
| --- | --- |
| `$10000` / `$30000` | `$80` / `$81` |
| `$0B000` / `$1B000` | `$80` / `$81` |
| `$0E000` / `$1E000` | `$80` / `$85` |
| `$0C000` / `$0D000` | `$81` / `$82` |
| `$1C000` / `$1D000` | `$84` / `$83` |

Ignoring the alternate-context bit or aliasing the two language-card `$D000`
banks causes the original CPU comparisons to take their failure path: X remains
`$80` at SYNC `$223E`, before RTS. The test observes that failure directly;
it does not repair the auxiliary stack or require a failed test to return to
`$2046`. No original Macintosh execution beyond the prior measured prefix,
full Quartus build or hardware behavior is claimed.

Next gates are `$2143` firmware-overlay behavior at `$C028/$C02B/$FFFA`, then
`$2163` controller softswitch/readback behavior at `$C0E0-$C0EF`, followed by
the final diagnostic report. The physical alternate-context map, normal firmware
execution and original-card compatibility remain open.

```powershell
& 'C:/Users/Elle/.cache/codex-runtimes/codex-primary-runtime/dependencies/python/python.exe' -B ../MacLC_MiSTer/tests/iie/fixtures/experiments/card-memory-banking/run.py
```
