---
step: 17
status: closed
started: 2026-12-16
closed: 2026-12-16
commit: 2205a0b
---
# Step 17: Natural sort in the file tree

#### Why
The file tree showed "Step 10" before "Step 2", because names were compared character by character.

#### What I want
Look into why the order is wrong.

#### Decisions
- **Fix:** natural sort in notat, like Obsidian. Notes are not renamed to "Step 00", "Step 01" and so on.

#### How it works
- In the file tree, numbers in names are compared by their value: `Step 2` comes before `Step 10`, and `Week 9` before `Week 10`.
- Everything else is as before: folders first, then notes, not case sensitive.
- Leading zeros don't change the order (`Step 02` sits with `Step 2`). Names that are otherwise equal keep a fixed order.

#### Goals
1. Names with numbers are shown in number order in the file tree.
2. Folders still come first, and case still doesn't matter.

#### Not in this step
- The order of results in Search in notes and Find note.

#### Plan
- `internal/collection/tree.go`: replace the string comparison with a natural compare.
- A test in `internal/collection` for the order.

#### Verification
| Goal | Test or check |
|---|---|
| 1 | `TestNaturalOrder`, `TestTreeIsInNaturalOrder` |
| 2 | `TestNaturalOrder` (case), `TestTreeIsInNaturalOrder` (folders first) |

#### After building
- Built straight after the fix was picked, without a separate go on the plan: picking the fix was the plan.
