# Normal upload integration: unfinished

This experiment starts native card RAM at zero, executes original CODE 1
firmware fill/upload/readback in a live Startup resource context, and invokes
the original driver reset path. It retains live QuickDraw glyph construction
and original driver initialization. It is not a passing Startup closure.

The current full run and the separate reset smoke run reached their watchdogs
while the host polled and the card CPU remained stopped. No passing result
record was produced. Their logs remain under ignored
`local/experiments/card-normal-upload/` and `card-reset-prefix/`.

The inherited debugger redirect at driver `$02D4` bypasses part of the original
reset caller. Its removal is prepared but has not been rerun. Next verify the
complete `$0450` reset return and first card reset capture before repeating the
long upload run. `check_reset.py` uses an explicit firmware preload for that
bounded check; it does not qualify uploads.

The candidate also adds stopped-CPU byte `$80` restart qualification, idle/data
latch read qualification and word command readback. These changes are not yet
promoted into the MacLC trial. Full unassisted Conf, configuration uploads,
original caller ordering and hardware behavior remain open.
