# Live hires page and mixed-mode continuation

2026-10-25. This extends the [CODE 5 PAGE2 bridge](../card-hires-refresh/REPORT.md)
to PAGE1 and live mixed text/hires refresh. Original CODE 1/5/6 run against
the same held monitor, PDS endpoint and native-memory backend. Source baseline:
`66234171aec48de5856e13161343a9fe50e2fe42`.

[prepare.py](../../../../MacLC_MiSTer/tests/iie/fixtures/experiments/card-hires-live-modes/prepare.py) preserves the earlier experiments and parameterizes
transaction bounds and display mask in one stable generated bench. Original
mode setup selects the refresh paths; original renderer dispatch selects
color or monochrome output. No guest instruction bytes are patched.

| Driver/composition | Mode | Evidence |
| --- | --- | --- |
| CODE 5 full PAGE1 | `$20` | [guest/RTL pass](../../../../MacLC_MiSTer/tests/iie/fixtures/experiments/card-hires-live-modes/results-5-20.json) |
| CODE 5 full PAGE2 | `$22` | [guest/RTL pass](../../../../MacLC_MiSTer/tests/iie/fixtures/experiments/card-hires-refresh/results-22.json) |
| CODE 5 PAGE2, mixed 40-column text | `$26` | [guest/RTL pass](../../../../MacLC_MiSTer/tests/iie/fixtures/experiments/card-hires-live-modes/results-5-26.json) |
| CODE 6 PAGE2, mixed 80-column text | `$3E` | [guest/RTL pass](../../../../MacLC_MiSTer/tests/iie/fixtures/experiments/card-hires-live-modes/results-6-3e.json) |
| CODE 6 full PAGE1 | `$30` | [guest/RTL pass](../../../../MacLC_MiSTer/tests/iie/fixtures/experiments/card-hires-live-modes/results-6-30.json) |
| CODE 6 full PAGE2 | `$32` | [guest/RTL pass](../../../../MacLC_MiSTer/tests/iie/fixtures/experiments/card-hires-live-modes/results-6-32.json) |
| CODE 5 PAGE2, mixed 80-column text | `$3E` | [guest/RTL pass](../../../../MacLC_MiSTer/tests/iie/fixtures/experiments/card-hires-live-modes/results-5-3e.json) |
| CODE 6 PAGE2, mixed 40-column text | `$36` | [guest/RTL pass](../../../../MacLC_MiSTer/tests/iie/fixtures/experiments/card-hires-live-modes/results-6-36.json) |

[run.py](../../../../MacLC_MiSTer/tests/iie/fixtures/experiments/card-hires-live-modes/run.py) checks every original host transaction and returned byte or
word against the held card fixture. Each case refreshes 8,192 main-memory
hires bytes. Mixed 40-column text additionally reads 1,024 main bytes;
80-column text reads 1,024 paired main/aux words. Original code converts
7,680 visible hires bytes, then draws 192 full or 160 mixed graphics rows
and 160/320 mixed text cells. Unselected host graphics memory remains zero.

Before both ACKs, independent oracles check complete 640x480 framebuffers
and guards, both raw pages, dirty maps, 30,848 converted-buffer bytes and
guards, the whole A5 world, unchanged CODE 1 and permitted driver mutations.
The selected hires page retains 512 dirty holes. Mixed text clears only
the visible bottom four rows. Color expectations use the reconstructed
software artifact decoder; monochrome expectations use the delayed bitstream.
Both reuse the earlier font-derived glyph model.

All cases check both card RTIs, restored registers/flags/stack, the `$FB65`
card boundary and host return `$20281C`, SP=`$3F0000`. Inherited contention,
exact-once, drain, transport and independent monitor text-clear checks remain
active. Verilator `-Wall` passes with inherited exclusions. Full PAGE1 requires
8,222 host transactions, full PAGE2 8,223 and mixed PAGE2 9,247. The later
service-4 `$0650-$06F7` payload leaves the selected graphics/text unchanged.

The [control](../../../../MacLC_MiSTer/tests/iie/fixtures/experiments/card-hires-live-modes/control-results.json) shifts the raw-image destination by one
byte during color mixed refresh. The image/guard oracle rejects it before
either ACK. Result files pin source/input hashes and captured output hashes.
Generated sources, guest assets and traces remain under ignored
`local/experiments/card-hires-live-modes/`.

MAME shutdown is intermittent after the debugger's validated guest return.
Each positive result records `host_shutdown`: normal zero exit or a 20-second
shutdown timeout followed by termination. Guest state, pixels and successful
RTL drain are required in either case; nonzero exits and Lua errors fail.
These bounded cases take roughly one to two minutes.

Geometry, allocation, mode, firmware and card RAM remain injected; QuickDraw,
physical routing, runtime pause semantics and architectural RAM qualification
retain their earlier boundaries. The separate [PAGE1 mixed continuation](../card-hires-page1-mixed/REPORT.md)
now checks service-4 cache/pixel updates in all four driver/column cases.
Double-hires, timed flashing and continuous initialization remain open. No production RTL, MacLC, sys, CPU
source or Quartus changes.

Run each case separately. Add `--mixed 40` or `--mixed 80` for PAGE2; mixed
PAGE1 is deliberately rejected until its service-4 cache updates are qualified:

```powershell
& 'C:/Users/Elle/.cache/codex-runtimes/codex-primary-runtime/dependencies/python/python.exe' -B ../MacLC_MiSTer/tests/iie/fixtures/experiments/card-hires-live-modes/run.py --driver 5
& 'C:/Users/Elle/.cache/codex-runtimes/codex-primary-runtime/dependencies/python/python.exe' -B ../MacLC_MiSTer/tests/iie/fixtures/experiments/card-hires-live-modes/run.py --driver 5 --page2 --mixed 40
& 'C:/Users/Elle/.cache/codex-runtimes/codex-primary-runtime/dependencies/python/python.exe' -B ../MacLC_MiSTer/tests/iie/fixtures/experiments/card-hires-live-modes/run.py --driver 6 --page2 --mixed 80
& 'C:/Users/Elle/.cache/codex-runtimes/codex-primary-runtime/dependencies/python/python.exe' -B ../MacLC_MiSTer/tests/iie/fixtures/experiments/card-hires-live-modes/run.py --driver 5 --page2 --mixed 40 --control
```

[run-remaining.ps1](../../../../MacLC_MiSTer/tests/iie/fixtures/experiments/card-hires-live-modes/run-remaining.ps1) reruns the four additional cases sequentially,
stopping on the first failure. Allow roughly four to eight minutes:

2026-10-26: all four additional guest/RTL runs pass, including full framebuffer
checks and both ACKs/RTIs. All 147 distinct recorded input/output hashes verify.
All four report shutdown timeout after validated guest return. Icarus compilation
and binding Verilator `-Wall` pass with the inherited exclusions.

```powershell
& ./../MacLC_MiSTer/tests/iie/fixtures/experiments/card-hires-live-modes/run-remaining.ps1
```
