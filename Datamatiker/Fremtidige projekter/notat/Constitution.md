# Constitution

The rules every step follows. A step can't break one of these; changing one is a [[Decisions|decision]] of its own.

#### Product principles
1. **Works out of the box.** Sensible defaults; customization is an option, never a requirement.
2. **Two kinds of users.** It caters to the casual user (the Obsidian crowd) and the adventurous one (Vim/NeoVim). Keys and styling can be changed both from the UI and from dot files.
3. **Local storage first.** Notes are plain markdown files in a folder. Git is optional.
4. **Obsidian-compatible.** An existing vault opens as it is. notat never writes its own files into the notes folder; settings live in `~/.config/notat/`.
5. **Readable on every theme.** Anything coloured must be easy to read in every built-in theme.
6. **Keys depend on focus.** The same key may do different things in the file tree and the editor.
7. **Fast to type in.** Nothing may make typing lag, even in long notes.

#### Technical rules
- Go, Bubble Tea, Lip Gloss; config in TOML.
- New dependencies are asked for, with a reason.
- Logic is kept apart from the UI, so it can be tested without a terminal.
- Every step's goals are covered by tests where they can be; the rest get a manual check in the step note.

#### Spec rules
- The specs decide what gets built. If code and spec disagree, the spec wins, or the spec is updated on purpose.
- Only the current step is built.
- Unclear specs are asked about, never guessed.
