# Actual MacLC host bus pause candidate

`run.py` passes 23 bounded Icarus scenarios against the pinned actual
`tg68k.v` and translated `TG68KdotC_Kernel.v`, which contains its specialized
ALU. `prepare.py` generates an optional wrapper under ignored
`local/experiments/maclc-host-quiesce/`; reference sources remain unchanged.
The default `QUIESCE=0` ignores an asserted stop input and matches the
unpaused candidate's 459-clock program completion. No live hookup is made.

With `QUIESCE=1`, synchronous `stop_req` blocks new `S_IDLE` bus admission
and internal kernel enables. Existing `S_WAIT`, `S_TAIL1`, `S_TAIL2` and
`S_ENDC` proceed unchanged, including data capture and the final kernel
enable. `stopped` requires three quiet idle ticks, DTACK and VMA released,
BERR cleared and no reset. E-clock generation continues. The existing
two-clock minimum kernel-enable spacing is retained and asserted in tests.

The self-authored 68020-mode program executes longword write/read,
`ADDQ.L` memory RMW, byte `TAS`, then a marker write. Tests pause on all
10 data transfers at each of the five wrapper boundaries, using normal
DTACK, VPA, or a seven-tick response tail. A separate case stops an
internal kernel step. Accepted bus payloads remain stable; acknowledged
pauses retain address/data/strobes with no kernel enables or new AS.
All 163 pauses resume; each run produces exactly six responder
writes and matches the entire unpaused 4 KiB memory image byte-for-byte.
See `results.json` for inputs, source pins and memory hash. The responder
is a test memory, not the MacLC SDRAM controller or cache path.

Four BERR cases verify the wrapper retains an injected read error through
`S_ENDC` and clears it before acknowledging stop. This program continues
instead of entering vector 2 both with and without pauses. Exception
delivery is therefore unproven; these cases establish wrapper BERR-tail
retention only. The kernel is unchanged.

The boundary is one completed bus cycle, not a completed instruction or
an atomic RMW transaction. A pause may occur between longword lanes or
between TAS/ADDQ read and write. Resume works because kernel state is
retained and the responder has no reserved downstream continuation. A
coordinator must preserve that state, prevent conflicting masters during
the pause and independently drain posted writes/controller requests. This
candidate must not acknowledge that a full host longword has committed,
reset the CPU while a multi-cycle operation is suspended, or block an
accepted downstream continuation. Integration must either prove those
conditions for the actual host path or select a stronger stop boundary.

Cold-start readiness, reset-release synchronization, fetch-cache abandoned
responses, BR/BG interaction, interrupts, real SDRAM drain and fitted timing
remain separate requirements. No Quartus build or safe activation claim.
