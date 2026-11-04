# Core build queue

Active development now uses the existing MacLC branch and `MacLC.qpf`.
Use the [runtime queue](RUNTIME.md#hardware-handoff-queue); the separate projects
below are historical experiments, not current build targets. Their pending
build requests and implementation directions are historical; do not resume them
as assignments. Current evidence and remaining work belong in RUNTIME.md.

A separate [MacLC IIe diagnostic project](experiments/maclc-iie-build/REPORT.md)
now binds the card into the stripped-down LC core. The user's full build fits
at 24,080 ALMs and 482 RAM blocks; all reported timing-summary checks pass.
Hardware testing confirms card detection after the full-address decode fix;
subsequent launch behavior remains unconfirmed. A separate
[IRQ diagnostic project](experiments/maclc-iie-irq-build/REPORT.md) now extends
the tested endpoint from `$202F` to `$203A`. Its user-run build fits at 24,215
ALMs and 482 RAM blocks, with all timing-summary checks passing. IRQ hardware
testing is pending. The separate [zero-page/protection project](experiments/maclc-iie-banking-build/REPORT.md)
now passes bounded binding tests through `$2040` and exports boundary/fault LED
indications. Its user build fits at 24,101 ALMs and 482 RAM blocks, with positive
timing-summary slack. Hardware launches on 2.2.1 and 2.2.2d1 show a steady red
light and no USER indication after launch. Case-clad DE10-Nano LEDs could not
be reliably identified, so these observations establish neither a freeze nor
an exact stop. The external USER pin carries a video clock. These test projects use
cold-only SDRAM init; warm host resets preserve the card backend. Baseline
MacLC and upstream sys remain unchanged. Full Startup remains unimplemented.

A separate [LC/card trial](experiments/maclc-iie-trial/REPORT.md) now packages
the final diagnostic and IWM register candidate with an on-screen status panel
as `MacLC_IIe_Trial`. Card/native-memory regression, panel tests and project
reference checks pass. Its full Quartus build and hardware test are pending;
the later monitor/render/input fixtures are not promoted into this trial.

The 2026-10-30 hardware shots and actual TG68K regression now identify the
early launch stall: CLR.B reads the idle data latch before its ACK write.
The trial accepts that read while stopped or captured; the old-guard control
reproduces the four completed accesses and subsequent PDS error. The updated
trial needs a fresh user build and fit/timing review. Runtime promotion remains
separate from this launch fix.

The unqualified hardware launch blocks promotion of that candidate, not independent
implementation. Continue diagnostic coverage, display service and CPU pacing
in separate tested components while preserving the hardware baseline.
Reserve hardware testing for specific questions that block further work;
expected failures from incomplete integration do not justify a test.

1. **Choose the memory path from measured results.** Compare
   [combined timing experiment](experiments/card-memory-timing/REPORT.md),
   native byte writes and fair admission under identical contention. Retain full-memory,
   exact-once and capture checks. The separate
   [CPU pacing component](experiments/card-cpu-pacing/REPORT.md) supplies an
   experimental enable schedule. The separate
   [paced system](experiments/card-paced-system/REPORT.md) exercises it with
   PDS service and native SDRAM contention through `$2043`. Justify maximum
   service delay before claiming normal or fast speed. The separate
   [CPU wait wrapper](experiments/card-cpu-wait/REPORT.md) uses the existing WDC
   CPU's CE/RDY behavior for pin sampling through waits and WAI. The separate
   [sampled paced system](experiments/card-sampled-system/REPORT.md) now composes
   that policy with native SDRAM through `$2043`. Native-memory WAI tests now
   cover host-command IRQ wakeup, host-only reset, stream service during WAI
   and a drained card restart under contention. A separate
   [NMI phase sweep](experiments/card-interrupt-timing/REPORT.md) checks 1,280
   low/rearm cases at the synchronous wait-wrapper boundary; physical CDC and
   card interrupt generation remain unqualified. The separate
   [deferred CPU reset](experiments/card-reset-system/REPORT.md) now drains
   accepted reads/writes before restart, including posted ACK, physical commit
   and paced response stages. Qualify interrupt CDC, global reset/controller
   reinit and worst-case service delay before activation.
2. **Close memory ownership and reset.** Review the isolated
   [loader bounds](experiments/card-memory-allocation/REPORT.md), admission and
   quiesce experiments together. The separate
   [deferred card CPU reset](experiments/card-reset-system/REPORT.md) now stops
   new CPU/host-register admission and drains accepted CPU work before resetting
   execution state; it does not reset the backend or controller.
   Isolated [real card endpoint hooks](experiments/card-quiesce/ENDPOINTS.md)
   now drain WDC CPU, PDS and floppy mailboxes through warm reinit.
   Wire and test the remaining [MacLC producer seams](experiments/card-quiesce/MACLC-SEAMS.md);
   accepted work must drain before SDRAM reinit or mailbox reset.
   Separate [host pause](experiments/maclc-host-quiesce/REPORT.md),
   [floppy window](experiments/maclc-window-quiesce/REPORT.md) and
   [sector committer](experiments/maclc-committer-quiesce/REPORT.md) tests pass.
   The isolated [download-port drain](experiments/maclc-download-quiesce/REPORT.md)
   now preserves ROM words, locked owners and registered REQ/ACK tails through
   actual-controller CAS and reinit. Actual HPS framing proves wait cannot
   reserve session admission; a real transport fence remains required.
   The isolated [real loader drain](experiments/maclc-loader-quiesce/REPORT.md)
   now retains one deferred mount, finishes accepted raw/DC42 loads through
   physical CAS and replays after warm reinit. SD backing-image ownership
   remains a modeled contract; live remount/service admission is unresolved.
   Compose them with real cache/posted-write drain, decoder-buffer ownership,
   writeback queues and HPS admission. Preserve host kernel state if
   pausing between longword or RMW bus cycles.
   Test warm reset at every outstanding-operation stage. The target has
   128 MiB SDRAM, but the existing controller exposes a 16 MiB aperture.
   [Component reset tests](experiments/card-quiesce/REPORT.md) retain the
   immediate-init cancellation control. Live integration, late download/mount
   barriers, frontend reset policy and reset constraints remain open.
3. **Exercise the actual MacLC bus.** Regenerate the baseline-pinned
   [dormant hookup](experiments/maclc-card-integration/REPORT.md) after reviewed
   controller prerequisites. Test TG68 cycles, ROM overlay/cache priority,
   FC7, aliases, empty slots and abandoned cycles. Resolve error handling
   before enabling the card decoder.
4. **Extend recovered card behavior.** Validate interrupt pin timing and the
   firmware overlay independently. Continue at the `$203A` banking test using
   original uploaded bytes and recovered Conf checks. Resolve control-bit
   effects from evidence before implementing them. The bounded `$2040` candidate
   covers zero-page inhibition and one firmware protection address. The separate
   [softswitch candidate](experiments/card-softswitch/REPORT.md) extends the
   simulated diagnostic through `$2043`; the separate
   [memory-banking candidate](experiments/card-memory-banking/REPORT.md) executes
   the original `$2198` test and stops at `$2046`. The
   [display/I/O trap selector](experiments/card-video/REPORT.md) covers documented
   access eligibility, and [display state](experiments/card-display-state/REPORT.md)
   resolves ordinary IIe mode/page state. Macintosh rendering remains open.
   [Original host-tail replay](experiments/card-host-tail/REPORT.md) checks the
   final Conf handshake; its zero return does not qualify CPU memory results.
   The [firmware-overlay candidate](experiments/card-firmware-overlay/REPORT.md)
   reaches `$204F`; the [IWM register front end](experiments/card-iwm/REPORT.md)
   passes the original controller subroutine. Their
   [combined diagnostic](experiments/card-diagnostic-final/REPORT.md) reaches
   the final CPU report with X=`$00`. Recover the original vector initialization
   and late `$C0E8` host-service path before claiming unchanged Conf completion.
   The separate [normal monitor entry](experiments/card-monitor-entry/REPORT.md)
   now runs original 2.2.1 monitor reset `$FA62` through its first service report
   and RTI to `$FBDF`, with paced native memory and a preloaded firmware snapshot.
   Its fixed internal-ROM view and harness service do not qualify normal upload
   or sustained execution.
   The separate [monitor continuation](experiments/card-monitor-resume/REPORT.md)
   now honors selected Cx ROM and the original external slot-3 fill, reaching
   `$FB63` before service 4. Its [runtime bridge](experiments/card-runtime-bridge/REPORT.md)
   connects original CODE 5/6 service-1 execution to live PDS transactions under
   an injected zero-volume Macintosh state. Recover service 4 and its populated
   host state next; normal upload and physical routing remain unqualified.
   The [service-4 contract](experiments/card-service4-contract/REPORT.md) identifies
   host `+$21` display-service enables before the original Macintosh cache update
   and renderer. A separate [mask-readback candidate](experiments/card-display-mask/REPORT.md)
   now executes the original CODE 5/6 mask setup against live RTL and preserves
   the stored byte through service-1 ACK. The [service-4 cache candidate](experiments/card-service4-cache/REPORT.md)
   now dispatches the real ID4 report through original CODE 5/6 and verifies
   all 168 cache pairs, stopping at renderer `$0A7E` without ACK. Recover original
   renderer initialization and host display-switch service next. Mask trap
   effects remain open.
   The [80STORE-on host service](experiments/card-store80-switch/REPORT.md)
   now executes original CODE 5/6 through the monitor's `$C00E/$C001` writes,
   including live control read/modify/write, and holds `$C055`. Continue the
   remaining display switches and renderer initialization from that boundary.
   The [five-switch continuation](experiments/card-display-switches/REPORT.md)
   now services all reset display switches with original CODE 5/6 and holds
   the first service-1 report. Qualify the original driver/PixMap initialization
   and populated renderer state next.
   The [display initializer](experiments/card-display-init/REPORT.md) now runs
   original PixMap stride extraction and CODE 5/6 table generation with injected
   geometry and a modeled absent-resource result. Compose it with original mode
   setup and live service 4, then check rendered pixels before ACK.
   The [service-4 renderer](experiments/card-service4-render/REPORT.md) now checks
   original mode-zero lores output for both drivers before forwarding ACK, then
   verifies the second card RTI. The
   [saved-register analysis](experiments/card-saved-register-return/REPORT.md)
   identifies the original host exchange: service 4 changes saved Y to 9. The
   [monitor boot continuation](experiments/card-monitor-boot/REPORT.md) injects
   that recovered result, checks the original nine-byte banner and reaches
   service 2 at `$FAB4`. The separate
   [live saved-register exchange](experiments/card-saved-register-live/REPORT.md)
   now connects all five write/read traps to original CODE 5/6 through 106 PDS
   transactions per driver. Original service 4 returns Y=9, both RTI contexts
   and the banner pass, and missing-Y controls fail before CPU release.
   Initializer snapshots and host scheduling remain modeled. The
   [BS2 continuation](experiments/card-boot-service2/REPORT.md) now runs original
   service 2 and its third register return in both drivers, with three flag/word
   fixtures and missing-store controls. It checks `$C6/$C8` returns, the monitor's
   page decrement and the next service-3 instruction at `$FAC0`. The
   [boot contract](experiments/card-boot-contract/REPORT.md) identifies the
   settings-word producer; flag production and real boot-device state remain
   open. The [first live BS3 return](experiments/card-boot-service3/REPORT.md)
   now checks original saved-status handling and four RTIs in both drivers,
   with three fixtures and wrong-status controls. It holds `$FAC2` before BEQ.
   Separate [matching-path coverage](experiments/card-boot-service3-resource/REPORT.md)
   executes the original STR `$5101` transform and renderer with modeled resource
   operations. Its one-byte write beyond resource content is explicitly checked
   against allocation slack. The [external Cx continuation](experiments/card-external-cx/REPORT.md)
   now checks `$C505 -> $2C505 = $EA` against original initializer fill and
   reaches A/page `$C4` at the next original BS3 instruction. Wrong internal-ROM
   routing controls fail; configured uploads and physical wiring remain open.
   The [live matching BS3 continuation](experiments/card-boot-service3-live-match/REPORT.md)
   now runs original CODE 5/6 through resource rendering, the fifth saved-P
   return and the monitor's BEQ to `$FA9B`. Missing-BSET controls fail before
   CPU release; resource traps remain modeled. The
   [cold-start continuation](experiments/card-monitor-post-match/REPORT.md)
   now executes original `$FA9B -> $E000 -> $F128`, RAM sizing and Applesoft
   initialization through `$F1D2` in both drivers. The original `$C000` handler
   uses the existing display-status candidate; routing/status controls reject
   wrong ROM and wrong handler selection. The
   [prompt continuation](experiments/card-monitor-prompt/REPORT.md) now runs
   original `$D43C` through the installed output/input vectors into the
   40-column keyboard loop. It checks prompt/cursor text-memory writes, 260
   empty-keyboard reads and seed carry in both drivers; dropped-store/carry
   controls fail at the intended boundaries. The
   [key-input continuation](experiments/card-monitor-key-input/REPORT.md) now
   delivers one scheduled PDS key at that idle boundary, runs the original
   cursor restore and `$C010` write-clear, and returns through original CODE
   5/6 service 6 to `$FD7A`. It checks ordinary input, the `$95` Z-bit case and
   `$FF->$88` translation, with missing-strobe/clear controls. The
   [echo continuation](experiments/card-monitor-key-echo/REPORT.md)
   now executes the original `$0200` store and output path through the next
   `$C267` input entry in both drivers. Ordinary input, Z-selected screen copy
   and translated empty-line delete check both full text banks and the buffer
   extent; missing-buffer/echo controls fail. The
   [prompt renderer](experiments/card-monitor-prompt-render/REPORT.md) now
   refreshes 1,024 live page-1 bytes and renders 960 original text cells in
   both drivers. Whole framebuffers, guards and host worlds match; wrong-glyph
   and destination controls reject. That fixture schedules admission and glyph
   setup. The [polling/display continuation](experiments/card-poll-display/REPORT.md)
   now derives text selection and rendering through original polling, qualifies
   accepted read/write pause drain, and rejects wrong-status/blocked-drain controls.
   The [continuous initializer](experiments/card-continuous-glyph/REPORT.md) now
   builds real QuickDraw glyphs and original driver tables in the same Macintosh
   session before live prompt rendering, without initializer/glyph snapshots.
   [Real QuickDraw](experiments/card-glyph-quickdraw/REPORT.md) also resolves the
   modeled boxed-space error. Normal uploads, full original caller flow and
   physical display routing remain integration boundaries.
   The [PAGE2 continuation](experiments/card-display-page2/REPORT.md) now runs
   original mode-change cache refresh through native memory and checks both
   renderers. Its runtime command hold preserves the pending report; physical
   command semantics and pauses with outstanding work remain unqualified.
   The [glyph construction experiment](experiments/card-display-glyph/REPORT.md)
   now checks original character ordering and inverse-bank generation using
   modeled QuickDraw and the supplied FONT. The
   [40-column text experiment](experiments/card-display-text/REPORT.md) now binds
   that snapshot to original CODE 5/6, executes original lookup generation and
   checks PAGE2 pixels before both ACKs. The
   [80-column continuation](experiments/card-display-text80/REPORT.md) now checks
   paired main/aux refresh and ordinary/alternate characters with both glyph
   banks in both renderers. The
   [monochrome hires experiment](experiments/card-hires-mono/REPORT.md) checks
   original CODE 6 conversion and full/mixed composition on both pages using
   injected memory. The [artifact-color experiment](experiments/card-hires-color/REPORT.md)
   now reconstructs CODE 5's table and checks full/mixed hires on both pages,
   including a corrupted-table control. The [live hires refresh](experiments/card-hires-refresh/REPORT.md)
   now checks all 8,192 PAGE2 bytes through PDS/native memory, original CODE 5
   artifact-color pixels before both ACKs and both card RTIs. Its
   [page/mixed continuation](experiments/card-hires-live-modes/REPORT.md) extends
   guest/RTL checks to full hires on both pages and PAGE2 mixed 40/80-column
   text in both drivers; MAME shutdown is recorded separately. The separate
   [PAGE1 mixed continuation](experiments/card-hires-page1-mixed/REPORT.md)
   now passes all four live driver/column cases, including service-4 cache/pixel
   updates before ACK and both RTIs. Its corrupted-pixel control blocks the
   second ACK. Full and mixed single-hires coverage now spans both pages and
   drivers with 40/80-column mixed text.
   The [double-hires renderers](experiments/card-double-hires/REPORT.md) now
   pass all eight driver/page/full-or-mixed cases with injected main/aux RAM,
   a reconstructed color table and table/bank corruption controls. Their
   [paired live continuation](experiments/card-double-hires-live/REPORT.md)
   now passes all eight combined live cases, including complete main/aux
   refresh, pixels before both ACKs and both RTIs. The shifted-auxiliary
   control is rejected before the first ACK.
   The [glyph-bank producer](experiments/card-glyph-bank-producer/REPORT.md)
   now runs original settings loading through rendered 80-column pixels in
   both drivers, including alternate characters and nonzero-word controls.
   Resource operations and settings remain modeled. The separate
   [settings reload](experiments/card-glyph-bank-reload/REPORT.md) now runs
   original `$0774` invalidation and redraw through bank 0/1/0 with retained
   caches and framebuffers in both drivers. Direct-call controls detect stale
   pixels when invalidation is omitted. The separate
   [reload caller](experiments/card-reload-caller/REPORT.md) now selects that
   entry through original CODE 1 and the initialized driver table, performs
   live PDS control updates, checks all three images before the original
   service-1 ACK and restores card execution through RTI. Wrong-entry controls
   block ACK. The separate
   [callback continuation](experiments/card-reload-callback/REPORT.md) now runs
   original descriptor installation and NetPrint alert-return invocation,
   producing selector 4 through the installed pointer with live PDS and pixel
   checks. Allocation/UI calls and an absent active-device context remain
   modeled. The separate
   [service-4 continuation](experiments/card-reload-service4/REPORT.md) now
   retains callback state through live ID4, checks visible PAGE1 cache updates
   before the second ACK and verifies both RTIs in both drivers. Its single-byte
   cache controls block the second ACK. The
   [retained-bank continuation](experiments/card-reload-service4-bank/REPORT.md)
   also checks service 4 with bank 1 selected, including repeated reloads and
   corrupted-cache controls in both drivers. The
   [VBL admission candidate](experiments/card-vbl-admission/REPORT.md) now
   installs the original callback and checks its fourth/then-every-third
   invocation cadence through original polling with live PDS. Missing-flag
   controls reject polling admission. The
   [timer delivery continuation](experiments/card-timer-delivery/REPORT.md) now
   delivers the installed callback from each primed record and checks the
   control-bit handshake across seven VBL/timer pairs. Missing-bit-set controls
   block polling. The [device-countdown continuation](experiments/card-vbl-countdowns/REPORT.md)
   now checks all eight countdown slots across seven live VBL/timer pairs,
   including one-shot expiry, reloads and thirteen ordered handler calls in
   both drivers. Missing-callback controls block the next poll. Device tables
   and handler bodies remain modeled. A [direct event experiment](experiments/card-event-processing/REPORT.md)
   executes type-3 and type-5 events in both drivers with a modeled source
   and checks the offset-$18 write. Its
   [live continuation](experiments/card-event-live/REPORT.md) now runs both
   event types after original polling admission, checks exact-once keyboard
   side effects over PDS and rejects missing writes in both drivers.
   The [queued-event continuation](experiments/card-event-buffer/REPORT.md)
   now checks original producer/consumer wraparound, live drains and zero-modifier
   register updates in both drivers. Missing-valid-bit controls block the drain.
   The [backpressure continuation](experiments/card-event-backpressure/REPORT.md)
   checks busy-keyboard retention and full-queue rejection in both drivers,
   with busy-branch and overwrite controls. The
   [CPU-consumer continuation](experiments/card-keyboard-recovery/REPORT.md)
   clears a seeded strobe with a synthetic CPU program, then checks original
   host drains in both drivers. Missing-clear controls reject busy status.
   The [strobe candidate](experiments/card-keyboard-strobe/REPORT.md) now
   infers host-arrival busy creation from original bytes and tests both `$C010`
   directions. Its [live arrival continuation](experiments/card-keyboard-arrival/REPORT.md)
   checks original `$41/$42` host writes, busy creation and synthetic CPU
   write-clear in both drivers. Consumption timing is bench-controlled;
   the [original input-routine continuation](experiments/card-keyboard-monitor/REPORT.md)
   now calls unchanged `$C83B-$C849` through an explicit ROM-selecting test
   caller and checks deferred host draining in both drivers. The second key
   remains queued through a busy response, then a later original `$2480` call
   drains it after CPU consumption. Missing-clear controls reject the next
   status read. The prompt fixture separately reaches the original 40-column
   input loop without a test caller. The key-input fixture adds scheduled PDS
   arrival and original consumption there; actual OS event delivery,
   asynchronous scheduling and physical strobe semantics remain open.
   Separate [non-keyboard event dispatch](experiments/card-event-paths/REPORT.md)
   checks types 1/2/non-special 11, all 24 masks and three modeled handlers in
   both drivers. Its [live continuation](experiments/card-event-paths-live/REPORT.md)
   now checks original polling admission, all 24 masks, three modeled callbacks
   and the command/control register tail in both drivers. Missing-middle-handler
   controls block the first tail request. Actual peripheral handlers and special
   event paths remain open.
   Qualify actual OS timing and interrupt delivery, device countdown producers
   and handlers, remaining event paths, continuous monitor input, live settings
   editing, timed flashing, real QuickDraw output and live switch-derived modes.
   Attach the existing
   drive/flux backend after qualifying the IWM interface and card wiring.
5. **Make dependencies and timing buildable.** Resolve CPU/ALU reuse
   permission or select a cleared implementation with equivalent behavior.
   Add reviewed project CDC/reset constraints outside sys. Elaborate the
   complete source closure and check that required local-only dependencies
   have a distributable source path.
6. **User Quartus and hardware validation.** The user runs the separate
   [MacLC_IIe build](experiments/maclc-iie-build/REPORT.md).
   Inspect fit, resources and STA before hardware loading. Verify reserved
   memory readback, reset/reinit, host boot, original Startup and display on
   the confirmed 128 MiB target. Simulation success does not replace these
   checks.

Each promotion should preserve the frozen diagnostic baseline and carry its
own source hashes, finite test scope and failure controls. No full Quartus
build has been run by the agent.
