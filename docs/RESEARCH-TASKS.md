# Apple IIe Card research tasks

Scope agreed 2026-10-22: assess what can be done with the card itself on MiSTer.
MacLC integration is one target. Estimate the card independently before choosing
between the existing host, a reduced host, or a card-focused experimental harness.
An isolated card harness can prove subsystems, not original Mac compatibility.

## Working rules

Read AGENTS.md, README.md, docs/FEASIBILITY.md, docs/BASELINE.md and
docs/RESEARCH.md. Existing notes describe prior proposals and evidence; current
user scope governs. Recheck stale claims and missing local references.

Each task works independently and owns only its assigned directory under
../MacLC_MiSTer/tests/iie/fixtures/research/. Do not edit shared notes or another task's files. Read other
findings if available; do not wait for them. State provisional assumptions and
what evidence would change the result. Preserve existing checkout changes.
No commits, pushes, source imports, hardware implementation, full Quartus builds,
long scripts, or changes to MacLC_MiSTer or upstream sys are part of this phase.
Small analysis scripts and reproducible experiment specifications may be placed
in the task's own directory. Do not download software already reported available
without first checking existing locations; ask for paths when needed, while
completing independent work.

Research using primary Apple documents, original software, HDL, tool reports and
verified emulator source where available. Cite URLs, pages, file paths, revisions,
hashes and relevant excerpts/line numbers. Separate measured facts, sourced
behavior, estimates and unknowns. No invented resource totals or register maps.

Each report should contain a concise conclusion, evidence, assumptions, concrete
next experiment and unresolved questions. Record missing inputs precisely.
Complete a useful bounded report without waiting on other tasks. Research chats
are peers; this parent chat will read and synthesize their reports. Do not send
messages to other chats or spawn additional research chats.

## 01 - Card architecture and host interface

Output: docs/research/card-architecture/REPORT.md

Recover the card-specific architecture, Gemini behavior, PDS address decoding,
registers, access widths, CPU reset/run/halt, speeds, banking, firmware protection,
interrupts and host/card synchronization. Prioritize Apple IIe Technical Note
#10, schematics and board documentation. Map which services reside on the card
and which are supplied by Macintosh software, including display, sound, input,
storage and host expansion RAM. Ordinary IIe behavior is not evidence of the
card-specific interface. Produce an evidence-backed block diagram/interface table
and mark unresolved behavior. Identify the smallest independently testable subset.

## 02 - Original software and initialization

Output: docs/research/software-bringup/REPORT.md

Inventory accessible Startup/Installer versions and local guest assets. The user
previously reported having archived software versions, but paths are unresolved.
Determine a justified initial Mac OS/Startup pairing and a reproducible way to
observe absent-card detection, initialization, firmware upload, memory tests and
CPU startup. If binaries are available, inspect resource forks and code; otherwise
finish an evidence-backed capture/disassembly plan and identify exact missing
files. Define incremental observable success criteria through initialization,
first 65C02 execution, Apple II boot and return to Mac. Do not patch Startup to
claim original-card compatibility or modify existing disk images.

## 03 - Reusable FPGA components

Output: docs/research/fpga-components/REPORT.md

Assess existing Apple II and 65C02 FPGA implementations for reuse, especially
Apple-II_MiSTer. Record exact revisions, component boundaries, clocking/memory
interfaces, accuracy limitations and per-file license evidence. Distinguish
ordinary IIe CPU/banking/video/disk logic from Gemini/host services still needed.
Identify the smallest candidate set and exclude unnecessary standalone-machine
infrastructure. Collect existing synthesis/resource evidence for components where
available, preserving device/tool/configuration context. Recommend candidates
without importing code or assuming an unavailable license grant.

## 04 - Card FPGA resource estimate

Output: docs/research/card-resources/REPORT.md

Priority question: what might the card itself cost on the MiSTer FPGA? Confirm
device capacities from local project/reports. Estimate CPU, banking/control,
host bridge/handshakes, memory arbitration, buffers, display-related logic and
peripherals separately. Include ALMs, registers, M10Ks, DSPs, PLLs, memory bits,
ports/width packing, and clock/timing risks where justified. Use ranges and
confidence levels; distinguish raw RAM capacity from actual M10K allocation.
Do not count software-serviced functions as duplicate hardware without evidence.

Compare (a) minimal card test harness, (b) minimally useful card with an LC host,
and (c) fuller compatibility. Account for the MiSTer shell and shared services
when discussing complete builds. Show on-chip versus SDRAM/DDR placement options,
their buffer/arbiter costs, concurrency, bandwidth and latency assumptions. Include
a deliberately conservative upper scenario and identify dominant uncertainties.
Use component/source/report evidence even if other tasks have not finished.
Prepare small synthesis experiment specifications, but do not run full Quartus
builds. A numerical subtotal is an estimate, not a fitted/timing-closed design.

## 05 - MacLC capacity and integration options

Output: docs/research/maclc-capacity/REPORT.md

Inspect C:/Workspace/Git/MacLC_MiSTer read-only. Audit the newest available fit and
timing reports against current source/configuration, including existing local
changes. Report device capacities, used/free ALMs, M10Ks, DSPs and PLLs, large
hierarchies and memories, and relevant timing constraints. Identify safe seams
for card host access, interrupts, memory, clocking and display.

Compare retaining the host with a separate reduced original-LC configuration.
List removable functions, their dependencies and compatibility consequences;
quantify savings only when supported, and label unmeasured savings. Pay special
attention to scanout RAM, guest-visible VRAM semantics and shared floppy/SDRAM
paths. Do not change HDL or shrink memories. Propose incremental builds the user
can run to measure savings, with acceptance checks that protect required behavior.
Do not promise fit from arithmetic alone.

## 06 - Card-first experiments and viability gates

Output: docs/research/viability-experiments/REPORT.md

Design the quickest useful sequence to learn whether the card is practical.
Compare simulation, a minimal card-focused FPGA harness and host integration.
Specify what each can prove, required inputs, observability and what remains
untested. Set concrete acceptance gates for CPU/memory/control, host recognition,
firmware/startup, display and storage, and later Option Panel round trips.
Separate tests runnable locally from Quartus builds and physical MiSTer runs.
Use provisional budgets if other reports are absent. Define decision criteria
for continuing full MacLC, trying a reduced host, or investigating a subsystem
in isolation. No arbitrary fit thresholds or claims that missing features are
nonessential without checking the compatibility goal.

## Research chats

- 01: Research IIe Card architecture; chat 01a165b2-5578-7370-a5e3-dc8870bd6392.
- 02: Research IIe Card software bring-up; chat 01a165b2-5ed0-70e3-a3c3-88d691477295.
- 03: Research reusable IIe FPGA components; chat 01a165b2-6877-78a1-a0d7-13d1a0fbe60a.
- 04: Estimate IIe Card FPGA resources; chat 01a165b2-72c0-7712-b2d9-15441ac2efa3.
- 05: Audit MacLC FPGA capacity; chat 01a165b2-7c5c-7521-b034-795307588c22.
- 06: Plan IIe Card viability experiments; chat 01a165b2-8633-7992-8c9b-eee3ff84e2b9.

## Baseline observations and report provenance

Apple-IIe-Card HEAD at setup: 0cc0600ae13700b68d2935da888cc4a74e38b267.
MacLC HEAD at setup: 814a7e0d1df1700ca7cbf02a2b9fea0243fcaf86;
MacLC.qsf has an existing local modification. Preserve it.

The current local MacLC.fit.summary reports 32,537 / 41,910 ALMs,
528 / 553 RAM blocks, 55 / 112 DSP blocks and 5 / 6 PLLs on 5CSEBA6U23I7.
That leaves 9,373 ALMs, 25 RAM blocks, 57 DSP blocks and one PLL in that fit.
The summary names Quartus 17.0.2 and a successful fitter run dated 2026-10-22.
Correspondence to current source and timing closure are not yet established.
Earlier figures in FEASIBILITY.md describe a different report; do not conflate
them. Resource estimates and proposed removals there require revalidation.
