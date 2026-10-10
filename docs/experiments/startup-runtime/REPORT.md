# Installed Startup runtime baseline

2026-10-22. The updated HDA boots in cardless MAME maclc and its installed,
unpatched IIe Startup reaches the dialog: "You must have an Apple IIe Card
installed to run this application."

This proves application launch and observed absent-card behavior. It does not
prove successful discovery, Conf execution, card transactions or FPGA behavior.
No Slot Manager OSErr or card-register bus accesses were measured. Debugger
breakpoints derived from an in-RAM resource match did not fire; that match is
not an execution trace. No discovery success or register responses were forged.

## Input identity

Original: `local/hardfiles/Apple-II_100MB.hda`, 104906752 bytes, SHA256 before
and after all work:

`5e6b04f58dcf631748baf655d0f5d398d6ecb6729f42226f00dfd378c15f2e60`

The installed Startup is **2.2.2d1**, not the previously analyzed 2.2.1.
Its resource fork is 400928 bytes, SHA256
`5674f658f77e333a91c309f477e2cfbc703c781cc5f914545974fe44d2ecce8c`.
`vers` 1 contains `02222001` and the literal short version `2.2.2d1`.
The data fork is empty. CODE 2 and multiple other resources differ from 2.2.1;
old instruction offsets must not be applied to this installation.

Conf 1000 and Monx 5632 payloads are byte-identical to the archive's 2.2.1
versions. This is static equality, not execution of their diagnostics or proof
that the disk-firmware payload shortfall identified previously is harmless.

System 7.1.2 and Finder 7.1.4 resource hashes match the prior baseline exactly.
Installed ProDOS File System reports 1.2.1 in `vers` 1 and package 2.2.1 in
`vers` 2. [inventory.json](../../../../MacLC_MiSTer/tests/iie/fixtures/experiments/startup-runtime/inventory.json) records these forks and changed
Startup payloads. The older whole-catalog helper stopped at an assertion when
processing the expanded image's archive files; the replacement inventories
these four explicit files only. No complete updated extension audit is claimed.

## Bounded run

MAME 0.289, original LC ROM and supplied Egret BIOS from the prior baseline,
4 MiB RAM, empty PDS slot. All launches completed in under 60 wall seconds.
The final clean replay used a new HDA copy, CHD, configuration and NVRAM.
It ran for 100 emulated seconds, approximately 10 wall seconds, and exited 0.

Only the disposable copy received an additional file:
`/IIe Startup` was copied with both forks and Finder metadata to
`/System 7.1.2/Startup Items/IIe Startup`. This enables Finder auto-launch;
the application's code/resources were not patched. Guest writes were allowed
on its derived uncompressed CHD (6403/1/32 CHS, 512-byte sectors).

The expanded software installation produces a blocking Finder dialog stating
that Network Extension is too old. One guest Return, posted through MAME's
natural keyboard at frame 3600, dismisses it. No extension was removed or
preference changed by the host. Later samples of low-memory CurApName read
`IIe Startup`, and the final screenshot preserves the absent-card dialog.
Addressing mode and File Sharing state were not independently established.

Ignored evidence:

- `local/experiments/startup-runtime/verified/capture/launch-frame-3000.png`:
  Network Extension modal before the Return.
- `local/experiments/startup-runtime/verified/capture/final100.png`:
  installed Startup absent-card dialog, visually checked.
- `local/experiments/startup-runtime/verified/mame.log`: frame/name samples.
- `local/experiments/startup-runtime/startup/IIe Startup.rsrc`: extracted fork.

Earlier exploratory runs used a shared disposable CHD and included failed
snapshot/debugger instrumentation. The clean replay above uses the final
standalone [launch.lua](../../../../MacLC_MiSTer/tests/iie/fixtures/experiments/startup-runtime/launch.lua), with no debugger instrumentation.
[RUN.json](../../../../MacLC_MiSTer/tests/iie/fixtures/experiments/startup-runtime/RUN.json) records artifact hashes and proof boundaries.

## Reproduce

From repository root, with the existing MAME, rb-cli and staged baseline ROMs:

```powershell
& ../MacLC_MiSTer/tests/iie/fixtures/experiments/startup-runtime/run.ps1 -RunName next-replay
```

The script refuses an existing run directory, copies the original, adds the
Startup Items copy, converts it, runs the original application and verifies
the original HDA hash again. Its single timed Return is specific to the
observed Network Extension modal; inspect captures before changing the input
image or boot timing. [MAME Lua input documentation](https://docs.mamedev.org/luascript/ref-input.html)
and [screen documentation](https://docs.mamedev.org/luascript/ref-devices.html)
describe the keyboard and snapshot APIs used.
