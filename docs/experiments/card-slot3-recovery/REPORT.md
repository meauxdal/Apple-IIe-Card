# Original external slot-3 initialization

2026-10-24. Static checks of original Startup 2.2.1 establish an external
slot-3 snapshot without selecting a CNxx resource. [analyze.py](../../../../MacLC_MiSTer/tests/iie/fixtures/experiments/card-slot3-recovery/analyze.py)
checks the original instruction bytes and hashes; [results.json](../../../../MacLC_MiSTer/tests/iie/fixtures/experiments/card-slot3-recovery/results.json)
records the checked windows. No Macintosh, card CPU or hardware execution is
claimed here.

CODE 1 `$04AC-$04B6` calls `$44D2` with start `$4000`, length `$C000`.
The wrapper passes these words to `$44E6`, which reads host `+$08`, writes
the start to `+$1C`, sets `+$0D` bit 3 and streams alternating `$00,$EA`
bytes through `+$10`. It writes 24,576 pairs over host `$4000-$FFFF`.
This precedes Monx loading and configuration-dependent slot uploads.

The CNmc loader at `$022A` records the selected metadata. At `$02CA-$02CE`,
slot 3 branches directly to the return at `$0460`, skipping CNxx and C8xx
upload. If CNmc is absent, `$0456-$045E` calls `$4C9C`; `$4CEE-$4CFA`
refills that slot's 256-byte host window with the same pattern. Thus either
ordinary path leaves host `$C300-$C3FF` as `$00,$EA` pairs. No selected
slot-3 CNxx payload is required by these paths.

The monitor deliberately probes external slot 3: `$C2E2` writes `$C00B`,
then `$F8B7` writes `$C006` and `$F8BC` reads `$C305,X` with X=2.
Internal monitor bytes `$C305-$C307` and comparison bytes `$FC9C-$FC9E`
are both `$38,$90,$18`. The original external fill gives `$C307=$EA`,
which mismatches `$18` and branches to `$F8CB`. The later `$CA89` 80-column
probe determines the subsequent slot-3 selection; this window does not establish
its final state. A fixed internal-ROM view incorrectly makes the first probe
succeed.

Mapping CPU external `$C300-$C3FF` to host `$C300-$C3FF`, and then to
candidate physical `$2C300-$2C3FF`, remains a card-routing hypothesis.
The original stream establishes the supplied data, not physical wiring.
This snapshot does not execute normal upload, qualify other slots or settle
D1/D2 and C8 routing. No original files or upstream sys were changed.
