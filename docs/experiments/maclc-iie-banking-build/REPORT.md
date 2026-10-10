# Bounded zero-page and protection build

2026-10-23. `MacLC_IIe_Banking` extends the IRQ candidate through the original
`$2058` zero-page test and `$20F6` protection test, stopping at SYNC `$2040`
before the softswitch tests. It does not complete Startup or Apple II boot.

Two explicit hypotheses implement the recovered Conf `$116` and `$33A`
expectations. Host control bit 2 inhibits auxiliary selection for CPU zero
page/stack; clearing it exposes the untouched auxiliary zero-page byte. CPU
`$E000`, with language-card reads disabled, maps to candidate firmware storage
`$26000`; control bit 4 permits writes there. Clearing bit 4 completes CPU
writes without changing that storage. The mapping and write-inhibit mechanism
are candidates, not recovered hardware facts. All other unsupported high-memory
accesses retain their guards. Full firmware ranges and later banking remain open.

Both original Startup forks pass native-SDRAM binding tests at clock phases
2/7 ns: 1,367 PDS requests, 2,802 backend operations, 1,206 physical writes,
463 completed CPU cycles and 46 captures. The new actual CPU reports are
`1,0,FF,0`. All 256 KiB match independently specified final bytes; the protected
write leaves firmware `$E000` complemented. Disabling auxiliary inhibit gives
report 2 instead of 0. Disabling protection leaves the CPU in its failure loop
and produces no next report. [binding-results.json](../../../../MacLC_MiSTer/tests/iie/fixtures/experiments/maclc-iie-banking-build/binding-results.json)
records these checks, source hashes and passing binding/card lint. Host helper
operations are replayed; original Macintosh execution beyond `$203A` is untested.

The generated host exports card boundary/fault signals to core USER. At the
current host clock, reaching `$2040` blinks about 1 Hz; a card fault blinks about
8 Hz and takes priority. Ordinary activity indication remains until either
condition. [led-results.json](../../../../MacLC_MiSTer/tests/iie/fixtures/experiments/maclc-iie-banking-build/led-results.json) checks the extracted LED logic,
including reset and priority. An unreported host stall need not assert a card
fault. The user-run full build fits at 24,101 ALMs and 482 RAM blocks;
all reported timing-summary checks have positive slack. On hardware, both
2.2.1 and 2.2.2d1 show a steady red light; the user clarified that USER stays
off after launch and lights only during reset. Reaching `$2040` is unconfirmed.
The compiled system source maps core USER to DE10-Nano `LED[0]` unless HPS
overrides it (`sys/sys_top.v:157`), while the external USER pin carries
`VGA_TX_CLK` (`sys/sys_top.v:184`). The I/O-board USER observation cannot locate
the card stop. Check DE10-Nano LED 0 on the existing build. Disk/HDD has a
separate path. The exact hardware stop remains unknown.

Baseline/IRQ projects, frozen RTL and upstream sys are preserved. Generated
variants remain under ignored local storage. [project-results.json](../../../../MacLC_MiSTer/tests/iie/fixtures/experiments/maclc-iie-banking-build/project-results.json)
records the new project and source hashes. The user runs the full build:

```powershell
Set-Location C:/Workspace/Git/MacLC_MiSTer
& 'C:/intelFPGA_lite/17.0/quartus/bin64/quartus_sh.exe' --flow compile MacLC_IIe_Banking
```

The RBF is in `output_files/IIe_Banking`.
Power-cycle for a complete reset, then launch Startup and observe DE10-Nano LED 0.
The deliberate stop still suspends Startup; slow blinking identifies that stop.
