---
step: 8
status: closed
started: 2026-12-10
closed: 2026-12-10
commit: 9d62528
---
# Step 8: Tabs

#### Why
Have several notes open at once.

#### What I want
It should be posible to have two or more notes open at the same time in tabs. WikiLinks and Backlinks should also open in a new tab.
Keybinds for tabs:
- Alt+1...9 -> Navigate to tabbed note
- Alt+Enter -> Open note on next empty tab
- Alt+Q -> Close tab
- Alt+Left or Right -> Move note in tabs. Remove them from links, the tabs solve this problem.

#### Decisions
_None recorded in v1._

#### How it works
- Notes open in tabs. Following a wikilink or a backlink opens a new tab.
- Alt+1 to Alt+9 go to a tab; Alt+Left/Right go to the tab beside.
- Alt+Enter opens a note in a new tab, from the file tree or Find note.
- Alt+Q closes a tab, asking about unsaved changes first.
- Alt+Shift+Left/Right move a tab.
- Quitting asks about every unsaved tab.

#### Goals
- Notes can be tabbed from the filetree
- Navigation can be done to other tabs
- Tabs can be closed
- Tabs can be moved

#### Not in this step
_None written in v1._

#### Plan
_Not written in v1._

#### Verification
Goal-by-goal mapping wasn't kept in v1. Tests added in this step:
- `TestFollowLinkOpensNewTab`
- `TestTabsFromFileTree`
- `TestSwitchMoveAndCloseTabs`
- `TestQuitAsksAboutEveryUnsavedTab`
- `TestTreeChangesUpdateTabs`
- `TestFinderOpensInNewTab`
- `TestSwitchFolderClosesTabs`

#### After building
- The spec gave Alt+Left/Right to moving tabs. They switch tabs instead, and moving got Alt+Shift+Left/Right.
