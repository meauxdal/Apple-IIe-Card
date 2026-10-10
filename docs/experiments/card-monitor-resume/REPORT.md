# Monitor continuation with selected Cx ROM

2026-10-24. This separate candidate runs original Startup 2.2.1 monitor reset
through service 1, RTI to `$FBDF`, text clearing and the next service boundary
at `$FB63` (`$02,$04`). Service 4 has not executed. The existing WDC CPU is
unchanged. This bench still acknowledges services through the harness;
[runtime bridge](../card-runtime-bridge/REPORT.md) connects the original host.

[prepare.py](../../../../MacLC_MiSTer/tests/iie/fixtures/experiments/card-monitor-resume/prepare.py) extends the pinned monitor-entry candidate. Cx reads
now honor internal-ROM and slot-3 selection, with C8 latch rules from the
hash-checked Apple-II implementation. Unimplemented external slots fail closed.
External slot 3 uses candidate physical `$2C300-$2C3FF` and the original host's
`$00,$EA` fill, established by [original-byte checks](../card-slot3-recovery/REPORT.md).
Firmware resources remain preloaded; normal upload is not executed.

The earlier fixed view incorrectly supplied internal `$C307=$18`. The selected
external read supplies `$EA`, taking the original mismatch branch and following
80-column RAM probe. Five switch captures now occur before service 1:
`$C00E,$C001,$C055,$C054,$C000`. These are harness-serviced switches, not
Macintosh rendering. The original receiver still reports service 1 at `$C07D`
and returns with A/X/Y, flags and stack restored.

[run.py](../../../../MacLC_MiSTer/tests/iie/fixtures/experiments/card-monitor-resume/run.py) passes both rates at phases 2/7 ns: each run completes 17,920
CPU cycles, 1,378 physical RAM writes, 19,194 backend operations and seven
captures. Minimum completion gaps are 31/17 system clocks. There are 12,412
Cx reads, including one external `$C307` probe, and one `$CFFF` read. The next
opcode is held before completion; only one NMI service and one RTI execute.

The final 24x40 main text cells independently equal `$A0`, and the corresponding
960 auxiliary cells equal zero. Text-page holes contain firmware state and are
excluded from this architectural oracle. All 256 KiB also pass the existing
completed-store transport comparison; that broader shadow is DUT-derived.
Physical-commit, private-response, refresh, exact-once and contention checks
remain active. Card/binding Verilator `-Wall` passes with inherited exclusions.
[check_controls.py](../../../../MacLC_MiSTer/tests/iie/fixtures/experiments/card-monitor-resume/check_controls.py) rejects fixed-Cx misrouting and corrupted
external `$C307` data at the explicit probe checks.

CPU-to-host/physical ROM routing remains a candidate mapping. This run exercises
internal Cx selection and external slot 3; it does not independently qualify all
C8 latch transitions, other slots or D1/D2 routing. The unselected `$CFFF` read
returns explicit floating-data value zero and clears C8 selection. Inactive game
inputs, raw `$C02B` readback, display-store trap suppression and the receiver
overlay retain the monitor-entry model's limitations. Normal upload, service 4,
display rendering, global reset and physical timing remain open. The hardware
freeze is unresolved; this does not promote that build. No sys edits or Quartus
build were made.

```powershell
& 'C:/Users/Elle/.cache/codex-runtimes/codex-primary-runtime/dependencies/python/python.exe' -B ../MacLC_MiSTer/tests/iie/fixtures/experiments/card-monitor-resume/run.py --fast 0
& 'C:/Users/Elle/.cache/codex-runtimes/codex-primary-runtime/dependencies/python/python.exe' -B ../MacLC_MiSTer/tests/iie/fixtures/experiments/card-monitor-resume/run.py --fast 1
& 'C:/Users/Elle/.cache/codex-runtimes/codex-primary-runtime/dependencies/python/python.exe' -B ../MacLC_MiSTer/tests/iie/fixtures/experiments/card-monitor-resume/check_controls.py
```
