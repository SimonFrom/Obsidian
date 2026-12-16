---
step: 10
status: closed
started: 2026-12-10
closed: 2026-12-10
commit: 2639a04
---
# Step 10: Side by side and mouse

#### Why
Read or write two notes at the same time, and place the cursor with the mouse.

#### What I want
When notat has more than 50% of the screen available it should be an option to have two or more notes open side by side and switch back and forth.
Essentially its two tabs open at the same time, so moving between them should just be done with the tab navigation keys, the same for closing.

Keybinds:
Alt+Shift+Enter -> Open note from filetree next to another open note. If none is open, just open normally.
Alt+Shift+T -> Split or unsplit open tabs into side by side view.

#### Decisions
_None recorded in v1._

#### How it works
- Two tabs can be shown side by side. Moving between them and closing them uses the tab keys.
- Alt+Shift+Enter opens a note next to the open one; with none open, it opens normally.
- Alt+Shift+T splits or unsplits the open tabs.
- Side by side needs room: each pane at least `min_pane_width` columns (config.toml). When the window gets too small, it falls back to one pane.
- Clicking in the editor places the cursor; the wheel scrolls.

#### Goals
- Notes can be opened and closed in tabs.
- Notes can be moved in order.
- Tabbed notes can be tabbed and untabbed.
- Available screen should be enforced when resizing window.

#### Not in this step
_None written in v1._

#### Plan
_Not written in v1._

#### Verification
Goal-by-goal mapping wasn't kept in v1. Tests added in this step:
- `TestPaneWidth`
- `TestPosAt`
- `TestScrollBy`
- `TestSideBySide`
- `TestMouse`
- `TestTabNamesOverTheirPanes`
- `TestFocusNeighbourTab`

#### After building
_Nothing recorded._
