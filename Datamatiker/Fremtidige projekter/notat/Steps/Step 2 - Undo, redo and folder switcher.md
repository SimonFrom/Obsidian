---
step: 2
status: closed
started: 2026-12-09
closed: 2026-12-09
commit: 6fc02ef
---
# Step 2: Undo, redo and folder switcher

#### Why
Safer editing day to day, and switching notes folders without editing the config by hand.

#### What I want
_Not kept apart in v1: the spec below was written from it. See [[v1/Build steps]]._

#### Decisions
_None recorded in v1._

#### How it works
Two things that make notat safer and more flexible to use day to day:
- Undo and redo changes in the editor, like in any other editor.
- Switch to another notes folder without editing the config by hand, like Obsidian's vault switcher. This also completes feature 4, opening existing Obsidian vaults.

Undo/redo:
- Typing is undone in chunks, about a word at a time, not one letter at a time.
- Pasting, deleting a selection or replacing it with typed text is one step.
- After undo or redo the cursor moves to where the change happened.
- Each open note has its own history. It is cleared when the note is closed or another note is opened.
- Undoing back to the saved text shows `✓ Saved` again in the bottom bar.

Open another folder:
- A folder switcher opens as a modal. It lists recently opened folders, the current one marked, and has a field to type a new path, like the setup screen from step 0.
- Recent folders are remembered in `~/.config/notat/config.toml`, newest first.
- A folder that no longer exists is shown greyed out and can be removed from the list.
- Opening an existing Obsidian vault leaves its `.obsidian` folder and other files untouched.

#### Goals
1. Undo -> Ctrl+Z
2. Redo -> Ctrl+Y or Ctrl+Shift+Z
3. Undo and redo work for typing, Enter, Backspace, Delete, paste and replacing a selection.
4. Open the folder switcher -> Ctrl+O
	1. Up/down arrows to pick a recent folder, Enter to open it
	2. Tab to move to the path field and type a new folder, Enter to open or create it
	3. Remove a folder from the list -> Delete (only removes it from the list, never from disk)
	4. Esc closes the switcher
5. Switching folder asks about unsaved changes first, like quitting does.
6. The opened folder is remembered for the next launch, like in step 0.

#### Not in this step
- Undo for file tree actions (rename, delete).
- Keeping undo history after closing a note.

#### Plan
_Not written in v1._

#### Verification
Goal-by-goal mapping wasn't kept in v1. Tests added in this step:
- `TestRecentFolders`
- `TestRecentIncludesCurrentFromOldConfig`
- `TestRecentFoldersSaved`
- `TestOpenedKeepsFolderFromOldConfig`
- `TestUndoTypingByWord`
- `TestUndoMovesCursorToChange`
- `TestMovingStartsNewUndoStep`
- `TestUndoEnterBackspaceDelete`
- `TestUndoPasteAndReplacedSelection`
- `TestNewEditClearsRedo`
- `TestSetTextClearsHistory`
- `TestUndoLimit`
- `TestUndoRedoKeys`
- `TestSwitcherOpensNewFolder`
- `TestSwitcherAsksAboutUnsavedChanges`
- `TestSwitcherRemoveAndMissing`
- `TestOldConfigWithoutRecentFolders`

#### After building
_Nothing recorded._
