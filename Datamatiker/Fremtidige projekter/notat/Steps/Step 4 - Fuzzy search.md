---
step: 4
status: closed
started: 2026-12-10
closed: 2026-12-10
commit: e3408ac
---
# Step 4: Fuzzy search

#### Why
Find notes, folders and words without clicking through the file tree.

#### What I want
_Not kept apart in v1: the spec below was written from it. See [[v1/Build steps]]._

#### Decisions
- **Fuzzy matching:** written in notat, no library.
- **Recent notes in Find note:** remembered for this session only.

#### How it works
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

#### Goals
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

#### Not in this step
- Find and replace inside the open note.
- Searching with regex or exact phrases in quotes.
- Searching tags or frontmatter properties.

#### Plan
_Not written in v1._

#### Verification
Goal-by-goal mapping wasn't kept in v1. Tests added in this step:
- `TestSelectRange`
- `TestFuzzyMatches`
- `TestFuzzyPositions`
- `TestRankOrder`
- `TestRankPrefersWordStartsAndRuns`
- `TestNotes`
- `TestNotesLimitAndCancel`
- `TestMatchLineUnicode`
- `TestFindNote`
- `TestFindFolder`
- `TestSearchInNotes`
- `TestSearchShortcutAndStaleResults`
- `TestFinderAsksAboutUnsavedChanges`
- `TestFinderViewFits`

#### After building
_Nothing recorded._
