---
name: notat
repo: https://github.com/SimonFrom/notat
code: ~/Code/notat/
---
# notat

A dead simple, bare bones note-taking app that lives in the terminal: a love child between NeoVim and Obsidian, with what I like from both combined.

It should cater both to the casual user (the Obsidian crowd) and the adventurous user (Vim/NeoVim users) in setup and use. Styling and keybinds, for example, can be changed from the UI and from dot files.

> "The ease of use from Obsidian and the freedom from NeoVim."

The rules it is built by are in [[Constitution]]. Ideas not yet planned are in [[Backlog]].

#### Layout
- On the left, a foldable file tree.
- The rest of the screen is the editor, with a tab bar on top.
- At the bottom, a bar with word count, character count, the note's name, whether it is saved, and messages.

#### Features
A feature is ticked when the step that built it is closed.

- [x] Open, edit and save markdown files: [[Step 0 - Foundation|step 0]]
- [x] Works out of the box; customization is only an option: [[Step 0 - Foundation|step 0]]
- [x] Local storage; git is an option: [[Step 0 - Foundation|step 0]]
- [x] Live preview: [[Step 1 - Live preview editor|step 1]]
- [x] Undo and redo: [[Step 2 - Undo, redo and folder switcher|step 2]]
- [x] Open existing Obsidian vaults: [[Step 2 - Undo, redo and folder switcher|step 2]]
- [x] Keybinds shown with F1, and changeable: [[Step 3 - Keybind help and own keybinds|step 3]]
- [x] Fuzzy search for notes, folders and words: [[Step 4 - Fuzzy search|step 4]]
- [x] Line numbers, list continuation, scrolling past the end: [[Step 5 - Small UI improvements|step 5]]
- [x] Markdown cheatsheet (F2): [[Step 6 - Markdown cheatsheet|step 6]]
- [x] Wikilinks and backlinks: [[Step 7 - Wikilinks and backlinks|step 7]]
- [x] Tabs: [[Step 8 - Tabs|step 8]]
- [x] Git pull and push: [[Step 9 - Git and jump to start or end|step 9]]
- [x] Side by side view and mouse: [[Step 10 - Side by side and mouse|step 10]]
- [ ] HTML preview, with CSS: [[Step 11 - HTML preview|step 11]], parked
- [ ] Live preview on and off: part of [[Step 11 - HTML preview|step 11]], parked
- [x] Colour themes (F3): [[Step 12 - Colour themes|step 12]]
- [x] Start screen with logo, multi-line cursor: [[Step 13 - Splash screen and multi-line cursor|step 13]]
- [x] Move lines, collections, pick up where you left off: [[Step 14 - Move lines, collections and sessions|step 14]]
- [x] Syntax highlighting in code blocks: [[Step 15 - Syntax highlighting|step 15]]
- [x] Coloured sections: [[Step 16 - Coloured sections|step 16]]
- [x] File tree in natural order (Step 2 before Step 10): [[Step 17 - Natural sort in the file tree|step 17]]
- [x] Notes changed outside notat show up by themselves: [[Step 18 - Update files and editor without reloading|step 18]]
- [x] MIT license, `--version`, release script: [[Step 19 - First release|step 19]]
- [ ] Different keybindings: Vim style, normal mouse and keyboard, and own. Own keybinds are done ([[Step 3 - Keybind help and own keybinds|step 3]]); Vim style is in [[Backlog]].
