---
step: 11
status: parked
started: 
closed: 
commit: 
---
# Step 11: HTML preview

#### Why
See the open note rendered as a web page next to notat, updated while typing.

#### What I want
_Not kept apart in v1: the spec below was written from it. See [[v1/Build steps]]._

#### Decisions
_None recorded in v1._

#### How it works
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

Note for building: turning markdown into HTML needs a library (for example goldmark). 

#### Goals
1. Start and stop the HTML preview -> Alt+H
	1. The browser opens on the active note
	2. Typing, switching tab and opening notes update the page right away
	3. Clicking a link in the page shows the linked note
2. Switch live preview on and off in the editor -> Alt+L
3. The bottom bar shows when the preview runs.
4. The new keybinds can be changed in config.toml and show up in the F1 help and the config comment.

#### Not in this step
- Custom CSS (feature 13).
- Syntax highlighting in code blocks (feature 15).
- Exporting a note to an HTML or PDF file.
- Editing in the browser.
- A rendered preview inside the terminal.
- Obsidian callouts and embeds of other notes (`![[Note]]`).

#### Plan
_Not written in v1._

#### Verification
_Not on main, so nothing to verify._

#### After building
- Built on a branch, `step-11-preview`, and not merged. The branch no longer exists locally or on GitHub.
- Main Concept had HTML preview and CSS ticked, but neither is on main.
