# Event processing

Original CODE 5 and 6 execute event types 3 and 5 through `$24AA` and `$2650`
and write `$41` to card offset `$18`. The event source is modeled at trap
`$A031`; this is a direct-call experiment, not the timer-delivery continuation.

| Driver | Type 3 | Type 5 | Missing-write controls |
| --- | --- | --- | --- |
| CODE 5 | [pass](../../../../MacLC_MiSTer/tests/iie/fixtures/experiments/card-event-processing/results-5-3.json) | [pass](../../../../MacLC_MiSTer/tests/iie/fixtures/experiments/card-event-processing/results-5-5.json) | [3](../../../../MacLC_MiSTer/tests/iie/fixtures/experiments/card-event-processing/control-5-3.json), [5](../../../../MacLC_MiSTer/tests/iie/fixtures/experiments/card-event-processing/control-5-5.json) |
| CODE 6 | [pass](../../../../MacLC_MiSTer/tests/iie/fixtures/experiments/card-event-processing/results-6-3.json) | [pass](../../../../MacLC_MiSTer/tests/iie/fixtures/experiments/card-event-processing/results-6-5.json) | [3](../../../../MacLC_MiSTer/tests/iie/fixtures/experiments/card-event-processing/control-6-3.json), [5](../../../../MacLC_MiSTer/tests/iie/fixtures/experiments/card-event-processing/control-6-5.json) |

The fixture sets the low-memory admission bit, a zero event-provider pointer,
zero keyboard buffering and a card pointer. The modeled trap checks D0=`$FFF7`
and A0 pointing to the A5-`$8E0` event record, then supplies a complete
16-byte record with message `$0000FF41` and zero modifiers. Original code
selects `$2650`, takes the `$FF` message-byte path, and writes the character
byte to offset `$18`. The tap records the bus write directly; no card RTL is
connected in this experiment. The complete A5 world, unmodified driver image,
return state and key execution points are checked. Controls skip only the
original write instruction and require the expected write to be absent.

The timer-delivery experiment stops at `$2846`, before calling this routine.
`$281C-$288B` and `$2650-$273B` are byte-identical in both drivers. The event
routine `$24AA-$2643` differs by one byte: the branch at `$254A` calls
`$3E12` in CODE 5 and `$3E02` in CODE 6. Those calls are outside the tested
path. `$25F4` can also access card offsets `$20` and `$0D` on other paths.

Next connect the modeled event source and its checked write to the live PDS
continuation after VBL admission. Real Toolbox event production, other event
values and handler dispatch, buffering, and full Startup remain unqualified.
The original source resources and MAME executable are hashed in each result;
generated captures remain under ignored `local/experiments/card-event-processing/`.
No Quartus build was run.

```powershell
& 'C:/Users/Elle/.cache/codex-runtimes/codex-primary-runtime/dependencies/python/python.exe' -B ../MacLC_MiSTer/tests/iie/fixtures/experiments/card-event-processing/run.py --driver 5 --event 3
```

Use `--driver 6`, `--event 5`, or `--control` for the other bounded cases.
