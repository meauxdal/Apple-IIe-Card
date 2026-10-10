# Non-keyboard event dispatch

Original CODE 5/6 execute event types 1, 2 and 11 through `$24AA` and the
`$25AC` handler-mask loop. Each checks all 24 masks in descending order and
calls the three selected handler entries at slots 20, 7 and 0. Type 11 uses
message `$0000FF41`, excluding its special `$00027F7F` branch.

| Driver | Type | Dispatch | Missing-handler control |
| --- | --- | --- | --- |
| CODE 5 | 1 | [pass](../../../../MacLC_MiSTer/tests/iie/fixtures/experiments/card-event-paths/results-5-1.json) | [detected](../../../../MacLC_MiSTer/tests/iie/fixtures/experiments/card-event-paths/control-5-1.json) |
| CODE 5 | 2 | [pass](../../../../MacLC_MiSTer/tests/iie/fixtures/experiments/card-event-paths/results-5-2.json) | [detected](../../../../MacLC_MiSTer/tests/iie/fixtures/experiments/card-event-paths/control-5-2.json) |
| CODE 5 | 11 | [pass](../../../../MacLC_MiSTer/tests/iie/fixtures/experiments/card-event-paths/results-5-11.json) | [detected](../../../../MacLC_MiSTer/tests/iie/fixtures/experiments/card-event-paths/control-5-11.json) |
| CODE 6 | 1 | [pass](../../../../MacLC_MiSTer/tests/iie/fixtures/experiments/card-event-paths/results-6-1.json) | [detected](../../../../MacLC_MiSTer/tests/iie/fixtures/experiments/card-event-paths/control-6-1.json) |
| CODE 6 | 2 | [pass](../../../../MacLC_MiSTer/tests/iie/fixtures/experiments/card-event-paths/results-6-2.json) | [detected](../../../../MacLC_MiSTer/tests/iie/fixtures/experiments/card-event-paths/control-6-2.json) |
| CODE 6 | 11 | [pass](../../../../MacLC_MiSTer/tests/iie/fixtures/experiments/card-event-paths/results-6-11.json) | [detected](../../../../MacLC_MiSTer/tests/iie/fixtures/experiments/card-event-paths/control-6-11.json) |

The modeled `$A031` source checks D0=`$FFF7` and A0=`$2FF720`, then provides
a complete event record with zero modifiers. The fixture initializes three
handler pointers and context pointers, and a nonmatching mask at slot 1 with
no handler. Original dispatch calls each selected pointer plus `$1C`, with
D0 equal to the event type, D1=`($C0 | slot) << 8`, D3 equal to the slot,
A0 equal to its handler, A1 equal to the event record and A3 equal to its
context pointer. Each callback has checked stack address `$3EFFF4`.

The callbacks are synthetic `MOVEQ #-1,D0; MOVEQ #-1,D3; RTS` stubs. Original
`$25D4/$25DC` preserves event type and loop index across their clobbers.
Trace checks require exact callback order and all 24 loop iterations.
Full A5-world, event record, callback bytes, unmodified original driver and
return-state comparisons pass. The original `$25F4` tail executes, producing
only offset-`$20/$0D` writes against the absent-card MAME address space;
there is no keyboard write or connected RTL in this experiment.

Controls skip only `$25D8-$25DB` for slot 7. They require the missing middle
callback, retained 20/0 order, all 24 probes and otherwise identical checked
world and return state. Input and capture hashes are recorded in each result.
The control oracle detects the omitted callback; original guest dispatch does
not reject the event.

This is direct-call coverage with initialized tables and modeled event
production, not live VBL admission or real peripheral handler installation.
Type 7, special type 11, null-handler error dispatch, actual handlers, OS
timing and live card effects remain unqualified. Shared assets and production
RTL are unchanged; no Quartus build was run. Captures remain under ignored
`local/experiments/card-event-paths/`.

```powershell
& 'C:/Users/Elle/.cache/codex-runtimes/codex-primary-runtime/dependencies/python/python.exe' -B ../MacLC_MiSTer/tests/iie/fixtures/experiments/card-event-paths/run.py --driver 5 --event 1
```

Use `--driver 6`, `--event 2`, `--event 11` or `--control` for the other cases.
