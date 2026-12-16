---
step: 6
status: closed
started: 2026-12-10
closed: 2026-12-10
commit: 99118ae
---
# Step 6: Markdown cheatsheet

#### Why
See the markdown notat supports, at the press of a key.

#### What I want
Add a markdown cheatsheet which can be opened with F2 and closed with Esc or F2.

It should display all of the supported item.

#### Decisions
_None recorded in v1._

#### How it works
- F2 opens a cheatsheet of every markdown item live preview supports: the syntax, and how it looks.
- Typing searches it by name, syntax or keywords.
- Esc or F2 closes it.
- Later steps add their own items (wikilinks, code languages, coloured sections).

#### Goals
The sheet can be opened and closed.

#### Not in this step
_None written in v1._

#### Plan
_Not written in v1._

#### Verification
Goal-by-goal mapping wasn't kept in v1. Tests added in this step:
- `TestCheatsheet`
- `TestCheatsheetSearch`

#### After building
_Nothing recorded._
