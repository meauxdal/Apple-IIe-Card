# Finite card memory timing comparison

2026-10-23. All four recorded variants pass the same 1325 original PDS
requests, 39 captures and full 256 KiB memory comparison. Each completes 1192
physical writes. [results.json](../../../../MacLC_MiSTer/tests/iie/fixtures/experiments/card-memory-timing/results.json) records source pins and trace
hashes; this report summarizes those results without rerunning them.

`run.py` composes isolated clock-placement, native-byte-write and fair-admission
variants under ignored `local/experiments/card-memory-timing/`. The unchanged
baseline and reference MacLC checkout remain separate. The bench uses the
actual SDRAM controller with a command-level chip model, 32.5 MHz system and
65 MHz memory clocks. Host and guarded floppy demand windows repeat at fixed
absolute memory ticks; a two-clock floppy mailbox and refresh also contend.
Runs take different total durations, so total competitor service counts differ.

Ordinary CPU memory latency covers 193 reads and 8 writes, excluding I/O and
trap cycles. Values are nanoseconds from offered cycle to completion.

| Variant | Read median / max | Write median / max | Reads / writes over 1.02 MHz cycle | Reads / writes over 1.9 MHz cycle |
| --- | --- | --- | --- | --- |
| Backend CDC baseline | 461.549 / 984.639 | 984.639 / 1015.409 | 1 / 8 | 39 / 8 |
| PDS-only CDC | 261.529 / 738.433 | 738.433 / 769.201 | 0 / 0 | 24 / 7 |
| PDS-only CDC, byte writes | 261.529 / 738.433 | 338.449 / 630.745 | 0 / 0 | 25 / 1 |
| PDS-only CDC, byte writes, fair admission | 246.145 / 692.281 | 269.221 / 276.913 | 0 / 0 | 22 / 0 |

Thresholds are full cycles: 980.392 ns at 1.02 MHz and 526.316 ns at 1.9 MHz.
Byte writes reduce backend operations from 2580 to 1388 without reducing
physical writes. All capture traces have the same recorded SHA256.

These finite observations are neither worst-case latency bounds nor an
implemented CPU enable schedule. The traffic is synthetic, only one clock
phase and one original stimulus fork are measured, and 22 reads still exceed
the faster full-cycle threshold in the final variant. Refresh, downloads and
real guarded floppy traffic require justified bounds before activation. No
Quartus, static timing or hardware claim follows from this simulation.
