# MacLC branch build

Use branch `integration-test` in `C:/Workspace/Git/MacLC_MiSTer`.
Open `MacLC.qpf`; edit `MacLC.sv` and `rtl/`, with sources listed in `files.qip`.
The build is self-contained in MacLC. Do not create alternate Quartus projects,
output subfolders or frozen source copies. All testing lives in MacLC's
`tests/iie`: active tools, historical fixtures and ignored local assets/results.
Apple-IIe-Card holds documentation only.
The target includes both candidate paths, pacing, deferred CPU reset, native
SDRAM, IWM registers, display service traps, keyboard handling and the status panel.
Apple II pixels are rendered by the original Macintosh driver into LC video RAM.

The Video menu's **IIe trial overlay** switches the status panel On (default)
or Off without resetting the Mac. Hiding the panel preserves card execution
and diagnostic capture. Shared menu entries follow the `OSD` branch layout.

The Machine menu's **IIe ROM mapping** selects Automatic (default) or a Runtime override. On a byte start command, Automatic selects runtime behavior for masks `$20-$23` and diagnostic behavior otherwise; a word stop preserves the selection. This is a candidate based on the original host sequence, not recovered physical card behavior. These paths also select display and keyboard conventions. Normal upload/reset and the complete transition remain unqualified. A picture and unassisted Startup are not established. No firmware preload or artificial host ACK is included in the FPGA.

The IIe card's two external 5.25 drives load WOZ images (bitstream tracks only) from the OSD entries **IIe 5.25 drive 1** and **IIe 5.25 drive 2**; writes follow **Floppy writes**. In simulation the original slot 6 firmware boots T0S0 from either drive (`tests/iie/tools/check_disk_boot.py`, add `--drive2` for the second). Disk writes, DOS beyond the boot sector and hardware runs are not tested.

## Hardware handoff queue

1. Automatic diagnostic-to-monitor transition: Conf starts with mask `$FC`;
   CODE 5/6 reset calls `$2A2`, which installs `$20` plus retained low bits
   before the byte start. The candidate uses this distinction on byte start.
   A short register-level reset sequence and the original-host transition prefix
   pass in simulation. Conf cleanup, receiver/vector upload and runtime reset
   preserve card state and reach the first monitor display write without a menu
   change. Original driver initialization and first display rendering pass for
   both drivers. Both also pass service 1 ACK/return and register-preserving
   RTI to `$FBDF` in the combined simulation. CODE 6 also passes all 960 clear
   cells and their pixels. CODE 5 clear and combined prompt remain pending;
   physical semantics remain unqualified.
2. Unassisted Startup: diagnostic and monitor checks still preload state or use
   synthetic early ACKs. Connect the original host sequence and verify monitor
   service and display initialization without those fixture inputs.
3. Hardware handoff: build and check fit/timing, then cold boot Macintosh and
   run original IIe Startup. Record the screen and panel at any stall; disk
   service, text glyph setup and physical video routing remain unqualified.

The panel FLAGS field has two hexadecimal digits. Bits 7-4 are sampled runtime
mapping, CPU running, reset pending and armed, respectively. Bits 3-0 remain
PDS claim, capture pending, boundary and fault. The upper bits expose card
state and do not control it.

The November 1 hardware image reports Problem 2 at diagnostic PC `$2052`,
FLAGS `$C1`, 63 captures and retained `$C07D/$E0/$82`. Automatic was selected
and the loaded image was `MacLC_20261101.rbf` from 04:53. The runtime-mapping
bit during diagnostics remains unexplained; simulation does not reproduce it.

The next build adds `START 00 O0 N0 F0` to the panel. START is the mask sampled
at the last CPU start; O is the sampled Runtime override input. N counts starts,
saturating at 7. Start context freezes on fault. F retains the first fault:

| F | Cause |
| --- | --- |
| 0 | No fault |
| 1 | Denied CPU memory response |
| 2 | CPU halted |
| 3 | Unsupported CPU access |
| 4 | Unclassified capture |
| 5 | Run command without reset capture or armed state |
| 6 | Unrecognized command |
| 7 | Nonzero ACK data |
| 8 | Wrong release type or unarmed reset release |
| 9 | ACK/release without a capture |

Cold reset clears the trace; card cleanup preserves it. Run
`python3 tests/iie/run.py trace` for short provenance, fault and panel checks.
The November 2 screen repeats Problem 2 with `START FC O0 N1 F5`. F5 identifies
an unarmed $88/$A8 command, but does not locate it in the host sequence. Start
context freezes on fault while live mapping can change on later resets; their
values need not describe the same start. The original-host diagnostic/cleanup
simulation still passes and does not reproduce this fault.

The next build adds two retained command rows. `CMD` is the last accepted
command word or zero-extended byte; `MASK` and `ST` are sampled before it takes
effect. The bottom `CAP`/`S` fields retain the capture address/status at that
command. ST bits 7-0 are Runtime override, runtime mapping, CPU running, reset
pending, armed, capture valid, reset capture and start pending. Capture fields
are meaningful only when ST bit 2 is set. The command rows freeze on fault and
survive cleanup; cold reset clears them. For F5 they identify the offending
command and its preconditions. Other faults retain the preceding command.

The November 2 first-launch capture retains `CMD 0088 MASK 00 ST 00`, with
`CAP C07D SE0`: the offending command arrived after the card stopped, without
a valid capture. Stopped `$88/$A8` updates now leave the CPU stopped and unarmed
instead of latching F5. Running, unarmed commands still fault. The full host
caller producing the stopped command remains unqualified.

`handshake --cleanup --uploaded` uses original Conf transfer bodies and decoded
resources, starting with zeroed card RAM and no candidate firmware/vector preload.
The CPU reports `$82` at `$2052`, but Conf discards that byte and returns zero.
After cleanup, an appended original CODE 5 `$548` command preserves stopped state.
Adding `--stopped-control` restores the old rejection and reproduces the captured
command context and F5. Resource Manager calls, the full memory test and full
driver caller are excluded. `$82` still exposes the unqualified firmware overlay;
it does not establish the cause of the host's Problem 2 timeout.

The November 2 20:50 capture reaches the Apple //e screen with `PC C723`,
`BUS C9CC`, `START 20 O0 N2 F3`. Original slot-7 CNxx 4096 executes
`JSR $C9CC` at `$C723`; external expansion-ROM reads were unsupported.
The runtime now selects a slot on an external `$Cn00-$CnFF` read and maps
`$C800-$CFFE` to its uploaded 2 KiB window. Internal ROM takes priority;
`$CFFF` and card reset release the external selection.

`python3 tests/iie/run.py slot` checks slots 1-7, release, internal priority
and resets. Original CNxx/C8xx 4096 bytes execute `$C720 -> $C723 -> $C9CC`
through `$C9D5`, with a harness ACK for the `$0778` display store. Disabling
expansion mapping reproduces `PC C723 BUS C9CC F3`. This checks the candidate
upload geometry and fault mechanism, not full slot service or disk boot.

Rebuild MacLC and cold-launch Startup to check the expansion-ROM fix on hardware. Capture all ten panel rows at any remaining failure. Disk boot is checked in simulation only.

## Build

Add sources directly to MacLC's `files.qip`. Record sources before a build if
using the fit freshness check:

```powershell
Set-Location C:/Workspace/Git/MacLC_MiSTer
& 'C:/Users/Elle/AppData/Local/Python/bin/python.exe' tests/iie/run.py prepare
```

Run the full build locally:

```powershell
Set-Location C:/Workspace/Git/MacLC_MiSTer
& 'C:/intelFPGA_lite/17.0/quartus/bin64/quartus_sh.exe' --flow compile MacLC
```

Then check the new fit and timing reports before loading:

```powershell
Set-Location C:/Workspace/Git/MacLC_MiSTer
& 'C:/Users/Elle/AppData/Local/Python/bin/python.exe' tests/iie/run.py fit
```

Output: `MacLC_MiSTer/output_files/MacLC.rbf`.
Power-cycle for a cold restart. The retained SDRAM policy does not reinitialize
the backend on a warm Macintosh reset.

## Verification

Current continuation: screen-hole and motor suppression changes invalidate the
older combined render/clear/service results below. User-provided output shows
both revised `--transition-render` checks pass through service 1 and the first
display framebuffer and guards; input hashes and wall times were not checked.
CODE 6 boot passes the full clear, service 4, banner, held service 2 and all
framebuffer/guard checks after correcting a premature return check. This is
user-provided output; input hashes and wall time were not checked. CODE 5 also
passes, though its runner changed during execution and its recorded runner hash
does not identify the loaded code. The short monitor path now
reaches service 1 at capture 16, then the first visible store at `$0400`.
The revised long fixtures compile for both drivers. `--transition-prefix` now stops after
the uncaptured `$05FB` commit at the next `$C00E/$E0/$89` switch capture.

`python3 tests/iie/run.py slot-host` executes unchanged CNmc 5632 reply and ACK
stubs on TG68K. Synthetic table and endpoint memory check one indexed source
read, one `+$19` reply, and the `CLR.B +$0C` read/write pair. Corrupted reply
and ACK-base controls must fail. This does not execute the PDS card or a complete
host device; `slot-io` separately checks the card's capture/reply transport.

`python3 tests/iie/run.py display-capture` checks 960 live CPU cases with short
and 73-cycle memory-response delays. Runtime captures now cover both HiRes
pages and enabled auxiliary text/HiRes writes. Text uses mask bits 5/4 for pages
and bit 3 for auxiliary eligibility; HiRes uses bits 7/6 and bit 2. Both original
CODE 5/6 dispatch tables select the expected handlers for normal and address-read
release statuses. Tests check held writes, bank isolation, exact-once commit
and HiRes, screen-hole and motor-suppression failure controls. Low-seven-bit
`$78-$7F` holes and motor-on writes commit without display capture. The Macintosh
renderer is not executed by this check; physical eligibility remains unverified.

`python3 tests/iie/run.py slot-io` checks all 96 registers in software slots
1-5 and 7 with both memory delays. Runtime reads/writes now capture status
`$09/$08`; writes release through host `+$0C`, and reads consume the reply at
`+$19`. It checks PDS register readback, held accesses, CPU receipt and commit,
and wrong-reply/wrong-release controls. Both original driver dispatch tables
and the original CNmc read-reply/ACK stub are checked. Slot 6 stays on the IWM
path. Host device implementations, disk boot and external drive media are not
qualified. Evidence is `display-capture.json` and `slot-io.json` locally.

`python3 tests/iie/run.py banking` runs 49 reports from a synthetic program on
the actual card CPU with short and 73-cycle memory-response delays. It checks `$C011-$C014/$C016` status, language-card switch
writes, write-enable sequencing, ignored protected writes, separate main/aux
language RAM and RAM/ROM interrupt-vector selection. Runtime `$E000` accesses
no longer use the diagnostic firmware override. Status and old-overlay failure
controls must fail at their expected reports. Evidence is `banking-runtime.json`
in the local runtime directory. Status bit 7 follows the pinned Apple-II core;
low bits remain zero rather than a modeled floating bus. This is CPU/bus
coverage, not original Startup, disk support or hardware qualification.

Run from the MacLC checkout. WSL uses native Python and HDL tools; Windows Python
launches the HDL tools through WSL. The active suite does not read the documentation
checkout. For example, prepare the long render check without running it:

```sh
cd /mnt/c/Workspace/Git/MacLC_MiSTer
python3 tests/iie/run.py upload --driver 5 --transition-render --prepare-only
```

Omit `--prepare-only` for the full render run. Other checks are `handshake`,
`runtime`, `prepare` and `fit`. Use `python3 tests/iie/tools/check_monitor_upload.py --help`
for upload options. In PowerShell, use Windows Python with the same `tests/iie/run.py`
arguments. Local outputs are under `tests/iie/local/experiments/maclc-iie-runtime`.
Historical fixtures are under `tests/iie/fixtures`; their evidence retains original
paths and hashes and is not a new qualification of every archived experiment.

The previous user-built runtime target fit at 25,068/41,910 ALMs, 482/553 RAM blocks
and 45/112 DSP blocks. All reported timing-summary slacks are positive;
the minimum was 0.070 ns. These results do not qualify the current automatic
mapping/status changes; regenerate, rebuild and run the fit check above.

`tests/iie/tools/check_runtime.py` runs Verilator lint, the actual TG68K launch prefix,
both assisted diagnostic forks with native SDRAM contention and complete
256 KiB comparison, and a synthetic runtime reset/display/keyboard check.
Diagnostic replay waits for paced captures rather than assuming old fixed gaps.
Results and source hashes are saved in the local runtime directory. These
checks do not qualify original host upload, renderer initialization or hardware.

Local CPU/ALU reuse clearance and source packaging remain release gates.

## First-handshake stop

The October 31 hardware shot stops at PC `$200B`, captured read `$C07D`,
status `$E1`, two captures and no card fault. Actual TG68K execution of the
original Conf reset and first-handshake helpers reproduces a PDS error at
the read preceding `CLR.B +$19`. The register accepted writes but rejected reads.

Byte reads of `+$19` now return zero without releasing the capture. Only its
write releases the held CPU read. `tests/iie/tools/check_handshake_bus.py` checks original
host execution through the following `$E0` write capture; `--control` restores
the rejected read and reproduces the stop. The fixture preloads original
diagnostic code and vectors; it does not test upload. Evidence is under
`tests/iie/local/experiments/maclc-iie-runtime/handshake-{pass,control}.json`.

The extended TG68K run also reproduces a rejected `+$0C` data-latch read
after a display-address read releases the capture. Reads now remain valid
while running without a capture; ACK writes still wait for the next capture.
`--diagnostic --idle-control` restores the rejection and fails at that read.

`--diagnostic` runs original Conf `$046-$100` and its helpers to a zero host
return, with 63 captures. The late `$C0E8` read remains held at status `$28`;
the final CPU report has not occurred. The fixture clears both ordinary RAM
banks and preloads unchanged diagnostic code in both banks, plus candidate
firmware/vectors. It does not qualify original upload or the auxiliary code
mapping. Evidence is `handshake-{diagnostic,idle-control}.json` in the same
local directory.

`--cleanup` continues through original Conf `$100-$114`: word `$0802` clears
the held late capture, drains card work and resets CPU/IWM state. The original
Pascal stack return delivers zero. `--cleanup --cleanup-error` seeds auxiliary
RAM `$0000` with `$80`; original Conf returns error 13 after 44 captures and
still resets the card. Evidence is `handshake-{cleanup,cleanup-error}.json`.
The saved registers, argument/return stack and firmware/code preloads remain
fixture inputs. The late trap does not block Conf return; it still prevents
qualification of the card's final CPU report. Normal upload and monitor entry
remain open. These checks require no FPGA source change.

## Monitor upload and entry

`tests/iie/tools/check_monitor_upload.py` runs unchanged CODE 1 `$4550-$45BC` on TG68K
to upload and verify Monx 2607/2611: 108 byte writes and 108 byte reads through
PDS. Neither receiver nor vectors are preloaded. With the original monitor
ROM and external slot-3 fill preloaded, the card executes `$FA62` (CLD) and
reports service 1 after 26 captures. Without `--driver`, reset and switch ACKs
use a synthetic host caller; the original runtime dispatcher does not execute.
`--control` corrupts vector readback and checks original error `$0A2E` before
CPU launch. Evidence is `monitor-upload-{pass,control}.json` locally.

`--full-rom` passes with Monx 2606/2607/2611 uploaded and verified: 16,492
bytes in each direction, including the full 16 KiB monitor ROM. No monitor,
receiver or vector preload is used; the monitor reaches service 1 after 26
captures. Evidence is `monitor-upload-full-pass.json`. Resource decoding,
enumeration, slot initialization and OS services remain fixture inputs;
this is not the full Startup loader.

`--driver 5` and `--driver 6` continue the receiver through original runtime
dispatch on TG68K. Both pass original register-save captures, service 1,
ACK, host loop return and card RTI to `$FBDF`, with A/X/Y/S/P restored.
The driver must handle `$C078-$C07C` before the service report so its later
read replies restore the saved registers. TG68K's `CLR.B +$0C` also reads
before writing; both service-latch reads are checked. `--driver 5
--service-control` substitutes ID0 and confirms the original zero-service
latch instead of accepting service 1. Evidence is
`monitor-upload-code{5,6}-pass.json` and
`monitor-upload-code5-service-control.json` locally.

These short checks upload receiver/vectors and preload monitor ROM and external
slot 3. The host A5 world is injected with zero sound volume; reset and early
switch ACKs remain synthetic. They stop before display stores and service 4.
Full Startup, populated display state, OS event delivery and hardware remain
unqualified. No FPGA logic change is required by this continuation.

`--driver 5 --display-store` and `--driver 6 --display-store` continue through
the first monitor clear store: `$A0` at `$0400`, status `$42`. Both check two
data-latch reads, one ACK, one card memory commit and the original host's cache
word `$00A0`. The original handler ACKs before drawing; pixels are checked when
it returns to polling. The full 640x480 framebuffer and 64-byte guards match an
independent 14x16 lores-cell oracle for both indexed and monochrome output.
Adding `--display-control` shifts the destination by one byte and must fail the
pixel comparison after the original ACK/commit, without claiming a gated ACK.
Evidence is `monitor-upload-code{5,6}-display-{pass,control}.json` locally.

These cases transplant hash-checked initializer world/CODE snapshots and inject
the recovered mode-zero dispatch entry from the original driver table. Reset
and early switch ACKs remain synthetic. They qualify one lores store after
upload and service 1, not continuous initialization, text-mode glyphs, a complete
screen clear, service 4 or physical Macintosh video routing.

The extended CODE 5 fixture also passed 42 cells, including ACK, commit, cache,
framebuffer and guard checks. This qualifies neither all 960 cells nor CODE 6
multi-cell execution.

`--automatic --driver 5 --transition` connects original Conf cleanup, normal
receiver/vector upload, driver `$2A2` setup, `$4CA` reset handshake and service 1
dispatch in one run, preserving card memory and control state between phases.
The original dispatcher handles early captures; no synthetic ACK loop is used.
The check requires diagnostic mapping through Conf, a drained stop, automatic
runtime selection, upload readback and register-preserving RTI to `$FBDF`.
The earlier run timed out; it does not establish service-1 completion.

Adding `--transition-prefix` checks Conf's zero return after 63 captures, a
drained stop, 108 uploaded/read-back bytes and automatic runtime selection at
original reset `$FA62`. It stops at capture 68: original `$C852` holds a zero
store to `$05FB`, status `$42`, stack `$F5`, before service 1 or any NMI return.
Both CODE 5 and CODE 6 pass; evidence is
`monitor-upload-prefix-transition-code{5,6}-automatic-pass.json` in the local
runtime directory. The prefix excludes `--full-rom`.

The original monitor enters its internal 80-column routine during `$FB2F`,
before the later display switches and service 1. The earlier upload fixture
synthetically ACKs this store. The combined fixture instead dispatches to the
original host's display handler with uninitialized display state. Populate that
state before qualifying rendering or continuing to service 1. Slow original
table/buffer clearing also precedes CPU start; a wall-clock timeout alone does
not identify a card stall. Timed-out short checks now print partial output.

`--transition-init` adds original driver `$0008 -> $004A` initialization before
the reset helpers in that same TG68K session; it requires `--transition-prefix`.
The fixture supplies geometry/stride and models an absent `EDEF` resource through
the CPU's A-line exception, checking its original arguments and resource-file
restoration. All 23,625 A5 bytes and the complete driver, including the generated
4,096-byte table, must match the independent initializer oracle before reset.
No initializer snapshot is loaded. Both drivers pass through the held `$05FB` store.
`--init-control` supplies a wrong stride and must fail at the second row offset.
Results use `monitor-upload-init-prefix-transition-code*-automatic-*.json`.
PixMap construction, QuickDraw glyphs, renderer lookup setup, framebuffer output
and service 1 remain outside this check.

`--driver 5 --transition-render --render-setup-only` continues through unchanged
CODE 1 `$4300-$43CE`. Both lookup tables (3,072 bytes) and a transferred 4,096-byte
glyph image are checked before runtime reset. The glyph input is a hash-checked
capture from the real QuickDraw experiment; QuickDraw does not execute here.
Both drivers pass. `--lookup-control` changes one constant in a disposable CODE 1
copy and must be rejected at wide-table entry 1.

Omitting `--render-setup-only` runs the first `$05FB` display handler through
its original ACK, card commit and return to host polling. The reset fragment
includes original `$047E` (`BCLR #3,+$0D`) to leave the upload memory context
before monitor start. It checks cache data,
then compares the full framebuffer and 64-byte guards at both ends against the
text oracle using the resulting live page. Both drivers passed in user runs;
their evidence manifests matched all recorded file hashes before the service-1
extension. Evidence is `monitor-upload-render-init-prefix-transition-code{5,6}-automatic-pass.json`.
This establishes first-display rendering, not service-1 completion.
The check has a 900-second wall limit.
Use `--prepare-only` to compile without running. Run the full check locally:

```powershell
Set-Location C:/Workspace/Git/MacLC_MiSTer
& 'C:/Users/Elle/AppData/Local/Python/bin/python.exe' tests/iie/run.py upload --driver 5 --transition-render
```

`--transition-service` includes the render check and continues without resetting
state through service 1. It requires the original ACK and host polling return,
the service latch, exactly one RTI to `$FBDF` and preserved CPU registers. The
framebuffer oracle checks the saved first-display output. Both drivers pass the
combined simulation and pixel oracle; both evidence manifests were verified
against their recorded input hashes.
Upload counters stop at upload completion, excluding renderer stream reads.
From WSL in the MacLC checkout:

```sh
python3 tests/iie/run.py upload --driver 5 --transition-service
python3 tests/iie/run.py upload --driver 6 --transition-service
```

Evidence uses `monitor-upload-service-render-init-prefix-transition-code{5,6}-automatic-pass.json`.
Service runs use separate first-display output files.

`--transition-clear CELLS` includes the combined service check and continues
through 1-960 original monitor clear stores. Each store must have the expected
Apple II text address and `$A0` data, two host data reads, one ACK, one memory
commit and the original cache update before host polling resumes. The final
page, text pixels and framebuffer guards are checked independently. No mode
dispatch is injected. Pre-ACK checks use the retained page at service 1 return;
Conf leaves `$A5` at `$0400`, so zero is not a valid initial-value assumption.
CODE 6 passes both 42 cells across the first row boundary and the full 960-cell
clear, including retained-page
pre-ACK checks, commits, cache and both framebuffer oracles. Its evidence hashes
match the recorded inputs for that older run. Both drivers now pass the revised
full clear as part of transition boot. Further prompt qualification remains pending.
Run a row-boundary check:

```sh
python3 tests/iie/run.py upload --driver 6 --transition-clear 42
```

Use `--driver 5` for the other driver and `--transition-clear 960` for the full
clear. Evidence is `monitor-upload-clear-CELLS-service-render-init-prefix-transition-codeN-automatic-pass.json`.

`--transition-boot` includes the full 960-cell clear and continues through the
original service-4 handler, its saved-register exchange and Y=9 return, and the
nine `Apple //e` banner stores. It stops with service 2 held before host dispatch.
Checks cover main/aux text, visible cache cells, the original service-4 host
message, framebuffer pixels and guards. Both drivers pass. Run locally:

```powershell
& 'C:/Users/Elle/AppData/Local/Python/bin/python.exe' tests/iie/run.py upload --driver 6 --transition-boot
```

Use `--driver 5` for the other driver. Evidence uses
`monitor-upload-boot-clear-960-service-render-init-prefix-transition-codeN-automatic-pass.json`.

`--transition-service2` continues through the original service 2 handler with
supplied flag 0 and settings `$A5B6`. It checks the host's `$C6` saved-A reply,
the other restored registers, and the monitor's `$C5` result at held service 3.
Both drivers pass with the inherited pixel checks. This does not qualify the
settings producer, service 3 dispatch, a disk backend or full Startup.
Boot-resource dispatch and prompt qualification remain outside this check.

This still preloads diagnostic firmware/code, monitor ROM and slot 3, and supplies
three A5 buffers. It excludes the full `$450` reset caller and Macintosh OS/display
setup. `--driver 6` selects the other original driver; `--full-rom` also uploads
the monitor ROM and is a longer check to run separately.
