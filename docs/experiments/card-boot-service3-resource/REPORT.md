# BS3 matching and resource paths

Original CODE 5/6 execute the matching service-3 paths from `$1D8A` through
return, using initialized driver/display snapshots. This direct-call fixture
is separate from the live monitor's first mismatch call. D1 starts at zero,
matching the original dispatcher's cleared high byte before its word compare.

| Fixture | Inputs | CODE 5 | CODE 6 |
| --- | --- | --- | --- |
| normal | flag 0, word `$A5B6`, saved A `$C4` | [pass](../../../../MacLC_MiSTer/tests/iie/fixtures/experiments/card-boot-service3-resource/results-5-normal.json) | [pass](../../../../MacLC_MiSTer/tests/iie/fixtures/experiments/card-boot-service3-resource/results-6-normal.json) |
| override | flag `$A5`, word `$A5B6`, saved A `$C4` | [pass](../../../../MacLC_MiSTer/tests/iie/fixtures/experiments/card-boot-service3-resource/results-5-override.json) | [pass](../../../../MacLC_MiSTer/tests/iie/fixtures/experiments/card-boot-service3-resource/results-6-override.json) |
| special | flag 0, word `$A5B1`, saved A `$C0` | [pass](../../../../MacLC_MiSTer/tests/iie/fixtures/experiments/card-boot-service3-resource/results-5-special.json) | [pass](../../../../MacLC_MiSTer/tests/iie/fixtures/experiments/card-boot-service3-resource/results-6-special.json) |
| absent | normal inputs, modeled null resource result | [pass](../../../../MacLC_MiSTer/tests/iie/fixtures/experiments/card-boot-service3-resource/results-5-absent.json) | [pass](../../../../MacLC_MiSTer/tests/iie/fixtures/experiments/card-boot-service3-resource/results-6-absent.json) |

The supplied original `STR ` resource `$5101` has 77 bytes, including Pascal
length 76. Normal and override cases execute original GetResource selection,
character conversion, `$057E` cache transfer, renderer and saved-P zero-bit set.
Override also clears the original flag. The fixture models GetResource's handle
result and HLock/HUnlock, checking trap arguments, stack, A0 and call counts.
It does not execute the Macintosh Resource Manager.

The original conversion loop processes length+1 bytes after the Pascal prefix:
76 characters plus one byte beyond the resource. The test explicitly allocates
guarded slack and checks that first trailing guard changes `$5A->$DA`, with all
other guards intact. Original files are unchanged. Renderer count stays 76:
logical `$0600-$064B` covers 40 cells on row 4 and 36 on row 12. Both drivers'
full guarded framebuffers match independently predicted mode-zero lores pixels.
All 76 cache data/dirty pairs, full worlds, driver bytes and return PC/SP match.

The special case directly sets saved P's zero bit without requesting a resource
or rendering. The absent case explicitly models a null GetResource result and
executes the original `$1DDC->$1E0C` branch; it changes only saved P. This is
coverage of the original null-result path, not a missing-input workaround.
All positives change saved P `$A5->$A7`.

The normal-case missing-BSET controls for [CODE 5](../../../../MacLC_MiSTer/tests/iie/fixtures/experiments/card-boot-service3-resource/control-5-normal.json) and
[CODE 6](../../../../MacLC_MiSTer/tests/iie/fixtures/experiments/card-boot-service3-resource/control-6-normal.json) skip only `$1E0C-$1E11`. Checked PC pairs,
identical before/after worlds and unchanged CODE verify the injection. Rendering
and resource conversion still pass, while saved P remains `$A5`; the control
oracle detects the missing update. The guest itself does not reject the fault.

These runs do not qualify handler admission from actual monitor page scanning,
live saved-P delivery, physical slot routing, Resource Manager allocation,
QuickDraw initialization or OS timing. Production RTL, shared assets, MacLC and
sys are unchanged. No Quartus build or hardware test is needed for this fixture.
Results record input and capture hashes; generated data remains under ignored
`local/experiments/card-boot-service3-resource/`.

```powershell
& 'C:/Users/Elle/.cache/codex-runtimes/codex-primary-runtime/dependencies/python/python.exe' -B ../MacLC_MiSTer/tests/iie/fixtures/experiments/card-boot-service3-resource/run.py --driver 5 --profile normal
```

Use `--driver 6`, `--profile override`, `--profile special`, `--profile absent`,
or normal-profile `--control` for the other cases.
