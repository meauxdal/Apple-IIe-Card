# Original PAGE2 refresh and runtime hold

2026-10-25. Original CODE 5/6 now execute a populated lores PAGE2 mode change,
refresh 1,024 bytes through live indexed PDS/native memory, render the changed
cells, and complete services 1 and 4 with two card RTIs. Both framebuffer
formats match independent pixel images before either ACK is forwarded.

[prepare.py](../../../../MacLC_MiSTer/tests/iie/fixtures/experiments/card-display-page2/prepare.py) extends the pinned service-4 renderer in an isolated
candidate. The host requests mode word `$0002` with previous resolved mode zero,
checked initializer snapshots, and a defined prior page-1 image/cache of zeros.
After the original mask prefix, `$07AE` resolves PAGE2, detects a changed mode,
and calls `$081A`. The native card is held at its first service-1 report. The
bench supplies a separate 1,024-byte pattern at main `$0800-$0BFF` at that held
boundary; it does not derive expected data from DUT read responses.

The original handler clears bit 3 of command `+$20` (`$88 -> $80`), programs
mask `$10/$13`, expands it to `$30/$33` for the page comparison, and sets command
bit 3 again. It clears control `+$0D` bit 3, sets index `$0800`, and reads all
1,024 bytes through byte port `+$10`. `$09CA-$09D0` builds dirty/data cache pairs.
All 1,055 host transactions, including every returned byte, are checked.

The previous candidate recognized `$80` as a restart only with mask `$FC` and
faulted under the runtime mask. This candidate accepts armed byte `$80` with a
non-`$FC` mask as a runtime hold and clears that hold on `$88`. New CPU admission
stops while accepted memory work can finish; capture and execution state remain
intact. During the tested hold, CPU completions and capture count stay fixed,
the original service-1 capture remains present, and no reset becomes pending.
The existing cold-start/reset decode is retained and exercised by startup.
This is a software-derived candidate policy, not measured Gemini bit semantics.
Pausing with outstanding CPU work, other command combinations and mask `$FC`
runtime ambiguity remain unqualified.

The page-comparison renderer visits all 960 visible cells and draws the 957
whose data differ from page 1. Three unchanged zero cells retain the matching
prior pixels. All visible dirty bits clear; 64 page-2 memory holes remain dirty.
The later real service-4 report updates 168 page-1 pairs without changing the
displayed PAGE2 pixels. Whole 640x480 framebuffers and both 64-byte guards match
the independent address/pixel oracle at both service boundaries. Whole A5 worlds
and allowed driver mutations are checked before and after ACK.

Each positive run at fast pacing, 2 ns phase has 18,052 CPU completions, 1,388
physical RAM writes and 20,349 backend operations. Both RTIs restore A/X/Y,
flags and stack; the card stops before `$FB65`, and the host returns to polling
at `$20281C`, SP=`$3F0000`. Native contention, drain, exact-once, transport and
the independent main/aux text-clear checks remain active. The transport shadow
is not an independent architectural RAM oracle. Card/binding Verilator `-Wall`
passes with inherited exclusions.

The negative control disables the runtime-hold branch. The original command
write faults at transaction 4, before either ACK. Results and hashes are in
[CODE 5](../../../../MacLC_MiSTer/tests/iie/fixtures/experiments/card-display-page2/results-5.json), [CODE 6](../../../../MacLC_MiSTer/tests/iie/fixtures/experiments/card-display-page2/results-6.json) and
[control](../../../../MacLC_MiSTer/tests/iie/fixtures/experiments/card-display-page2/control-results.json). Run each bounded case separately:

```powershell
& 'C:/Users/Elle/.cache/codex-runtimes/codex-primary-runtime/dependencies/python/python.exe' -B ../MacLC_MiSTer/tests/iie/fixtures/experiments/card-display-page2/run.py --driver 5
& 'C:/Users/Elle/.cache/codex-runtimes/codex-primary-runtime/dependencies/python/python.exe' -B ../MacLC_MiSTer/tests/iie/fixtures/experiments/card-display-page2/run.py --driver 6
& 'C:/Users/Elle/.cache/codex-runtimes/codex-primary-runtime/dependencies/python/python.exe' -B ../MacLC_MiSTer/tests/iie/fixtures/experiments/card-display-page2/run.py --driver 5 --control
```

The mode request is injected; it is not produced by a live card PAGE2 switch.
Initializer snapshots, modeled absent resource, injected geometry, candidate
routing, harness-serviced earlier switches and the poll-admission barrier remain
boundaries. No MacLC, sys, CPU source or Quartus changes were made.

Next: recover the original CODE 2 `$0340` glyph construction using supplied
`FONT` `$6488` before text rendering, then qualify hires and mixed modes. Bind
live switch-derived host modes and continuous initialization separately.
