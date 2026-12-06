
## Notes copied from Claude memory (2026-12-06)

## project_inkscape_restart

Built 2026-10-19 in the Flatpak extensions folder, `restart-inkscape/`. Menu: Map's Edge Tools > General > Inkscape > Restart Inkscape (no dialog). Tool Panel button key `restart_inkscape` (General > Inkscape). The user had asked about this on 2026-10-13; built on request "terminate inkscape, re-open with the active file from the closing window".

How: the effect double-forks a helper (output to /dev/null) that waits for the script to exit, sleeps 1.5 s, activates the `quit` action over D-Bus (so Inkscape still asks about unsaved changes), waits up to 600 s for the Inkscape pid to exit, then execs `inkscape [--app-id-tag=X] <DOCUMENT_PATH>` inside the same sandbox (no flatpak-spawn permission). The D-Bus name and path include the app-id tag: name org.inkscape.Inkscape.<tag>, path /org/inkscape/Inkscape/<tag>. A newer restart SIGTERMs an older waiting helper (pid file restart_inkscape_helper.pid in the sandbox /tmp), so a cancelled quit followed by another restart can't open Inkscape twice.

Gotchas found in testing: os.fork() in the extension printed a DeprecationWarning (multi-threaded process); Inkscape showed it in a dialog, and a quit arriving while that dialog was up crashed Inkscape (restoreBackup). Fixed by warnings.simplefilter('ignore') before the fork (inkex overrides module-level filters) and redirecting output before the second fork. Spawn helpers in other extensions may have the same warning issue.

Tested 2026-10-19 on a separate off-screen Inkscape (--app-id-tag=rstest): no changes -> closed in ~2 s and reopened with the file; unsaved change -> save prompt, Cancel kept it open; Close without saving -> reopened with the file. Not run in the user's own Inkscape. Committed bdf11d5 and pushed to a new PUBLIC repo github.com/theRoadLessOrdinary/restart-inkscape; panel commit 013b83b pushed.

Related: [[project-maps-edge-tools-panel]].

**2026-10-25: "close all dialogs before restart" request (goal: avoid the Flatpak 1.4.4 crash on close with a dialog open).** Findings on an off-screen test copy (INKSCAPE_PROFILE_DIR copy at ~/.claude/backups/restart-dialogs-test-20261025/, script pattern: reset dialogs-state-ex.ini from the real one before each run or earlier runs' dialogs come back): no dialogs -> clean quit (2 of 2); Undo History, Fill and Stroke, or Objects open (floating, via win.dialog-open) -> SIGSEGV + emergency save every time. So it is any dialog, not only Undo History. Window D-Bus actions are only dialog-open and dialog-toggle; dialog-toggle (hide all) and document-close before quit do NOT prevent the crash. No window tools (xdotool/wmctrl/xprop) in the Flatpak sandbox. Not decided: how to proceed; options given to the user. Gotcha: `pkill -f <tag>` matched the running bash command itself; kill by pid after checking /proc/<pid>/comm.
2026-10-25: user keeps dialogs floating and chose to leave Restart unchanged ("I work with it as is").

2026-10-26: Restart now SAVES first (user): helper runs win.document-save over D-Bus on every /org/inkscape/Inkscape[/tag]/window/N (found by Introspect) before quit; never-saved new docs get Save As. Tested live with a tagged Inkscape on Xvfb :96 (change made, restart: file saved, new process reopened it, no prompt). README, docstring and panel tip updated. Backup ~/.claude/backups/restart-save-first-20261026/. Committed and pushed 2026-10-26.
