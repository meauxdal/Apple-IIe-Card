# Optional native byte writes

2026-10-23. The isolated byte-aware path passes against the actual MacLC SDRAM
controller with a small source-pinned optional patch. Each valid frontend byte
write now uses one native transaction, preserving the other byte through SDRAM
DQM. Baseline MacLC, `sys`, existing arbiters/adapters and guest bytes remain
unchanged. No synthesis or hardware run.

## Optional controller change

`native-byte-enable.patch` adds `NATIVE_BYTE_ENABLE=0` and an `eth_ds[1:0]`
input. Only the native branch of the frozen `ds_q` assignment changes:
enabled uses `eth_ds`, disabled forces `11` as before. Posted ACK, grant logic,
read retiming, refresh and all other requesters are unchanged. Reads still
return both bytes; READ DQM remains `00`. Existing named instantiations may omit
the new input when the parameter stays zero. The default-off test drives it X
and verifies whole-word writes/readback remain defined.

The patch applies to controller SHA256
`953c6a255646ced9ce01cc5b0367bfe496e6fc24aa747d3135fc36d9315f2d04`.
`prepare.py` checks that source, writes only ignored scratch, emits the tracked
patch and records hashes. `run.py` checks patch application in another scratch
copy and verifies the live source remains unchanged.

## Byte-aware experiment modules

- `card_byte_memory_arbiter.sv` retains the existing two-master ready/valid
  contract, byte-address/lane validation, externally sampled write permission,
  private response owner, held responses and round robin. It adds backend
  `mem_be[1:0]` and sends byte writes directly instead of read/merge/write.
- `card_byte_native_adapter.sv` adds `mem_be` input and frozen `native_ds`
  output to the existing native-adapter contract. It retains the source-pinned
  eight-tick posted-write drain, request/ACK rearm and held committed response.
- `card_byte_native_port_mux.sv` adds card/floppy DS inputs and a frozen native
  DS output to the existing ownership contract. DS follows the same owner and
  lifetime as address, data and write direction; it cannot leak or change on
  an inactive client's input changes.

All three are self-authored same-clock experiment modules. Reads return the
complete aligned word; the caller selects its byte. Even/odd byte addresses
require BE `01`/`10`; aligned words use `11`. Warm reset stops upstream
acceptance, drains accepted work and responses, and gates downstream stop only
after upstream drains. Cold reset still requires coordinated backend reset or
prior quiescence; it cannot cancel a physical write.

## Executed results

Icarus 12.0 runs `tb_native_byte_memory.sv` with the actual patched controller
and a BL=1/CL=2 command-level chip model. The full initialization ladder runs.
Only the vendor clock-output primitive is stubbed. This is not an electrical
or JEDEC timing model.

| Run | Frontend/backend operations | Physical writes / DQM low-high-word | Result |
| --- | ---: | ---: | --- |
| Byte enabled | 63 / 63 | 38 / 9-10-19 | PASS |
| Base `$D40000` high-bit alias | 63 / 63 | 38 / 9-10-19 | PASS |
| Default off, X native DS, words only | 41 / 41 | 19 / 0-0-19 | PASS |
| Byte + optional fair admission | 63 / 63 | 38 / 9-10-19 | PASS |
| Swapped low/high BE | Read `0034` instead of `12AB` | Wrong adjacent byte | Expected failure |

Enabled traffic covers asymmetric low/high/word writes and full/byte readback,
untouched-byte preservation, the last address and all 17 one-hot word offsets.
All 128K backing words match a separate byte-aware reference at the end.
Nineteen writes are byte writes: they issue nineteen fewer backend reads than
the existing RMW contract would require for the same workload. The observed
63-to-63 operation count rejects any hidden read/merge transaction.

Two concurrent frontend writers update different lanes of one word, each
receiving eight grants and completions. Six Macintosh CPU reads, six guarded
floppy-window reads and six floppy writeback reads through native ownership
verify private responses. Fifteen refresh commands execute in enabled runs.
Native fields including DS stay frozen while request is held; frontend
responses remain stable through seven clocks of backpressure. Warm reset
during a word and a byte write drains the committed operation. All 38 native
write ACKs precede physical CAS; no adapter response precedes physical commit
and native rearm.

The unchanged admission policy still blocks a native request for all 512
checked clocks while Macintosh OE is held high, then recovers on release.
The base `$D40000` run proves the controller still ignores input word bit 23,
aliasing to `$540000`; the simulation region is not a hardware reservation.

## Composition and limits

Both optional patches touch the controller parameter declaration. Apply their
exported transforms in this order, rather than applying both standalone diffs:

`byte_support(native_admission.patched(original))`

The byte transform accepts the fair controller's existing parameter list and
`grant_cpu` DS selector. The composed scratch controller passes the entire
byte/reference test with both options enabled, including native progress under
the same 512-clock held host OE. Fair-admission source is imported as a
transform, not merged into this patch; its separate report owns the arbitration
policy. The clock-placement experiment owns subsequent CPU latency comparison.

Largest observed frontend acceptance-to-consumption is 56 clocks in byte-only
traffic (533 including deliberate starvation), and 54 in the composed fair
run. These include held frontend responses and describe one finite schedule;
they are not historical timing, CPU sampling deadlines or worst-case bounds.
Removing RMW does not establish either normal or fast card timing by itself.

Timing-aware Verilator 5.032 lint reports only the two existing controller width
warnings; no warning originates in the new modules/bench. `results.json` and
`patch-results.json` record tested hashes and output. Run with bundled Python:

```powershell
C:/Users/Elle/.cache/codex-runtimes/codex-primary-runtime/dependencies/python/python.exe -B ../MacLC_MiSTer/tests/iie/fixtures/experiments/native-byte-memory/run.py
```

This five-run bounded check takes about two seconds, with 30-second subprocess
timeouts and a 20000-clock simulation watchdog. Logs, binaries and generated
controller copies stay ignored under `local/experiments/native-byte-memory`.
Real allocation, reset/reinit coordination, CDC/STA, original-software progress
and hardware verification remain integration gates.
