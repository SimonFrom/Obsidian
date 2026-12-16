---
step: 9
status: closed
started: 2026-12-10
closed: 2026-12-10
commit: d483205
---
# Step 9: Git and jump to start or end

#### Why
Sync notes with git without leaving notat, and get to the top or bottom of a note quickly.

#### What I want
##### Git
From inside notat it should be possible to push and pull to repos. Creating repos and showing git ignore files and other git functions are not important now. 
On openening a folder that is a repo, it should be pulled on every open and display a small notification. On merge conflicts, show a notification that says "There is conflicts in the git repo. Resolve them outside of notat."
There is no ambition to include a full git suite of tools. A simple call through a hidden terminal is fine for right now.

Keybinds:
Ctrl+Shift+P -> Stage, commit and push
Ctrl+P -> Pull

##### Navigation
Ctrl+Alt+Up or down should scroll to the beginning or end of the document.

#### Decisions
_None recorded in v1._

#### How it works
- Git runs through the `git` command, hidden; there is no git UI.
- Opening a folder that is a git repo pulls it, with a small message.
- Alt+P pulls. Alt+Shift+P stages everything, commits and pushes.
- Merge conflicts show "There is conflicts in the git repo. Resolve them outside of notat."
- Ctrl+Alt+Up/Down go to the start or end of the note.

#### Goals
- Pull and stage, commit and push from notat.
- Notify on errors.
- Move with Ctrl+Alt+Up and down

#### Not in this step
_None written in v1._

#### Plan
_Not written in v1._

#### Verification
Goal-by-goal mapping wasn't kept in v1. Tests added in this step:
- `TestDocStartAndEnd`
- `TestPushAndPull`
- `TestPushRejectedAndConflict`
- `TestNotRepo`
- `TestPullOnOpenAndPush`
- `TestPullRefreshesTabsAndReportsConflicts`
- `TestNotARepo`
- `TestDocStartEndKeys`
- `TestNameList`

#### After building
- The spec gave Ctrl+P and Ctrl+Shift+P to git, but Ctrl+P is Find note. Git got Alt+P and Alt+Shift+P.
