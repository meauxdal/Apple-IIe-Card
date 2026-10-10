# PDS transaction adapter

2026-10-23. Standalone Icarus simulation and warning-free Verilator lint pass.
[Results](../../../../MacLC_MiSTer/tests/iie/fixtures/experiments/card-pds-harness/results.json) record source hashes, including the read-only MacLC
sources inspected for hookup. No MacLC edits, integrated simulation or Quartus
build. The aliases are synthetic MAME candidates, not established card decode.

`card_pds_adapter.sv` accepts the full 32-bit, even-aligned CPU address,
active-low AS/UDS/LDS, R/W, function code and 16-bit write bus. It claims only
`$80000000`, `$80E00000` and `$00E00000`, each `$24` bytes long, excluding FC=7.
UDS addresses the even byte; LDS addresses the odd byte. Both strobes form one
16-bit big-endian operation. No strobe produces no request. Odd bus addresses
are rejected; MacLC currently hardwires address bit 0 to zero.

The normalized host interface is `req_valid/req_ready`, `req_offset[5:0]`,
`req_word`, `req_write`, `req_wdata[15:0]`, then
`rsp_valid/rsp_ready`, `rsp_rdata[15:0]`, `rsp_error`. Byte data is right-justified.
The unused CPU read lane is `$FF`. There is one outstanding operation. Request
fields remain stable through backpressure; responses are buffered through AS
release. AS must be sampled high once between cycles. Backend errors expose
`error` and suppress DTACK; the caller must provide the bus-error policy.

CPU-side reset cancels an unaccepted request. Accepted transactions must finish
at the backend: the adapter continues accepting their response, discards it,
and never acknowledges the abandoned CPU cycle. AS withdrawal uses the same
drain rule. No new request is accepted until the response drains and AS has
been observed high. An external cold reset may initialize the whole subsystem,
but must not cancel only the host backend while this adapter awaits a response.
These signals all use one clock; this module provides no clock crossing.

The bench checks 18 asymmetric word/byte read/write combinations across all
aliases, request and response delay, held AS/strobes, one-clock AS rearming,
late strobes, stable latched request/response, FC=7 and range/alignment rejection,
no-strobe cycles, reset before acceptance, reset/abort after acceptance, and
backend errors. All 22 accepted requests return exactly one consumed response.

## MacLC hookup points

- `MacLC.sv` CPU bus near lines 691-715 and 930-938 already supplies full
  `cpuAddr`, `cpuFC`, active-low strobes, and the 16-bit TG68 bus. Instantiate
  on `clk_sys`; verify its timing relationship to the host register backend.
- Feed `claim` into the existing `addrController_top` `pds_claim` port
  (currently tied low at MacLC line 1126). Its current implementation masks
  only `selectRAM` at line 379. Claimed `$80000000` truncates to `$000000` and
  can select overlay ROM, so mask ROM/native-memory requests as well. Verify
  all peripheral selects and cache fills are suppressed for claimed cycles.
- Add card priority to `_cpuDTACK` near line 865, ahead of cache/native paths,
  and to `cpu_din_muxed` near line 1048. Gate the VPA path near line 864 and
  `vpa_periph_read` near line 1044 with `!claim`. DTACK must remain inactive
  until the card response; the adapter never supplies VPA.
- Exclude claimed cycles from native unmapped/slot bus-error generation and
  route adapter `error` into an explicit card bus-error policy. FC=7 interrupt
  acknowledge and other CPU-space cycles must retain the existing behavior.
- Suppression must start with the combinational `claim`, before a registered
  request is issued, to prevent duplicate guest RAM writes or early VPA/DTACK.

These are required integration changes, not checks of an integrated core.

Reproduce from the repository root:

```powershell
& 'C:/Users/Elle/.cache/codex-runtimes/codex-primary-runtime/dependencies/python/python.exe' -B ../MacLC_MiSTer/tests/iie/fixtures/experiments/card-pds-harness/run.py
```

The script invokes existing WSL Icarus/Verilator; generated files stay under
ignored `local/experiments/card-pds-harness/`. Each command has a 30-second bound.
