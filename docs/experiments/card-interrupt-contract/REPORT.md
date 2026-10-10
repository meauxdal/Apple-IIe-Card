# Next interrupt contract

2026-10-23. New isolated experiments only. Existing diagnostic models, card RTL
and their recorded results were not changed. Original fork/resource hashes are
validated for Startup 2.2.1 and installed 2.2.2d1. No guest bytes were patched.

## Recovered host behavior

`interrupt_model.py` replays Conf `$200-$242`. Scripted reads validate ordering
and error behavior; they do not produce or prove hardware interrupts.

| Stage | Original transactions | Result |
| --- | --- | --- |
| First report | ACK `+$0C`; WAIT; read `+$0C` | Timeout or data other than 2 returns 11. Timeout skips the data read. |
| Interrupt request | ACK; byte read/modify/write sets `+$20` bit 5; WAIT; byte read/modify/write clears bit 5 | Clear occurs even after timeout; timeout returns 12. |
| Final report | ACK; WAIT | Timeout returns 12; otherwise zero. |

WAIT discards its first status sample and tests up to 1001 more. Every nonzero
status is accepted. This helper never compares any status, reads a captured
address, or checks the second/final report data. Each RMW preserves the other
bits from its own read, including intervening changes. Common cleanup belongs
to the caller. The successful final report remains suspended.

`test_interrupt_model.py` passes exact ordering, all 255 nonzero statuses,
all 255 wrong first-data values, all three timeout positions, unconditional
bit-clear and preservation checks. It hashes the helper, caller, earlier
`+$21` clear, and later control-bit-2/4 helper instruction spans on both forks.
Those later helpers toggle bits 2/4 in `+$0D`; they do not establish the meaning
of command bit 5 or the `+$21` latch.

## Evidence and limits

| Evidence | Establishes | Does not establish |
| --- | --- | --- |
| Conf 1002, logical `$D000` | Original LDA #2; STA `$C07D`; RTI | How hardware selects its uploaded context/index `$5000` during NMI |
| Both vector payloads | NMI/reset/IRQ targets `$D000/$2000/$2003` | Physical vector/firmware bank selection |
| `$202F`: `$02,$00`, then CLI | A two-byte service-looking sequence precedes the counter loop | A hardware NMI edge or its timing |
| IRQ entry `$2003` | INC `$200A`; STA `$C07D`; RTI; main later reports the increment | Which signal raises IRQ or how often it can retrigger |
| Conf `+$21` clear at `$0B4` | A full byte zero is written before `$C0A0`, keyboard and VBL tests | Interrupt mask polarity, bit assignment, or an NMI source |
| Decoded monitor `$02` sites | Validated service operands 1-6 recur at `$CB21,$FAB4,$FAC0,$FB63,$FBDD,$FD78,$FFDA` | Generic opcode interception, operand latching, or host handler behavior |

The archived WDC implementation decodes `$02` as a two-byte immediate NOP.
It generates no NMI internally. Its NMI sampler needs two enabled CPU edges;
IRQ is level-sensitive with a delayed I-mask view for CLI, while RTI restores
that mask immediately. Reset reads three stack locations and ends at SP `$FD`;
interrupt entry pushes PCH/PCL/P, sets I and selects the appropriate vector.
These are source/experiment observations about this implementation, not silicon
timing validation. Since `card_cpu_bus` gates CPU enable with completion, pin
pulses occurring wholly during a suspended access are not sampled.

## Isolated CPU comparison

`run_cpu.py` loads original payloads at their logical addresses in a separate
RAM image, including the original NMI handler and vectors. It runs the full
prefix without host traps and suspends actual `$C07D` stores after `$202F`.
This deliberately bypasses unresolved physical firmware banking.

Eight cases pass: both forks, with/without periodic memory stalls, with/without
candidate interrupts. Bare WDC `$02` consumes the operand, executes CLI and
loops on the unchanged zero counter without reports. The candidate asserts
NMI at the known `$202F` SYNC boundary until the NMI vector is read, then asserts
IRQ after releasing the NMI report and clears it before releasing the IRQ report.
Real instruction execution produces reports 2, 0, 1; `$200A` becomes 1. Two
RTIs restore SP `$FD`. Saved NMI PC is `$2031` with I set/B clear; saved IRQ PC
is `$2035` with I/B clear. No report/status queue is supplied.

This is a fixed-boundary pin hypothesis, not generic opcode decoding. A decode
registered after the completed opcode fetch can shift the NMI return PC because
the archived sampler is enabled-cycle based. Other possible service mechanisms
include operand-qualified opcode interception or an independently triggered NMI;
the recovered software does not distinguish them.

Next bounded RTL experiment: add explicit command-byte readback for the RMW,
test the chosen IRQ level and opcode-completion/NMI timing, and map only the
original interrupt firmware during the appropriate vector/service interval.
Compare actual vector reads, pushes, reports and RTIs against these results,
including withheld/early-cleared pins and delayed memory. Keep `+$21` semantics
unassigned until evidence distinguishes them. Stop before the `$2058` banking
call; do not promote pin or firmware-bank choices to hardware facts.

Reproduce with bundled Python `-B`:

```powershell
& $py -B ../MacLC_MiSTer/tests/iie/fixtures/experiments/card-interrupt-contract/test_interrupt_model.py
& $py -B ../MacLC_MiSTer/tests/iie/fixtures/experiments/card-interrupt-contract/run_cpu.py
```

[Host results](../../../../MacLC_MiSTer/tests/iie/fixtures/experiments/card-interrupt-contract/results.json) and [CPU results](../../../../MacLC_MiSTer/tests/iie/fixtures/experiments/card-interrupt-contract/cpu-results.json) record source
and input hashes. CPU images/binaries stay ignored under
`local/experiments/card-interrupt-contract/`. WSL commands have 30-second bounds.
