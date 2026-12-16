---
step: 0
status: closed
started: 2026-12-09
closed: 2026-12-09
commit: 4878263
---
# Step 0: Foundation

#### Why
A first usable notat: open a notes folder, see it as a file tree, write a note and save it.

#### What I want
Decide on a language that works well for this.
- Is there a good terminal UI library?
- Is there an existing editor component, so you don't have to write text editing from scratch?
- Can it ship as a single binary? This matters for "works out of the box", because casual users won't install a runtime first.
- Are there libraries for markdown, git and fuzzy search?

Go seems like a good choice.

#### Decisions
- **TOML library:** BurntSushi/toml.
- **Choosing the folder on first launch:** type a path.
- **Deleting from the file tree:** moves to the system trash.
- **What the file tree shows:** markdown files only.

#### How it works
- Written in Go, as one binary; see [[Decisions]].
- On first launch notat asks for a notes folder, creates it if needed, and remembers it in `~/.config/notat/config.toml`. An existing Obsidian vault opens as it is.
- The screen has a foldable file tree on the left, the editor on the right and a bottom bar; see the layout in [[Product]].
- The bottom bar shows word count, character count, the note's name, and whether it is saved.

#### Goals
1. Open tui editor with `notat` and choose a location for the base folder and create it or open an existing Obsidian folder and remember it for next launch. Stored in `~/.config/notat/config.toml`.
2. Prompt the user if there's unsaved changes that will be lost.
3. Navigate with keyboard and simple keybindings:
	1. Save file -> Ctrl+S
	2. Navigate -> arrow keys
	3. Quit notat -> Ctrl+Q with prompt if file is not saved
	4. Fold filetree -> Ctrl+B
	5. Switch focus between filetree and editor -> Ctrl+E
	6. Filetree only:
		1. New file -> f
		2. New folder -> F
		3. Rename -> r
		4. Delete item -> d with prompt
		5. Open note/Expand folder -> Enter or right arrow
4. Write text in the editor and save it.
5. Have the bottom bar display the info.

#### Not in this step
_None written in v1._

#### Plan
_Not written in v1._

#### Verification
Goal-by-goal mapping wasn't kept in v1. Tests added in this step:
- `TestSaveAndLoad`
- `TestLoadMissing`
- `TestDefaultPathUsesXDG`
- `TestFirstLaunchCreatesFolderAndRemembersIt`
- `TestMissingFolderAsksAgain`
- `TestCreateWriteSaveNote`
- `TestQuitAsksAboutUnsavedChanges`
- `TestQuitWithoutSaving`
- `TestSwitchingNoteAsksAboutUnsavedChanges`
- `TestFolderRenameAndTree`
- `TestDeleteMovesToTrash`
- `TestFoldTreeAndFocus`
- `TestViewFitsScreen`
- `TestOpenFolderCreatesMissing`
- `TestOpenFolderKeepsExisting`
- `TestOpenFolderRejects`
- `TestExpandHome`
- `TestReadTree`
- `TestCreateNoteAndFolder`
- `TestValidateName`
- `TestRename`
- `TestReadAndSaveNote`
- `TestIsInside`
- `TestTrash`
- `TestCounts`

#### After building
- Go was chosen as the language; see [[Decisions]].
