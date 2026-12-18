The first release of notat: a note-taking app for the terminal, with the ease of use from Obsidian and the freedom from NeoVim.

notat edits plain markdown files in a folder you choose, and opens existing Obsidian vaults as they are.

## What's in it

- **Live preview** like Obsidian's editing view, with syntax highlighting for C#, Rust and TypeScript code blocks, and coloured sections.
- **Wikilinks and backlinks** in every form Obsidian uses, with suggestions as you type `[[`.
- **Fuzzy search** for notes and folders, and search in the text of every note.
- **Tabs**, two notes side by side, and several collections. notat remembers where you left off.
- **Works with other tools:** notes changed outside notat, for example by another editor or an AI assistant, show up by themselves.
- **Your keys and colours:** every key can be changed, with built-in themes and your own.
- **Git, if you want it:** pull when a collection opens, and stage, commit and push with one key.
- Press **F1** for every key, **F2** for a markdown cheatsheet, **F3** for themes.

## Install

Download the archive for your machine below (`linux_amd64` for most PCs, `linux_arm64` for ARM), then:

```sh
tar -xzf notat_v0.1.0_linux_amd64.tar.gz
mv notat_v0.1.0_linux_amd64/notat ~/.local/bin/
notat --version
```

Or with Go 1.27 or newer: `go install github.com/SimonFrom/notat@v0.1.0`

## Good to know

This is a first release, developed and tested on Linux. It does a few things well rather than everything; the README lists what isn't there yet, such as tables, a spell checker and Vim-style keys.

Feedback and bug reports are welcome in the issues.
