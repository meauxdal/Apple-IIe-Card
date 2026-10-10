# Original diagnostic final report

2026-10-24. A separate candidate executes the unmodified diagnostic through its
final `STX $C07D` at `$2052`, reporting X=`$00`. It combines the memory-bank and
firmware-overlay candidates with the tested IWM register front end. The CPU/ALU
are the unchanged WDC sources from the complete local Apple-II implementation.
No instruction or success result is supplied by a behavioral CPU model.

Four runs cover both original Startup forks at clock phases 2/7 ns through
PDS, actual CPU, arbiter and the unchanged SDRAM controller command model:

- 64 ordered captures, 910 completed CPU cycles, 3,230 backend operations and
  1,230 physical writes. One NMI, one IRQ and two RTIs remain exact-once.
- All 256 KiB match independently specified final bytes. The final controller
  JSR leaves `$2051` on the stack; S returns to `$FD` and actual CPU X is zero.
- Original IWM mode comparisons read real frontend state. Holding the mode
  register at zero takes the original failure path and reports X=`$81`.
- The final report remains held after the host data read. The original word
  `$0802` command then clears CPU, capture and IWM state without further writes.
- Existing contention, refresh, physical-commit, alias, held-AS, private-floppy
  and abandoned host-read drain checks remain active. Binding/card lint passes
  with the existing filename, unused-signal and empty-output exclusions.

Two explicit harness provisions remain. The overlay uses the prior candidate's
six original monitor-vector bytes preloaded through sixteen additional PDS
transactions at physical `$2FFFA-$2FFFF`. That is candidate initialization,
not a recovered original Conf upload. The frozen `$C0E8` trap also remains
enabled during the controller test. The harness waits for status `$28`, checks
the address and ACKs this additional read before waiting for the final `$E0`
report. No evidence yet explains how original Macintosh service handles that
late read. The resulting 2,125/2,128 PDS counts include actual zero-status polls.
Each wait discards one sample and tests at most 1,001 more; wrong nonzero status
fails immediately.

IWM side effects commit on CPU completion. Earlier trapped `$C0E8/$C0E9` reads
retain the prior synthetic reply; untrapped controller reads use the new IWM
mux. Backend data/sense/busy inputs describe an idle, absent medium. No drive
timing, flux engine or media persistence is activated. The controller test
qualifies mode registers, not disk operation.

`run.py` reconstructs the added vector preload and expected memory against
pinned prior inputs. `results.json` records all source/input and capture hashes.
Generated sources stay in ignored `local/experiments/card-diagnostic-final/`.
This is a diagnostic candidate, not full Startup, normal Apple II execution,
original-card compatibility or hardware validation. CPU pacing and independent
interrupt sampling remain separately tested variants. Frozen projects, MacLC,
sys and original guest bytes are unchanged; no Quartus build was run.

```powershell
& 'C:/Users/Elle/.cache/codex-runtimes/codex-primary-runtime/dependencies/python/python.exe' -B ../MacLC_MiSTer/tests/iie/fixtures/experiments/card-diagnostic-final/run.py
```
