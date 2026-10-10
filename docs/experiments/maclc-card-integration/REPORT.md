# Dormant MacLC hookup proposal

2026-10-23. `dormant-hookup.patch` is a review artifact against read-only MacLC
`07770d622facce6215dc98daa197511286817825`. It changes only `MacLC.sv` and
`files.qip` in an ignored scratch copy. It does not instantiate or enable a card,
and is not a build-ready card patch. No MacLC checkout, `sys`, guest media or
third-party CPU source was changed or copied into tracked output.

## Concrete seams

The patch puts bus changes under `APPLE_IIE_CARD_DORMANT_SEAMS`. With the guard
off, every nonblank MacLC source line is identical to the pinned baseline.
With the guard on, claim remains tied to zero, DTACK inactive, error zero and
the native port remains a combinational floppy pass-through. The QIP include
and macro assignment are inside `if {0}`. Setting `APPLE_IIE_CARD_ENABLE` in
the environment explicitly fails QIP evaluation. There is no live enable path.

The proposed bus seams show the required priority before a future binding:

| Pinned MacLC seam | Guarded hookup |
| --- | --- |
| `addrController_top.pds_claim`, line 1126 | Effective card claim excludes FC7 and inactive AS. |
| ROM/RAM OE/WE outputs, lines 1136-1138 | Preserve raw decoder outputs; immediately force all three strobes inactive on claim. This includes overlay ROM. |
| `_cpuDTACK`, lines 865-877 | FC7 BERR stays first; card response takes priority over cache, slot, SDRAM and peripheral completion. Error never asserts DTACK. |
| `_cpuVPA`, line 864 | Preserve FC7 IACK priority; suppress VPA for card cycles. |
| `cpu_din_muxed`, lines 1048-1051 | Card data precedes slot FFFF, cache and existing data paths. |
| Fetch cache, lines 1009-1010 | Claimed cycles are neither cacheable nor snoopable. |
| `cpu_berr`, line 973 | Reserved error path is claim-qualified; it is dormant and needs TG68 recovery validation before live use. |
| SDRAM spare port, lines 2532-2537 | Six named native wires replace the direct floppy bundle, ready for exclusive platform ownership. |

The existing address-controller claim input masks `selectRAM` only
(`addrController_top.v:378-390`). It does not mask `selectROM`; the candidate
`80000000` alias truncates into the overlay ROM/RAM region. Connecting claim
alone would therefore leave a second responder and potentially wrong SDRAM
traffic. The guarded top-level strobe masks and cache/response priorities are
required together. Other address-controller peripherals retain their existing
decode; expanding card aliases requires a fresh overlap audit.

## Future platform binding

After the gates below close, replace dormant assignments with one
`card_platform` instance and its source closure from
`../MacLC_MiSTer/tests/iie/fixtures/experiments/card-platform/card_platform.qip`. The exact signal mapping is:

| Platform port | Existing MacLC signal or reserved seam |
| --- | --- |
| `clk_sys`, `clk_mem` | `clk_sys`, `clk_mem` (32.5/65 MHz baseline) |
| `pds_address`, `pds_fc` | Full `cpuAddr[31:0]`, `cpuFC[2:0]` |
| `pds_as_n`, `pds_uds_n`, `pds_lds_n`, `pds_rw` | `_cpuAS`, `_cpuUDS`, `_cpuLDS`, `_cpuRW` |
| `pds_write_data` | `cpuDataOut`, the TG68 write-data bus, not the CPU read mux |
| `claim`, `dtack_n`, `pds_read_data`, `error` | `iie_card_claim_raw`, `iie_card_dtack_n`, `iie_card_read_data`, `iie_card_error` |
| `floppy_req`, `floppy_addr`, `floppy_ack`, `floppy_data` | `flp_mem_req`, `flp_mem_addr`, `flp_mem_ack`, `flp_mem_dout` |
| `native_req`, `native_we`, `native_addr`, `native_din`, `native_ack`, `native_dout` | The six `iie_native_*` wires reaching the SDRAM spare port |
| `por_n_sys`, `por_n_mem`, `host_reset` | Unassigned until the reset/quiesce protocol is implemented and tested. |
| `BASE_WORD` | Unassigned until an audited physical reservation exists. |

Remove the dormant floppy pass-through assignments when binding the platform;
leaving them alongside platform outputs would create multiple drivers and
bypass ownership. Preserve existing host CPU, floppy window, download and
refresh controller paths. The source closure references ignored WDC CPU files;
reuse notices remain unresolved. No copied third-party CPU is part of this
artifact, and its availability does not establish redistribution permission.

## Gates that block activation

1. **Quiesce and SDRAM reinitialization.** MacLC's explicit user reset starts
   `sdram_reinit` at lines 2468-2486. The controller immediately resets its
   sequencer during initialization; it does not first drain a card write.
   Holding the Mac CPU in reset for milliseconds does not stop the separate
   card CPU or drain its mailboxes. Current platform adapter/mux quiesce inputs
   are tied low and their drain outputs are unexposed. Add a protocol that stops
   new card/host/floppy acceptance, completes accepted RMW operations, native
   writes, responses and request/ACK tails, then permits SDRAM reinit. Downstream
   quiesce must not block already accepted upstream work. Keep mailbox epochs
   intact while draining; reset both domains only after coordinated quiescence.
   Establish cold startup readiness and synchronized reset release separately.
   Host reset currently resets the PDS adapter while accepted card work drains;
   it is not a safe cold cancellation or SDRAM reinit protocol.
2. **Physical reservation.** The user confirms 128 MiB SDRAM, but the current
   controller exposes only 16 MiB and ignores word bit 23. The
   [source-pinned allocation audit](../card-memory-allocation/REPORT.md) finds
   all bounded retained producers avoid word `$540000-$55FFFF` (byte
   `$A80000-$ABFFFF`). It also proves an unbounded floppy-loader counterexample:
   a raw `$E80200`-byte mount emits word `$D40000`, aliasing onto `$540000`.
   Therefore the gap is not yet an unconditional reservation. The isolated
   loader-bounds patch rejects oversize mounts before any SDRAM write and passes
   bounded actual-loader tests, but remains unapplied. Review and apply that
   prerequisite, complete full-image/hardware readback checks, then designate
   the experimental reservation and regenerate this baseline-pinned hookup.
3. **Timing and CDC constraints.** Platform simulation tests two-clock mailbox
   behavior, not metastability or fitted timing. Review toggle synchronization,
   frozen payload paths, reset crossings and actual 32.5/65 MHz relationships;
   add narrowly justified project constraints outside `sys`, then inspect STA.
4. **Native admission.** Existing SDRAM spare-port admission requires host OE/WE
   low. The tested continuous-host negative control still starves card access.
   Bounded arbitration must preserve host, floppy, download and refresh progress.
   Round robin inside the native ownership mux does not solve this.
5. **Response/error behavior and compatibility.** Candidate error currently
   withholds DTACK. The dormant BERR seam is not permission to enable normal
   TG68 bus errors: the baseline records unrecoverable slot-probe BERR behavior.
   Recover a valid error policy and test actual TG68 cycles, overlay/cache
   conflicts, FC7 IACK/probes, empty slots and noncard accesses. The bounded
   diagnostic stops at `$202F`; IRQ, remaining diagnostic execution, display and
   original Startup completion are still open. Historical aliases remain
   candidate behavior rather than a complete physical PDS specification.

## Executed checks

Run the bundled Python with `-B`:

```powershell
C:/Users/Elle/.cache/codex-runtimes/codex-primary-runtime/dependencies/python/python.exe -B ../MacLC_MiSTer/tests/iie/fixtures/experiments/maclc-card-integration/prepare.py
```

The generator refuses changed baseline hashes, emits the optional patch, runs
`git apply --check`, applies it only under ignored
`local/experiments/maclc-card-integration`, and compares the scratch outputs
byte-for-byte with the transform. It verifies default guard-off nonblank source
equivalence and checks the live MacLC files remain unchanged. `--enable` was
tested and refused with the missing gates listed. `results.json` records tested
hashes; `SOURCES.csv` identifies other inspected source inputs. No full MacLC
elaboration, Quartus build, timing or hardware validation is claimed.
