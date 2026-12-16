# Decisions

Choices that shape more than one step. Decisions that only matter to one step stay in that step's note.

Newest first. Each one: what was decided, why, and what it rules out.

#### 2026-12-16: Section colours are worked out from each theme's palette
- **Why:** a fixed blue looks wrong in some themes, and per-theme hand-picked colours don't scale to new themes.
- **How:** tints of the theme's own colours; the text colour is picked to meet WCAG contrast 4.5, and a test checks every theme.
- **Rules out:** one fixed colour set for all themes. The `terminal` theme is the exception, with hand-picked 256-colour values.
- From [[Step 16 - Coloured sections]].

#### 2026-12-16: Chroma for syntax highlighting
- **Why:** it is what Glamour and Hugo use, and knows about 250 languages, so more can be turned on without new code.
- **Rules out:** writing our own highlighters.
- From [[Step 15 - Syntax highlighting]].

#### 2026-12-11: Remembered state goes in session.toml, not config.toml
- **Why:** config.toml is edited by hand, and notat only rewrites a few lines of it, to keep comments. State that changes on every quit belongs in its own file.
- **Rules out:** writing tabs, cursors and layout into config.toml.
- From [[Step 14 - Move lines, collections and sessions]].

#### 2026-12-11: "Collection", not "vault"
- **Why:** vault is Obsidian's word.
- **Rules out:** "vault" in the UI and the code. Obsidian vaults are still what a collection can open.
- From [[Step 14 - Move lines, collections and sessions]].

#### 2026-12-10: Keys that terminals take are avoided
- **Why:** many terminals use Ctrl+Shift+F for their own search, and send Ctrl+Enter as a plain Enter.
- **So:** Search in notes is Ctrl+F, following a link is Ctrl+G.
- From [[Step 4 - Fuzzy search]] and [[Step 7 - Wikilinks and backlinks]].

#### 2026-12-10: Our own fuzzy matching
- **Why:** not recorded; it was the recommended option when asked.
- **Rules out:** a fuzzy-search library.
- From [[Step 4 - Fuzzy search]].

#### 2026-12-09: Deleting moves to the system trash
- **Why:** a deleted note can be got back.
- From [[Step 0 - Foundation]].

#### 2026-12-09: The file tree shows markdown only
- **Why:** not recorded. Search in notes skips other files too.
- From [[Step 0 - Foundation]].

#### 2026-12-09: BurntSushi/toml for config
- **Why:** config.toml is TOML, and Go needs a library to read and write it.
- From [[Step 0 - Foundation]].

#### 2026-12-09: Go
- **Why:** good terminal UI libraries (Bubble Tea), ships as one binary so casual users need no runtime, and libraries for markdown, git and fuzzy search.
- From [[Step 0 - Foundation]].
