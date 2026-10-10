# Live saved-register exchange

Original CODE 5/6 now service the monitor receiver's five saved-register
writes and five reads around services 1 and 4 through live PDS. The isolated
candidate traps `$C078-$C07C`, replacing the local saved-register latches.
No register value is injected into the CPU or its saved-register state.

| Driver | Live exchange and banner | Missing-Y control |
| --- | --- | --- |
| CODE 5 | [pass](../../../../MacLC_MiSTer/tests/iie/fixtures/experiments/card-saved-register-live/results-5.json) | [rejected](../../../../MacLC_MiSTer/tests/iie/fixtures/experiments/card-saved-register-live/control-5.json) |
| CODE 6 | [pass](../../../../MacLC_MiSTer/tests/iie/fixtures/experiments/card-saved-register-live/results-6.json) | [rejected](../../../../MacLC_MiSTer/tests/iie/fixtures/experiments/card-saved-register-live/control-6.json) |

Original status dispatch selects `$135E` for captured writes (`$E0`) and
`$17BA` for reads (`$E1`). The receiver writes A/X/Y/SP/stacked P and later
reads SP/P/Y/X/A. The original write handlers save captured bytes in the
Macintosh world. The read handlers write those bytes to PDS `+$19`, which
latches the returned byte and releases the CPU access. The latch remains
stable through paced completion; nonzero return data is permitted.

Service 1 restores all five values. Original service 4 executes `$1EE0`,
setting its saved Y to 9. The receiver then obtains 9 from the original Y-read
handler and returns through RTI with A/X/S/P preserved. Unmodified monitor
firmware writes the nine-byte `Apple //e` banner and stops before completing
the service-2 opcode at `$FAB4`. Boot service is not dispatched.

Each driver runs at the fast rate with system-clock phase 2 ns and forwards
106 checked PDS transactions, with 22 saved-state records:
ten save ACKs, two service ACKs and ten read responses. All ten original
register handlers execute twice. RTL checks ordered saves, original stacked
P and post-push SP, returned values through completion, both RTI contexts,
28 captures and the banner/page oracle. Native memory accounting drains with
18,256 CPU completions, 1,402 writes and 19,543 backend operations. All 256 KiB
pass the inherited DUT-derived transport comparison.

Full Macintosh worlds, buffers, driver bytes, return PC/SP and independently
predicted renderer pixels match. Host bus rows equal forwarded transactions.
The inherited initializer snapshots and zero-volume host state remain fixtures.
Status polls wait for the next card capture; terminal idle polling after the
tenth register return is modeled as zero without forwarding. These are harness
scheduling boundaries, not OS timing or interrupt-delivery qualification.

Controls skip only the original `$1EE0-$1EE5` saved-Y update. Checked PC pairs,
identical before/after worlds and retained CODE bytes establish the injection.
Rendering still passes, but the second Y return supplies zero. The RTL oracle
rejects it before CPU release; controls claim neither the banner nor a drained
finish. The guest handlers themselves do not detect the omitted update.

Card/binding Verilator `-Wall` passes with the inherited filename, unused-signal
and unconnected-output exclusions. Results hash sources, snapshots and captures.
Shared baseline image hashes remain unchanged. Generated files stay under
ignored `local/experiments/card-saved-register-live/`.

Next extend original host dispatch to service 2 with its required populated
state. Normal firmware upload, physical ROM/PDS routing, full Startup and
hardware timing remain unqualified. Production RTL, MacLC and sys are unchanged;
no Quartus build was run.

```powershell
& 'C:/Users/Elle/.cache/codex-runtimes/codex-primary-runtime/dependencies/python/python.exe' -B ../MacLC_MiSTer/tests/iie/fixtures/experiments/card-saved-register-live/run.py --driver 5
```

Use `--driver 6` or `--control` for the other bounded cases.
