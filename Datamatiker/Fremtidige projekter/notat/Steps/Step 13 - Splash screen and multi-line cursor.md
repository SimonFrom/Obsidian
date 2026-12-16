---
step: 13
status: closed
started: 2026-12-10
closed: 2026-12-10
commit: 647a86f
---
# Step 13: Splash screen and multi-line cursor

#### Why
A start screen with the logo, and editing several lines at once.

#### What I want
##### Logo
I want to use assets/notat-logo.png as a splash screen logo. It should open and let the user choose what vault to open from the config, if there's multiple. 
If there's only one option or until a note is opened, display it on the empty editor. 

##### Multiline cursor
I want to be able to have the cursor be on multiple lines at the same index and edit all lines at once. 
Alt+Up or Down moves it and Esc goes back to the normal mode.

#### Decisions
- **Logo:** the PNG is ASCII art and Alacritty can't show images, so the logo is drawn as text.
- **Alt+Up/Down:** only add cursors, like VS Code.
- **Short lines:** a cursor beyond the end of a line sits at its end.
- **Keys on every cursor:** typing, paste, Backspace, Delete, Ctrl+Backspace, Left/Right, Home/End and word jumps. Anything else leaves multi-cursor mode first. Undo removes the whole edit in one step.

#### How it works
##### Logo
- The ASCII logo is shown on a start screen when there are several collections, to pick one.
- With one collection, or until a note is opened, it is shown in the empty editor. It hides when the window is too small.

##### Multi-line cursor
- Alt+Up/Down add a cursor on the line above or below, at the same column.
- Esc goes back to one cursor.

#### Goals
- Open notat and see the logo and/or choose a vault.
- Edit multiple lines at once.

#### Not in this step
_None written in v1._

#### Plan
_Not written in v1._

#### Verification
Goal-by-goal mapping wasn't kept in v1. Tests added in this step:
- `TestAddCursors`
- `TestAddCursorAboveOnlyAdds`
- `TestMultiMoveAndWords`
- `TestMultiUndoIsOneStep`
- `TestLeavingMultiCursor`
- `TestExtraCursorsShowRawMarkdownAndAreDrawn`
- `TestLogoOnFirstLaunchAndEmptyEditor`
- `TestLogoHiddenWhenTooSmall`
- `TestSplashChoosesVault`
- `TestOneVaultSkipsSplash`
- `TestSplashQuits`
- `TestMultiCursorKeys`

#### After building
- [[Step 14 - Move lines, collections and sessions|Step 14]] moved adding cursors to Alt+Shift+Up/Down.
- Vault was renamed to collection in step 14.
