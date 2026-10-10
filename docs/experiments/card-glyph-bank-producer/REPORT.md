# Original glyph-bank setting producer

2026-10-26. Original CODE 5/6 `$035A-$0416` now derives the glyph-bank byte
from a settings resource and drives original 80-column PAGE2 text rendering.
The bank byte is not supplied directly. No production RTL, MacLC, sys, CPU or
Quartus changes.

| Driver | Ordinary, bank 0 | Ordinary, bank 1 | Alternate, bank 0 | Alternate, bank 1 |
| --- | --- | --- | --- | --- |
| CODE 5 | [pass](../../../../MacLC_MiSTer/tests/iie/fixtures/experiments/card-glyph-bank-producer/results-5-4a-0000.json) | [pass](../../../../MacLC_MiSTer/tests/iie/fixtures/experiments/card-glyph-bank-producer/results-5-4a-0001.json) | [pass](../../../../MacLC_MiSTer/tests/iie/fixtures/experiments/card-glyph-bank-producer/results-5-ca-0000.json) | [pass](../../../../MacLC_MiSTer/tests/iie/fixtures/experiments/card-glyph-bank-producer/results-5-ca-0001.json) |
| CODE 6 | [pass](../../../../MacLC_MiSTer/tests/iie/fixtures/experiments/card-glyph-bank-producer/results-6-4a-0000.json) | [pass](../../../../MacLC_MiSTer/tests/iie/fixtures/experiments/card-glyph-bank-producer/results-6-4a-0001.json) | [pass](../../../../MacLC_MiSTer/tests/iie/fixtures/experiments/card-glyph-bank-producer/results-6-ca-0000.json) | [pass](../../../../MacLC_MiSTer/tests/iie/fixtures/experiments/card-glyph-bank-producer/results-6-ca-0001.json) |

The original routine finds settings types `$5000/$5100` in the injected
resource table, locks the mode handle, copies 32 bytes to A5-`$886`, unlocks
it, and reads the font header. It updates the original mode-profile field and
the low two bits of the modeled card `+$0D` register. At `$0404` it clears the
whole bank word; `$0408-$040E` sets A5-`$970` to `$80` for any nonzero setting
word at A5-`$880`. The neighboring byte stays zero.

Handle lock/unlock are explicit no-op trap models. BlockMove uses a disposable
32-byte copy loop outside the original resources. Debugger snapshots check
actual A0/A1/D0 trap arguments, and original instruction traces check every
trap boundary. Guest resource bytes are unchanged in positive cases. The
font/mode handles, original settings bytes and font header remain unchanged.

Original CODE 1 builds the lookup tables, then original `$0A7E` dispatch draws
1,920 characters using the produced bank byte. Independent font-derived
oracles check the full framebuffer and guards and the complete A5 world,
including cleared visible dirty flags and preserved holes. Both code resources,
the modeled card control byte, A5/A6 and the final stack/PC are checked.

Additional [CODE 5 `$8000`](../../../../MacLC_MiSTer/tests/iie/fixtures/experiments/card-glyph-bank-producer/results-5-4a-8000.json) and
[CODE 6 `$FFFF`](../../../../MacLC_MiSTer/tests/iie/fixtures/experiments/card-glyph-bank-producer/results-6-4a-ffff.json) settings select bank `$80`, confirming
that the producer tests the whole word for nonzero. The controls for
[CODE 5](../../../../MacLC_MiSTer/tests/iie/fixtures/experiments/card-glyph-bank-producer/control-5.json) and [CODE 6](../../../../MacLC_MiSTer/tests/iie/fixtures/experiments/card-glyph-bank-producer/control-6.json) change a disposable
producer's bit number from 7 to 6. Both world and pixel oracles reject the
wrong bank. All ten positive cases and two controls pass; each takes about
seven seconds.

Settings, resource-table bindings, display mode, alternate selector, initialized
geometry, cached text and glyph construction remain fixtures. This does not
qualify real Resource Manager/Memory Manager behavior, live PDS settings
reload, timed flashing or continuous startup ordering. The font-bank setting
is not evidence of a flash-phase producer.

Run a case with `--driver 5` or `--driver 6`, `--setting 0` or `--setting 1`,
and optionally `--alternate`:

```powershell
& 'C:/Users/Elle/.cache/codex-runtimes/codex-primary-runtime/dependencies/python/python.exe' -B ../MacLC_MiSTer/tests/iie/fixtures/experiments/card-glyph-bank-producer/run.py --driver 5 --setting 1
```
