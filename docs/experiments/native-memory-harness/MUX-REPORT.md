# Shared native-port ownership

2026-10-23. `card_native_port_mux.sv` gives the card (client 0) and floppy
writeback (client 1) separate level-handshake ownership of one native port.
This is a same-clock experiment; MacLC and upstream `sys` remain unchanged.

The inspected MacLC `floppy_sd.v` requester settles its address before raising
`mem_req`, captures data when `mem_ack` is high, drops request and explicitly
waits for ACK low in `P_FILL_TURN` / `F_SCAN_TURN` (lines 647-657, 718-727 at
`07770d622facce6215dc98daa197511286817825`). MacLC connects it read-only to
the SDRAM spare port. The new mux preserves that request/ACK protocol.

The mux freezes the selected address, write direction and data at grant. Only
the owner receives ACK and read data; the other response/data are zero.
Ownership persists while the client holds request, including after posted
write ACK, and through native ACK returning low after request drops. Input
field changes after grant cannot change the frozen native bundle. Simultaneous
pending clients use round robin; request levels are not queued internally.
A client must not begin its next request before its previous ACK returns low.

`reset_request` blocks new ownership but drains the current owner. It does not
cancel an operation or force a requester to drop its level. `drained` means
no granted owner and native ACK low; it does not mean queued client request
levels have disappeared. Cold `por_n` requires coordinated backend reset or
previous quiescence. It cannot safely cancel an issued physical write.

In a layered implementation, do not block ownership for a card operation
already accepted upstream: defer mux quiesce until the card arbiter and native
adapter have drained. Coordinate floppy requester quiescence separately. The
card adapter still owns posted-write completion; the mux routes posted ACK
unchanged and does not itself supply a commit fence. Its round robin cannot
bound native controller admission or an owner's request hold time. The real
floppy requester runs at `clk_sys`; this test supplies no CDC implementation.

## Bounded verification

Icarus 12.0 passes `tb_native_port_mux.sv` in 455 ticks with a 3000-tick
watchdog. Verilator 5.032 timing-aware lint passes with zero warnings. The
synthetic native backend supplies early write ACK, later write commit, delayed
read ACK and a four-tick ACK tail after request low. Checks cover:

- 27 native starts/rearms and matching client completions: card 14, floppy 13.
- 23 simultaneous-pending decisions checked against an independent round-robin
  expectation; both clients finish their 12-operation concurrent sequences.
- Seven posted-ACK writes and 20 delayed reads; requests held after ACK do not
  duplicate or change native operations.
- Changed client address/data after ACK cannot alter native fields before ACK
  rearm. Read data and ACK never leak to the other client.
- A stale unowned native ACK blocks admission and is not exposed to a client.
- Warm quiesce during an active write lets it drain, holds the queued floppy
  request for ten stopped ticks, then serves it after quiesce is lifted.

This mux test uses a synthetic backend, not the actual SDRAM controller.
The separately recorded native adapter test exercises the actual controller;
the combined mux/adapter/controller chain still needs its own integration test.
The prior adapter test inputs and results are unchanged.

Run in WSL from the card repository:

```sh
sh ../MacLC_MiSTer/tests/iie/fixtures/experiments/native-memory-harness/run-mux.sh
```

Logs and binary are ignored under `local/experiments/native-memory-harness`.
`MUX-SOURCES.csv` and `mux-results.json` record tested inputs and outcomes.
The next gate remains bounded controller admission, coordinated requester/clock
integration and a reserved physical allocation; no build or hardware claim.
