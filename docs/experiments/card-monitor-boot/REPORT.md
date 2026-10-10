# Monitor banner and boot-service boundary

Original monitor firmware continues beyond service 4 to service 2 at `$FAB4`.
The bench injects saved Y=9 after the service-4 report, matching the original
host handler recovered by the [saved-register analyzer](../card-saved-register-return/REPORT.md).
It acknowledges service 4 through PDS, but does not execute Macintosh code or
the original saved-register exchange.

| Rate | Phase 2 ns | Phase 7 ns |
| --- | --- | --- |
| Normal | [pass](../../../../MacLC_MiSTer/tests/iie/fixtures/experiments/card-monitor-boot/results-0-2.json) | [pass](../../../../MacLC_MiSTer/tests/iie/fixtures/experiments/card-monitor-boot/results-0-7.json) |
| Fast | [pass](../../../../MacLC_MiSTer/tests/iie/fixtures/experiments/card-monitor-boot/results-1-2.json) | [pass](../../../../MacLC_MiSTer/tests/iie/fixtures/experiments/card-monitor-boot/results-1-7.json) |

Each run retains the original five reset display switches, service 1, both
receiver returns and the final service-2 report without ACK. There are three
NMI entries, two RTIs, 18,354 CPU completions, 1,411 physical writes and 19,645
backend operations. Minimum completion gaps remain 31/17 system clocks.
The original banner loop copies nine bytes from `$FF12..$FF0A` to
`$0417..$040F`, yielding `Apple //e`. All 960 visible main text cells and 960
auxiliary cells match the source-based page oracle. The original five-byte
reset-vector copy also matches. All 256 KiB pass the inherited transport
comparison; that shadow follows completed DUT stores rather than providing
an independent architectural oracle for all RAM.

The [misrouted-store control](../../../../MacLC_MiSTer/tests/iie/fixtures/experiments/card-monitor-boot/results-1-2-control.json) sends the CPU's `$0416`
store to `$0417`. It is detected by the banner oracle before a drained finish.
The [preserved-Y case](../../../../MacLC_MiSTer/tests/iie/fixtures/experiments/card-monitor-boot/results-1-2-preserved-y.json) keeps the existing local
latch value zero and records 256 copy iterations instead. It reaches service 2
but does not produce the normal banner. The source snapshot handles wrapping
`$FF09+Y` and the separate vector mapping; its nine RAM bytes in the Y=0 case
come from the pre-copy transport shadow. This is a diagnostic reproduction of
the missing host-return exchange, not a compatible mode.

The original host writes Y=9 into its Macintosh world, while the existing
candidate restores the CPU from local `$C078-$C07C` latches. Those paths are
not connected. The injected latch update demonstrates the required monitor
continuation without qualifying that missing exchange. Recover and connect
the original saved-register write/read traps before extending live host
dispatch to service 2. Physical ROM routing, normal upload, boot-device
service, normal keyboard input and full Startup remain unqualified.

The runner verifies the monitor-resume source/image pins before generating
only its own ignored sources. Original assets, production RTL, MacLC and sys
are unchanged. No Quartus build was run.

```powershell
& 'C:/Users/Elle/.cache/codex-runtimes/codex-primary-runtime/dependencies/python/python.exe' -B ../MacLC_MiSTer/tests/iie/fixtures/experiments/card-monitor-boot/run.py --fast 1 --phase 2
```

Use `--fast 0`, `--phase 7`, `--control` or `--preserve-y` for the other cases.
