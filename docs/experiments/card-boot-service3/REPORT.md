# Live first boot-service-3 return

Original CODE 5/6 now service the monitor's first BS3 request at `$FAC0` through
live PDS. All three inherited flag/settings fixtures take the mismatch branch
at `$1DB8`, clear saved P's zero bit and return through the original receiver.

| Fixture | Saved A | CODE 5 | CODE 6 |
| --- | --- | --- | --- |
| slot6 | `$C5` | [pass](../../../../MacLC_MiSTer/tests/iie/fixtures/experiments/card-boot-service3/results-5-slot6.json) | [pass](../../../../MacLC_MiSTer/tests/iie/fixtures/experiments/card-boot-service3/results-6-slot6.json) |
| slot8 | `$C7` | [pass](../../../../MacLC_MiSTer/tests/iie/fixtures/experiments/card-boot-service3/results-5-slot8.json) | [pass](../../../../MacLC_MiSTer/tests/iie/fixtures/experiments/card-boot-service3/results-6-slot8.json) |
| override | `$C5` | [pass](../../../../MacLC_MiSTer/tests/iie/fixtures/experiments/card-boot-service3/results-5-override.json) | [pass](../../../../MacLC_MiSTer/tests/iie/fixtures/experiments/card-boot-service3/results-6-override.json) |

Fixture names do not qualify physical slots or device selection. The
[contract](../card-boot-service3-contract/REPORT.md) pins original handler and
monitor bytes. Matching and resource branches have separate
[direct-call coverage](../card-boot-service3-resource/REPORT.md).

Each live run uses fast pacing and phase 2 ns: 206 bridged PDS transactions,
44 saved-state records, 20 ordered saves/reads and four checked RTI contexts.
Only BS3's saved zero bit may change; A/X/Y/SP and other status bits retain
their captured values. The CPU stops at `$FAC2` before completing BEQ, with
A/zero-page `$01` equal to `$C5` or `$C7` and Y=5. Four completed receiver
returns gate this stop, excluding the opcode prefetch before NMI entry.

Full host worlds at service 4, BS2, BS3 and final return, buffers, CODE, pixels,
PC/SP, register records and bus rows match. The nine-byte banner/page oracle
remains active. Native accounting drains with 50 captures, 18,536 CPU
completions, 1,425 physical writes and 19,824 backend operations. All 256 KiB
pass the inherited DUT-derived transport comparison.

Incoming Z is already clear, so omitting BCLR would be an ineffective control.
The [CODE 5](../../../../MacLC_MiSTer/tests/iie/fixtures/experiments/card-boot-service3/control-5-slot6.json) and [CODE 6](../../../../MacLC_MiSTer/tests/iie/fixtures/experiments/card-boot-service3/control-6-slot6.json) controls
instead redirect `$1DB8` to the original BSET at `$1E0C`. Checked PC pairs and
full before/after worlds require only saved P bit 1 to change. Original CODE
bytes remain intact. The RTL oracle rejects the wrong fourth P return before
CPU release; no successful continuation or drained finish is claimed.

Initializer snapshots, host flag/settings inputs, zero-volume service 1,
capture-gated polling and terminal modeled idle status retain the
[previous fixture's](../card-boot-service2/REPORT.md) limits. Normal monitor
scanning beyond BEQ, matching resource calls over the live bridge, physical Cx
ROM routing and full Startup remain open. Next qualify the monitor's external
Cx reads and compose the separately checked matching handler into that scan.
Hardware testing does not block this step. Production RTL, MacLC and sys are
unchanged; no Quartus build was run.

Results pin sources and captures; generated files stay under ignored
`local/experiments/card-boot-service3/`.
Card/binding Verilator `-Wall` passes with the inherited filename,
unused-signal and unconnected-output exclusions.

```powershell
& 'C:/Users/Elle/.cache/codex-runtimes/codex-primary-runtime/dependencies/python/python.exe' -B ../MacLC_MiSTer/tests/iie/fixtures/experiments/card-boot-service3/run.py --driver 5 --profile slot6
```

Use `--driver 6`, `--profile slot8`, `--profile override` or `--control` for
the other bounded cases.
