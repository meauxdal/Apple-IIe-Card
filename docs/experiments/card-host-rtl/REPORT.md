# Candidate host-register RTL

2026-10-23. [card_host_registers.sv](../../../../MacLC_MiSTer/tests/iie/fixtures/experiments/card-host-rtl/card_host_registers.sv) implements the
existing two-context/two-lane stream hypothesis with an external memory
request/response interface. Both complete original Startup preludes and the
full three-plane address-signature test pass. This is experimental RTL, not
verified physical Gemini decoding.

## Verification

[run.py](../../../../MacLC_MiSTer/tests/iie/fixtures/experiments/card-host-rtl/run.py) generates ordered transactions using the existing Python
contract and original hash-checked resource forks. Icarus replays every read
and write, compares responses and all 256 KiB of final memory, and applies
variable memory acceptance/completion delays and response backpressure.
[results.json](../../../../MacLC_MiSTer/tests/iie/fixtures/experiments/card-host-rtl/results.json) records source/fork hashes and measured results.

Each fork passes 787650 host transactions, 1049744 byte-memory operations and
9580453 clocks. The ordered trace digest remains
3b0a80338b26804c237e9dd7097f4882bb9d6a83ccdc7ca5d1f3c3cf3223a935,
previously matched against original Conf execution in MAME. This test replays
that contract; it does not execute Macintosh instructions in RTL.

The signature run passes 1572988 transactions, covering every context/lane/index
in three byte planes, followed by asymmetric word accesses at even, odd and
wrap boundaries. Odd byte operations use BE10, even operations BE01. Word
stream accesses serialize two bytes 64 KiB apart and increment the index once.

[test_faults.py](../../../../MacLC_MiSTer/tests/iie/fixtures/experiments/card-host-rtl/test_faults.py) additionally passes denied first/second lane
operations, unchanged index on denial, partial word completion, read snapshots,
one-shot decoded strobes, invalid width/offset errors and stalled responses.
[unit-results.json](../../../../MacLC_MiSTer/tests/iie/fixtures/experiments/card-host-rtl/unit-results.json) records these tests and clean Verilator
`-Wall` lint. Tests use a byte-memory backend; native SDRAM is separate.

## Interface

All signals use one clock. Host `req_valid/req_ready` accepts offset[5:0],
word flag, write flag and right-justified wdata[15:0]. One outstanding request
produces a held `rsp_valid/rsp_ready`, rdata[15:0] and error. Byte responses are
right-justified. Unsupported accesses return error without a side effect.

Memory uses held `mem_req_valid/ready`, byte addr[17:0], write, wdata[15:0] and
be[1:0], followed by `mem_rsp_valid/ready`, rdata[15:0] and denied. This matches
the standalone memory arbiter requester. Reads select the addressed byte from
the aligned response word. Writes advance only after committed completion.
On denial the index remains unchanged. A word is two independent byte
transactions: if its second lane is denied, its first lane may already be
committed. No atomic word guarantee is claimed.

Control[7:0] and index[15:0] are exposed. External inputs supply status, captured
address/data, keyboard status and opaque +08 data. Registered one-cycle
sidefx outputs preserve offset, width, direction and write value. Decoded
strobes identify +0C ACK, +19 read release, +04 address read, +0D control,
+20 command (byte/word), +21 mask and +18 keyboard writes. Read responses
snapshot inputs before these strobes can change the capture. Stream accesses
do not generate sidefx pulses.

Reset is a coordinated cold flush. Host CPU reset must drain accepted
transactions through this block; it must not assert this reset independently
of the memory backend. Already committed writes cannot be undone. The PDS
adapter's accepted-transaction drain requires the host backend to remain alive.

Control bit 3 selects context; port +10 word high byte selects lane 0, low byte
lane 1; +10/+11 byte selects its lane. Index wraps at 16 bits and increments
once per successful transfer. These remain candidate geometry. Register decode
and sidefx strobes establish no reset/ACK/capture hardware behavior themselves;
the system wrapper must implement and qualify those hypotheses. No production
PDS wiring, clock crossing, timing closure or Quartus fit is claimed.

```powershell
& 'C:/Users/Elle/.cache/codex-runtimes/codex-primary-runtime/dependencies/python/python.exe' -B ../MacLC_MiSTer/tests/iie/fixtures/experiments/card-host-rtl/run.py
& 'C:/Users/Elle/.cache/codex-runtimes/codex-primary-runtime/dependencies/python/python.exe' -B ../MacLC_MiSTer/tests/iie/fixtures/experiments/card-host-rtl/test_faults.py
```
