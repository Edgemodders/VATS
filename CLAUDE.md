# VATS: notes for Claude sessions

VATS (Visual Assisted Targeting System) is a drop-in REDnode mod for Cyberpunk 2077, game 2.5: body part targeting while scanning. Read [docs/design.md](docs/design.md) first. The research, spikes V1 to V13 and their in-game results, lives in REDnode's `docs/vats.md` (checked out at `../REDnode`), with the spike app `packages/overlay/apps/vats-spike` there.

## Decided with the owner

- VATS is its own mod. It depends on REDnode (and REDnode's own needs) only. Its quickhacks are made with EDGEhack, the quickhack editor, but nothing in VATS needs EDGEhack to run (2026-11-14).
- V's time is never changed (a free Sandevistan otherwise).
- Hit chances go in a VATS tab in the scanner's panel, not in callouts (2026-11-14). It is the third tab (Data, Hacking, VATS): moving its header after Data broke the game's tab animations, which find headers by place.
- The part's outline should be green (the colour number is still to find; 2, 5 and 3 gave blue, white and red).

## Current status

- Spike V13 (the VATS tab): first run 2026-11-14 showed the tab and its chances, with headers and bodies crossed after moving the header (design.md, "Spike V13"); the fix (VATS third, a margin, a chance column) is deployed; the quickhack list and RAM vanished on the VATS tab (the game hides them for TwinTone), fixed by wrapping `QuickhacksListGameController.IsPanelBlocked()`, compile-checked, awaiting a game restart and retest.
- Sounds (the owner's, 2026-11-14): `assets/sounds/vats-zoom.mp3` (the zoom starts) and `vats-select.mp3` (a part lights). While VATS is in research they play from REDnode's VATS spike app (0.5.2), and `tools/deploy.ps1` copies them into its `sounds` folder in the game.

- The lit part's line under the enemy's name (`PartLine.reds`, 2026-11-14): compile-checked, awaiting a deploy with the game closed and its test.

## Working rules (as in every Edgemodders repo)

- **Writing files on this PC:** follow the section of that name in REDnode's `CLAUDE.md` (Windows, Git Bash, PowerShell 5.1): Write and Edit for file content, never a heredoc, `node -e`, `python -c` or `sed`; read the diff after a scripted change; files are LF (`.gitattributes`).
- Commit straight to `main` and push, in small logical commits; agree the plan in chat first.
- Git identity per repo: `CyberbuildsAI` with the GitHub no-reply email, and `credential.https://github.com.username=CyberbuildsAI` so Git Credential Manager pushes as that account without asking (set on 2026-11-14). Never change the global identity.
- Never commit game files or anything extracted from them, game scripts included: the decompiled game scripts used to write the wraps stay in a scratchpad.
- **The game's own compiler checks too:** `check-scripts.ps1` also runs the game's `engine	oolsscc.exe` on a scratch copy of the game's layout in `outscc` (with Codeware's scripts). It is stricter than redscript-cli in places: a negative field default (`private let x: Int32 = -1;`) passed the CLI and stopped every script in the game (2026-11-14). Never deploy on a failed check.
- **redscript:** check every change with redscript-cli before it reaches the game, since one compile error stops every script in the game: `.\tools\check-scripts.ps1` (alone, and beside Codeware's scripts, counting errors in VATS's files only; this CLI version reports 24 errors in Codeware 1.21's own files, which the game's compiler accepts). redscript-cli is at `E:\Modding\Tools\redscript-cli` on the dev PC (REDnode's docs/dev-setup.md).
- Deploying writes into the game folder: ask the owner first, with the game closed (`.\tools\deploy.ps1`).
- Writing style: plain, short sentences; tables for facts; mark anything unverified as unverified.
- Scripts in this shell: write them with the Write tool, not heredocs (they eat backslashes), and never let PowerShell's `Set-Content` write a `.reds` file (its BOM is a syntax error at line 1).
- **The wiki at each release (the owner's rule, 2026-11-21, every Edgemodders repo; VATS #1):** right after a release with a version number, in the same piece of work, this session brings EDGEweb's pages about VATS (sibling checkout `../EDGEweb`: its wiki section, its rows on shared wiki pages, its card and platform section, found with `grep -rln VATS docs`) up to that version, from the released changelog section. Set each changed page's `reviewed` date, follow EDGEweb's `CLAUDE.md` (Wiki), and push to EDGEweb's `main` as `CyberbuildsAI` with the dashboard entry. Change the wiki with a release only, never for what is only on `main`. VATS has no release and no wiki pages yet: the first release starts its section.

## Dashboard (EDGEweb)

The platform dashboard at https://edgemodders.ai/dashboard.html draws one file in the EDGEweb repo, `docs/assets/dashboard/status.js` (plain JSON after the equals sign, one object per tool under `tools`). The owner and a managing session read it to see every tool's state, so VATS's entry is kept current by the session that works on VATS.

- **When:** in the same piece of work as any change to VATS's status: a phase built or done, a hand test added, run, passed or failed, a release, something VATS starts or stops waiting on, something only the owner can do.
- **How:** in the sibling checkout `../EDGEweb`, `git pull`, edit only VATS's object, set its `checkedBy` to this session and the date, bump the `?v=` on the `status.js` script tag in `docs/dashboard.html`, commit and push to `main` (as `CyberbuildsAI`). Leave `issues`, `lastTag`, `lastTagDate`, `lastCommit` and `commitsSinceTag` alone: EDGEweb's `tools/dashboard/refresh.py` writes those.
- **Words:** phases are `done`, `built, tests pending`, `in progress` or `planned`; tests are `passed`, `not run`, `partly run` or `failed`. The fields are described in EDGEweb's `CLAUDE.md`, under Dashboard.
- **Honest:** never mark a test passed or a phase done that this repo's own docs do not. A test with a step still to run is `partly run`.
- **Waits:** when you add or change a hand test in status.js, set its waits (owner, script, other or nothing). If it waits on the owner, add or name the open ownerActions entry that covers it and put that entry's ref in the test's ref. A test the owner must run is not listed until it has an ID row.
