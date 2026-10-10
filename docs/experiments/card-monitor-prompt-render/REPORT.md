# Original prompt rendering from live card RAM

Original CODE 5/6 now render the monitor prompt, echoed key and next input
cursor from live page-1 RAM. Whole 640x480 framebuffers and both 64-byte guards
match the independent text/glyph oracle. Card firmware and initial RAM remain
unchanged; host rendering entry, text mode and glyph setup are harness inputs.

| Fixture | CODE 5 | CODE 6 |
| --- | --- | --- |
| Raw 41, slot6 | [pass](../../../../MacLC_MiSTer/tests/iie/fixtures/experiments/card-monitor-prompt-render/results-5-slot6-init-key41.json) | [pass](../../../../MacLC_MiSTer/tests/iie/fixtures/experiments/card-monitor-prompt-render/results-6-slot6-init-key41.json) |
| Raw 41, override | [pass](../../../../MacLC_MiSTer/tests/iie/fixtures/experiments/card-monitor-prompt-render/results-5-override-init-key41.json) | [pass](../../../../MacLC_MiSTer/tests/iie/fixtures/experiments/card-monitor-prompt-render/results-6-override-init-key41.json) |
| Raw 15, slot6 | [pass](../../../../MacLC_MiSTer/tests/iie/fixtures/experiments/card-monitor-prompt-render/results-5-slot6-init-key15.json) | [pass](../../../../MacLC_MiSTer/tests/iie/fixtures/experiments/card-monitor-prompt-render/results-6-slot6-init-key15.json) |
| Raw 7F, slot6 | [pass](../../../../MacLC_MiSTer/tests/iie/fixtures/experiments/card-monitor-prompt-render/results-5-slot6-init-key7f.json) | [pass](../../../../MacLC_MiSTer/tests/iie/fixtures/experiments/card-monitor-prompt-render/results-6-slot6-init-key7f.json) |
| Wrong A glyph | [rejected](../../../../MacLC_MiSTer/tests/iie/fixtures/experiments/card-monitor-prompt-render/control-5-slot6-init-key41-glyph.json) | [rejected](../../../../MacLC_MiSTer/tests/iie/fixtures/experiments/card-monitor-prompt-render/control-6-slot6-init-key41-glyph.json) |
| Shifted destination | [rejected](../../../../MacLC_MiSTer/tests/iie/fixtures/experiments/card-monitor-prompt-render/control-5-slot6-init-key41-destination.json) | [rejected](../../../../MacLC_MiSTer/tests/iie/fixtures/experiments/card-monitor-prompt-render/control-6-slot6-init-key41-destination.json) |

The complete [input/echo checks](../card-monitor-key-echo/REPORT.md) run before
rendering. The same Macintosh session executes all six services, returns the
key, and preserves its original polling PC/SP, host world, driver and guarded
framebuffer. One width-zero protocol checkpoint waits for the card's sixth
RTI and original echo, checks `$C267`, then snapshots native `$0400-$07FF`.
This checkpoint creates no PDS request. The CPU stays at that boundary while
original Macintosh code continues; this is scheduled admission.

After preserving the polling checkpoint, the harness loads the pinned
[modeled glyph snapshot](../card-display-glyph/REPORT.md), loads unchanged
CODE 1 and requests host mode `$0040`. Original CODE 1 `$4300` generates both
lookup tables. Original CODE 5/6 `$07AE -> $081A` selects mask `$20`, refreshes
all 1,024 page-1 bytes through live indexed PDS/native memory, and dispatches
`$0A7E` to the 40-column text renderer. All 960 visible dirty flags clear;
64 memory holes remain dirty. No card RAM is transplanted for rendering.

An independent row/column mapping checks every visible source byte: the
original Apple //e banner, prompt, ordinary echo or Z-selected space, and the
next cursor. Translated delete takes its original empty-line path and renders
a fresh prompt on row 3. Every PDS refresh byte is compared with the separate
native-memory snapshot, including holes. The font-derived pixel oracle checks
all stored nibbles/bits and untouched frame bytes. It does not use the driver's
lookup tables or PDS read responses as expected pixel data. The inherited
glyph fixture renders spaces as outlined boxes; this does not establish the
real QuickDraw font output.

The full 23,625-byte post-render host world must equal the checked prefix plus
only the glyph/lookup setup, requested/resolved mode and refreshed cache.
Complete CODE 1 and driver images remain unchanged. Traces count 1,024 original
cache reads, 960 dirty clears and 960 character-renderer calls. Host rendering
returns to the harness sentinel `$290000` with SP=`$3F0000`.

With no pending report, original `$081A` reads status zero and writes an empty
ACK at `$08EE`. The candidate accepts this only after its armed, non-reset
runtime `$80 -> $88` command sequence; the empty ACK consumes that permission.
All other empty ACK/read-release fault checks remain. The bench checks one ACK,
no pending capture, no reset and unchanged CPU completion, store and capture
counts throughout rendering. This software-derived policy is not a physical
Gemini command/ACK measurement; pause with outstanding CPU work remains open.

Each run has 1,354 guest PDS requests, one key delivery and 16 prelude requests:
1,371 real PDS requests. The separate protocol checkpoint gives 1,355 protocol
requests. Register evidence has 67 inherited records plus the empty ACK.
Six services/RTIs and 73 captures remain. Drained CPU/write/backend totals are
32687/2503/35761 for 41, 32699/2503/35772 for 15, and 33072/2531/36167 for 7F.
The full 256 KiB memory transport comparison remains active.

Controls flip one bit in the supplied A glyph or shift the text destination
by one byte after the preserved prefix. Both complete the same original
refresh and renderer, retain all non-pixel checks with only their explicit
injection allowed, and fail the independent framebuffer comparison. No later
ACK or CPU release is claimed as a pixel-validation gate.

Icarus and binding Verilator `-Wall` pass with inherited exclusions.
[`verify.py`](../../../../MacLC_MiSTer/tests/iie/fixtures/experiments/card-monitor-prompt-render/verify.py) checks twelve records, source/capture hashes, syntax,
ASCII and whitespace. Generated sources and guest captures remain in ignored
`local/experiments/card-monitor-prompt-render/`.

Next qualify original polling/display admission and continuous glyph setup.
Initializer snapshots, modeled resource operations, explicit external ROM
fill, injected host geometry/mode, scheduled key delivery and stored pixel
indices/bits retain inherited limits. OS timing, normal uploads, physical
display routing and full Startup remain open. Production RTL, MacLC and sys
are unchanged; no Quartus build was run.

```powershell
& 'C:/Users/Elle/.cache/codex-runtimes/codex-primary-runtime/dependencies/python/python.exe' -B ../MacLC_MiSTer/tests/iie/fixtures/experiments/card-monitor-prompt-render/run.py --driver 5 --key 41
```

Use `--driver 6`, `--profile override`, slot6 `--key 15` / `--key 7f`, or
ordinary slot6 `--render-control glyph` / `--render-control destination`.
