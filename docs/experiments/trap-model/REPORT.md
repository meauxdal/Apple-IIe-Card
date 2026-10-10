# Synthetic trap boundary

2026-10-22. Eight assertion tests pass on bundled CPython 3.12.14 (0.808 s).
This executable transaction model demonstrates an internally consistent
capture/service/resume contract under explicit assumptions. It does not validate
Gemini, a CPU implementation, or original Startup compatibility.

## Run and results

From the repository root, using Python 3.10 or newer and no external packages:

```powershell
python -B -m unittest discover -s ../MacLC_MiSTer/tests/iie/fixtures/experiments/trap-model -p test_trap_model.py -v
```

The measured run used
`C:/Users/Elle/.cache/codex-runtimes/codex-primary-runtime/dependencies/python/python.exe`
in place of `python`. See [results.txt](../../../../MacLC_MiSTer/tests/iie/fixtures/experiments/trap-model/results.txt) for the captured test results.
`trap_model.py` contains the synthetic driver and artificial host port;
`test_trap_model.py` supplies the bus traffic and independent expected sets.

| Test | Result established within the model |
| --- | --- |
| Complete I/O space | Exact positive and negative sets over all 65,536 addresses for read/write, both banks and both motor states: 524,288 classifications |
| Display matrix | Nine explicit active-page/mode configurations, both banks, writes and reads over $0000-$6000; includes disabled display, mixed active pages, page 2 and motor suppression |
| Edges and holes | Positive boundaries and adjacent negatives, both hole patterns, and motor-on I/O accesses remain trapped |
| Delayed write | Waits of 0, 1, 7 and 257 ticks preserve captured fields and retirement count; new requests blocked; exactly one write on completion; duplicate completion rejected |
| Read/repetition | Four replies ($00, $80, $FF, $17) retire once each after 11 ticks; captured sample survives backing-store changes; missing reply rejected |
| Pending reset | Both read and write cancelled without commit; later request gets a fresh token; stale reply cannot complete it |
| Local/repeated writes | Main/aux data remain distinct; four identical trapped writes are four separate completions |
| Invalid/order cases | Unsolicited service and read data on write completion rejected; service-before-reset retains committed data |

## Evidence checked

[Apple IIe Technical Note #10, July 1991](https://mirrors.apple2.org.za/ground.icaen.uiowa.edu/Mirrors/umich/technotes/tn/aiie/TN.AIIE.010),
Memory Access and Timing, table and notes 1-4, was read through the web tool.
It covers Startup 1.0. It describes temporary suspension and captured address/data,
the access classes implemented by `classify`, screen-hole exclusions, the slot-6
motor display-write exception, and conditional auxiliary display trapping.
The nearby speed warning for $C05C does not establish a different trap class;
register contents and speed switching are outside this experiment.

The architecture report's access capsule agrees with the recovered note.
The viability report's closing claim that Note #10 is missing is stale.
Neither report supplies a verified hardware completion protocol.

No raw note hash is claimed: browser-visible text was inspected, but direct local
download failed DNS resolution. No source text or Apple software is redistributed.

## Chosen policies and unresolved behavior

- `Display` supplies resolved active text/HiRes pages and selected main/aux bank.
  PAGE2, 80STORE, RAMWRT, mixed-mode row eligibility and soft-switch sequencing
  are not decoded. Configurations are independent inputs, not a legal-mode validator.
  In particular, the full-graphics test isolates the auxiliary text exclusion;
  callers must disable the main text page when it is not active.
- Screen holes use the note's literal low-seven-bit $78-$7F exclusion across
  all listed display ranges, including HiRes. This interpretation is tested,
  not independently verified against silicon or software traces.
- One outstanding immutable request blocks new requests. `finish(token, byte)`
  is an artificial host service API. Tokens stay monotonic across reset to reject
  stale replies; these are not proposed hardware registers or wire encodings.
- Reads capture a synthetic local sample at acceptance, then consume a separately
  supplied host byte on completion. The note does not establish host read-data
  injection, when the real read latch samples, or what the processor has consumed
  before suspension. This test establishes the chosen reply contract only.
- Writes commit once at completion. All addresses use banked scratch storage;
  I/O writes are logged byte transfers, not emulated peripheral side effects.
  Reset cancels an uncommitted transaction and retains RAM. Real write visibility,
  I/O effects before suspension, reset disposition and control-reset scope remain
  unknown. Reset-before-service and service-before-reset are serialized policies;
  simultaneous arbitration is not modeled.
- A wait tick has no physical duration. Retirement counts bus transactions, not
  instructions or CPU architectural state. Held strobes, SYNC, RDY/clock gating,
  PHI2 edges, read-modify-write cycles, setup/hold, CDC and memory arbitration are
  unmodeled. Repeated issue calls represent separate accesses, not a held request.

The experiment proves the tested classifier and ownership invariants of this
Python implementation. It cannot establish electrical timing, correct 65C02
execution, original PDS decoding/IRQ/acknowledgement, display rendering, startup,
firmware, physical memory banking, resource use or compatibility with later
Startup releases. No CPU/source imports, production HDL integration or builds
were performed. Next evidence needed is a real trapped read/write trace resolving
capture phase, write visibility, release and reset behavior before CPU integration.

## Provenance

Repository HEAD: `0cc0600ae13700b68d2935da888cc4a74e38b267`.
Paths below are relative to `C:/Workspace/Git/Apple-IIe-Card/`; hashes are SHA256.
Existing checkout changes were preserved; all task files are in this directory.

| Input/output | Hash |
| --- | --- |
| AGENTS.md | `c71bf96a9d4304e5eeeee1a3385fd1b722662d9e5d8bb6b86138d850a8df4773` |
| docs/NEXT-TASKS.md | `e59d55d15b6f47e036465739f7b7c7e6034d81a514ad96e4d089ec0c2b19fbbc` |
| docs/research/card-architecture/REPORT.md | `67ca1798f128d8788138d8218f8b02de97672523b066c99b566a1bc59f78b919` |
| docs/research/viability-experiments/REPORT.md | `ef79073b0d73b9dfa4b29f78a423579f95077245e87f6aae048c6190e1a5b39a` |
| ../MacLC_MiSTer/tests/iie/fixtures/experiments/trap-model/trap_model.py | `184fe8ecc110cecd45fde4c13a2da013f8c847e9141b36fa5fb182734624137f` |
| ../MacLC_MiSTer/tests/iie/fixtures/experiments/trap-model/test_trap_model.py | `6f9a6e612c55903f1f437ce09eba81e10ac5fade6d5e8fb3772982e0bd42c527` |
