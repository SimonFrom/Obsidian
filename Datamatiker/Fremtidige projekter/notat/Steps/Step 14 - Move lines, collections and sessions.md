---
step: 14
status: closed
started: 2026-12-11
closed: 2026-12-11
commit: f791068
---
# Step 14: Move lines, collections and sessions

#### Why
Four small changes: moving lines, the word collection, remembering where you were, and key hints that always show.

#### What I want
##### Line movement.
Unbind the Alt+Up and Down from the cursor and use Alt+Shift+Up or Down instead.
Instead use Alt+Up or Down for moving the line the cursor is on up or down. If text is selected, it should instead only move the text. Works with multi line selections as well.

##### Wording change and create new collection of notes from the start screen.
Change the "Vault" to "Collection", vault is to Obsidian. Both code and ui should get this change.
It should also be an option to create new collections directly from the start screen. 

##### Pick up where you left off.
When notat is closed and opened, it should open the same notes and cursor location as when closed.
Im thinking it just gets added to the config.toml and the written at same time the user shuts down the program and then read on start up.

##### Move F1,2 and 3 helper text to live in the bottom of the filetree instead of the bottombar.
When the window is the bottombar fills up quick and i would like those to be visible at all widths.

#### Decisions
- **Alt+Up/Down with a selection inside a line:** moves the whole lines.
- **Start screen:** still only with several collections.
- **What is remembered:** open tabs and cursors, side by side view, file tree state; per collection.
- **Where it is remembered:** `session.toml` beside config.toml, not in config.toml, which is hand-edited.
- **Key hints when the file tree is hidden:** not shown.

#### How it works
- Alt+Up/Down move the cursor's line, or the selected lines, up or down. Adding cursors moved to Alt+Shift+Up/Down.
- "Vault" is "Collection" everywhere, in code and UI. New collections can be made from the start screen.
- notat remembers, per collection, the open tabs and cursors, side by side view and file tree state, in `~/.config/notat/session.toml`, and restores them on start. Notes that are gone are skipped.
- The F1, F2 and F3 hints sit at the bottom of the file tree instead of the bottom bar.

#### Goals
_None written in v1; written afterwards from what was built._

1. Alt+Up/Down move lines and selections; Alt+Shift+Up/Down add cursors.
2. The UI and code say collection, and a collection can be made from the start screen.
3. Closing and opening notat brings back the same notes, cursors and layout.
4. The F1–F3 hints are visible at every width while the file tree shows.

#### Not in this step
_None written in v1._

#### Plan
_Not written in v1._

#### Verification
Goal-by-goal mapping wasn't kept in v1. Tests added in this step:
- `TestMoveLine`
- `TestMoveSelectedLines`
- `TestMoveSelectionEndingAtLineStart`
- `TestMoveLinesUndo`
- `TestMoveLineLeavesMultiCursor`
- `TestSaveAndLoad`
- `TestLoadBrokenFile`
- `TestSplashChoosesCollection`
- `TestOneCollectionSkipsSplash`
- `TestAltUpDownMovesLines`
- `TestSplashNewCollection`
- `TestPickUpWhereYouLeftOff`
- `TestSessionSkipsMissingNotesAndIsPerCollection`
- `TestKeyHintsInFileTree`

#### After building
_Nothing recorded._
