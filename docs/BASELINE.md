# Source baseline

Inspected 2026-10-10. No commits, pushes, builds, or source imports performed.

| Repository | Inspected HEAD | State |
| --- | --- | --- |
| Apple-IIe-Card | 0492f8dd543ad90afdcad475411d21a9e07b4b16 | Only .gitattributes tracked; no remote |
| MacLC_MiSTer | dfc353f9e632fcb7cadcaebd8b8d5620f8a8c9f6 | Modified docs/HDMI-480I-ISOLATION-20261009.md; untracked docs/VIDEO-OUTPUT-OPTIONS.md |
| Template_MiSTer | 9c8eadb40067c8ce3aef90899844f62d688ac73a | Clean |

LC remotes: origin https://github.com/meauxdal/MacLC_MiSTer.git;
upstream https://github.com/MiSTer-devel/MacLC_MiSTer.git.
Template origin: https://github.com/MiSTer-devel/Template_MiSTer.git.
LC AGENTS.md read and imported unchanged into the destination at the user's
request. Destination initially had no AGENTS.md; local Template has none.

## Minimal import boundary

After licensing is resolved, pin imports to the LC HEAD above, using committed
files rather than copying its working tree. Start from the LC host's dependency
closure in files.qip and the Quartus project/constraints. Preserve CPU, V8/Ariel,
Egret/ADB, ASC, VIA, SCC, SWIM, NCR5380/SCSI, SDRAM, clocks, and VRAM behavior.
Keep TG68K's VHDL originals and notices alongside converted Verilog.

Use `sys` from the pinned upstream Template, byte-for-byte. The LC `sys` differs
from that checkout in ascal.vhd, emu_ports.vh, sysmem.sv, sys_top.sdc, sys_top.v,
and yc_out.sv. Review those dependencies; move required local behavior outside
`sys`. Do not transplant the LC directory wholesale or assume it is upstream.

Remove Ethernet, CD-ROM/CD audio, extra SCSI targets, BlueSCSI vendor services,
MT32-pi guest extensions, and optional buffered TV features in separate reviewable
steps. The Ethernet SDRAM requester is also shared with floppy transfers; removing
it must preserve the floppy path. Keep ordinary MiSTer mounting/scaling controls.

Exclude releases, generated reports/netlists, simulator vendor copies, guest
disassembly, ROM/firmware files, disks, local scripts/configuration, and unrelated
documentation. Generated vendor PLL source is a source dependency, not a blanket
reason to copy output directories; preserve its vendor terms if required.

## Licensing gate

No repository-wide LC license file was found. MacLC.sv names Dani Sarfati and
GPL-2.0-or-later; rtl/sdram.v names Till Harbaum and GPL-3.0-or-later. TG68K VHDL
names Tobias Gubener and LGPL-3.0-or-later; converted Verilog lacks that header.
Several essential files, including addrDecoder.v, dataController_top.sv,
vram_bram.sv, and scc.v, have no explicit license notice. Egret wrapper attribution
names R. Belmont/MAME and Ulrich Riedel, but does not establish complete rights.
MiSTer system files mix GPL notices and Intel/Altera IP terms.

Resolve ownership/license coverage for missing notices before source import. Do
not impose one license on third-party files. Preserve file notices, include the
applicable license texts, and record upstream revisions and conversion provenance.
The LC README credits Sorgelig's MacPlus core and the Plus Too project; retain
that lineage when importing the host. No Apple software redistribution permission
is inferred from availability in an archive.

User identifies nearly all recent additions as work by danifunker, danielb,
and alanswx with LLM assistance, with no intent to restrict reuse. GPL-3.0-or-later
is a possible project direction, not a confirmed grant for each file. Preserve
existing notices and resolve missing coverage before assigning licenses.

Apple-II_MiSTer is a component candidate only. Its README credits Stephen Edwards,
Sorgelig, Gyurco, Wsoltys, AlanSWX, Kitrinx, and Newsdee. Per-file CPU/video licenses
were not verified; disk_ii.vhd has author attribution without an explicit grant.
Import none until rights and card suitability are established.
