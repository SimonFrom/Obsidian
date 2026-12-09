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

#### Step 1: Live preview editor
Show the markdown styled while typing, like Obsidian's editing view (live preview).
Markers like `**` and `#` are hidden and the text is styled. The line with the cursor shows the raw markdown, so it can be edited.

The editor from step 0 can only show plain text, so notat gets its own editor component. This is also needed later for Vim keybindings.

What gets styled:
- Headings `#` to `######` - bold, coloured, with different colours per level.
- Bold `**text**`, italic `*text*` / `_text_`, bold italic `***text***`.
- Strikethrough `~~text~~` and highlight `==text==`.
- Inline code `` `code` `` - with a background colour.
- Code blocks between ` ``` ` - with a background colour, no language highlighting yet (feature 14).
- Lists - `-`, `*` and `+` shown as `•`, numbered lists kept as numbers.
- Tasks - `- [ ]` shown as `☐` and `- [x]` as `☑`.
- Quotes `>` - shown with a bar `│` in front.
- Horizontal rule `---` - shown as a line across the editor.
- Links `[text](url)` - only the text is shown, underlined.
- Wikilinks `[[note]]` - only the name is shown, coloured. Not clickable yet (feature 5).

#### Goal for step 1:
1. The styles above are shown on every line except the one with the cursor.
2. Moving the cursor onto a line shows its raw markdown, moving away styles it again.
3. Editing works like in step 0:
	1. Type, Enter, Backspace, Delete
	2. Arrow keys, Home/End, Page Up/Page Down
	3. Paste text
	4. Long lines wrap to the editor width
	5. The editor scrolls to keep the cursor visible
4. Select text and copy it:
	1. Select -> Shift+arrow keys, Shift+Home/End
	2. Select all -> Ctrl+A
	3. Copy to the system clipboard -> Ctrl+C
	4. Typing, Enter, Backspace or Delete replaces the selected text
5. Tabs are kept as tabs when saving.
6. Everything from step 0 still works: keybindings, unsaved prompts and the bottom bar.

Not in step 1: undo/redo, cut, selecting with the mouse, tables, images, callouts and turning live preview off.

#### Step 2:  Undo/redo and open another base folder, Obsidian vault for example



#### Step 3: Show keybinds with Shift+?


#### Goal for step 3:
1. In the bottom bar there should be a help icon(a book or question mark) and show the bind for showing the keybinds in a modal and searching in them.
2. The modal should also show the path to the config.toml for editing them.
