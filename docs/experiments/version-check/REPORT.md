# Installed Startup version boundary

2026-10-22. Static comparison; no guest execution or source imports here.

The updated HDA installs Startup 2.2.2d1, not the previously analyzed 2.2.1.
Resource-fork hashes are pinned in compare.py and comparison.json. Of 277 resource
identities, 252 have identical payloads. All five Conf and ten Monx resources
are byte-identical. All eight CODE resources differ.

The Conf transaction sequence, diagnostic payloads, Monx descriptors and the
twelve-byte disk-resource shortfall therefore carry over exactly. This does not
verify the caller's runtime inputs or CODE-based firmware transformation/upload
paths. In particular, do not transplant 2.2.1 CODE offsets, A5 globals or jump
table destinations into a 2.2.2d1 debugger.

Selected installed CODE 2 instructions were independently decoded with MAME's
unidasm, using m68020. Offsets include the four-byte resource header, not runtime
PCs:

| Action | 2.2.2d1 resource offset / operand |
| --- | --- |
| Discovery call / entry | $77C / $95A |
| SNextTypeSRsrc trap | $998, D0=$15; return inspected at $99A |
| Discovery output | $780 saves D0 at A5-$11E2 |
| Absent-card message call | $790, JSR A5+$AA, message index 5 |
| Saved machine / processor comparison | A5-$13BE / A5-$1024 |
| Conditional base override | $7D0 stores $50FC0000 at A5-$11E2 |
| Conf dispatcher call | $7DC calls CODE 2 $004 |

The discovery routine still sets category $000A, type $0015, DrSW=1 and mask=1,
uses returned slot byte at PB+$31, returns zero on search error, and computes
$FEE00000 for slot E. Successful zero-slot fallback still requires machine $13.
Selected instructions preserve the previously recovered conditional $50FC0000
override; electrical decode and actual OS results remain separate evidence.

Run compare.py with the bundled Python recorded in the runtime baseline. It
checks both input hashes, records selected payload hashes and exports original
CODE plus disassembly only under ignored local/experiments/version-check/.
The static map above is a debugger aid, not proof those instructions executed.
