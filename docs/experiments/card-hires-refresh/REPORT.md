# Original CODE 5 live PAGE2 hires refresh

2026-10-25. Original CODE 5 refreshes all 8,192 PAGE2 hires bytes through
live PDS/native memory, converts and renders a complete artifact-color frame,
then completes both monitor services. This binds the checked
[artifact-color renderer](../card-hires-color/REPORT.md) to the
[held monitor bridge](../card-display-text80/REPORT.md).
Source baseline: `66234171aec48de5856e13161343a9fe50e2fe42`.

[prepare.py](../../../../MacLC_MiSTer/tests/iie/fixtures/experiments/card-hires-refresh/prepare.py) adds a held-boundary main-memory fixture at
`$2000-$5FFF`, using the artifact-color experiment's two raw pages. Host
image and dirty buffers start at zero; converted buffers and guards start
at `$5A`. Original CODE 1 generates both text and hires lookup tables.
Original CODE 5 `$07AE/$081A` selects mode `$22`, mask `$40` and stream
address `$4000`; `$0A72` reads 8,192 individual bytes through the real
PDS endpoint and native-memory backend under inherited contention.

[run.py](../../../../MacLC_MiSTer/tests/iie/fixtures/experiments/card-hires-refresh/run.py) checks every returned byte against the fixture, independently
of the DUT response and transport shadow. Before each ACK it checks both
complete raw pages and guards, dirty maps, 30,848 converted-buffer bytes and
guards, all 640x480 framebuffer pixels/guards, the whole 23,625-byte A5 world,
unchanged CODE 1 and permitted CODE 5 mutations. The unselected host page
remains zero. Conversion clears 7,680 visible dirty bytes; the 512 PAGE2
holes remain dirty. Pixel expectations use the separately reconstructed
software artifact decoder, not the driver's color table.

The [passing run](../../../../MacLC_MiSTer/tests/iie/fixtures/experiments/card-hires-refresh/results-22.json) checks all 8,223 transactions. Traces
count 8,192 refresh reads, 7,680 conversion iterations and 192 graphics
rows. The later service-4 report leaves the graphics buffers and pixels
unchanged because its `$0650-$06F7` payload lies outside the selected hires
range. Its original cache-update routine checks all four display-mask bits.
Both RTIs restore card registers, flags and stack. Card execution stops
before `$FB65`; the host returns to `$20281C`, SP=`$3F0000`.
Inherited drain, exact-once, memory transport and independent monitor
text-clear checks pass: 18,052 CPU completions, 1,388 physical RAM writes
and 27,517 backend operations. Card/binding Verilator `-Wall` passes with
inherited exclusions. The bounded positive case takes about one minute.

The [negative control](../../../../MacLC_MiSTer/tests/iie/fixtures/experiments/card-hires-refresh/control-results.json) shifts the injected raw-image
destination by one byte. The live image/guard oracle rejects it after 8,213
transactions, before either ACK. Original resource bytes and the expected
image remain unchanged. Both results record input hashes; the passing run
also records output hashes. Guest assets, generated
sources and traces remain in ignored `local/experiments/card-hires-refresh/`.

Only CODE 5 full PAGE2 single-hires is qualified here. Mode, geometry,
allocation, preloaded firmware and card RAM are injected. The transport
shadow is not an independent architectural RAM oracle. Earlier monitor
switches remain harness-serviced; runtime pause and physical routing retain
their prior boundaries. Live PAGE1, mixed modes, CODE 6, paired double-hires,
timed flashing, continuous initialization and physical RGB/CLUT output remain
open. No production RTL, MacLC, sys, CPU source or Quartus changes.
Next: extend live refresh to PAGE1 and mixed/monochrome rendering, then qualify
double-hires separately.

Run each bounded case separately:

```powershell
& 'C:/Users/Elle/.cache/codex-runtimes/codex-primary-runtime/dependencies/python/python.exe' -B ../MacLC_MiSTer/tests/iie/fixtures/experiments/card-hires-refresh/run.py --page2
& 'C:/Users/Elle/.cache/codex-runtimes/codex-primary-runtime/dependencies/python/python.exe' -B ../MacLC_MiSTer/tests/iie/fixtures/experiments/card-hires-refresh/run.py --page2 --control
```
