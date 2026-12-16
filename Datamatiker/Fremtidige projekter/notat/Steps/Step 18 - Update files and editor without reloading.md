---
step: 18
status: building
started: 2026-12-17
closed: 
commit: 
---
# Step 18: Update files in notat when changed from outside

#### Why
When a note is changed outside of notat, you have to reopen/reload notat or the collection
for the changes to show up.

#### What I want
Ideally it should happen by itself, either by just checking fairly often or some sort of event. But im open to having a reload keybind or changing something in my workflow.
Test line from Claude, written outside notat at 00:12:12.

#### Decisions
- **When to check:** when notat gets focus, and every 2 seconds while it runs.
- **Unsaved edits and an outside change to the same note:** ask which to keep.
- **Undo:** loading an outside change is one undo step; earlier history stays.
- **A reload key:** no; checking happens by itself.
- **Git pull:** keeps its own reload for now.

#### How it works
- notat checks the notes folder when the terminal gives it focus, and every 2 seconds. The check runs in the background, so typing never waits for it.
- Notes and folders added, deleted or renamed outside show up in the file tree. The selection and open folders stay as they were.
- An open note that changed outside, with no unsaved edits in notat, is loaded right away. The cursor stays where it was, or as close as the new text allows. Ctrl+Z undoes the reload; earlier undo history is kept.
- An open note that changed outside while it has unsaved edits in notat gives a prompt: `"Note" changed outside notat. Load the new version? [y] load it  [n] keep mine`.
	- **Load it:** the new version replaces your edits. Ctrl+Z brings them back.
	- **Keep mine:** your edits stay, and notat doesn't ask again about that version. Saving overwrites the outside change.
	- If several notes need asking, they are asked one at a time. A prompt that is already open, like a rename, is never interrupted.
- An open note that was deleted outside is closed if it has no unsaved edits, with a message. With unsaved edits, it stays open, and saving writes it back.
- Notat's own saves don't count as outside changes.
- Backlinks are counted again when notes changed.
- The terminal must report focus for the focus check; Alacritty does. Without it, the 2-second check still catches every change.

#### Goals
1. Change a note outside and see the change the next time notat has focus.
2. Have Claude update a note and see the change the next time notat has focus.
3. A change also shows within 2 seconds while notat keeps focus, for example beside Claude in a split.
4. New, deleted and renamed notes show in the file tree, without losing the selection or open folders.
5. Unsaved edits are never lost without asking, and a reload can be undone.
6. Typing doesn't lag while notat checks, even in a big collection.

#### Not in this step
- A reload key.
- Merging an outside change with unsaved edits; it's one or the other.
- Changes to config.toml or theme files while notat runs.
- Changing how a git pull reloads notes; it still clears undo history.

#### Plan
- `internal/ui/watch.go` (new): a 2-second tick and the focus message start a background check. It reads the tree and every open tab's file, and sends the result back as a message. Only one check runs at a time.
- Handling the result: replace the tree if its paths changed (`setRoot` keeps the selection); reload clean tabs; queue prompts for tabs with unsaved edits; close clean tabs whose file is gone; count backlinks again if anything changed.
- Each tab remembers the last disk version it was asked about, so "keep mine" isn't asked again for the same version.
- `internal/ui/app.go`: turn on focus reporting in the view (`ReportFocus`), handle the focus message, start the tick.
- `internal/editor`: a `Reload(text)` that replaces the whole text as one undo step and keeps the cursor as close as it can.
- Tests: an editor test for `Reload` and undo, and UI tests that write files in a temp folder and send the check result: clean reload, prompt both ways, deleted note, tree update, and no prompt again after "keep mine".

#### Verification
| Goal | Test or check |
|---|---|
| 1, 2 | `TestOutsideChangeReloads`, `TestFocusStartsCheck`; manual check in Alacritty with Claude editing a note |
| 3 | `TestOutsideChangeReloads` (the timed check), `TestOwnSaveIsNotOutside` |
| 4 | `TestTreeFollowsOutside`, `TestDeletedOutside` |
| 5 | `TestOutsideChangeKeepMine`, `TestOutsideChangeLoadIt`, `TestOutsideChangeEscKeepsMine`, `TestReloadIsOneUndoStep`, `TestReloadKeepsCursorInside` |
| 6 | The check runs outside the UI; one check of the whole Obsidian vault (540 notes and folders) took about 2 ms |

#### After building
- Esc on the "changed outside" prompt means "keep mine", so it isn't asked again every 2 seconds.
- A check that started before one of notat's own saves or file tree changes is dropped; the next one is up to date.
- No checks run while a git pull or push is busy; the pull reloads notes itself.
- `TestSplashChoosesCollection` checked "no collection opened" through `Init()`, which now always starts the timer. It checks the opening command instead.
- While building, a notat still running the old version had this note open and saved its old copy over the spec. The spec was put back from the build session. That is the exact problem this step fixes.
