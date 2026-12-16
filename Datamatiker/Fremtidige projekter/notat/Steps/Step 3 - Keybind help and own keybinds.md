---
step: 3
status: closed
started: 2026-12-09
closed: 2026-12-09
commit: c25aa98, 94de726
---
# Step 3: Keybind help and own keybinds

#### Why
Nobody should have to remember keybinds or look them up in the spec, and they should be changeable.

#### What I want
_Not kept apart in v1: the spec below was written from it. See [[v1/Build steps]]._

#### Decisions
_None recorded in v1._

#### How it works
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

##### Keybinds to be added
Ctrl + up or down -> Jump 10 lines (Should be configurable later)
Ctrl + left or right -> Jump whole words
Ctrl + Backspace -> Delete whole word

#### Goals
1. In the bottom bar there is a help hint, `? Keybinds`, showing the key that opens the modal.
2. Open the keybind modal -> F1 everywhere.
	1. Type to search, Backspace to clear the search
	2. Up/down arrows and Page Up/Page Down to scroll
	3. Esc or F1 closes it
3. The modal shows the path to config.toml for changing keybinds.
4. Keybinds can be changed in the `[keybinds]` section of config.toml, and the changes are used after restarting notat.
5. config.toml contains a commented-out list of all keybinds with their defaults, a list of the keys that can't be changed, and a short explanation, added automatically if the section is missing.

#### Not in this step
- Changing keybinds from inside notat.
- Vim keybindings (feature 8).

#### Plan
_Not written in v1._

#### Verification
Goal-by-goal mapping wasn't kept in v1. Tests added in this step:
- `TestSaveKeepsUserText`
- `TestSaveDoesNotWriteKeybinds`
- `TestWordMoves`
- `TestDeleteWord`
- `TestJump`
- `TestDefaultsHaveNoClashes`
- `TestMatch`
- `TestChanges`
- `TestSwapKeys`
- `TestBadChangesKeepDefaults`
- `TestNormalize`
- `TestDisplay`
- `TestHelpModal`
- `TestHelpScrolls`
- `TestChangedKeybinds`
- `TestBadKeybindShownAtStartup`
- `TestSwitchingFolderKeepsKeybinds`
- `TestWordAndJumpKeys`
- `TestNewConfigGetsKeybindsHelp`
- `TestAddKeybindsHelp`
- `TestConfigTemplate`

#### After building
- The commented-out keybind list in config.toml came in a follow-up commit, `94de726`.
