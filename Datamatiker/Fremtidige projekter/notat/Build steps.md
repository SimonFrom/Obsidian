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


##### Step 5: Small ui improvements
1. Allow the editor buffer to scroll further down that there are lines written to allow text and cursor to be centered. The amount of empty lines allowed should be adjustable in the config. Start with 25.
2. When doing numbered lists, a new line should continue the list.
3. Remove the ? from the keybinds helper in the bottom bar.
4. Add line numbers. Togglable in the config.

##### Goals for step 5:
All of the above.


##### Step 6: Markdown cheatsheet
Add a markdown cheatsheet which can be opened with F2 and closed with Esc or F2.

It should display all of the supported item.

##### Goals for step 6:
The sheet can be opened and closed.


##### Step 7: Wikilinks and backlinks and a minor corection to folder search
Link notes together and move between them, like in Obsidian. This completes feature 5.

Wikilinks:
- The forms Obsidian uses all work:
	- `[[Note]]` - links to a note by name.
	- `[[Folder/Note]]` - links by path, when two notes share a name.
	- `[[Note|shown text]]` - shows `shown text` in live preview instead of the name.
	- `[[Note#Heading]]` - links to a heading in the note.
- A link finds its note like Obsidian does: by name anywhere in the folder, not case sensitive, with or without `.md`. If several notes share the name, the one closest to the base folder wins.
- In live preview, a link to a note that doesn't exist is shown in another colour (faint), so broken links are easy to spot.

Following a link:
- With the cursor on a link, a keybind opens the linked note. A `[[Note#Heading]]` link puts the cursor on the heading.
- Links in the markdown form `[text](Note.md)` to notes in the folder can be followed too.
- Following a link to a note that doesn't exist creates it in the base folder and opens it, like Obsidian.
- Opening another note asks about unsaved changes first, like everywhere else.
- Back and forward go through the notes opened by following links, like in a browser. The cursor returns to where it was.

Typing a link:
- Typing `[[` opens a small list of notes below the cursor, using the fuzzy matching from Find note (step 4).
- Typing filters the list, up/down picks, Enter or Tab puts in the note name and closes the link with `]]`. Esc closes the list and keeps what was typed.

Backlinks:
- The bottom bar shows how many other notes link to the open note, for example `3 backlinks`.
- A backlinks modal, like Search in notes, lists the notes that link here, each with the line that holds the link and its line number.
- Opening a result opens the note with the cursor on the link.
- Backlinks are found in the background, so a big vault doesn't freeze notat, and are updated when a note is saved.
- 
Folder search improvement:
When a folder i found with Ctrl+P and selected and opened with Enter, the filetree should unfold folders to that path.

##### Goal for step 7:
1. Follow the link under the cursor -> Ctrl+G (not Ctrl+Enter, because many terminals send it as a plain Enter)
2. Go back -> Alt+Left, go forward -> Alt+Right
3. Open backlinks -> Ctrl+L
	1. Up/down arrows and Page Up/Page Down to pick a result
	2. Enter opens it
	3. Esc closes
4. Typing `[[` suggests notes, and picking one completes the link.
5. Links to missing notes look different, and following one creates the note.
6. The bottom bar shows the number of backlinks.
7. The new keybinds can be changed in config.toml and show up in the F1 help and the config comment. The cheatsheet (step 6) shows the wikilink forms.
8. Filetree unfolds when a folder is opened through search

Not in step 7: updating links when a note is renamed or moved, embeds `![[Note]]`, block links `[[Note#^id]]`, unlinked mentions, opening web links in the browser, a graph view.


##### Step 8: Multitab support
It should be posible to have two or more notes open at the same time in tabs. WikiLinks and Backlinks should also open in a new tab.
Keybinds for tabs:
- Alt+1...9 -> Navigate to tabbed note
- Alt+Enter -> Open note on next empty tab
- Alt+Q -> Close tab
- Alt+Left or Right -> Move note in tabs. Remove them from links, the tabs solve this problem.


##### Goal for step 8:
- Notes can be tabbed from the filetree
- Navigation can be done to other tabs
- Tabs can be closed
- Tabs can be moved


##### Step 9: Git functionality and two new keybinds for navigation
#### Git:
From inside notat it should be possible to push and pull to repos. Creating repos and showing git ignore files and other git functions are not important now. 
On openening a folder that is a repo, it should be pulled on every open and display a small notification. On merge conflicts, show a notification that says "There is conflicts in the git repo. Resolve them outside of notat."
There is no ambition to include a full git suite of tools. A simple call through a hidden terminal is fine for right now.

Keybinds:
Ctrl+Shift+P -> Stage, commit and push
Ctrl+P -> Pull

#### Navigation:
Ctrl+Alt+Up or down should scroll to the beginning or end of the document.


##### Goals for step 9:
- Pull and stage, commit and push from notat.
- Notify on errors.
- Move with Ctrl+Alt+Up and down


##### Step 10: Side by side view for notes and mouse support for placing cursor in the editor
When notat has more than 50% of the screen available it should be an option to have two or more notes open side by side and switch back and forth.
Essentially its two tabs open at the same time, so moving between them should just be done with the tab navigation keys, the same for closing.

Keybinds:
Alt+Shift+Enter -> Open note from filetree next to another open note. If none is open, just open normally.
Alt+Shift+T -> Split or unsplit open tabs into side by side view.

##### Goals for step 10:
- Notes can be opened and closed in tabs.
- Notes can be moved in order.
- Tabbed notes can be tabbed and untabbed.
- Available screen should be enforced when resizing window.


##### Step 11: Html preview (Is build on step-11-preview, but not decided if worth keeping)
See the open note rendered as a web page next to notat, updated while typing, and turn the live preview in the editor on and off. This completes feature 12.

A terminal can't show a rendered page, so the preview opens in the browser. A browser window can be placed next to the terminal or moved to a second monitor, which makes it detachable for free.

HTML preview:
- A keybind starts the preview: notat runs a small web server on this computer and opens the page in the default browser. The same keybind stops it again.
- The page shows the active note and follows it: switching tab or opening another note shows that note.
- It updates while typing, without reloading the page and without losing the scroll position. Unsaved changes are shown too.
- It scrolls along with the cursor, so the part being edited is visible.
- Everything live preview supports (step 1) is rendered, plus:
	- Tables.
	- Images, both `![alt](image.png)` and `![[image.png]]`, from inside the notes folder.
	- Wikilinks and links to notes are clickable and show the linked note in the preview. Links to missing notes look different, like in the editor.
	- Web links open in the browser.
	- Frontmatter is shown as a small table of properties at the top, or hidden.
- The page has a simple, readable style that follows the system's light or dark mode. Custom CSS is feature 13, not this step.
- If notat closes or the preview is stopped, the page says so instead of showing an error.
- The bottom bar shows that the preview is running, for example `◉ Preview`.

Safety:
- The server only listens on this computer (127.0.0.1), on a free port.
- The page address contains a random key, so other programs and web pages can't read notes through it.
- Only notes and images inside the notes folder can be served.

Live preview on/off:
- A keybind switches the editor between live preview and plain markdown, where every line is shown raw, like the cursor line is now.
- The choice is remembered in config.toml (`live_preview = true`) and works in every tab and in side by side view.

##### Goals for step 11:
1. Start and stop the HTML preview -> Alt+H
	1. The browser opens on the active note
	2. Typing, switching tab and opening notes update the page right away
	3. Clicking a link in the page shows the linked note
2. Switch live preview on and off in the editor -> Alt+L
3. The bottom bar shows when the preview runs.
4. The new keybinds can be changed in config.toml and show up in the F1 help and the config comment.

Not in step 11: custom CSS (feature 13), syntax highlighting in code blocks (feature 15), exporting a note to an HTML or PDF file, editing in the browser, a rendered preview inside the terminal, Obsidian callouts and embeds of other notes (`![[Note]]`).

Note for building: turning markdown into HTML needs a library (for example goldmark). 

##### Step 12: Colour themes for the editor
Choose how notat looks: the colours of the editor, the file tree, the tab bar, the bottom bar and the popups. This is feature 14.

Today notat uses the terminal's own 16 colours, so it already follows the terminal's theme. That stays the default, so nothing changes for someone who never touches themes. Themes are for those who want notat to look different from the rest of the terminal, like picking a theme in Obsidian.

Built-in themes:
- `terminal`: the current look, using the terminal's colours. The default.
- A few well known light and dark themes, for example Catppuccin (Mocha and Latte), Gruvbox (dark and light), Nord, Tokyo Night and Solarized (dark and light).
- Built-in themes use exact colours (hex like `#1e1e2e`), so they look the same in every terminal. The theme also sets the background colour of notat.

Choosing a theme:
- A keybind opens a theme picker: a list of all themes, searchable by typing like the finder.
- Moving up and down in the list shows the theme on the whole app right away, so it can be seen before choosing.
- Enter keeps the theme, Esc goes back to the one that was used before.
- The choice is saved in config.toml (`theme = "gruvbox-dark"`), like the base folder is.

Own themes:
- A theme is a small TOML file in `~/.config/notat/themes/`, for example `mytheme.toml`. Its file name is its name in the picker.
- A theme can start from another theme (`base = "nord"`) and only change some colours.
- Colours can be hex (`#ff8800`) or a terminal colour number (`0`–`15`, `8` for grey and so on).
- Colours are given by what they are used for, not by where, so one setting colours the same kind of thing everywhere:
	- Text and background, faint text (line numbers, hints, markdown markers).
	- Headings, one colour for all or one per level.
	- Bold, italic, highlights (`==text==`), inline code and code blocks, quotes.
	- Links, missing links, tags.
	- Selection, cursor line, search matches.
	- File tree: folders, the open note, the selected row.
	- Tab bar: the active tab, other tabs, the tab beside it in side by side view.
	- Bottom bar: background, saved, unsaved, messages, errors.
	- Popups and dialogs: border, selected item.
- Colours a theme leaves out come from its base, or from `terminal`.
- A theme with a mistake (a wrong colour, an unknown name) still loads: the bad lines are skipped and the bottom bar says what was wrong and in which file, like a broken keybind in config.toml.
- Theme files are read again when the picker opens, so a theme can be edited in one window and tried in notat without restarting.

##### Goals for step 12:
1. notat looks as it does now when no theme is chosen.
2. Open the theme picker -> F3
	1. Moving in the list shows each theme on the whole app
	2. Enter keeps it and saves it in config.toml, Esc goes back
3. The built-in themes cover the editor, file tree, tab bar, bottom bar, finder, F1 help, cheatsheet, prompts and the link popup. No place is left in the old colours.
4. Own themes in `~/.config/notat/themes/` show up in the picker and can build on another theme.
5. A broken theme file gives a clear message instead of a crash or a wrong look.
6. The keybind can be changed in config.toml and shows up in the F1 help and the config comment.

Not in step 12: syntax highlighting in code blocks (feature 15), CSS or themes for the HTML preview (feature 13, waits on step 11), changing fonts or font size (the terminal decides those), a colour editor inside notat, and changing a theme automatically with the system's light or dark mode.

##### Step 13: Add logo to a start up splash screen and new cursor feature
#### Logo:
I want to use assets/notat-logo.png as a splash screen logo. It should open and let the user choose what vault to open from the config, if there's multiple. 
If there's only one option or until a note is opened, display it on the empty editor. 

#### Multiline cursor:
I want to be able to have the cursor be on multiple lines at the same index and edit all lines at once. 
Alt+Up or Down moves it and Esc goes back to the normal mode.

##### Goals for step 13:
- Open notat and see the logo and/or choose a vault.
- Edit multiple lines at once.


##### Step 14: Move line or selection up or down and changes to previous items as well
#### Line movement.
Unbind the Alt+Up and Down from the cursor and use Alt+Shift+Up or Down instead.
Instead use Alt+Up or Down for moving the line the cursor is on up or down. If text is selected, it should instead only move the text. Works with multi line selections as well.

#### Wording change and create new collection of notes from the start screen.
Change the "Vault" to "Collection", vault is to Obsidian. Both code and ui should get this change.
It should also be an option to create new collections directly from the start screen. 

#### Pick up where you left off.
When notat is closed and opened, it should open the same notes and cursor location as when closed.
Im thinking it just gets added to the config.toml and the written at same time the user shuts down the program and then read on start up.

#### Move F1,2 and 3 helper text to live in the bottom of the filetree instead of the bottombar.
When the window is the bottombar fills up quick and i would like those to be visible at all widths.

##### Step 15: Syntax Highlighting for code blocks
I want to introduce syntax highligtning for code blocks. 
Start with c#, rust and typescript

Code inside fenced code blocks is coloured by language, like in Obsidian and code editors. This is feature 15.

How it works:
- Uses Chroma (`github.com/alecthomas/chroma/v2`), the Go library Glamour and Hugo use. It knows about 250 languages, so more can be turned on later without new code.
- The language is the word after the opening fence. These names work:
	- C#: ` ```cs `, ` ```csharp `, ` ```c# `
	- Rust: ` ```rs `, ` ```rust `
	- TypeScript: ` ```ts `, ` ```typescript `, ` ```tsx `
- A block with another language, or no language, looks as it does now.
- The whole block is highlighted at once, so things that span lines are coloured right: block comments, TypeScript template strings, C# verbatim strings.
- The cursor's line inside a code block is highlighted too. Raw and shown text are the same there, so colours don't flicker when the cursor moves.
- The code block keeps its background colour. The fence lines (```` ``` ````) stay faint.

Colours:
- New theme colours for code: `code_keyword`, `code_string`, `code_comment`, `code_number`, `code_type`, `code_function` and `code_operator`.
- Every built-in theme has values for them that fit the theme. `terminal` uses the terminal's own colours.
- Own themes can set them like any other colour, and leave them out to get their base theme's.

##### Goals for step 15:
1. C#, Rust and TypeScript code blocks are coloured by syntax.
2. Other languages and blocks without a language look as before.
3. The colours follow the theme, change with F3, and can be set in own themes.
4. Typing in a long code block doesn't lag.
5. The cheatsheet (F2) shows how to name the language of a code block.

Not in step 15: highlighting inline code, guessing the language of a block without one, more languages than the three above, highlighting in the HTML preview.


##### Step 16: Make coloured sections, like the code block, but with custom colours and a title.
I want the option to create a small section, like code blocks but for normal text,
that is coloured. A few basic ones is fine:
- Black
- Very light grey
- Blue
- Red

The font colour should be a nice contrast to the background. 
The syntax for creating a block should be ```blue```, like the code blocks if thats possible.

How it works:
- A coloured section is written like a code block, with a colour name after the opening fence:
```
	```blue My title
	Some **text** with a [[wikilink]]
	```
```
- The colour names are `black`, `grey` (`gray` works too), `blue` and `red`, in any case. Any other word after the fence is a normal code block, as before.
- The colour names should not be shown when cursor isnt on the line.
- The title is optional. It is the text after the colour name, shown bold on the first line of the section.
- The text inside is Markdown, rendered like the rest of the note (bold, lists, wikilinks and so on). It is not shown as code.
- The fence lines stay faint, like a code block's.
- Code blocks are a separate thing and stay as they are. Only coloured sections get the colours.
- Obsidian's callout syntax (`> [!blue]`) is not used.

Colours:
- Each built-in theme has its own background for each colour, tuned to fit the theme, with a text colour that contrasts with it. In a dark theme, `black` must still stand out from the editor background.
- New theme colours: `section_black`, `section_grey`, `section_blue` and `section_red`, each with a matching text colour.
- Own themes can set them like any other colour, and leave them out to get their base theme's.

##### Goals for step 16:
1. Create a section in each of the four colours, with and without a title.
2. The text is easy to read on every colour in every built-in theme.
3. The colours change with the theme (F3) and can be set in own themes.
4. Code blocks look and work as before, syntax highlighting included.
5. The cheatsheet (F2) shows how to make a coloured section.

Not in step 16: coloured sections in the HTML preview, colours beyond the four, colouring code blocks.
