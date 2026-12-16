---
Name: notat
git repo: https://github.com/SimonFrom/notat
local code path: ~/Code/notat/
---
#### Idea:
A dead simple bare bones note taking app that lives in the terminal.
It can be described as a love child between NeoVim and Obsidian, with what I like from both combined.
It should both cater to the casual user(Obsidian crowd) and the adventurous user(Vim/NeoVim user) in setup and use. So styling and keybinds for example, should support customization from the UI and dot files.
In short, it could be described as: 
"The ease of use from Obsidian and the freedom from NeoVim".

#### Main features:
These will be elaborated elsewhere, this is just the overview.
- [x] Editor: Open, edit and save markdown files
- [x] Should work out of the box - Customization is only an option.
- [x] Local storage - Git is an option, not requirement
- [x] Open existing Obsidian Vaults
- [x] Include wikilinks and backlinks between files
- [x] Include fuzzy search for files, folders and words
- [x] Filetree like Obsidian - Collapsible folders with files in them
- [x] Different keybindings - Vim style, normal m&k and custom
- [x] Markdown cheatsheet at the press of a key - Searchable by keywords, actions, characters and so on
- [x] Git built in - Sync, auto pull and push
- [x] Multitab for open notes and side by side editing
- [x] Live preview on/off - With the ability to render to html in a browser or else where
- [x] Support CSS for the preview
- [x] Colour themes for the editor
- [x] Support syntax highlighting for code languages
- [ ] Spell checker for multiple languages
- [ ] Scrolling moves the cursor in the filetree, not normal scrolling
- [ ] Saving needs to able to automatic, different from git push
- [ ] Guards against exiting without saving or pushing
- [ ] Alt should be reserved for pane navigation. So Alt+Left or Right should move focus from editor panes to the next or move to filetree


#### New features:
- [x] Multi line edit like VS Code. Alt+Up or Down places another cursor on the next line at the same index as where started.
- [x] Add CLUADE.md to ignore.
- [x] Remember where you left off when closed
- [ ] Scratchpad for just writing text that will get copied over to another place without saving it as a note.
- [ ] Make readme and skill to create release docs.
- [ ] Check security.
- [ ] Auto update text if added outside the editor, Claude for example.
- [ ] Git push and pull should be reworked to help with the option to keep one collection per project and not having to have multiple repos to pull and push from. 
- [ ] Make coloured sections, like the code block, but with custom colours and a title.
