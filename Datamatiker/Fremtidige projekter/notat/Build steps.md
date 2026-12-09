#### Step 0:
Decide on a language that works well for this.
- Is there a good terminal UI library?
- Is there an existing editor component, so you don't have to write text editing from scratch?
- Can it ship as a single binary? This matters for "works out of the box", because casual users won't install a runtime first.
- Are there libraries for markdown, git and fuzzy search?

Go seems like a good choice.

#### Layout:
Rough layout of the editor window:
On the left side there is a panel with the filetree, that should be foldable.
The rest of the screen is for the editor panel.

On the bottom of the window there should be a bar with the following:
- Word count.
- Character count.
- Current filename
- Saved since changes? Just icon and a short text
- Later other features will live down here also.

#### Goal for step 0:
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