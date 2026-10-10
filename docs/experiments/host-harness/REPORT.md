# Startup host-stream harness

2026-10-22. Seven bounded check groups passed against both original Startup
2.2.1 and the installed 2.2.2d1 resource fork. This is hand-authored Python replay
of recovered Conf instructions, not execution of either Macintosh application,
the diagnostic 65C02 code, or a Gemini implementation. No RTL or Quartus build.

## Inputs and reproduction

The replay specification is
[transactions.md](../startup-protocol/transactions.md),
[evidence.json](../../../../MacLC_MiSTer/tests/iie/fixtures/experiments/startup-protocol/evidence.json), and the
[firmware inventory](../firmware-memory/REPORT.md). The loader parses each
fork's resource map with the existing `inspect_resources.py`; it does not reuse
2.2.1 offsets for the installed fork. It checks the fork hash, all five Conf
resource hashes against 2.2.1 evidence, and the four upload payload hashes
against [metadata.json](../../../../MacLC_MiSTer/tests/iie/fixtures/experiments/firmware-memory/metadata.json).

| Input | Resource-fork SHA256 | Measured run |
| --- | --- | ---: |
| 2.2.1, `local/experiments/firmware-memory/app221/IIe Startup.rsrc` | `04eaa7546e7fa426f9c07dea5f193de75fb172d83d29dd362d1954b3385266c9` | 3.320 s |
| Installed 2.2.2d1, `local/experiments/startup-runtime/startup/IIe Startup.rsrc` | `5674f658f77e333a91c309f477e2cfbc703c781cc5f914545974fe44d2ecce8c` | 3.353 s |

From the repository root, using the existing bundled interpreter:

```powershell
$py = 'C:/Users/Elle/.cache/codex-runtimes/codex-primary-runtime/dependencies/python/python.exe'
& $py -B ../MacLC_MiSTer/tests/iie/fixtures/experiments/host-harness/test_host_model.py --write-upload-trace
& $py -B ../MacLC_MiSTer/tests/iie/fixtures/experiments/host-harness/test_host_model.py --resource-fork 'local/experiments/startup-runtime/startup/IIe Startup.rsrc'
```

Measured summaries: [2.2.1](../../../../MacLC_MiSTer/tests/iie/fixtures/experiments/host-harness/results-221.json), [installed fork](../../../../MacLC_MiSTer/tests/iie/fixtures/experiments/host-harness/results-222d1.json).
Original resource bytes are read only. The optional exact upload trace is
`local/experiments/host-harness/uploads.jsonl`, confirmed ignored by Git. Tracked
outputs contain counts, hashes and synthetic fault results, not guest payloads.

## Executable boundary

[host_model.py](../../../../MacLC_MiSTer/tests/iie/fixtures/experiments/host-harness/host_model.py) preserves instruction-level width and order:

- Initial byte/word control writes and the discarded word read at `+$04`.
- Bit 3 set, full Conf RAM helper, bit 3 clear, full Conf RAM helper.
- For each pattern/context, 65536 word writes, then separately reset streams
  of 65536 byte reads through each port. Patterns are `$FFFF`, then zero.
- The five uploads in recovered order: 1001 through `+$10`, 1001 through `+$11`,
  then 1002/1003/1004 through `+$10` with bit 3 set. Exactly 1168 payload bytes.
- Every discarded `+$08` read and explicit `+$1C` index write, including the
  separate resets before each lane read. Upload return clears bit 3.
- Final byte writes `$FC` to `+$21`, `$80` to `+$20`. The successful prelude
  stops before the first diagnostic status poll and returns
  `error=None, diagnostic_pending=True`.

The complete prelude has 787650 transactions: 262144 word stream stores,
524288 byte stream reads, 1168 upload byte stores, and 50 setup/control/index
transactions. There are 17 reads of `+$08` and 17 word writes to `+$1C`.
The upload-only trace has 1184 transactions. Both source forks produce identical
trace hashes. The digest hashes packed `>BBHI` records containing write flag,
width in bits, base-relative offset, and value; it includes scripted read values.
The JSONL equivalent is `[write_boolean, width_bits, offset, value]` per line.
Byte RMW is a read plus a write here; physical PDS cycle count is unproven.

## Checks and limits

[test_host_model.py](../../../../MacLC_MiSTer/tests/iie/fixtures/experiments/host-harness/test_host_model.py) checks asymmetric word lanes, byte
increment, index wrap, preserved control bits, explicit repeated opaque reads,
invalid accesses, exact original uploads and their ordered trace digest,
full prelude counts, RAM failure cleanup and missing-resource exits.

The address signature uses three passes encoding all 18 candidate address bits
across three byte planes. Each pass fills every context/lane before any
verification, so later writes expose cross-selection aliases. The independent
candidate passes all 262144 addresses. These injected faults all pass the
original constant-pattern Conf RAM test and fail the signature:

| Fault | First signature mismatch at context 0, lane 0, index 0 |
| --- | --- |
| Index bit 0 ignored | low plane: expected 0, got 1 |
| Index bit 15 ignored | middle plane: expected 0, got 128 |
| Lane selection ignored | high plane: expected 0, got 1 |
| Context selection ignored | high plane: expected 0, got 2 |

Additional checks reject zero/two byte-step alias behavior using the signature.
Thus Conf RAM success alone establishes neither capacity nor lane/context
independence. A corrupted stream read returns error 1 and common `$0802`
cleanup; first-context failure preserves bit 3, as the recovered early branch
does. All four missing upload resources exercise the helper failure; missing
1004 also exercises the full main path, returning zero with diagnostics skipped.

## Shared ROM probe and Startup model

2026-10-22. [test_probe_startup.py](../../../../MacLC_MiSTer/tests/iie/fixtures/experiments/host-harness/test_probe_startup.py) adds five bounded
check groups against both forks: [2.2.1](../../../../MacLC_MiSTer/tests/iie/fixtures/experiments/host-harness/probe-startup-221.json) and
[installed 2.2.2d1](../../../../MacLC_MiSTer/tests/iie/fixtures/experiments/host-harness/probe-startup-222d1.json). Both pass. Results record script
and input hashes. The original seven host-stream check groups also still pass.

The candidate now reads words at `+$10` using the same lane order and increment
as word writes. Word reads at `+$1C` return the index without advancing it.
Asymmetric data checks cover both word-lane hypotheses, context selection,
wraparound, unchanged memory/control and word write/read agreement.

`rom_probe` replays the ordinary helper's register operations from the
[ROM investigation](../slot-identity/REPORT.md). Its result matches the separate
arithmetic model for all 65536 initial indices at each word step 0, 1 and 2.
Ordered traces check seven reads on the full path and three on early mismatch,
including both `$FFFC` false accepts. No reset or index write is added.

One bus instance, without reinitialization, runs the probe from index `$FFFE`
and control `$D8`, the full Startup prelude, then another probe. The first probe
wraps to index 2 and preserves control. Startup reaches the diagnostic boundary
at index `$4000`, control zero, with its original 787650-transaction digest
`3b0a80338b26804c237e9dd7097f4882bb9d6a83ccdc7ca5d1f3c3cf3223a935`.
The final probe advances to `$4004` without changing uploaded memory. Both
forks produce identical stage traces and final candidate memory hash.

At initial `$FFFC`, zero/two word-step candidates pass the probe but fail
Startup RAM with error 1. A lane-alias candidate and a reversed word-lane
candidate pass both. The combined checks therefore constrain increment
behavior but still do not establish independent lanes or physical layout.

```powershell
& $py -B ../MacLC_MiSTer/tests/iie/fixtures/experiments/host-harness/test_probe_startup.py --output ../MacLC_MiSTer/tests/iie/fixtures/experiments/host-harness/probe-startup-221.json
& $py -B ../MacLC_MiSTer/tests/iie/fixtures/experiments/host-harness/test_probe_startup.py --resource-fork 'local/experiments/startup-runtime/startup/IIe Startup.rsrc' --output ../MacLC_MiSTer/tests/iie/fixtures/experiments/host-harness/probe-startup-222d1.json
```

This shared-model check remains synthetic replay. Mode switching, vectors, bus errors, address
decode/aliases, Slot Manager insertion and original guest execution are outside
the model. The execution follow-up below exposes the same register behavior to original ROM/Startup
execution and observes resource restoration and discovery without patching a
resource entry. No original guest assets, MacLC core or upstream sys were edited.

## Original ROM and installed Startup execution

2026-10-22. [execute.lua](../../../../MacLC_MiSTer/tests/iie/fixtures/experiments/host-harness/execute.lua) supplies the candidate registers through
MAME 0.289 memory taps while the original LC ROM and installed Startup 2.2.2d1
execute. [execution.json](../../../../MacLC_MiSTer/tests/iie/fixtures/experiments/host-harness/execution.json) records the measured run and hashes;
[analyze_execution.py](../../../../MacLC_MiSTer/tests/iie/fixtures/experiments/host-harness/analyze_execution.py) passes transaction, discovery and
resource-table checks. This run does not execute Startup 2.2.1.

- The ROM performs all seven probe reads, ending at index 4. At $A4BF08,
  D1.W=D2.W=4, Z=1, MMU32Bit=0 and vector 8=$A026F0. The caller accepts
  the probe and executes the InsertSRTRec branch at $A4BCEE.
- The captured slot table contains enabled slot-0 ID $EF, type
  $000A/$0015/1/1, sourced from the original ROM at $A7F22E.
- Startup's SNextTypeSRsrc returns D0=0. Its discovery routine returns
  $FEE00000, and the Conf dispatcher receives that base. No absent-card
  branch is observed.
- The original Conf code executes all 787650 prelude transactions. Every
  recorded read agrees with the Python model; the full ordered trace matches
  the synthetic prelude digest above. Uploaded memory also matches exactly.
- The next access is a byte read at +$01. The adapter requests exit at this
  unmodeled diagnostic boundary, with index=$4000 and control=0. It supplies
  no validated diagnostic status; subsequent execution is excluded.

This establishes discovery and prelude execution against synthetic register
responses, not physical card behavior. The adapter explicitly joins MAME
windows $80000000, $80E00000 and $00E00000 to one candidate. The observed ROM
accesses use $80000000 and Startup accesses use $00E00000. These aliases and
word lanes remain hypotheses. MAME's 32-bit access masks are decoded into
byte/word operations before applying the same candidate behavior.

The runner uses a fresh disposable HDA/CHD and the existing Startup Items copy
and timed Return. Original HDA SHA256 remains
`5e6b04f58dcf631748baf655d0f5d398d6ecb6729f42226f00dfd378c15f2e60`.
No guest instructions, resources or Slot Manager results are patched. The
register responses are deliberately synthetic. Original assets, raw bus trace,
RAM and instruction trace remain ignored under
`local/experiments/host-execution/measured/`.

```powershell
& ../MacLC_MiSTer/tests/iie/fixtures/experiments/host-harness/execute.ps1 -RunName measured
& $py -B ../MacLC_MiSTer/tests/iie/fixtures/experiments/host-harness/analyze_execution.py --run measured --output ../MacLC_MiSTer/tests/iie/fixtures/experiments/host-harness/execution.json
```

Use a new run name when reproducing. The runner has an 85-emulated-second
limit and exits earlier at the first unsupported access. Instrumentation uses
MAME's [memory tap API](https://docs.mamedev.org/luascript/ref-mem.html) and
[debugger API](https://docs.mamedev.org/luascript/ref-debugger.html).
Next: validate +$01 event production with 65C02 execution using the software
contract below. No diagnostic success, physical decode, timing or
production RTL integration is established.

## Diagnostic polling and reset-sync contract

2026-10-23. [diagnostic_model.py](../../../../MacLC_MiSTer/tests/iie/fixtures/experiments/host-harness/diagnostic_model.py) replays Conf $052-$07A,
$364-$386 and $5E4-$5FC using supplied read responses. Five check groups pass
in [diagnostic-results.json](../../../../MacLC_MiSTer/tests/iie/fixtures/experiments/host-harness/diagnostic-results.json). The test validates both
original forks and instruction-span hashes; no resource bytes are tracked.
This is hand-authored software replay, not a status producer or CPU execution.

- WAIT discards its first +$01 byte sample, then tests at most 1001 more.
  Every nonzero byte is accepted. All-zero tested samples return error 2,
  even if the discarded sample was nonzero. No ACK occurs inside WAIT.
- Reset sync waits, reads a word at +$04, and requires $FFFC. A different
  address causes a zero byte write to +$0C and another WAIT. WAIT timeout
  causes common word $0802 cleanup at +$20. The address search has no guest
  retry bound. The replay's explicit attempt limit raises a harness exception
  without inventing guest timeout or cleanup transactions.
- At $FFFC, the original order is byte $88 to +$20, zero to +$0C, then 3
  to +$0D. The first helper then requires WAIT status $E1, zero byte write
  to +$19, and WAIT status $E0. There is no +$0C write between these waits.
  Timeout returns 2; an unexpected nonzero status returns 7. This helper
  leaves common cleanup to its caller.

[test_diagnostic_model.py](../../../../MacLC_MiSTer/tests/iie/fixtures/experiments/host-harness/test_diagnostic_model.py) checks all 255 nonzero
statuses, every tested read position, discarded-first-sample timeout, exact
reset-sync ordering, wrong-address retry/bound, and both handshake timeouts
and mismatches. The existing MAME adapter still stops at its first +$01 read.
The existing seven host-stream groups, five shared-probe groups and measured
execution analyzer were rerun successfully; the prelude digest is unchanged.

```powershell
& $py -B ../MacLC_MiSTer/tests/iie/fixtures/experiments/host-harness/test_diagnostic_model.py --output ../MacLC_MiSTer/tests/iie/fixtures/experiments/host-harness/diagnostic-results.json
```

The required CPU-side capture starts with reset reads at $FFFC/$FFFD, entry
at $2000, its jump to $200B, then the read and write at $C07D ($200B/$200E).
The correspondence of those two accesses with $E1/$E0 is a candidate to test,
not an established event encoding. Before later diagnostics, execution also
needs real stack RAM and the $2124 subroutine's auxiliary/main display writes.
The supplied code does not resolve whether +$01 reads clear status, whether
+$19 releases the first trapped access, or how +$0C acknowledges other events.
A CPU/card model must expose those events and remain suspended until the
corresponding host action; queued success bytes alone cannot validate it.

## Bounded diagnostic CPU execution

2026-10-23. [diagnostic_cpu.py](../../../../MacLC_MiSTer/tests/iie/fixtures/experiments/host-harness/diagnostic_cpu.py) executes the original uploaded
diagnostic prefix with local [py65 1.2.0](https://github.com/mnaberez/py65).
Seven check groups pass per fork in
[diagnostic-cpu-results.json](../../../../MacLC_MiSTer/tests/iie/fixtures/experiments/host-harness/diagnostic-cpu-results.json). The existing upload
helper populates the shared stream memory; no guest bytes or instructions are
patched. This run uses the Python Conf helpers, not Macintosh execution.

- An actual py65 reset-vector read creates the pending $FFFC capture. Host reset
  sync releases it; the CPU reads uploaded $FFFC/$FFFD and enters $2000.
- The CPU executes the jump to $200B and captures its $C07D read. Completing
  that read with a synthetic byte retires LDA; the $200E STA captures the same
  byte as a separate pending write. No status response queue is used.
- The candidate sticky statuses are $80 for reset, $E1 for read and $E0 for
  write. The recovered host handshake returns zero after +$19 releases the
  read. Its final $E0 sample leaves the write suspended. A separate +$0C write
  releases STA, reaching $2011.
- Each reset/read/write capture survives 1002 repeated status/address polls
  without changing CPU state, uploaded memory or completed CPU accesses.
  Wrong releases and stale completions fail; write completion occurs once.
  Reset cancels a suspended write without committing it. Four synthetic read
  values propagate through LDA to STA without replacing the diagnostic code.
- Both CPU lane choices and both uploaded vector locations ($3FFA/$7FFA in
  context 1) pass. Duplicate uploads therefore still cannot resolve mapping.
  Corrupt vectors/opcodes and instruction bounds stop execution. Suppressing
  +$19 release produces host error 7. A one-shot destructive status candidate
  times out because WAIT discards its only nonzero sample.
- JSR at $2011 writes return address $2013 to main stack $01FF/$01FE.
  The original $2124 subroutine selects auxiliary writes with $C005, stores
  to $0400/$0800/$2000/$4000, selects main writes with $C004 and repeats
  those stores. RTS reads the stack and returns to $2014 with SP restored.
  All eight stores update shared memory and are observed in order. Full-memory
  comparison permits only those stores and the two stack bytes to change.
- Auxiliary write selection leaves instruction reads and stack mapping in
  main RAM. Instruction-budget stops preserve completed stores without replay.
  The standalone display check inspects the return at $2014 before $C0E9.
  Both forks and all four lane/vector candidates reach that boundary; four
  synthetic read values also propagate through the display stores.

This adapter deliberately assumes sticky status, +$19 read release, +$0C
reset/write release, and $88/control-3 gating. These are consistent with the
tested prefix, not recovered Gemini behavior. The destructive-status result
only rejects the tested immediate one-shot policy; it does not resolve real
sampling, event arrival or latch timing.
The selected CPU lane is treated as main RAM, the other lane as auxiliary RAM,
with RAMWRT initially clear. This bank layout and nontrapping display stores
under control 3 are additional candidates, not physical mapping evidence.

py65 is instruction-level. An intercepted reset/LDA/STA is retried from saved
CPU state on release, with exactly one authorized data access. Only JMP, LDA
absolute, STA absolute, JSR and RTS are admitted. Nontrapped writes are limited
to stack RAM, the two write-bank switches and the four display-test addresses.
The saved-state retry is safe for this prefix; it is not a general suspension
mechanism. Reset dummy cycles, initial flag accuracy, RDY/PHI2 and hardware
timing are not validated. Guest payloads and the dependency stay ignored.
Results record fork, harness and dependency source hashes.
The existing host/probe checks pass against both forks; the polling checks and
recorded MAME execution analyzer also pass. The prelude digest is unchanged.

```powershell
& $py -m pip install --disable-pip-version-check --no-deps --target local/experiments/host-harness/deps py65==1.2.0
& $py -B ../MacLC_MiSTer/tests/iie/fixtures/experiments/host-harness/test_diagnostic_cpu.py --output ../MacLC_MiSTer/tests/iie/fixtures/experiments/host-harness/diagnostic-cpu-results.json
```

## Host-driven display and C0E9 captures

2026-10-23. The CPU checks now include Conf $084's zero write to +$0D,
the $3E6 display helper and the $2DC helper. Seven CPU check groups pass per
fork; the polling replay's fifth group checks exact ACK/WAIT order, wrong
statuses and timeouts at every new helper stage. Original instruction spans
$07C-$098, $2DC-$300 and $3E6-$45E are hash-checked in both forks.

The candidate now suspends each of $2124's eight display stores under control
zero. CPU accesses, bank selection and write direction produce these statuses;
there is no status queue:

| Bank | $0400 | $0800 | $2000 | $4000 |
| --- | --- | --- | --- | --- |
| Auxiliary | $0A | $2A | $0C | $2C |
| Main | $02 | $22 | $04 | $24 |

Each +$0C write releases the preceding capture. The display helper returns zero
with seven stores committed and the final store still suspended at $213F.
The $2DC helper releases it, observes the $2014 write to $C0E9 as $38, releases
that write, then observes the $2017 read as $38. It returns zero with the read
still suspended. A separate +$0C release supplies a synthetic $17 reply and
reaches $201A. No IWM or motor side effect is assigned to these accesses.

Both forks and all four lane/vector candidates pass. Each new capture survives
1002 repeated status/address polls without a CPU or memory change. Display
stores commit once on release. Reset cancels an uncommitted display store;
stale tokens and +$19 releases are rejected. Suppressing a display release
returns host error 3. Wrong status or timeout returns 3 from $3E6 and 5 from
$2DC; neither helper directly returns WAIT's error 2 or performs common cleanup.
Repeated attempts at $201A stop without executing the next JSR.

Control-zero display trapping, status encoding and +$0C release for the $C0E9
read remain hypotheses consistent with these software checks. This bounded
diagnostic mode does not implement normal active-page/mode trap selection.

## Interleaved display/report candidate

2026-10-23. Conf $098-$0AA and helper $148-$1FE are now replayed in exact host
order, with both instruction spans hash-checked against both original forks.
Nine CPU check groups pass per fork; six polling replay groups pass. The CPU
executes the original JSR $2075 and its eight display/report pairs, then stops
at $201D before the unsupported $C0E8 store.

The helper writes ACK, waits, reads the captured address at +$04, and compares
the preceding status with $0B,$2B,$0D,$2D,$03,$23,$05,$25. Between pairs it
waits again without testing either error or status. It does not compare the
address. Wrong display status or timeout returns 6, after the address read;
intermediate timeout or wrong status alone is ignored. The caller writes
$98 to +$20 before the helper and restores $88 on success or failure.

The candidate assumes $98 selects a display status with bit 0 set and that
reading its address releases the store. CPU execution then produces the
following $C07D write, which stays suspended until ACK. These are explicit
hypotheses: no release side effect is established by the disassembly. Disabling
address-read release returns error 6 because the next ACK exposes the first
report where Conf expects the second display. This rejects only that variant
of the current sticky-capture model; another service mechanism remains possible.

All four lane/vector mappings pass for both forks. Full-memory comparison
permits only eight new display stores and the JSR stack update. Synthetic $17
from the $C0E9 read propagates to every store and report. The final display is
committed when the helper returns, with PC $20A8 before the final report; that
report is first polled after the caller restores $88. Releasing it executes
RTS and restores SP at $201D. Repeated attempts at the unsupported boundary
preserve CPU state and completed accesses. Status polling alone preserves a
display capture for 1002 reads; its address read commits once. Report polling
and address reads preserve the final report for 1002 repetitions. Reset cancels
an uncommitted display capture and clears the candidate report mode.

Polling tests check exact ordering, ignored intermediate failures, and every
display-stage mismatch/timeout, including the address read and $88 restoration
on failure. The existing host/probe regressions and recorded MAME analyzer pass.
The MAME adapter still stops at its first +$01 read; joining it to this CPU
requires an explicit service/suspension bridge. Full diagnostic success remains
unproven. Next is Conf $2B8 and the $C0E8 write/read pair at $201D/$2020.

## C0E8/C0A0, keyboard and vertical-blank candidate

2026-10-23. Eleven CPU check groups pass per fork; seven polling replay
groups pass. The bounded CPU now reaches $202F, before the two-byte NOP and
interrupt sequence. Conf $0AC-$0D0, $244-$2DC and $388-$3E6 are hash-checked
against both original forks. No uploaded bytes were changed.

- Conf $2B8 requires $28 for both the $201D write and $2020 read at $C0E8.
  Timeout or mismatch returns 4. Conf $388 requires $08 for the $2023 write
  and $09 for the $2026 read at $C0A0; mismatch returns 8, WAIT timeout 2.
  Each helper leaves its second access suspended. The caller clears +$21
  before $388. No IWM or peripheral side effects are assigned.
- Conf $244 writes $A0 to +$18 and tests +$09 bit 7. The candidate stores a
  keyboard latch there; $C000 reads it, $C010 clears its strobe, and control
  bit 7 supplies $C010's any-key-down bit. The original $20AC subroutine
  therefore reports $A0,$80,$20,$00 through four real $C07D stores. +$0C
  reads expose captured write data without releasing it. Wrong data returns
  9; WAIT timeout remains 2. Failure preserves control at the guest's exit.
- Conf $3B0 sets then clears control bit 6. The candidate maps that bit to
  $C019 bit 7, producing original-code reports $80,$00 from $2117. Wrong
  sign returns 10; timeout remains 2. This models software-controlled test
  input, not video timing or a running vertical-blank generator.

The four lane/vector candidates pass on both forks. Memory comparisons allow
only the two JSR stack bytes to change across keyboard/vertical-blank checks.
Captured reads and report writes survive 1002 repeated polls without CPU,
memory or completed-access changes. Ignoring control bits 7/6 produces errors
9/10; corrupting the host key to $C5 produces an actual $C5 report and error 9.
Reset cancels pending reports and clears the keyboard latch; stale completions
fail. Repeated attempts at $202F stop with unchanged CPU and memory.

When an ACK follows the last display address read without another status poll,
the adapter first runs the CPU to its next capture within the instruction
bound. This supplies the final real $C07D report that the ACK releases. It
does not manufacture a pending event or a status response. CPU progression
between host transactions remains a scheduling hypothesis.

These keyboard, control-input and peripheral status mappings remain explicit
candidates consistent with recovered host ordering. IRQ injection, CMOS NOP
behavior, language-card/auxiliary banking and the remaining diagnostics are
unsupported. The existing Python adapter is not cycle-level CPU evidence.
The [original-execution bridge](BRIDGE.md) reaches this boundary with the
original LC ROM and installed Startup executing in MAME.

## Unresolved assumptions and RTL seam

The selected hypothesis has two 64 KiB lanes per context and two contexts,
16-bit index wrap, high word byte in port `+$10`'s lane, and one index increment
per word or byte instruction. It is a candidate layout, not physical mapping
evidence. Reversing the word-lane assignment gives a different valid candidate
image; an asymmetric measured transfer must distinguish it. A different full
address permutation can also pass stream readback.

`+$0D` readback is modeled as a latch for RMW. Bit 3 selects the candidate
context. Other bits are retained without hardware meaning. The supplied opaque
responses are zero for `+$08` byte reads and the initial `+$04` word read;
these values are discarded by this software segment. Opaque reads do not alter
the candidate index or memory. Six consecutive `+$08` reads are explicitly
tested as six distinct response requests, without assigning reset effects.
`+$20/+$21/+$0C` writes are observed without run/reset/ACK side effects.
The stream backend alone models no status, traps, protection, CPU mapping,
timing or arbitration. The bounded CPU adapter above tests only its stated
mapping and trap hypotheses through $202F.

The [live RTL bridge](RTL-BRIDGE.md) now tests the base-relative transaction
adapter, CPU and native memory path with the original host. Its isolated IRQ
extension reaches `$203A`. The stream-only limitations above remain relevant;
successful candidate execution does not establish physical Gemini semantics.
