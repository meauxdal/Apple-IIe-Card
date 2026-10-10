# Card candidate through native SDRAM

2026-10-23. Both original Startup forks pass the bounded assembled RTL path:

`card_host_registers -> WDC CPU/card_cpu_bus -> card_memory_arbiter ->`
`card_native_memory_adapter -> card_native_port_mux -> MacLC sdram.v`

The host register frontend also feeds the shared card-memory arbiter. CPU and
host use the same backing store and committed write order. MacLC `sdram.v` is
unmodified at `07770d622facce6215dc98daa197511286817825`; no MacLC or `sys`
source changes, synthesis or hardware execution.

The bench reuses the generated system-harness stimulus and expected images:
1184 original upload transactions, two start writes and all 139 measured host
diagnostic transactions, preserving the same request order and gaps. No guest
bytes are patched. Both forks reach CPU `$202F`, before NOP/IRQ handling, with
restored stack `$FD`. All 39 capture records match the measured original-host
bridge trace, and all 262144 backing bytes match the existing expected image.
Candidate register/capture semantics and the deliberately bounded diagnostic
implementation remain hypotheses; this does not establish a complete IIe Card.

The actual controller runs its initialization ladder and emits SDRAM commands
to a self-authored BL=1/CL=2 chip model. The model applies bank/row/column
addressing and byte masks on physical WRITE commands; it is not an electrical
or JEDEC timing model. Only the vendor DDR output primitive is stubbed, using
the controller's existing `TB_NO_TRISTATE` pin split. Its 128K-word card region
at word `$540000` is a simulation allocation, not a reserved hardware region.

Three concurrent synthetic requesters exercise shared ownership and controller
priority throughout upload and execution: Macintosh host reads at `$000100`,
guarded floppy-window reads at `$600100`, and floppy writeback reads through
the ownership mux at `$600000`. They verify distinct BEEF, CAFE and D00D data.
Native request fields remain frozen through request/ACK drain; ACK cannot leak
to both clients. The actual `floppy_sd.v` requester is not instantiated. All
test clients and card logic use one controller clock; real CDC is still open.

Both forks produce identical counters:

| Check | Observed |
| --- | ---: |
| Host accepted/responded | 1325 / 1325 |
| Backend accepted/responded | 2578 / 2578 |
| Physical card WRITE commands | 1192 |
| Posted write ACKs observed before physical WRITE | 1192 |
| Capture trace records / CPU cycles | 39 / 250 |
| Macintosh host reads | 3520 |
| Floppy-window reads | 1301 |
| Floppy writeback shared-port reads | 2679 |
| Refresh commands, including eight at initialization | 495 |
| Maximum observed backend acceptance-to-consumption | 49 ticks |
| Total run / watchdog | 156774 / 2000000 ticks |

The independent physical WRITE count equals completed card stores, and backend
response checks reject completion before physical writes or native rearm.
Final memory comparison catches untouched-byte loss and stray stores. The 49
ticks are an observation under this finite schedule, not a service bound. The
clock period is arbitrary; this run does not establish either historical CPU
speed or live floppy deadlines. Continuous host OE still starves the native
port as demonstrated separately in the native-memory harness.

Icarus 12.0 passes both runs. Verilator 5.032 timing-aware lint completes with
only the two existing WIDTHEXPAND warnings in MacLC `sdram.v:361,448`. The runner
rejects extra warnings. `results.json` hashes all RTL, input images/stimulus,
measured capture evidence and the runner.

Run with the bundled Windows Python, after `card-system-harness/run.py` has
generated its local inputs:

```powershell
C:/Users/Elle/.cache/codex-runtimes/codex-primary-runtime/dependencies/python/python.exe -B ../MacLC_MiSTer/tests/iie/fixtures/experiments/card-native-system-harness/run.py
```

Each WSL subprocess has a 60-second timeout; this two-fork run took about three
seconds. Logs, capture traces and simulator binary are ignored under
`local/experiments/card-native-system-harness`.

The combined test closes the previously untested mux/adapter/controller chain.
Remaining build gates include real clock crossings, an audited allocation,
bounded native admission that preserves host/floppy/download/refresh progress,
PDS integration and the unsupported diagnostic continuation. The adapter's
write drain remains tied to the hashed controller schedule. No CPU-cycle
deadline, board safety, resource fit or original Startup completion is claimed.
