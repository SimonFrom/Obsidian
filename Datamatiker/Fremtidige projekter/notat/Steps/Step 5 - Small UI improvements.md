---
step: 5
status: closed
started: 2026-12-10
closed: 2026-12-10
commit: 56c543f
---
# Step 5: Small UI improvements

#### Why
A handful of small things that made daily writing nicer.

#### What I want
1. Allow the editor buffer to scroll further down that there are lines written to allow text and cursor to be centered. The amount of empty lines allowed should be adjustable in the config. Start with 25.
2. When doing numbered lists, a new line should continue the list.
3. Remove the ? from the keybinds helper in the bottom bar.
4. Add line numbers. Togglable in the config.

#### Decisions
_None recorded in v1._

#### How it works
- The editor can scroll past the last line, so text and cursor can be centred. How far is `scroll_past_end` in config.toml, 25 lines by default.
- Enter on a list item continues the list: bullets, numbers (counting up), tasks and quotes. Not inside code blocks.
- The keybind hint in the bottom bar has no `?`.
- Line numbers, turned on and off with `line_numbers` in config.toml.

#### Goals
1. All of the above.

#### Not in this step
_None written in v1._

#### Plan
_Not written in v1._

#### Verification
Goal-by-goal mapping wasn't kept in v1. Tests added in this step:
- `TestEditorSettings`
- `TestListContinues`
- `TestListContinuesMidLine`
- `TestListNotContinuedBeforeMarkerOrInCode`
- `TestLineNumbers`
- `TestScrollPastEnd`
- `TestStatusBarKeybindHint`
- `TestEditorSettingsFromConfig`
- `TestEnterContinuesList`

#### After building
_Nothing recorded._
