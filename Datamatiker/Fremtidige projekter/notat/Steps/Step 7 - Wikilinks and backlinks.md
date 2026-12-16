---
step: 7
status: closed
started: 2026-12-10
closed: 2026-12-10
commit: 087b66a
---
# Step 7: Wikilinks and backlinks

#### Why
Link notes together and move between them, like in Obsidian.

#### What I want
_Not kept apart in v1: the spec below was written from it. See [[v1/Build steps]]._

#### Decisions
_None recorded in v1._

#### How it works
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

#### Goals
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

#### Not in this step
- Updating links when a note is renamed or moved.
- Embeds `![[Note]]`.
- Block links `[[Note#^id]]`.
- Unlinked mentions.
- Opening web links in the browser.
- A graph view.

#### Plan
_Not written in v1._

#### Verification
Goal-by-goal mapping wasn't kept in v1. Tests added in this step:
- `TestFindHeading`
- `TestLinkQueryAndComplete`
- `TestMissingLinksGreyedOut`
- `TestLinkAtCursorSkipsCode`
- `TestParse`
- `TestAt`
- `TestResolve`
- `TestAttachmentsAndNewNames`
- `TestBacklinks`
- `TestFollowLinkAndGoBack`
- `TestFollowLinkAsksAboutUnsavedChanges`
- `TestFollowLinkCreatesMissingNote`
- `TestMarkdownLinkAndWebLink`
- `TestLinkCompletion`
- `TestOpenNoteUnfoldsTree`
- `TestFollowLinkToNoteNamedWithMD`
- `TestCreateNoteAt`

#### After building
- Back and forward (Alt+Left/Right) were removed in [[Step 8 - Tabs|step 8]]: links open in new tabs instead, and Alt+Left/Right switch tabs.
