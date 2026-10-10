# Isolated card IRQ extension

2026-10-23. Fourteen bounded RTL cases pass against original Startup 2.2.1 and
installed 2.2.2d1 uploads. Successful cases stop at SYNC `$203A`, before the
JSR `$2058` banking test. This is a generated experimental variant; the frozen
baseline card/platform and live MAME proof remain at their documented boundary.
No guest bytes, live MacLC source or upstream sys were changed.

`prepare.py` checks hashes of the self-authored baseline candidate, host
registers and CPU wrapper, then generates variants only under ignored
`local/experiments/card-irq-system/`. It exposes the existing CPU's RTI-complete
signal and adds three explicit hypotheses:

- A returned opcode `$02` on an actual CPU SYNC read asserts NMI before that
  fetch's completion edge. Detection uses the returned data and completion
  handshake, with no PC match. NMI stays asserted until the `$FFFA` vector
  read completes. The unchanged CPU consumes the following operand as its
  normal two-byte NOP behavior; no instruction replacement occurs.
- During that NMI service, logical `$D000-$D005` reads map to the original
  six-byte Conf 1002 upload at physical `$25000-$25005` (host context 1,
  index `$5000`). RTI also performs a non-SYNC dummy read at `$D006`; only
  that additional dummy access maps to adjacent `$25006`. The overlay clears
  on actual RTI completion. Other high-memory accesses retain the guard.
- A command-byte shadow supports real `+$20` byte RMW. Bit 5 drives a
  level-sensitive IRQ pin. `+$21` is retained without assigning interrupt
  mask semantics. These choices are candidates, not recovered Gemini facts.

The bench uploads the originals through host RTL and replays the measured
diagnostic prefix through its final VBL report. Its hand-authored Conf
`$200-$242` helper then reads actual status/data and performs the recovered ACK,
WAIT and command-RMW operations. No status queue or injected success result is
used. All first 39 captures match the prior original-execution trace.

| Case, on both forks | Observed result |
| --- | --- |
| Immediate NMI, backend delay scales 0 and 2 | Real NMI report 2, IRQ report 0, main report 1; helper zero and `$203A` stop |
| NMI delayed 100 test clocks | NMI saved PC changes `$2031` to `$2035`; IRQ report becomes 2; helper still passes and main report is 1 |
| NMI suppressed or delayed 100000 clocks | Helper error 11; no NMI vector, firmware read, stack push or report is manufactured |
| IRQ suppressed or delayed 100000 clocks | NMI completes, then helper error 12; command bit 5 is cleared and counter stays zero |

Successful cases have one generic opcode event, one NMI and one IRQ vector,
six ordered stack pushes, two RTIs, `$200A=1`, SP `$FD`, 42 captures, and a
cleared overlay/IRQ level at the stop. Vector reads, physical firmware reads,
stack writes and RTI returns are traced. The handler's immediate operand 2
does not retrigger generic opcode detection. Full 256 KiB comparison permits
only the three interrupt-stack bytes and counter byte beyond the prefix's
expected writes; adjacent bytes remain unchanged. Host responses are checked
while backpressured. Successful endpoints drain the memory backend.

`results.json` records source/generated hashes, captures, stack pushes and
suppressed/delayed-pin results. Verilator `-Wall` passes with the baseline's
explicit filename, unused-signal/output and testbench blocking-assignment
exclusions. The backend is a bounded whole-word memory model, not native SDRAM
or a cycle-accurate PDS host. The Macintosh Conf helper is replayed here rather
than executed by MAME. Pin/decode timing and interrupt firmware banking still
need independent hardware evidence before promotion into the main core.

Reproduce with bundled Python:

```powershell
& $py -B ../MacLC_MiSTer/tests/iie/fixtures/experiments/card-irq-system/run.py
```

Each WSL invocation is bounded to 30 seconds. Source pins intentionally fail
if the baseline changes, requiring review before regenerating this variant.
