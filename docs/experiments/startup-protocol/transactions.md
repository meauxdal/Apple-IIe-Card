# Startup 2.2.1 host transactions

Static instruction order, not a captured bus trace. PCs are hexadecimal resource
payload offsets, including CODE headers. B = saved base at A5-$1236; A4 = B in
Conf 1000. B8/B16 denote byte/word width. RMW denotes a byte read-modify-write
instruction, not a proven count of physical PDS cycles. WAIT is defined below.
No symbolic Gemini register names are assigned.

## Discovery and dispatch

| PC, resource | Address expression | Width, direction | Ordering / value | Expected response / failure branch |
| --- | --- | --- | --- | --- |
| CODE 2 $546-$54A | A5-$107E, host SysEnvRec | OS call | A0=record, D0=1, trap $A090 | Populates processor at A5-$1078; call result is not checked here |
| CODE 2 $77C-$78C | host Gestalt `mach` result | OS call, R16 | Through A5+$1DA; save low word at A5-$1412 | Machine code used even though caller does not test OSErr here |
| CODE 2 $974-$9AE | PB=A6-$42, 56 bytes | host writes, OS call | Zero PB; category=$000A, cType=$0015, DrSW=1, DrHW=0, mask=1; slot/ID/extDev=0; D0=$15, A0=PB, trap $A06E | SNextTypeSRsrc skips disabled resources, ignores DrHW; nonzero OSErr -> $9CC, D0=0 |
| CODE 2 $9B4-$9DC | PB+$31, spSlot | B8 R | After successful search; use returned slot, not spsPointer as base | Nonzero s -> ROR32((((s OR $F0)<<4) OR s),12). Slots $9/$A/$E yield $F9900000/$FAA00000/$FEE00000. Zero slot -> $FEE00000 only if mach=$13; otherwise zero |
| CODE 2 $796-$7AA | A5-$1236 | B32 W | Save discovery return before overrides | Zero selects STR#128 index 5 through CODE 1 $355A; termination inside message routine is not dynamically verified |
| CODE 2 $7AC-$7F0 | A5-$1236 | B32 W, conditional | LC (mach=$13) and SysEnvirons.processor !=3: B=$50FC0000. Non-LC: successful `sltc` query with zero bitmap also selects this base. Otherwise retain B | Override calls CODE 1 $4184 via A5+$D2; no card test precedes it in this routine |
| CODE 1 $4184-$41AE | host low memory $574, $DBC, [$CEC] | B32 R/W, B8 RMW | Save old $574 handler at CODE 1 $415A, mask SR interrupts, install $415E at both vectors; clear bit 3 of byte pointed to by $CEC; restore SR | Host hook setup; register/pin meaning unresolved; these addresses are not B-relative card transactions |
| CODE 2 $7F2, $004-$056 | Conf 1000 handle, then B argument | OS calls / indirect JSR | GetResource('Conf',1000), HLock; call payload with saved B and word return slot | Missing Conf skips test ($01E->$04E); nonzero returned word selects message 42 through CODE 1 $35B8; unlock/release afterward |

## Conf setup, RAM and diagnostic upload

All failure returns below pass through Conf $100, writing B16 $0802 to B+$20,
then return a word in the caller's stack slot. Successful completion does the
same cleanup. This is software behavior; the meaning of $0802 is unresolved.

| Conf PC | Address expression | Width, direction | Ordering / value | Expected response / failure branch |
| --- | --- | --- | --- | --- |
| $00A,$00E,$014,$018 | B+$0D; B+$20; B+$04; B+$0C | B8 W; B16 W; B16 R; B8 W | In order: 0, $0802, discarded read, 0 | No response comparison; read side effect unresolved |
| $01C,$022,$02C,$032 | B+$0D | B8 RMW | Set bit 3; call RAM $528; clear bit 3; call RAM $528 | Either nonzero RAM return -> $100, error 1. Two selections are tested separately; independence is not tested |
| $530/$54A/$56A/$58A/$5A4/$5C2 | B+$08 then B+$1C | B8 R; B16 W | Before each stream: discarded read, write index 0 | Read side effect / reset requirement unresolved; preserve both operations |
| $53E,$542,$598,$59C | B+$10 | B16 W | Pattern $FFFF, then $0000; each pattern has 32768 DBRA iterations with two writes each | 65536 word instructions per pattern per bit-3 selection; no physical capacity/increment inference |
| $558,$560,$578,$57E | B+$10 then separately B+$11 | B8 R | 65536 reads at each port after $FFFF write stream; index reset between ports | Every byte must be $FF; first mismatch -> $5E2 with D0=1 |
| $5B2,$5B8,$5D0,$5D6 | B+$10 then separately B+$11 | B8 R | Same read counts after $0000 write stream | Every byte must be zero; first nonzero -> $5E2 with D0=1; full RAM pass -> D0=0 |
| $4A2-$4E2 | B+$0D | B8 RMW | Clear bit 3; upload 1001 via $4E4 to +$10, then 1001 via $45E to +$11; set bit 3; upload 1002,1003,1004 via +$10; always clear bit 3 on return | Missing resource -> D0=-1; main $042 branches to $0FE and clears error to zero, then cleanup/return (CPU test skipped) |
| $504,$508,$514 / $47E,$482,$48E | B+$08; B+$1C; B+$10 or +$11 | B8 R; B16 W; B8 W | Discarded +$08 read; destination LE16 from descriptor bytes 2..3; count LE16 bytes 4..5; stream descriptor+6, count bytes | No upload readback. Missing resource alone gives -1; no separate card-write failure test |
| $046,$04C | B+$21 then B+$20 | B8 W | $FC then $80, after uploads | Side effects unresolved; do not equate combined word value with reset/run bits |
| $052-$06A | WAIT; B+$04; B+$0C | B8 R; B16 R; B8 W | WAIT; compare +$04 word with $FFFC; if unequal write zero +$0C and repeat | WAIT timeout -> $100, error 2. No global retry limit if repeated nonzero status arrives with wrong +$04 |
| $06C,$072,$076 | B+$20; B+$0C; B+$0D | B8 W | $88, 0, 3; then call $364 | Start of cooperative diagnostic sequence below; control bit meanings unresolved |

Uploads, in exact order (destinations are host port index values):

| Conf resource | Bit 3 of B+$0D | Port | Index | Bytes |
| --- | --- | --- | --- | ---: |
| 1001 | 0 | B+$10 | $2000 | 575 |
| 1001 | 0 | B+$11 | $2000 | 575 |
| 1002 | 1 | B+$10 | $5000 | 6 |
| 1003 | 1 | B+$10 | $7FFA | 6 |
| 1004 | 1 | B+$10 | $3FFA | 6 |

## WAIT and diagnostic handshakes

WAIT = Conf $5E4: D0.W=0, D1=$3E8. Read B+$01 into D2.B once
($5EC), then read it again ($5F0); only this second/read-loop value is tested.
Any nonzero byte returns success, retaining that byte in D2.B. For zero, DBRA
retries $5F0 up to 1000 further times; after 1001 loop reads (1002 including
the first unused read), return D0=2. No bit-specific completion condition and
no elapsed-time guarantee. All WAIT accesses are B8 R. The first read may have
side effects and cannot be removed based on this static evidence.

ACK below means B8 W zero to B+$0C. Its inferred role is letting the diagnostic
advance; actual release/clear/latch semantics are unresolved. Preserve the listed
order. Error numbers are decimal; PCs and response bytes are hexadecimal.

| Main call PC -> helper | Address expression | Width, direction and ordered actions | Expected response | Failure branch / return |
| --- | --- | --- | --- | --- |
| $07C -> $364 | B+$01, B+$19 | WAIT, then B8 W zero +$19, then WAIT; no ACK between these waits | D2=$E1 then $E0 | Timeout propagates 2; mismatch $384 -> 7 |
| $084,$088 -> $3E6 | B+$0D, B+$0C, B+$01 | B8 W zero +$0D; eight ACK/WAIT pairs | D2=$0A,$2A,$0C,$2C,$02,$22,$04,$24 | $45A -> 3; WAIT D0 is not checked; timeout's D2=0 causes mismatch |
| $090 -> $2DC | B+$0C, B+$01 | Two ACK/WAIT pairs | D2=$38 twice | $2FC -> 5; WAIT D0 not checked |
| $098,$09E,$0A2 -> $148 | B+$20, B+$0C, B+$01, B+$04 | B8 W $98 +$20; eight repetitions ACK, WAIT, B16 R +$04; extra WAIT between repetitions; B8 W $88 +$20 after helper | D2=$0B,$2B,$0D,$2D,$03,$23,$05,$25; +$04 values not compared | $1FC -> 6; WAIT D0 not checked; +$04 side effects unresolved; final $88 write also occurs on failure |
| $0AC -> $2B8 | B+$0C, B+$01 | Two ACK/WAIT pairs | D2=$28 twice | $2D8 -> 4; WAIT D0 not checked |
| $0B4,$0B8 -> $388 | B+$21, B+$0C, B+$01 | B8 W zero +$21; two ACK/WAIT pairs | D2=$08 then $09 | Timeout 2; mismatch $3AC -> 8 |
| $0C0 -> $244 | B+$18, B+$09, B+$0D, B+$0C, B+$01 | B8 W $A0 +$18; B8 R bit7 +$09; set bit7 +$0D (RMW); two ACK/WAIT/read +$0C; clear bit7 +$0D (RMW); read bit7 +$09; two ACK/WAIT/read +$0C | +$09 bit7 initially 1 then 0; +$0C=$A0, negative, $20, nonnegative | Timeout 2; bad bit/value/sign -> $2B2, 9. Read/write alias meanings unresolved |
| $0C8 -> $3B0 | B+$0D, B+$0C, B+$01 | Set bit6 +$0D (RMW); ACK/WAIT/B8 R +$0C; clear bit6 +$0D; ACK/WAIT/B8 R +$0C | +$0C negative then nonnegative | Timeout 2; bad sign -> $3E0, 10 |
| $0D0 -> $200 | B+$0C, B+$20, B+$01 | ACK/WAIT/B8 R +$0C; ACK; set bit5 +$20 (RMW); WAIT; clear bit5 +$20; ACK/WAIT | First +$0C byte=2; each WAIT succeeds | First stage timeout/mismatch -> $23E, 11; later timeout -> $238, 12; bit5 cleared even if middle WAIT times out |
| $0D8 -> $116 | B+$0D, B+$0C, B+$01 | Set bit2 +$0D (RMW); ACK/WAIT; clear bit2 +$0D; ACK/WAIT/B8 R +$0C | WAIT success and final +$0C=0 | Any failure -> $142, 13 |
| $0DE -> $33A | B+$0D, B+$0C, B+$01 | Set bit4 +$0D (RMW); ACK/WAIT; clear bit4 +$0D; ACK/WAIT | Both WAITs succeed | Any timeout -> $35E, 14 |
| $0E6 -> $300 | B+$0C, B+$01, B+$08 | Eight ACK/WAIT pairs, B8 R +$08; eight more ACK/WAIT pairs, B8 R +$08 | All WAITs succeed; +$08=$FF then 0 | Any failure -> $334, 15 |
| $0EE-$0FE | B+$0C, B+$01 | ACK/WAIT, then B8 R +$0C | WAIT success required; returned +$0C byte is immediately overwritten by MOVEQ #0,D0 | WAIT timeout -> $100, 2; final byte never determines returned error |
| $100 | B+$20 | B16 W $0802 | Common cleanup on every Conf return | No verification read; failure does not restore all earlier bit changes |

The 65C02 payload contains $C07D accesses between diagnostic phases; see
Conf 1001 at $200B/$200E, $207B onward, and final STX $C07D at $2052.
This supports a cooperative handshake interpretation but does not establish
that B+$0C is a direct $C07D alias or that B+$01 reports a particular CPU pin.
Full firmware transformation, physical memory mapping and normal CPU entry
are outside this table.
