
# Workflow

How one step goes from idea to closed. The `status` property of the step note says where it is.

| Status | Who | What happens | Done when |
|---|---|---|---|
| `idea` | Simon | Pick an item from [[Backlog]] and make a step note from [[Templates/Step]]. Fill in **Why** and **What I want**, in your own words. | The note exists |
| `clarifying` | Claude asks, Simon answers | Claude reads the step, [[Constitution]] and the code, and asks about anything unclear with the picker. The answers go under **Decisions**, and Claude writes **How it works** and **Goals** from them. | Simon has read **How it works** and agrees |
| `planned` | Claude | Claude fills in **Plan**: the approach and the files touched. Simon reads it; this is the cheap moment to change course. | Simon says go |
| `building` | Claude | Code and tests. Each goal gets at least one test, or a manual check. | `go vet` and `go test` pass, and it's installed |
| `closed` | Claude, Simon checks | Fill in **Verification** and **After building** in the step note, record cross-step choices in [[Decisions]], tick the feature in [[Product]], add the step to [[Start here]], commit with the step's number. | The note matches what was built |

#### Rules of thumb
- If the spec changes during building, change the note first, then the code.
- If a goal turns out wrong, change it in the note and say why under **After building**. Don't quietly build something else.
- Small fixes to a closed step don't need a new step; add a line under **After building**.

#### CLAUDE.md
The code repo's `CLAUDE.md` points here and follows this workflow. Change both together.
