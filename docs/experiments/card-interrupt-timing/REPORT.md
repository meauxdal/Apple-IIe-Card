# Sampled NMI phase and rearm

The unchanged [CPU wait wrapper](../card-cpu-wait/REPORT.md) passes 1,280
synthetic NMI cases: low-pulse and intervening-high sweeps at both configured
rates. Each sweep uses widths 1/2/32/64/128 system clocks and offsets 0-63
from a fixed sampling origin. The archived WDC CPU/ALU and frozen wrapper,
pacer and banking hashes are checked before execution.

| Rate selection | Low captured / missed | High rearmed / missed |
| --- | ---: | ---: |
| 1.02 MHz | 163 / 157 | 163 / 157 |
| 1.9 MHz | 191 / 129 | 190 / 130 |

Every low pulse covering a sampling edge causes exactly one NMI vector fetch
and one handler increment. A pulse missing all sampling edges leaves WAI
unchanged. An intervening high level rearms NMI only when it covers a sampling
edge. All tested 64/128-clock low and high intervals are captured. A separate
held-low test checks no repeated entry after RTI, followed by a second entry
after a sampled high. Every check returns to WAI with SP `$FD`, no pending
response and matched accepted/completed bus counts. WAI emits no bus requests.

The deliberate control preserves a level request when the NMI vector clears
pending state. The held-low check rejects its repeated entry. Icarus compilation
and both bounded simulation runs pass. [results.json](../../../../MacLC_MiSTer/tests/iie/fixtures/experiments/card-interrupt-timing/results.json) records
outcomes and input hashes; [run.py](../../../../MacLC_MiSTer/tests/iie/fixtures/experiments/card-interrupt-timing/run.py) regenerates only its own ignored
directory.

The candidate pin contract remains synchronous to the wrapper clock: low and
intervening high must each cover a CPU sampling edge. The fractional pacer's
maximum nominal sampling interval is 64 system clocks at normal rate and 35
at fast rate, calculated from its configured rates. This sweep checks selected
widths and offsets from fixed reset phases, not every accumulator state or
minimum electrical pulse width. The testbench clock period is a simulation
convenience; all widths are expressed in system clocks.

Current card IRQ/NMI sources are generated in the card clock domain after host
transactions cross their existing mailbox. This test adds no asynchronous pin
interface, synchronizer or pulse stretcher. Metastability, physical CDC/reset
constraints, silicon timing and the original card's interrupt generation remain
unqualified. Held memory access and WAI IRQ behavior retain their earlier
bounded tests. No production RTL, shared assets, MacLC or sys changes and no
Quartus build.

```powershell
& 'C:/Users/Elle/.cache/codex-runtimes/codex-primary-runtime/dependencies/python/python.exe' -B ../MacLC_MiSTer/tests/iie/fixtures/experiments/card-interrupt-timing/run.py
```
