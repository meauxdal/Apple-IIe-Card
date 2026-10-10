# Original 80-column PAGE2 text

2026-10-25. Original CODE 5/6 pass all four combinations of ordinary/alternate
characters and first/second glyph bank in 80-column PAGE2 text. Each run checks
1,920 rendered cells, both complete framebuffers before ACK, and two card RTIs.
This extends the [40-column experiment](../card-display-text/REPORT.md) using
the same modeled QuickDraw glyph snapshot and original CODE 1 lookup generator.
Baseline: `e7b93e713167b3fd596c4c8e3f3da48c94128002`.

[prepare.py](../../../../MacLC_MiSTer/tests/iie/fixtures/experiments/card-display-text80/prepare.py) injects mode `$004A` or `$00CA` and glyph-bank byte
A5-`$970` = `$00` or `$80`. Original `$07AE` sets the alternate-character
selector at A5-`$96E`; the bank byte is supplied directly. Its producer and
timed flashing are not qualified. Original `$081A` selects mask `$18/$1B` and
refreshes 1,024 words through the live PDS/native-memory path. Each word returns
main in its high byte and auxiliary in its low byte. Original `$0976-$0984`
builds both caches; the renderers place auxiliary in even columns and main in
odd columns.

Independent held-boundary fixtures populate main/aux `$0800-$0BFF` with
`(i*37 + (i//256)*11 + 61) & 255` and
`(i*53 + (i//256)*17 + 127) & 255`. Each bank covers all 256 byte values in
visible cells. All 1,053 host transactions, including every returned word,
are checked. Both visible caches clear their dirty bits; 128 memory holes
remain dirty. The later service-4 payload leaves PAGE2 pixels and page-1
caches unchanged under this mask.

[run.py](../../../../MacLC_MiSTer/tests/iie/fixtures/experiments/card-display-text80/run.py) constructs expected pixels from independent character rules
and font-derived glyph rows, without consuming driver mapping/lookup tables
or DUT read responses. Alternate mode selects glyph slots `$00-$1F` for bytes
`$40-$5F` and inverse lowercase for `$60-$7F`. Each cell is seven pixels wide
with vertically doubled rows. CODE 5's ordinary flashing-class entries use
shade `$3`; its `$3F80-$3F92` mask leaves the last pixel of even columns
unshaded. That original behavior is retained. CODE 6 uses monochrome pixels.

Full 640x480 frames, both 64-byte guards, whole 23,625-byte A5 worlds, glyphs,
generated tables, unchanged CODE 1 and permitted driver mutations match before
both ACKs. Traces check 1,024 word-cache iterations and 1,920 character draws.
All eight runs at fast pacing, 2 ns phase have 18,052 CPU completions, 1,388
physical RAM writes and 21,373 backend operations. Both RTIs restore card
registers/flags/stack; the card stops before `$FB65`, and the host returns to
`$20281C`, SP=`$3F0000`. Inherited contention, runtime hold, drain, exact-once
and independent text-clear checks remain active. The transport shadow is not
an independent architectural RAM oracle. Card/binding Verilator `-Wall`
passes with inherited exclusions.

Input/output hashes and evidence:

| Characters | Glyph bank | CODE 5 | CODE 6 |
| --- | --- | --- | --- |
| Ordinary | First | [pass](../../../../MacLC_MiSTer/tests/iie/fixtures/experiments/card-display-text80/results-5-4a-00.json) | [pass](../../../../MacLC_MiSTer/tests/iie/fixtures/experiments/card-display-text80/results-6-4a-00.json) |
| Alternate | First | [pass](../../../../MacLC_MiSTer/tests/iie/fixtures/experiments/card-display-text80/results-5-ca-00.json) | [pass](../../../../MacLC_MiSTer/tests/iie/fixtures/experiments/card-display-text80/results-6-ca-00.json) |
| Ordinary | Second | [pass](../../../../MacLC_MiSTer/tests/iie/fixtures/experiments/card-display-text80/results-5-4a-80.json) | [pass](../../../../MacLC_MiSTer/tests/iie/fixtures/experiments/card-display-text80/results-6-4a-80.json) |
| Alternate | Second | [pass](../../../../MacLC_MiSTer/tests/iie/fixtures/experiments/card-display-text80/results-5-ca-80.json) | [pass](../../../../MacLC_MiSTer/tests/iie/fixtures/experiments/card-display-text80/results-6-ca-80.json) |

The [control](../../../../MacLC_MiSTer/tests/iie/fixtures/experiments/card-display-text80/control-results.json) flips one injected `@` glyph pixel. The
framebuffer oracle rejects it after 1,045 forwarded transactions, before
either ACK. Guest assets and outputs remain in ignored
`local/experiments/card-display-text80/`.

QuickDraw, geometry/mode injection, bank-flag policy, candidate routing,
earlier harness-serviced switches, snapshots and the poll-admission barrier
remain boundaries. No MacLC, sys, CPU source, production RTL or Quartus changes.
Next: hires/mixed modes; recover the bank flag's producer and any timed flash
policy separately, then live switch-derived modes and continuous initialization.

Run each bounded case separately, selecting driver 5 or 6 and adding
`--alternate`, `--inverse-bank`, or both for the matrix above. The control uses
driver 5 with ordinary characters and the first bank:

```powershell
& 'C:/Users/Elle/.cache/codex-runtimes/codex-primary-runtime/dependencies/python/python.exe' -B ../MacLC_MiSTer/tests/iie/fixtures/experiments/card-display-text80/run.py --driver 5
& 'C:/Users/Elle/.cache/codex-runtimes/codex-primary-runtime/dependencies/python/python.exe' -B ../MacLC_MiSTer/tests/iie/fixtures/experiments/card-display-text80/run.py --driver 5 --control
```
