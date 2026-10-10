# Completed display switch state

2026-10-24. [card_display_state.sv](../../../../MacLC_MiSTer/tests/iie/fixtures/experiments/card-display-state/card_display_state.sv) tracks eight display
switch latches and composes [card_trap_decode](../card-video/REPORT.md). It
advances the standalone display path without changing the frozen diagnostic
candidates, MacLC, sys or original sources.

The completed valid access updates TEXT, MIXED, PAGE2, HIRES and the raw
`$C05E/$C05F` latch on reads or writes. 80STORE, 80COL and ALTCHAR change only
on writes. Internal bit packing follows diagnostic order as a module interface
choice; it does not establish individual host `+$08` bit assignments. The latch
bits have named outputs. Side effects wait for `valid && complete`; holding a trap
does not change them. This differs deliberately from the separate softswitch
candidate's capture-time host shadow, which satisfies Conf's read-before-ACK
sequence. Do not connect these outputs directly to that candidate's `+$08`.

Ordinary IIe evidence comes from the pinned local archive's `apple2.v`
softswitch decode and `timing_generator.v` display-address selection. The latter
selects display page 2 only when PAGE2 is set and 80STORE is clear. The original
uploaded diagnostic independently establishes the eight on/off switch
addresses; its aggregate host readback does not establish card page resolution.
The new page resolver therefore models ordinary IIe rules, not measured Gemini
hardware. [results.json](../../../../MacLC_MiSTer/tests/iie/fixtures/experiments/card-display-state/results.json) records exact source/archive hashes.
No third-party source is copied into the implementation.

Text mode and lores enable the text/lores memory page. HiRes graphics enables
the HiRes page; mixed HiRes also enables the text page. These are whole-page
eligibility outputs. They do not resolve the bottom four text rows or suppress
hidden graphics rows, and are not a claim of exact mixed-mode trap behavior.
The physical main/aux bank remains a caller input; PAGE2/80STORE display-page
resolution does not replace CPU RAMRD/RAMWRT banking.

Normalized double-HiRes state and effective slot-6 motor state remain caller
inputs. The archived implementation explicitly labels its DHIRES polarity a
quirk, and Disk II motor timing is not card IWM evidence. The raw annunciator
latch is exposed without guessing either mapping. ALTCHAR is retained for
future host rendering but does not change trap eligibility. Reset defaults to
all-clear, matching the archived model; `RESET_STATE` makes that policy explicit.
The card's physical power-up state remains unmeasured.

[run.py](../../../../MacLC_MiSTer/tests/iie/fixtures/experiments/card-display-state/run.py) passes all 256 latch combinations, 2,048 deliberately held
state-changing requests, 2,048 invalid completions, 768 reads of write-only
switches and 262,144 page/bank/direction/motor/double-HiRes classifications over
64 boundary and I/O addresses. An independent mode/page table and enumerated
visible-byte sets supply expectations. Reset wins over a completing switch and
suppresses trap outputs. Negative controls that update state early or ignore
80STORE fail the held-state and page-plan checks. Verilator `--lint-only -Wall`
passes without exclusions. No Quartus, live integration, renderer, hardware
validation or later-Startup compatibility is claimed.

```powershell
& 'C:/Users/Elle/.cache/codex-runtimes/codex-primary-runtime/dependencies/python/python.exe' -B ../MacLC_MiSTer/tests/iie/fixtures/experiments/card-display-state/run.py
```
