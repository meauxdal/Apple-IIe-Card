# Apple IIe Card for MiSTer

Documentation and research for the Apple IIe Card on MiSTer. Active FPGA development
uses the existing `integration-test` branch in the sibling MacLC_MiSTer
checkout: `MacLC.qpf`, `MacLC.sv`, `rtl/` and `files.qip`. All test tooling,
fixtures and local test assets live in `MacLC_MiSTer/tests/iie`. Run tests from
that checkout; this repository holds reports and documentation. Do not create
separate Quartus targets or build source copies. See [build and runtime notes](docs/RUNTIME.md).
Original IIe Startup, Option Panel, and switching between Macintosh and Apple II
operation provide compatibility goals for the LC integration path.

Bounded card RTL executes an original Startup diagnostic prefix in simulation,
including live transactions from unmodified Macintosh Startup. Historical separate MacLC diagnostic projects fit and pass reported
timing-summary checks; current builds use MacLC.qpf as described above.
physical semantics and hardware behavior remain unverified.
Full Startup and normal card operation remain unimplemented.

A separate [diagnostic candidate](docs/experiments/card-diagnostic-final/REPORT.md)
reaches the original final CPU report using additional vector initialization
and host service. Its physical mapping and original host flow remain unverified.

A separate [normal monitor candidate](docs/experiments/card-monitor-entry/REPORT.md)
executes original reset firmware through its first NMI service report and return.
It uses candidate ROM mapping and harness acknowledgments without Macintosh
runtime dispatch.

A separate [runtime bridge](docs/experiments/card-runtime-bridge/REPORT.md)
now connects original Macintosh CODE 5/6 service-1 dispatch to paced card RTL
and continues to the next monitor service at `$FB63`. It uses an injected,
zero-volume host state and preloaded firmware with candidate physical mapping;
full Startup remains open.

The [service-4 renderer](docs/experiments/card-service4-render/REPORT.md) checks
original mode-zero lores pixels for both Macintosh drivers before ACK and the
card's second RTI. It uses initializer snapshots; other display modes and normal
display setup remain unqualified.

- [Machine, resources, and milestones](docs/FEASIBILITY.md)
- [Source baseline and licensing](docs/BASELINE.md)
- [Research inventory](docs/RESEARCH.md)
- [Independent research tasks](docs/RESEARCH-TASKS.md)
- [Installed-software and harness experiments](docs/PHASE3.md)
- [Two-clock card RTL endpoint](docs/experiments/card-platform/REPORT.md)
- [Original Startup driving live RTL](docs/experiments/host-harness/RTL-BRIDGE.md)
- [Experimental MacLC IIe build](docs/experiments/maclc-iie-build/REPORT.md)
- [Queue toward an integrated build](docs/BUILD-QUEUE.md)
- [MacLC branch build and runtime](docs/RUNTIME.md)

Do not treat standalone Apple II emulation as original-card compatibility.
