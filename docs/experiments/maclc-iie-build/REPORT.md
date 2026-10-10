# Experimental MacLC IIe diagnostic build

2026-10-23. [MacLC_IIe.qpf](C:/Workspace/Git/MacLC_MiSTer/MacLC_IIe.qpf)
is a separate local project in the stripped-down MacLC checkout. It instantiates
the real card endpoint in the actual MacLC bus and SDRAM paths. The original
MacLC project, baseline RTL, frozen card RTL and all `sys` files are unchanged.
Generated host variants stay under `local/experiments/maclc-iie-build`.

## Build

The project is generated and passes Quartus 17.0.2 Analysis & Elaboration:
**zero errors, 174 warnings, 19 seconds**. The elaborated hierarchy includes
the actual host, WDC CPU, card mailboxes, bounded floppy loader and SDRAM.
[quartus-results.json](../../../../MacLC_MiSTer/tests/iie/fixtures/experiments/maclc-iie-build/quartus-results.json) records the log digest and 107
source/settings hashes.

The user-run full compile completed at 14:42 on October 23. Fitting succeeds
with 24,080/41,910 ALMs (57%), 482/553 RAM blocks (87%), 45 DSPs and four PLLs.
That is 1,181 additional ALMs and no additional RAM blocks versus the stripped
host. Remaining capacity is 17,830 ALMs and 71 RAM blocks.

All reported timing summary checks have positive slack and zero TNS. Worst
setup is +0.266 ns (HDMI), hold +0.075 ns (video), recovery +4.304 ns and removal
+0.389 ns. Both SDC files load successfully. Zero clocks are unconstrained;
the four unconstrained input ports and 50 output ports match the host baseline
exactly. Existing I/O constraint gaps remain; this is not complete board-level
qualification. Fitter warning categories match the host baseline. The card
hierarchy is retained in the fitted design. [fit-results.json](../../../../MacLC_MiSTer/tests/iie/fixtures/experiments/maclc-iie-build/fit-results.json)
records resource/timing results, report hashes and the actual RBF hash.
At that build, generated source hashes matched; the saved QSF differed only in
blank lines and its EOF newline. The discovery correction below needs a new build.

To repeat the full build from PowerShell:

```powershell
Set-Location C:/Workspace/Git/MacLC_MiSTer
& 'C:/intelFPGA_lite/17.0/quartus/bin64/quartus_sh.exe' --flow compile MacLC_IIe
```

The reviewed artifact is
`C:/Workspace/Git/MacLC_MiSTer/output_files/IIe/MacLC_IIe_01.rbf`.
The first hardware test is a cold Mac boot followed by original IIe Startup
detection/upload and the bounded diagnostic. Preserve the cold-only SDRAM
reset policy below; full Startup completion is not expected.

To regenerate the local project from the card checkout:

```powershell
& 'C:/Users/Elle/.cache/codex-runtimes/codex-primary-runtime/dependencies/python/python.exe' -B ../MacLC_MiSTer/tests/iie/fixtures/experiments/maclc-iie-build/prepare.py
```

Regeneration checks pinned host hashes and refuses to overwrite independently
changed project files. Existing local WDC CPU/ALU sources are required; they
are referenced without copying them into tracked output. This is a local test
project, not a distributable source package.

## Binding and reset policy

The reviewed bus seams now connect one `card_platform`: full PDS addresses,
FC, strobes, write data and card-first read/DTACK priority. Claims suppress
ROM/RAM strobes and cache eligibility together, including overlay aliases.
FC7 remains outside card claims. Unsupported card operations hold DTACK;
no new BERR or slot interrupt behavior is enabled. Floppy writeback and card
memory share the existing native SDRAM port through the tested ownership mux.

The card uses word `$540000-$55FFFF` (256 KiB). The tested loader-bounds
transform is included in this project to reject oversized mounts before they
can wrap into the reservation. The original SDRAM logic gains only a readiness
output; admission, refresh and command sequencing are unchanged.

User-approved diagnostic policy: **SDRAM initializes only on cold PLL loss**.
Warm Mac resets abort the PDS frontend while accepted backend work drains;
card CPU, mailboxes and SDRAM remain alive. Cold readiness releases each card
domain through two reset registers. Use a power cycle for a complete restart.
This bypasses warm SDRAM reinit; it does not implement the missing transport
fence or full coordinated warm reset. Avoid live remount/ROM replacement during
the diagnostic: service/backing-image ownership remains unresolved.

Quartus-native synchronizer attributes replace ignored `ASYNC_REG` metadata
in generated mailbox copies and the binding. Existing host constraints remain
in force; no new false paths or multicycle timing credit are added. New
mailbox/data/reset paths still need fitted STA and reset review. Elaboration
warnings include existing host/vendor connectivity and width warnings, card
width truncations and unused diagnostic outputs; zero errors is not a timing
or connectivity qualification.

## Hardware discovery correction

The user reports that installed Startup, including 2.2.1, displays the absent-card
dialog. The binding passed full TG68 addresses to an adapter that recognized
only MAME-masked aliases. The LC ROM probes `$FE000000`; Startup also uses
`$FEE00000`. Neither full address was claimed by the fitted design.

The binding now translates the `$FE` high byte to `$80` before the existing
adapter decode. This admits the two full register windows while preserving
register bounds, FC7 exclusion and the existing aliases. Frozen card RTL and
baseline MacLC/sys are unchanged. The current project already references the
binding source directly; rebuild it without regenerating project settings.

`run.py --existing-project` tests the generated controller and binding without
rewriting the user's QSF. Both original Startup forks pass at phases 2/7 ns
using full LC and 24-bit aliases. The recovered seven-read ROM probe sequence
advances the index by four. Each run completes 1,332 PDS requests, 2,588 backend
operations, 1,192 physical writes and 39 unchanged captures, with all 256 KiB
compared. Eleven unclaimed cases include full-address bounds and FC7. Removing
the translation fails at the probe's first full-address claim. Binding/card lint
and the existing seam checks pass. These are modeled bus tests; hardware
detection is now confirmed by the user, followed by a freeze at an unmeasured
point. The separate [IRQ build](../maclc-iie-irq-build/REPORT.md) tests the next
bounded diagnostic stage.

## Executed functional checks

[run.py](../../../../MacLC_MiSTer/tests/iie/fixtures/experiments/maclc-iie-build/run.py) generates the project and tests its actual binding/controller
with the existing original diagnostic bench. Before the discovery correction,
both Startup forks at nominal 32.5/65 MHz and system phases 2/7 ns passed:
1,325 PDS requests, 2,580 backend
operations, 1,192 physical writes, 39 identical captures, 250 CPU cycles to
`$202F`, and all 256 KiB compared. Floppy mailbox, host/window competition,
refresh and an accepted read abandoned by host reset remain covered.
[binding-results.json](../../../../MacLC_MiSTer/tests/iie/fixtures/experiments/maclc-iie-build/binding-results.json) records outcomes and hashes.
Binding/card Verilator `-Wall` passes with filename/unused exclusions.

Exact combinational expressions extracted from the generated MacLC top pass
overlay strobe exclusion, card-over-cache response priority, FC7, idle,
noncard slot/cache and error-hold checks. Removing overlay masking or card
DTACK priority fails at the intended assertion. These checks do not execute
the actual TG68 kernel; full mixed-language hierarchy is covered by Quartus
elaboration, with actual host behavior still requiring hardware validation.

Hardware detection is confirmed; upload and the exact execution stop remain
unmeasured. This baseline endpoint deliberately stops at
`$202F`. Full Startup completion, `$203A` banking, interrupts, Apple II video
and normal execution are not implemented. Native admission has no proven
worst-case bound or real-time CPU schedule.
