# IWM register front end

2026-10-24. `card_iwm_frontend.sv` now executes the original `$2163-$2197`
controller diagnostic with the actual WDC CPU. It implements the IWM register
interface separately from drive/serial timing. This is not a complete IWM,
Disk II or Apple II implementation, and no production project enables it.

## Existing implementations and recovered test

The complete pinned Apple-II archive contains `rtl/woz/disk_ii_woz.sv`,
`flux_drive.v`, the WOZ controller/buffers and Disk II ROM. Its controller is
Disk II/P6: it exposes the sequencer register in every mode and ties the drive's
`IWM_MODE` input to zero. It has no IWM mode-register/status mux. Reusing that
controller directly would not implement the diagnostic below. Existing drive
and WOZ engines remain candidates for backend reuse; no replacements were made.

Read-only MacLC `rtl/swim.v` provides an existing IWM-mode front end: Q6/Q7
next-state selection, motor-off five-bit mode writes, status and handshake
muxing (`739-774`, `826-840`, `894-903` in the hashed source). The new small
module follows that register behavior without importing the Macintosh drive
backend or SWIM/ISM machinery. `results.json` records the complete archive disk
inventory, archive/source hashes and original resource-span hashes.

Both original Startup forks contain identical bytes at `$2163-$2197`:
initialize X=`$81`; clear Q7, Q6, four phases and motor; set Q6; write `$1F`
through `$C0EF`; read `$C0EE` and compare its low five bits; repeat with zero;
set X=0 only if both comparisons pass, then RTS. This recovers a real IWM mode
check, not disk-image I/O or a generic write/read latch test.

## Interface and verification

`selected && complete` commits one access. The input is a completion event,
not a held select: consecutive completed edges are distinct accesses. The
four phase, motor, drive-select and Q6/Q7 latches change only at completion.
Read selection previews the Q6/Q7 change made by the current access, so a
`$C0EE` read observes status immediately. Status contains external sense,
motor-active and five mode bits; handshake uses external busy/underrun inputs.
With motor off, Q6=Q7=1 writes mode; with motor on, they emit one backend
`data_write` pulse and forward all eight data bits through `data_out`. Read
mode emits `data_read` when active and returns `$FF` while inactive.

Raw motor/drive-selection mapping is a card-wiring candidate based on the
existing Disk II switch layout. Mode-write gating uses the registered motor
state as the existing SWIM front end does. Physical drive enables, motor
holdover, serial data framing, read-latch clearing delay, bit clocks, media and
write persistence require backend integration and separate qualification.
No timing effect is assigned to individual mode bits here.

The short `run.py` suite passes:

- Four actual-CPU runs: both original forks with immediate and variable held
  accesses. Each executes 83 CPU cycles, exactly twelve controller accesses,
  two stack writes and returns X=0/SP=`$FD`. The original routine is unchanged;
  a synthetic JSR/reset-vector fixture invokes it in flat memory. All 256 KiB
  match independently specified final bytes. Ordered I/O address/direction,
  written values and both status comparisons are checked.
- All 32 mode patterns with upper write bits set, same-access Q7 read muxing,
  phase/select/motor switching, active data writes, changing data/sense/busy/
  underrun inputs, held uncompleted cycles, unselected accesses and reset.
- Frozen-mode and single-stuck-bit controls take the original failure path
  and return X=`$81` instead of zero.
- Standalone Verilator `-Wall` without exclusions or warnings.

The standalone fixture has no host traps. A full card still needs to preserve
the earlier `$C0E8/$C0E9` trap/reply contract while composing these controller
side effects; this experiment does not suppress those traps. Original host
execution, hardware behavior and CPU-source reuse permission remain open.
Frozen sources/results, MacLC and sys are unchanged. No Quartus build was run.

```powershell
& 'C:/Users/Elle/.cache/codex-runtimes/codex-primary-runtime/dependencies/python/python.exe' -B ../MacLC_MiSTer/tests/iie/fixtures/experiments/card-iwm/run.py
```
