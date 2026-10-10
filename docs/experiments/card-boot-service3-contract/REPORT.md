# Boot service 3 contract

Original CODE 5/6 dispatch ID3 through `$1CC0` to identical handler `$1D8A`.
It reads flag A5-`$5814`, the low settings nibble at A5-`$86C` and saved A,
then changes saved P's zero bit. A resource branch can also clear the flag.

| Condition | Result |
| --- | --- |
| Nonzero flag, A not `$C4` | Clear saved P bit 1 |
| Nonzero flag, A=`$C4` | Clear flag, take resource path, set saved P bit 1 |
| Zero flag, settings nibble 1, A=`$C0` | Set saved P bit 1 without resource |
| Zero flag, nibble 1, other A | Clear saved P bit 1 |
| Zero flag, other nibble, A=`$C0 OR ((nibble-2) mod 256)` | Resource path, then set saved P bit 1 |
| Other cases | Clear saved P bit 1 |

The first service-3 call after the three BS2 fixtures receives A=`$C5/$C7/$C5`.
All take the clear-bit branch at `$1DB8`. Since the preceding original LDA
already clears Z for these nonzero bytes, skipping BCLR alone is an inert
control. Deliberately setting that bit instead produces a detectable wrong
return. Matching-path tests can omit the original BSET to detect a wrong clear.

After a clear return, monitor `$FAC4` stores A at `$07F8`, then `$FAC7` reads
`($00),Y` with Y=5. Initial addresses are `$C505/$C705/$C505`. Signature mismatch
would decrement the candidate page and request ID3 again. Conditional on those
mismatches, slot6/override reach matching `$C4` on call 2; slot8 reaches direct
matching `$C0` on call 8. This is static control flow, not qualification of
external Cx data, physical slot routing, or successful monitor scanning.

The resource path requests `GetResource('STR ', $5101)` at `$1DD8`. A null
handle skips display work and still sets saved P bit 1. A nonnull handle is
locked at `$1DE2`, dereferenced, transformed, passed to `$057E` with logical
display address `$0600`, then unlocked at `$1E0A`. GetResource's stack contains
the ID word, type long and reserved result long; HLock/HUnlock use A0.

The supplied original resource is 77 bytes, comprising prefix length 76 and
76 text bytes. The original `$1DF6-$1DFA` DBRA loop transforms length+1 bytes
after the prefix, including one byte beyond the resource. A bounded resource
fixture must provide explicit allocation slack and check that extra mutation;
the extra byte is not original resource content. D2 passed to `$057E` remains
76. This static check does not establish allocator padding behavior.

[analyze.py](../../../../MacLC_MiSTer/tests/iie/fixtures/experiments/card-boot-service3-contract/analyze.py) pins both CODE resources, monitor, original resource
fork and metadata against existing results. It checks the exact handler and
monitor windows and extracts only an ignored local resource copy.
[results.json](../../../../MacLC_MiSTer/tests/iie/fixtures/experiments/card-boot-service3-contract/results.json) records hashes and branch/read contracts. The
resource SHA256 is `7ac92c372d437cde3ae558834bd3c93c425912ef3491d3e2610052355b9ac8da`.
No guest execution, source promotion, hardware test or build is claimed.

```powershell
& 'C:/Users/Elle/.cache/codex-runtimes/codex-primary-runtime/dependencies/python/python.exe' -B ../MacLC_MiSTer/tests/iie/fixtures/experiments/card-boot-service3-contract/analyze.py
```
