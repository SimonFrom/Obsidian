---
step: 15
status: closed
started: 2026-12-16
closed: 2026-12-16
commit: b788920
---
# Step 15: Syntax highlighting

#### Why
Code in notes should be coloured by language, like in Obsidian and code editors.

#### What I want
_Not kept apart in v1: the spec below was written from it. See [[v1/Build steps]]._

#### Decisions
- **Library:** Chroma, after asking; see [[Decisions]].
- **Languages to start with:** C#, Rust and TypeScript.

#### How it works
I want to introduce syntax highligtning for code blocks. 
Start with c#, rust and typescript

Code inside fenced code blocks is coloured by language, like in Obsidian and code editors. This is feature 15.

How it works:
- Uses Chroma (`github.com/alecthomas/chroma/v2`), the Go library Glamour and Hugo use. It knows about 250 languages, so more can be turned on later without new code.
- The language is the word after the opening fence. These names work:
	- C#: ` ```cs `, ` ```csharp `, ` ```c# `
	- Rust: ` ```rs `, ` ```rust `
	- TypeScript: ` ```ts `, ` ```typescript `, ` ```tsx `
- A block with another language, or no language, looks as it does now.
- The whole block is highlighted at once, so things that span lines are coloured right: block comments, TypeScript template strings, C# verbatim strings.
- The cursor's line inside a code block is highlighted too. Raw and shown text are the same there, so colours don't flicker when the cursor moves.
- The code block keeps its background colour. The fence lines (```` ``` ````) stay faint.

Colours:
- New theme colours for code: `code_keyword`, `code_string`, `code_comment`, `code_number`, `code_type`, `code_function` and `code_operator`.
- Every built-in theme has values for them that fit the theme. `terminal` uses the terminal's own colours.
- Own themes can set them like any other colour, and leave them out to get their base theme's.

#### Goals
1. C#, Rust and TypeScript code blocks are coloured by syntax.
2. Other languages and blocks without a language look as before.
3. The colours follow the theme, change with F3, and can be set in own themes.
4. Typing in a long code block doesn't lag.
5. The cheatsheet (F2) shows how to name the language of a code block.

#### Not in this step
- Highlighting inline code.
- Guessing the language of a block without one.
- More languages than the three above.
- Highlighting in the HTML preview.

#### Plan
_Not written in v1._

#### Verification
Goal-by-goal mapping wasn't kept in v1. Tests added in this step:
- `TestCodeBlocksAreColoured`
- `TestCodeColoursFollowEdits`
- `TestLongBlockColoursAWindow`
- `TestLanguages`
- `TestCSharp`
- `TestRust`
- `TestTypeScript`
- `TestUnicodeAndUnfinished`

#### After building
_Nothing recorded._
