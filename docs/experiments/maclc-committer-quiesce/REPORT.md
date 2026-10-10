# Actual sector committer drain candidate

`run.py` extracts `floppy_write_committer` from the pinned actual MacLC
`rtl/floppy_sd.v`; source and generated hashes are in `results.json`.
Generated RTL and binaries stay under ignored
`local/experiments/maclc-committer-quiesce/`. MacLC and `sys` are unchanged.

The candidate adds an observation-only `upstream_stopped` / `stopped` hook.
The input is a producer contract: no further sector pulse may arrive, and
the decoder buffer must remain owned and stable through commit. It does not
mask `sector_valid`, drop an offer, reset state or interrupt a sector.
Stopped requires idle, no offered sector, no request, no done pulse and ACK
low, with reset inactive. A coordinator must establish the producer contract
before trusting this indication.

The extracted baseline moves to the next word immediately on ACK high.
With ACK held nine clocks after request release, it consumes stale ACK and
skips words: the second responder write addresses `0x1206`, not `0x1202`.
The isolated candidate adds an `ACK_LOW` state before fetching the next word
or pulsing sector done. This keeps the entire 256-word sector busy through
the final ACK tail. Done and any downstream persistence enqueue now follow
ACK low; integration with those consumers remains to be tested.

Bounded Icarus results:

- Stop after word 13: all 256 words complete; full 512-byte comparison passes
  across two sectors and two drain-then-reset cycles.
- Stop during final held ACK: the same full comparisons and two resets pass.
- Requests retain address/data until ACK, and no new request starts before
  ACK low. Stopped never overlaps busy, done, request, ACK or sector offer.
- Immediate reset after word 13 leaves 13 writes and no sector done,
  demonstrating discarded accepted work.
- The baseline held-ACK test fails as expected at the second physical
  responder write. This is a protocol stress counterexample, not evidence
  that the connected MacLC controller produces this particular ACK duration.

The responder delays acceptance by 4-8 clocks, writes once per LEVEL
transaction, and holds ACK for nine clocks after request release. These
counts are responder writes, not SDRAM CAS accounting. The bench models the
actual registered decoder-buffer read latency, uses a 500-us watchdog, and
each compile/run subprocess has a 30-second timeout.

Producer-side decoder/sector-buffer ownership is unresolved. This component
test does not close the actual decoder stop boundary, persistence queue,
loader arbitration, physical SDRAM completion, CDC/reset constraints or
whole-platform warm reset. No activation claim follows from it.

Run with bundled Python using `-B ../MacLC_MiSTer/tests/iie/fixtures/experiments/maclc-committer-quiesce/run.py`;
WSL Icarus is required.
