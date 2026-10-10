# User-run measurement

## Reproduce the completed calculation

From the Apple-IIe-Card checkout in PowerShell:

```powershell
& ./../MacLC_MiSTer/tests/iie/fixtures/experiments/memory-experiment/latency-model.ps1
```

Expected: CSV header and 80 rows, no assertion failure. Compare with
model-results.csv. To vary measured service/turnaround costs later, pass e.g.
`-ServiceTicks 10 -ResidualTicks 10 -TurnaroundTicks 6`. Non-default runs disable
the default-value assertions; they remain conditional calculations.

## Standalone hardware experiment specification

User-run follow-up, not implemented or executed here. Do not build in the active
MacLC checkout. First confirm installed SDRAM capacity and reserve a scratch
256 KiB region after auditing every writer/clear/download range. The proposed
word 540000-55FFFF is only a candidate. No test may overwrite guest media or RAM.

1. In an isolated user-chosen project, pin LC 07770d6, its local QSF delta,
   Quartus 17.0.2 Lite, device 5CSEBA6U23I7 and seed 4. Keep upstream sys
   unchanged. Reference the licensed SDRAM controller with its notices; add a
   self-authored traffic generator, not Apple CPU/software. No new CPU PLL.
   The reduced-host baseline build belongs to its separate owner; obtain that
   source-matched fit/STA output before any integrated resource comparison;
   REPORT.md records a late summary snapshot, not that owner's validation.
2. Implement REPORT.md's ready/valid interface in clk_mem=65 MHz. Stage 1 is
   aligned whole-word accesses through the existing eth_req/we/addr/din and
   eth_ack/dout contract. Reserve that port in the standalone harness; emulate
   floppy writeback as an additional queued requester, never a combinational
   mux that can steal an in-flight operation. Stage 2 adds per-byte enables on
   a dedicated card port, or a locked two-transaction RMW adapter. Measure and
   report each stage separately. Add no production PDS decoder.
3. Generate exactly 4096 tagged CPU-like accesses at each speed. Use a phase
   accumulator increment 102 or 190, threshold 6500 at 65 MHz, giving average
   1.02/1.9 MHz. Record 63/64 and 34/35 tick intervals; this is synthetic jitter,
   not a claimed card clock. Never issue the next CPU access until completion;
   count missed nominal deadlines and schedule slips rather than hiding them.
   Sweep 16 launch offsets (0..15 memory ticks); also force one read to arrive
   just after each refresh/floppy grant in directed cases.
4. Run idle-only, Q=0 and Q=1 policies under idle host, continuously asserted
   host demand, 16-word host bursts, normal floppy fetch/guard plus writeback,
   and download/refresh contention. Include cold-read/random addresses, repeated
   same-byte host/CPU collisions, alternating byte lanes, protected writes,
   loader unlock/lock and readback fence, stop/reset while pending, and a
   trap-like suspended requester with host service delays 0/32/1024 ticks.
   These synthetic service delays have no claim to original-card timing.
5. Fill all 128K words with an address-derived pattern while stopped, verify
   every word, then use distinct main/aux/upper-half patterns. Test 00/FF and
   alternating bytes. Verify every untouched byte after masked writes. Use a
   scoreboard in simulation or a rolling expected pattern plus error counters
   on hardware; do not consume 256 M10Ks for an FPGA reference RAM. Restore or
   discard only the explicitly reserved scratch region after the test.

Observe registered source launch, queue accept, native ACTIVE/grant, read-data
capture, response delivery, write commit/fence, owner, refresh and floppy guard.
Use a 32-bit free-running timestamp at 65 MHz; each bounded run is far shorter
than its approximately 66-second wrap interval. Keep counters rather than a
large continuous trace. A short failure trace may be captured on the first error.

Export one row per run:

```text
source_hashes,tool,device,seed,policy,byte_mode,speed,phase,host_load,
floppy_load,download_load,requests,responses,duplicates,data_errors,
protection_errors,deadline_misses,schedule_slips,max_queue,
max_launch_to_response_ticks,max_accept_to_grant_ticks,max_grant_to_data_ticks,
max_host_gap_ticks,max_floppy_gap_ticks,max_refresh_gap_ticks
```

Capture native write-issue and commit separately: existing posted ack is not a
commit probe. Count accepted requests against completed plus still-outstanding
requests during reset; an issued write must drain before the next epoch starts.

Pass requirements: zero data/protection/duplicate/ownership errors; no lost
responses; stable fields under backpressure; no side-effect repetition while
stalled; stopped/fenced before loader or mapping transitions. For ordinary RAM,
zero nominal deadline misses at both speeds in the tested cases is a necessary
gate, followed by an arbiter bound covering all admitted traffic and the actual
sampling window. Finite stress success alone does not prove a universal bound.
Idle-only starvation under sustained host demand is the expected negative
control. Do not deploy an integrated design that sacrifices floppy freshness,
refresh requirements or host progress to obtain a card result.

For synthesis/fitting, keep request/response and counters observable. Record
incremental hierarchy ALMs, registers, M10Ks/logical bits, DSPs, PLLs, actual
memory inference, warnings and all-corner setup/hold/SDRAM I/O timing. Attribute
controller, adapter/arbiter and instrumentation separately. No dummy RAM fit
counts as an external-memory experiment. Run hardware only after timing review.
Compare integrated totals only with a source-matched reduced-host baseline;
the 32,537-ALM/528-M10K original-host report is not that baseline.
