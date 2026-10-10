# Third phase

2026-10-22. Updated guest software, host replay and standalone memory arbitration.
Original guest media and existing research outputs are preserved. MacLC and
upstream sys are read-only in this phase. No full Quartus builds or CPU imports.

| Work | Result / output |
| --- | --- |
| Installed software and cardless launch | Installed 2.2.2d1 reaches absent-card dialog in MAME; [runtime](experiments/startup-runtime/REPORT.md) |
| Version boundary | Five Conf and ten Monx payloads identical to 2.2.1; [comparison](experiments/version-check/REPORT.md) |
| RAM-test and diagnostic-upload replay | Seven check groups pass on both forks; [host harness](experiments/host-harness/REPORT.md) |
| Standalone arbiter and locked byte writes | Icarus tests and Verilator lint pass; [memory harness](experiments/memory-harness/REPORT.md) |
| Cardless Startup discovery trace | SNextTypeSRsrc returns -344, zero base selects absent dialog; [discovery trace](experiments/startup-discovery/REPORT.md) |
| LC ROM identity and boot probe | Host-ROM slot-0 ID $EF is deleted; failed index probe prevents restoration; [ROM trace](experiments/slot-identity/REPORT.md) |

The host prelude replays 787650 transactions and 1168 uploaded diagnostic bytes,
then stops before status polling. Address-signature checks expose aliases that
Startup's constant-pattern test misses. No CPU diagnostic execution is claimed.
RTL tests cover all address bits, final-word byte lanes, contention, backpressure
and reset draining against a synthetic backend. Detailed runtime Slot Manager
results and card-register accesses were not captured in the initial run. The
follow-up discovery trace measures the search failure and no hits in four
candidate address windows; it does not establish card-present behavior.
The runtime launch uses an autostart copy and dismisses an old Network Extension
alert with Return. The supplied HDA retains SHA256
5e6b04f58dcf631748baf655d0f5d398d6ecb6729f42226f00dfd378c15f2e60.

## Production integration boundary

The reduced host at MacLC revision 07770d6 no longer has the previous Ethernet
card bridge. Inspection of MacLC.sv finds pds_claim tied low at line 1126,
generic slot-space completion at lines 865-867, and the old eth SDRAM port owned
by floppy reads at lines 2532-2537. A new card responder must take priority over
the generic slot response, suppress ordinary RAM selection for its entire bus
cycle, and preserve independent completion/data paths. Do not wire a card onto
the floppy port or infer the card's decode from Ethernet's former addresses.

The standalone arbiter's backend completion means committed write/read data.
The current SDRAM auxiliary write ack is posted at ACTIVE (rtl/sdram.v:501),
before its write command. Directly connecting those signals would violate the
new contract. Bounded controller arbitration, byte-write ownership and a real
drain indication remain integration work.

The prior candidate SDRAM word range 540000-55FFFF is not reserved here.
Installed physical capacity, every writer and alias, download/clear behavior,
and controller latency must be verified before hardware access to that region.

The LC ROM follow-up identifies the stock LC identity producer and its physical
word-read/index probe. Card-present execution and the relation between that
32-bit probe base and Startup's 24-bit base remain unvalidated.

Next gates: validate ROM discovery against a card model; test the recovered
diagnostic against an actual CPU/card model; connect the arbiter to the real
controller with a committed-write contract. Synthetic replay and arbitration
tests do not establish those properties or original-card compatibility.
