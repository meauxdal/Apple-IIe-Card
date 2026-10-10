# External Cx scan continuation

The original monitor now completes its first external boot-signature read after
the live BS3 mismatch. With the explicit initial-fill fixture, `$C505` reads
`$EA` from candidate backing `$2C505`. Original `$FAC9/$FACC` reject it against
`$FB06=$03`, then `$FABC/$FABE` decrement the page and load A=`$C4`.
The CPU stops at the next original BS3 instruction `$FAC0`, before requesting
the matching handler. No monitor bytes or CPU registers are patched.

| Fixture | CODE 5 | CODE 6 |
| --- | --- | --- |
| slot6 | [pass](../../../../MacLC_MiSTer/tests/iie/fixtures/experiments/card-external-cx/results-5-slot6.json) | [pass](../../../../MacLC_MiSTer/tests/iie/fixtures/experiments/card-external-cx/results-6-slot6.json) |
| override | [pass](../../../../MacLC_MiSTer/tests/iie/fixtures/experiments/card-external-cx/results-5-override.json) | [pass](../../../../MacLC_MiSTer/tests/iie/fixtures/experiments/card-external-cx/results-6-override.json) |

The candidate accepts selected external reads throughout `$C100-$C7FF`, with
the existing internal-ROM and slot-3 selectors taking precedence. External
addresses map to physical `$20000 + CPU address`. The actual new scan covers
only `$C505`; the inherited `$C307` probe, internal Cx accesses and `$CFFF`
release remain checked. External writes and external C8 routing remain open.

The fixture verifies all 1792 external-page bytes against the original
[initializer fill](../card-slot3-recovery/REPORT.md), with its source hashes
checked. No CNxx uploads are selected. This supplies a bounded pre-upload
snapshot, not configured slot-ROM contents or physical card wiring. Host
flag/settings inputs retain the previous fixture's meaning; their names do
not qualify real boot-device selection.

Both drivers retain the first four original host services, 206 live PDS
transactions, 44 register records, 20 saves/returns and four checked RTI
contexts. Full host worlds, driver CODE, guarded framebuffers and original
banner match. The scan adds 28 CPU completions and two RAM writes, ending with
18,564 completions, 1,427 committed writes and 19,854 backend operations.
Native accounting drains and all 256 KiB pass the transport comparison.
The eight-instruction scan suffix is checked independently.

The [CODE 5](../../../../MacLC_MiSTer/tests/iie/fixtures/experiments/card-external-cx/control-5-slot6.json) and [CODE 6](../../../../MacLC_MiSTer/tests/iie/fixtures/experiments/card-external-cx/control-6-slot6.json) controls
route external scan reads to internal ROM while preserving the earlier
slot-3 probe. The completion oracle rejects `$C505 -> $20505 = $38` against
the independently required `$2C505 = $EA`. Host services and full host-world
checks still pass; no successful scan or drained endpoint is claimed for
these controls.

The next step is to compose the separately checked
[matching handler](../card-boot-service3-resource/REPORT.md) into this live
scan. That second BS3 call, Resource Manager behavior, configured uploads and
full Startup are not qualified here. Production RTL, MacLC and sys are
unchanged. No Quartus build was run. Card/binding Verilator `-Wall` passes
with inherited filename, unused-signal and unconnected-output exclusions.
Generated files remain under ignored `local/experiments/card-external-cx/`.

```powershell
& 'C:/Users/Elle/.cache/codex-runtimes/codex-primary-runtime/dependencies/python/python.exe' -B ../MacLC_MiSTer/tests/iie/fixtures/experiments/card-external-cx/run.py --driver 5 --profile slot6
```

Use `--driver 6`, `--profile override` or `--routing-control` for the other
bounded cases. The routing control uses the slot6 profile.
