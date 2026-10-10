# Original 80STORE-on service

2026-10-25. This candidate extends revision `1364e39`'s first-switch experiment
through the monitor's `$C001` write. Original Startup 2.2.1 CODE 5/6 service
both `$C00E` and `$C001` through live PDS transactions, then stop with `$C055`
held. Renderer initialization and service 4 remain open.

[prepare.py](../../../../MacLC_MiSTer/tests/iie/fixtures/experiments/card-store80-switch/prepare.py) preserves the mask-readback source pins and the
first-switch candidate's `$E0` display-switch status. It moves the card boundary
to `$C055` and lets the Macintosh continue its original polling loop after the
first ACK. Only the initial CODE/A5/stack injection redirects the host PC.
Admission of the second poll waits for the actual `$C001` capture; this does
not establish physical host/card timing.

The original `$135E` dispatcher selects `$15B2` for `$C001`. That handler ACKs
first, sets bit 0 of A5-`$971`, reads the resulting word at A5-`$972` and selects
the longword `$00080001` from `$0B60`. It stores that value at A5-`$978`, then
uses BFINS to replace the low two bits of host control `+$0D`: a real read of
`$03` is followed by a real write of `$01`. The original stack adjustment returns
to polling at `$281C` without rendering on this injected-state path.

[run.py](../../../../MacLC_MiSTer/tests/iie/fixtures/experiments/card-store80-switch/run.py) checks both drivers at fast pacing, 2 ns phase. Each positive
run completes 1,115 card CPU cycles, 93 physical RAM writes and 1,174 backend
operations, with four captures including reset. The completed card latches
have 80STORE set and ALTCHAR clear; stored host control equals `$01`. No NMI,
RTI or service-ID write has executed. Exact-once, physical-commit, contention,
drain and the 256 KiB completed-store transport comparison remain active.
That comparison is not an independent architectural RAM oracle.

The entire 23,625-byte A5 world matches an independent expected image: card
pointer, mode bit and selected longword, with zeros elsewhere. Loaded and final
CODE resources match the original hashes exactly. All ten host transactions,
the complete executed Macintosh instruction path and restored stack are
checked. The final PC is `$20281C`; the debugger stops before its next polling
instruction. [results.json](../../../../MacLC_MiSTer/tests/iie/fixtures/experiments/card-store80-switch/results.json) records input and output hashes.

The negative control substitutes status `$08` for the two `$C001` polls while
the actual RTL returns `$E0`. The original code enters slot-device route `$0B10`
instead of `$15B2`; its address read is serviced, and execution stops there
without the second ACK. Card/binding Verilator `-Wall` passes with inherited
exclusions. Emulator outputs stay in ignored local storage.

The injected reset-state host world, zero sound volume, preloaded firmware,
candidate ROM routing and `$E0` status remain model boundaries. The live bridge
does not qualify normal upload, Macintosh display initialization, physical bus
timing or the unresolved hardware freeze. No MacLC, sys or CPU source changed;
no Quartus build was run.

Next: recover the `$C055/$C054/$C000` host paths and the original initialization
of renderer mode, destination and stride before allowing service 4 to render.

```powershell
& 'C:/Users/Elle/.cache/codex-runtimes/codex-primary-runtime/dependencies/python/python.exe' -B ../MacLC_MiSTer/tests/iie/fixtures/experiments/card-store80-switch/run.py
```
