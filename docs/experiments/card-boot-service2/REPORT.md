# Live boot service 2

Original CODE 5/6 now execute service 2 at `$1D66` after the monitor's `$FAB4`
request. The live PDS bridge carries its saved-A update through the original
receiver and third RTI. The monitor then stores/decrements the returned value
and stops before completing the service-3 opcode at `$FAC0`.

The [original-byte contract](../card-boot-contract/REPORT.md) identifies two
inputs: byte A5-`$5814` and the low nibble of word A5-`$86C`. A nonzero flag
returns `$C6`; a zero flag with nibble 1 returns `$C8`; other zero-flag cases
return `$C0 OR nibble`. BS2 changes only saved A. It performs no Toolbox call,
device-table traversal or disk access.

| Fixture | Flag / word | Returned A | CODE 5 | CODE 6 |
| --- | --- | --- | --- | --- |
| slot6 | `$00 / $A5B6` | `$C6` | [pass](../../../../MacLC_MiSTer/tests/iie/fixtures/experiments/card-boot-service2/results-5-slot6.json) | [pass](../../../../MacLC_MiSTer/tests/iie/fixtures/experiments/card-boot-service2/results-6-slot6.json) |
| slot8 | `$00 / $A5B1` | `$C8` | [pass](../../../../MacLC_MiSTer/tests/iie/fixtures/experiments/card-boot-service2/results-5-slot8.json) | [pass](../../../../MacLC_MiSTer/tests/iie/fixtures/experiments/card-boot-service2/results-6-slot8.json) |
| override | `$A5 / $A5B1` | `$C6` | [pass](../../../../MacLC_MiSTer/tests/iie/fixtures/experiments/card-boot-service2/results-5-override.json) | [pass](../../../../MacLC_MiSTer/tests/iie/fixtures/experiments/card-boot-service2/results-6-override.json) |

These names label initialized host-state fixtures; they do not qualify physical
slots or boot devices. The word's settings-resource producer is identified by
the static analyzer, but is not executed here. The flag's producer remains
unrecovered. The all-zero fixture returns `$C0`, covered by static analysis only.

All six runs use the fast rate and phase 2 ns. Each forwards 156 PDS transactions,
checks 33 progressive saved-state records and completes three NMI/RTI pairs.
Original service 4 still returns Y=9 and renders its checked pixels. BS2 returns
A through PDS `+$19` without CPU-register injection, preserving X/Y/SP/P.
The monitor reaches `$FAC0` with Y=5, zero-page `$00=0`, and A/`$01` equal to
`$C5` or `$C7` as appropriate. The nine-byte banner and both text pages retain
their architectural checks.

Native-memory accounting drains with 39 captures, 18,404 CPU completions,
1,415 writes and 19,693 backend operations. The inherited 256 KiB transport
shadow is DUT-derived. Independent host checks cover full worlds before
service-4 and BS2 ACKs and at the final boundary, buffers, CODE, renderer pixels,
all register records, PC/SP and exact bus rows. Original instructions and
baseline guest assets remain unchanged.

The missing-store controls for [CODE 5](../../../../MacLC_MiSTer/tests/iie/fixtures/experiments/card-boot-service2/control-5-slot6.json) and
[CODE 6](../../../../MacLC_MiSTer/tests/iie/fixtures/experiments/card-boot-service2/control-6-slot6.json) skip only `$1D84-$1D87`, leaving saved A unchanged.
Captured PC pairs, identical before/after worlds and expected retained CODE
bytes check the fault injection. The RTL oracle rejects the wrong third A
return before CPU release; the guest does not reject the omitted update.
Controls claim no successful continuation or drained finish.

Initializer snapshots, zero-volume service 1, status-poll scheduling and terminal
idle polling retain the [live register fixture's](../card-saved-register-live/REPORT.md)
limits. Physical mapping, OS interrupt timing, normal upload and complete Startup
remain unqualified. Production RTL, MacLC and sys are unchanged. Hardware testing
does not block this work; no Quartus build or hardware test is requested.

Next execute original service 3 using the returned candidate page and its
required settings/resource state. Generated files remain under ignored
`local/experiments/card-boot-service2/`; results record input/capture hashes.

```powershell
& 'C:/Users/Elle/.cache/codex-runtimes/codex-primary-runtime/dependencies/python/python.exe' -B ../MacLC_MiSTer/tests/iie/fixtures/experiments/card-boot-service2/run.py --driver 5 --profile slot6
```

Use `--driver 6`, `--profile slot8`, `--profile override` or `--control` for the
other bounded cases.
