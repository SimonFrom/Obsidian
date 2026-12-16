---
step: 12
status: closed
started: 2026-12-10
closed: 2026-12-10
commit: 0eb5154
---
# Step 12: Colour themes

#### Why
Choose how notat looks, like picking a theme in Obsidian, while the terminal's own colours stay the default.

#### What I want
_Not kept apart in v1: the spec below was written from it. See [[v1/Build steps]]._

#### Decisions
_None recorded in v1._

#### How it works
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

#### Goals
1. notat looks as it does now when no theme is chosen.
2. Open the theme picker -> F3
	1. Moving in the list shows each theme on the whole app
	2. Enter keeps it and saves it in config.toml, Esc goes back
3. The built-in themes cover the editor, file tree, tab bar, bottom bar, finder, F1 help, cheatsheet, prompts and the link popup. No place is left in the old colours.
4. Own themes in `~/.config/notat/themes/` show up in the picker and can build on another theme.
5. A broken theme file gives a clear message instead of a crash or a wrong look.
6. The keybind can be changed in config.toml and shows up in the F1 help and the config comment.

#### Not in this step
- Syntax highlighting in code blocks (feature 15).
- CSS or themes for the HTML preview (feature 13, waits on step 11).
- Changing fonts or font size (the terminal decides those).
- A colour editor inside notat.
- Changing a theme automatically with the system's light or dark mode.

#### Plan
_Not written in v1._

#### Verification
Goal-by-goal mapping wasn't kept in v1. Tests added in this step:
- `TestTags`
- `TestThemedSelection`
- `TestBuiltins`
- `TestOwnTheme`
- `TestTemplateLoads`
- `TestThemePicker`
- `TestOwnThemes`

#### After building
_Nothing recorded._
