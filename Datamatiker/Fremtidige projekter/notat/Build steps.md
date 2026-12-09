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

##### Goal for step 1:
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

#### Step 2: Undo/redo and open another base folder, Obsidian vault for example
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

##### Goal for step 2:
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

Not in step 2: undo for file tree actions (rename, delete), keeping undo history after closing a note.

#### Step 3: Show keybinds with F1 and more keybinds
A help modal that lists every keybind, so nobody has to remember them or look them up here.

The modal:
- Keybinds are grouped by where they work: General, File tree, Editor and Folder switcher.
- Each row shows the key and what it does, for example `Ctrl+S  Save note`.
- Typing filters the list by key or description, so `save` or `ctrl+s` both find the save keybind.
- At the bottom it shows where keybinds can be changed: `Change keybinds in ~/.config/notat/config.toml`.

Changing keybinds in the config:
```toml
[keybinds]
save = "ctrl+s"
quit = "ctrl+q"
toggle_filetree = "ctrl+b"
```
- Only the keybinds that are changed need to be in the file. The rest use the defaults.
- If config.toml has no `[keybinds]` section, notat adds one at startup: a comment explaining how to change keybinds, and every keybind that can be changed, commented out, with its default key. Removing the `#` in front of a line and changing the key is all it takes.
- notat never changes the `[keybinds]` section or comments after that. It only updates its own `base_folder` and `recent_folders` lines.
- The modal always shows the keybinds in use, including changed ones.
- A keybind that can't be read, or that two actions share, is shown as an error at startup, and the default is used instead.

##### Keybinds to be added:
Ctrl + up or down -> Jump 10 lines (Should be configurable later)
Ctrl + left or right -> Jump whole words
Ctrl + Backspace -> Delete whole word

##### Goal for step 3:
1. In the bottom bar there is a help hint, `? Keybinds`, showing the key that opens the modal.
2. Open the keybind modal -> F1 everywhere.
	1. Type to search, Backspace to clear the search
	2. Up/down arrows and Page Up/Page Down to scroll
	3. Esc or F1 closes it
3. The modal shows the path to config.toml for changing keybinds.
4. Keybinds can be changed in the `[keybinds]` section of config.toml, and the changes are used after restarting notat.
5. config.toml contains a commented-out list of all keybinds with their defaults, a list of the keys that can't be changed, and a short explanation, added automatically if the section is missing.

Not in step 3: changing keybinds from inside notat, Vim keybindings (feature 8).

#### Step 4: Fuzzy search for notes, folders and words
Find things without clicking through the file tree. Two searches, both in a modal like the folder switcher (feature 6):
- **Find note** - jump to a note or folder by typing part of its name, like Obsidian's quick switcher.
- **Search in notes** - find words inside all notes in the folder, like Obsidian's search.

Find note:
- Fuzzy matching: the typed letters must appear in order, but not next to each other. `mtg` finds `Meetings/2026-12 team.md`.
- Best matches first: matches at the start of words, letters next to each other and matches in the name score higher than matches in the folder path.
- Matched letters are highlighted in the results.
- Each result shows the name, and the folder it is in, greyed out.
- With nothing typed, the most recently opened notes are shown, newest first.
- Folders are found too, shown with a folder icon. Opening a folder shows it in the file tree, expanded and selected.

Search in notes:
- Searches the text of every note in the folder, as you type.
- Not case sensitive. With several words, every word must be on the same line, in any order: `meeting budget` finds `Budget for the meeting`.
- Results are grouped by note: the note name, then each matching line with its line number and the matched words highlighted.
- Shows how many matches and notes were found, for example `12 matches in 4 notes`.
- Opening a result opens the note with the cursor on the match.
- Hidden folders (like `.obsidian` and `.git`) and files that aren't markdown are skipped, like in the file tree.
- Searching a big vault must not freeze notat: the search runs in the background, and typing more cancels the old search.

Both searches:
- Opening a note asks about unsaved changes first, like everywhere else.
- The new keybinds can be changed in config.toml and show up in the F1 help and the config comment.

##### Goal for step 4:
1. Open Find note -> Ctrl+P
2. Open Search in notes -> Ctrl+F (not Ctrl+Shift+F, because Alacritty, GNOME Terminal and Konsole use it for their own search)
3. In both:
	1. Type to search, results update while typing
	2. Up/down arrows and Page Up/Page Down to pick a result
	3. Enter opens the picked note or folder
	4. Esc closes
4. Find note shows recent notes when nothing is typed, and finds both notes and folders.
5. Search in notes jumps to the matching line when a result is opened.
6. A vault with a few thousand notes can be searched without notat freezing.

Not in step 4: find and replace inside the open note, searching with regex or exact phrases in quotes, searching tags or frontmatter properties.
