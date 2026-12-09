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
1. Open tui editor with `notat` and choose a location for the base folder and create it.
2. Navigate with keyboard and simple keybindings - Ctrl+S for save, Enter to open folders in the filetree and so on.
3. Write text in the editor and save it.
4. Delete a note or folder from the tui.
5. Have the bottom bar display the info.
6. Fold the filetree with Alt+F