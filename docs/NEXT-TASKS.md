# Historical experiments

The assignments below describe the 2026-10-22 research phase. They do not set
current implementation scope, reasoning level or execution permissions. Use
[RUNTIME.md](RUNTIME.md) for the active queue; retain these assignments as
context for their reports.

Second task group, 2026-10-22. All chats use Medium reasoning.

Read AGENTS.md, README.md, docs/RESEARCH-TASKS.md, and the relevant first-round
reports. First-round scope restrictions described that research phase; this
group additionally permits small task-local analysis tools and behavioral
experiments. Preserve all existing changes and original guest assets.

The user supplied local/hardfiles/Apple-II_100MB.hda as SSW 7.1.2. Verify its
contents; do not infer compatibility or boot success from the label.

Each task owns only its directory under ../MacLC_MiSTer/tests/iie/fixtures/experiments/. Ignored extracted
assets and disposable disk copies belong under local/experiments/<task>/.
Keep reports concise and cite exact input hashes, paths, revisions and evidence.
Do not edit shared notes, first-round reports, another task's files, MacLC_MiSTer,
or upstream sys. No commits, pushes, full Quartus builds, long scripts, software
redistribution, or production core imports. Ask directly for missing resources
instead of finding workarounds. Finish independent work while input is pending.
No new chats, subagents, or messages to other chats are requested by these tasks.

The separate MacLC feature-reduction chat owns host changes and build setup.
Current reports do not establish the resource use of that changed host.

## Tasks

1. system-baseline: Verify the SSW 7.1.2 disk, software pairing and cardless baseline.
2. startup-protocol: Recover original Startup discovery, control and host transactions.
3. firmware-memory: Recover firmware transformation, uploads, diagnostic and memory layout.
4. trap-model: Run a synthetic trap, service and resume behavioral experiment.
5. memory-experiment: Specify and model external card-memory arbitration and latency.

Outputs: docs/experiments/<task>/REPORT.md plus necessary compact evidence/tools.
Each chat receives its detailed bounded assignment at creation.

## Chats

- system-baseline: 01a165d3-1561-7ff1-85c4-e6459c726855.
- startup-protocol: 01a165d3-1ec3-7df2-a9d4-4b04e9d74eca.
- firmware-memory: 01a165d3-28eb-7883-8801-2338066b1255.
- trap-model: 01a165d3-32a8-7211-bbc5-72f4ab7a917d.
- memory-experiment: 01a165d3-41d4-77a1-bc2c-a35e7a40972b.
