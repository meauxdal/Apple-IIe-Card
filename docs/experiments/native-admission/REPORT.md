# Optional native admission

2026-10-23. Source-pinned experiment only. The live MacLC controller and upstream
sys were not edited. [Results](../../../../MacLC_MiSTer/tests/iie/fixtures/experiments/native-admission/results.json) record source hashes and command-model
checks. No Quartus build or hardware timing validation.

`fair-native.patch` adds `FAIR_NATIVE_ADMISSION=0` to the controller pinned at
SHA256 `953c6a255646ced9ce01cc5b0367bfe496e6fc24aa747d3135fc36d9315f2d04`.
The runner generates the patched full source only under ignored
`local/experiments/native-admission/`, preserving its GPL notice.

Default zero retains idle-only admission. Value one makes native requests
eligible even while host OE/WE remains asserted. A turn bit alternates CPU and
native selection when both are eligible; it updates only on their actual
admission. Floppy windows, download grants, parity, guards and refresh thresholds
retain their existing precedence. Every ACTIVE field and ownership/ACK choice
uses the same selected grant. Command sequencing, data retiming, posted ACK and
write commit behavior are unchanged. Native transfers remain whole words.

| Check | Result |
| --- | --- |
| Default-off negative control | Completed host OE held high denies native for 600 ticks; withdrawing OE restores progress. |
| Fair mode, same held host level | Native completes while the completed CPU request remains asserted. |
| Bounded concurrent windows | 169 CPU reads, 64 native operations, 23 floppy windows, 34 download writes and 12 runtime refreshes complete. |
| Contested grants | CPU wins 7 and native 16; both eligible directions are exercised. |
| Native latency in that workload | Maximum 42 controller ticks to ACK; this includes posted write ACKs, not write-completion latency. |
| Refresh in bounded workload | Maximum observed interval 348 ticks; asserted ceiling 550 for this schedule. Floppy data arrives within its 12-tick window after a 12-tick guard. |
| Commit/data | Each native/download write commits once; native ACK still precedes CAS. CPU, native and floppy private read data remain distinct. |
| Unbounded exclusion | A held floppy guard denies CPU/native for 1100 ticks and defers refresh. On release, overdue refresh precedes their resumed grants. |

Thus admission is conditionally fair; it cannot establish a finite latency bound
under unbounded floppy/download exclusions. The bounded workload is a concrete
schedule, not a proof for all traffic or a statement that its artificial clock
period meets board timing.

The actual local `tb_icache_seam.v` regression was rerun against both parameter
values. Each positive run passes 107 checks with zero errors; each deliberate
`SDRAM_NO_DONE_LEVEL_FIX` negative run detects three stale-done violations.
Scratch copies add only the parameter setting and explicitly inactive native
inputs: the old bench left that unused port unconnected. No seam assertions or
stimulus were changed. Logs remain ignored alongside the generated controller.

For composition, import `patched(original_utf8_text)` from `run.py`, then apply
`native-byte-memory/prepare.py`'s `byte_support` transform. The independent
unified patches both touch the module header and should not be blindly stacked.
The byte-memory experiment separately checks the combined source; neither
parameter is enabled in the live controller.

Reproduce from the repository root with bundled Python:

```powershell
& $py -B ../MacLC_MiSTer/tests/iie/fixtures/experiments/native-admission/run.py
```

Each WSL command has a 30-second bound. Full controller imports remain ignored;
the tracked patch contains only the optional admission change.
