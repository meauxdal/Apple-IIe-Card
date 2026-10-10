# Matching BS3 through the live monitor scan

Original CODE 5/6 now execute the matching BS3 resource path after the monitor's
external `$C505` probe. The monitor naturally decrements A/page from `$C5` to
`$C4`, requests BS3 again, receives saved P `$A5->$A7` through the original
receiver and takes `$FAC2` BEQ to `$FA9B`. No monitor bytes or card CPU registers
are patched. The CPU stops before executing `$FA9B`.

| Fixture | CODE 5 | CODE 6 |
| --- | --- | --- |
| slot6 | [pass](../../../../MacLC_MiSTer/tests/iie/fixtures/experiments/card-boot-service3-live-match/results-5-slot6.json) | [pass](../../../../MacLC_MiSTer/tests/iie/fixtures/experiments/card-boot-service3-live-match/results-6-slot6.json) |
| override | [pass](../../../../MacLC_MiSTer/tests/iie/fixtures/experiments/card-boot-service3-live-match/results-5-override.json) | [pass](../../../../MacLC_MiSTer/tests/iie/fixtures/experiments/card-boot-service3-live-match/results-6-override.json) |

The override case also clears the original host flag. Both fixtures execute
the original STR `$5101` selection, conversion and renderer. GetResource's
result and HLock/HUnlock remain modeled, with stack arguments, A0 and one
call each checked. This does not execute the Macintosh Resource Manager.

The 77-byte original resource retains explicit guarded allocation slack.
All 76 characters become cache data with cleared dirty bytes, and 77 bytes
after the Pascal prefix are transformed: the first trailing guard changes
`$5A->$DA`, with all other guards intact. Full guarded framebuffer predictions
cover the existing 160 visible banner cells plus 76 resource cells in mode-zero
lores, for both color and monochrome drivers. No actual resource bytes are
changed on disk.

Each positive checks five host services, 260 live PDS transactions, 55 register
records, 25 saves/returns and five RTI contexts. Only the fifth return's zero
bit changes; A/X/Y/SP and other status bits retain their captured values.
Full intermediate/final host worlds and CODE match. Original banner and
external-probe checks remain active. Native accounting drains with 61 captures,
18,699 CPU completions, 1,437 committed writes and 19,988 backend operations;
all 256 KiB pass the transport comparison.

The [CODE 5](../../../../MacLC_MiSTer/tests/iie/fixtures/experiments/card-boot-service3-live-match/control-5-slot6.json) and [CODE 6](../../../../MacLC_MiSTer/tests/iie/fixtures/experiments/card-boot-service3-live-match/control-6-slot6.json) controls
skip only original BSET `$1E0C-$1E11`. Checked PC pairs, identical before/after
worlds and unchanged CODE verify the injection. Resource, rendering and full
host-world checks still pass. The receiver oracle rejects `$A5` instead of
`$A7` at the fifth service's P return, before CPU release. These controls do
not claim a successful BEQ or drained endpoint.

Initializer snapshots, zero-volume service 1, capture-gated host polling and
the explicit no-CNxx-upload fill retain the
[external scan fixture's](../card-external-cx/REPORT.md) limits. Physical ROM
wiring, configured uploads, Resource Manager allocation, OS timing and full
Startup remain open. Next continue the monitor from `$FA9B`; mode changes and
continuous initialization remain separate integration work. Production RTL,
MacLC and sys are unchanged; no Quartus build was run.

Card/binding Verilator `-Wall` passes with inherited filename, unused-signal
and unconnected-output exclusions. Results pin sources and captures; generated
files remain under ignored `local/experiments/card-boot-service3-live-match/`.

```powershell
& 'C:/Users/Elle/.cache/codex-runtimes/codex-primary-runtime/dependencies/python/python.exe' -B ../MacLC_MiSTer/tests/iie/fixtures/experiments/card-boot-service3-live-match/run.py --driver 5 --profile slot6
```

Use `--driver 6`, `--profile override` or slot6-profile `--control` for the
other bounded cases.
