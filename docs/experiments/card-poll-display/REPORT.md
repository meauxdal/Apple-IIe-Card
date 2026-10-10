# Original polling and display admission

Original CODE 5/6 now reach the prompt through live polling, read-triggered
display switches and mask-selected text writes. Both complete framebuffer and
guard comparisons pass. No host mode word or renderer entry is supplied after
the initial harness entry. The endpoint is 260 empty keyboard reads; the card
does not remain held during rendering.

The candidate recognizes reads of `$C050-$C05F` and uses mask bits 5/4 for
page-1/page-2 text writes. Write status `$42` selects the original mode-dependent
display handler; `$02` only acknowledges the write and leaves stale pixels.
These remain software-derived candidate semantics, not measured Gemini behavior.
The original `$C051` handler selects text. Original `$07AE/$081A` performs the
initial full refresh, then original write handlers update individual cells.

All 1,024 cache data bytes and 640x480 pixels match an independent oracle.
Expected characters combine live card RAM with the original service-4 banner
and STR `$5101` message: those host services write their display cache without
copying the messages into card RAM. Visible dirty flags clear. Existing native
memory, commit, contention, exact-once and 256 KiB transport checks remain active.

After the prompt capture, separate probes pause with one accepted memory read
or write outstanding. Each response advances the CPU exactly once, no new CPU
request enters during the hold, and resume advances execution. A paused CPU
must still consume its accepted response. Runtime refresh permission also
allows the host ACK to complete without waiting for a new card capture.
The pause probe temporarily suppresses pacing to select outstanding work.

| Case | Evidence |
| --- | --- |
| CODE 5 | [pass](../../../../MacLC_MiSTer/tests/iie/fixtures/experiments/card-poll-display/results-5-slot6-init-key41.json) |
| CODE 6 | [pass](../../../../MacLC_MiSTer/tests/iie/fixtures/experiments/card-poll-display/results-6-slot6-init-key41.json) |
| Status `$02` | [pixel mismatch rejected](../../../../MacLC_MiSTer/tests/iie/fixtures/experiments/card-poll-display/control-5-slot6-init-key41-status.json) |
| Block response while paused | [drain failure rejected](../../../../MacLC_MiSTer/tests/iie/fixtures/experiments/card-poll-display/control-5-slot6-init-key41-pause.json) |

Positive runs have 6,644 guest PDS requests, six reset-prelude requests and
nine pause-probe requests. The prompt has 1,050 captures and 32,111 completed
CPU cycles before the probes. Card/binding Icarus and Verilator checks pass.

Initializer and modeled glyph snapshots, firmware preload, supplied geometry,
modeled boot resource operations and candidate physical mapping remain. The
original boot-message overlays also remain part of the fixture. OS cadence,
normal upload and physical display operation are unqualified. Production RTL,
MacLC and sys are unchanged; no Quartus build was run.

```powershell
& 'C:/Users/Elle/.cache/codex-runtimes/codex-primary-runtime/dependencies/python/python.exe' -B ../MacLC_MiSTer/tests/iie/fixtures/experiments/card-poll-display/run.py --driver 5
```

Use `--driver 6` or CODE 5 `--poll-control status` / `--poll-control pause`.
