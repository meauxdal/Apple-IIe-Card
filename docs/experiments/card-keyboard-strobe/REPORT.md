# Keyboard strobe candidate

2026-10-28. Original Startup 2.2.1 bytes support creating a keyboard strobe
on a host character write and clearing it on completed `$C010` accesses.
The [isolated candidate](../../../../MacLC_MiSTer/tests/iie/fixtures/experiments/card-keyboard-strobe/card_keyboard_candidate.sv) passes
[899 checks](../../../../MacLC_MiSTer/tests/iie/fixtures/experiments/card-keyboard-strobe/results.json); it is not connected to the card CPU or host bridge.

Original CODE 5/6 `$2480` tests PDS offset `$09` bit 7 before dequeuing.
`$2496` moves the queue entry's low byte directly to offset `$18`; direct
delivery at `$2730` also writes the character unchanged. The
[live queue fixture](../card-event-buffer/REPORT.md) delivers `$41/$42` through
the queued path. Busy must therefore be created separately from character bit 7
for ordinary seven-bit queued characters. This is a software-derived inference,
not a measured card register specification. The candidate takes seven-bit
characters; eight-bit host payload and non-character writes remain unqualified.

Decoded original `Monx_2606` contains `LDA $C000; STA $C010; BMI` at
`$C298-$C29F`, and `STA $C010; RTS` at `$C846-$C849`. It also contains
`BIT $C010` at `$FA7E`, `$FB85` and `$FB91`. The runner checks these exact
operand windows and original CODE bytes, and hashes all local inputs.
These are static windows; this experiment does not establish their execution.
The firmware supports permitting write-clear as well as the existing read-clear
candidate, but does not establish all alias addresses or returned data bits.

[Apple Technical Note 10](https://mirrors.apple2.org.za/ground.icaen.uiowa.edu/Mirrors/umich/technotes/tn/aiie/TN.AIIE.010)
directs most compatibility questions to the IIe technical reference and lists
no `$C010` exception. Its trap table omits `$C010`; it supplies no PDS keyboard
register specification. The supplied technical-reference PDF has no extractable
text in this check; no reference-manual write-clear qualification is claimed.

The test sweeps all 128 characters: host arrival sets busy; three stalled
`$C010` cycles retain it; completed `$C000` reads retain it; a completed `$C010`
access clears only bit 7. Cold reset clears the latch, including a coincident
host write. Missing-strobe and missing-clear mutants fail at their first
incorrect observation. Verilator `-Wall` passes.

The interface receives completed accesses without a read/write qualifier,
so callers must admit both directions at `$C010`. Acceptance, CPU wait timing,
PDS exact-once delivery, warm reset and a real monitor consumer remain integration
work. A host arrival wins a simultaneous clear in this candidate; that collision
policy is explicitly unqualified. Production RTL, MacLC, sys and shared assets
are unchanged. No Quartus build was run.

```powershell
& 'C:/Users/Elle/.cache/codex-runtimes/codex-primary-runtime/dependencies/python/python.exe' -B ../MacLC_MiSTer/tests/iie/fixtures/experiments/card-keyboard-strobe/run.py
```
