# MacLC IRQ diagnostic build

2026-10-23. The user confirms that the corrected baseline detects the card on
hardware, then freezes during Startup. Its exact hardware stop is unmeasured.
This separate `MacLC_IIe_IRQ` project extends the diagnostic endpoint from
`$202F` through the interrupt check to `$203A`, before JSR `$2058` banking.
Full Startup and Apple II boot remain unsupported.

The project reuses the full-address discovery fix, host hookup, 256 KiB SDRAM
reservation and cold-only memory initialization. It binds the existing
[IRQ candidate](../card-irq-system/REPORT.md), including its explicit opcode
`$02` NMI, temporary firmware overlay and command-bit-5 IRQ hypotheses.
These mechanisms are not established Gemini hardware behavior.

`prepare.py` derives a separate project from the user's current `MacLC_IIe`
settings. Baseline project files, frozen card RTL and sys are unchanged.
Generated variants remain under ignored `local/experiments/maclc-iie-irq-build`.
[project-results.json](../../../../MacLC_MiSTer/tests/iie/fixtures/experiments/maclc-iie-irq-build/project-results.json) records source and generated hashes.

`run.py` replays original uploads from both Startup forks and the measured
155-transaction host diagnostic through the actual binding, clock crossings
and native SDRAM controller with a command-level chip model. At system phases
2/7 ns, all four cases pass: 1,348 PDS requests including the ROM probe,
2,704 backend operations, 1,199 writes and 42 unchanged captures. Each has
one NMI, one IRQ, two RTIs and a restored stack. All 256 KiB are compared;
the saved IRQ PC permits only the previously observed `$2032/$2035` alternatives.
Suppressing either interrupt fails the original host status readback.
Binding/card Verilator lint passes. [binding-results.json](../../../../MacLC_MiSTer/tests/iie/fixtures/experiments/maclc-iie-irq-build/binding-results.json)
records results and source hashes. IRQ hardware behavior remains unverified;
no full Quartus compile was run by the agent.

Quartus 17.0.2 Analysis & Elaboration passes with zero errors and 174 warnings
in 69 seconds. The IRQ hierarchy is present and the warning count matches the
baseline build. [quartus-results.json](../../../../MacLC_MiSTer/tests/iie/fixtures/experiments/maclc-iie-irq-build/quartus-results.json) records the log and
project hashes. This does not establish fit or timing.

The user-run full compile succeeds. The reviewed fit uses 24,215 ALMs, 135 more
than the baseline card, with 482 RAM blocks, 45 DSPs and four PLLs unchanged.
All timing-summary checks pass with zero TNS; minimum setup/hold slack is
0.487/0.113 ns. Zero clocks are unconstrained; the four unconstrained input
ports and 50 output ports match the baseline exactly. Sixteen tested RTL
source hashes still match. [fit-results.json](../../../../MacLC_MiSTer/tests/iie/fixtures/experiments/maclc-iie-irq-build/fit-results.json) records report
and RBF hashes. The artifact is `output_files/IIe_IRQ/MacLC_IIe_IRQ.rbf` in the
MacLC checkout. Hardware testing is next.

Run the bounded checks with bundled Python:

```powershell
& $py -B ../MacLC_MiSTer/tests/iie/fixtures/experiments/maclc-iie-irq-build/run.py
```

The user builds the separate project:

```powershell
Set-Location C:/Workspace/Git/MacLC_MiSTer
& 'C:/intelFPGA_lite/17.0/quartus/bin64/quartus_sh.exe' --flow compile MacLC_IIe_IRQ
```

Output belongs in `output_files/IIe_IRQ`. Review fit/timing before testing.
Power-cycle for a complete card reset. Another wait/freeze is expected at the
next deliberate boundary; it cannot alone establish the exact execution point.
