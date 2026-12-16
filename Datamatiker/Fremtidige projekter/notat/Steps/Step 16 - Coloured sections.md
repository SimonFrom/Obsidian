---
step: 16
status: closed
started: 2026-12-16
closed: 2026-12-16
commit: f879f17
---
# Step 16: Coloured sections

#### Why
To make parts of a note stand out, like a coloured box, without leaving markdown.

#### What I want
I want the option to create a small section, like code blocks but for normal text, that is coloured. A few basic ones is fine: black, very light grey, blue and red.

The font colour should be a nice contrast to the background. The syntax for creating a block should be like the code blocks, if that's possible.

#### Decisions
- **Syntax:** a fence with the colour after it, ```` ```blue ````. Not Obsidian's callouts.
- **Title:** optional, after the colour: ```` ```blue My title ````.
- **Text inside:** Markdown, not raw text.
- **Code blocks:** a separate thing; they stay as they are and can't be coloured.
- **Colours per theme:** each built-in theme gets its own tailored version of each colour.
- **Which colours:** only the four; any other word is a normal code block.
- **Grey's name:** `grey`, and `gray` works too.
- **HTML preview:** not in this step.
- **Extras:** a cheatsheet entry, and own themes can set the colours.

#### How it works
- A section is written like a code block, with a colour name after the opening fence:
```
	```blue My title
	Some **text** with a [[wikilink]]
	```
```
- Colour names: `black`, `grey` (`gray`), `blue`, `red`, in any case.
- The title is shown bold on the first line. The fences and the colour name are hidden, unless the cursor is on the fence; then it shows as typed, faint.
- The text inside is rendered like the rest of the note. Lists continue, wikilinks can be followed.
- Text, links and tags inside take the section's text colour, so they stay readable; wikilinks are underlined. Inline code and highlights keep their own colours.
- Rows are filled with the section colour to the edge of the editor.
- Theme colours: `section_black`, `section_grey`, `section_blue`, `section_red`, each with a `_text` colour. Own themes can set them, or leave them out to get their base's.

#### Goals
1. A section can be made in each of the four colours, with and without a title.
2. The text is easy to read on every colour in every built-in theme.
3. The colours change with the theme (F3) and can be set in own themes.
4. Code blocks look and work as before, syntax highlighting included.
5. The cheatsheet (F2) shows how to make a coloured section.

#### Not in this step
- Coloured sections in the HTML preview.
- Colours beyond the four.
- Colouring code blocks.

#### Plan
- `internal/theme/section.go`: work out each theme's section colours from its palette; pick the text colour by WCAG contrast.
- `internal/editor/section.go`: recognise section fences, show the title, tint the cells.
- `preview.go`, `layout.go`, `view.go`: new line kinds for sections; fill rows with the section colour.
- `links.go`, `lists.go`: treat section lines as normal text.
- `cheatsheet.go`: two entries.

#### Verification
| Goal | Test or check |
|---|---|
| 1 | `TestSectionKinds`, `TestSectionLooks` |
| 2 | `TestSectionsAreReadable`: contrast at least 4.5 in every hex theme. `terminal` is checked by hand. |
| 3 | `TestOwnThemeSections`, `TestBuiltins` |
| 4 | `TestCodeBlocksStayTheSame`, `TestCodeBlocksAreColoured` |
| 5 | `TestCheatsheet`, plus a manual check |
| Lists and links work inside | `TestSectionsActLikeText` |

#### After building
- In dark themes `black` is only a little darker than the background, as the background is already close to black.
- A section ends at the next line starting with ```` ``` ````, so a code block inside a section must use `~~~` fences.
