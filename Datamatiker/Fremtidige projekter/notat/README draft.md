```
 __   __     ______     ______   ______     ______
/\ "-.\ \   /\  __ \   /\__  _\ /\  __ \   /\__  _\
\ \ \-.  \  \ \ \/\ \  \/_/\ \/ \ \  __ \  \/_/\ \/
 \ \_\\"\_\  \ \_____\    \ \_\  \ \_\ \_\    \ \_\
  \/_/ \/_/   \/_____/     \/_/   \/_/\/_/     \/_/
```

A note-taking app for the terminal.
The ease of use from Obsidian, the freedom from NeoVim.

notat edits plain markdown files in a folder you choose. It opens existing Obsidian vaults as they are, works out of the box, and lets you change keys, colours and settings in one text file when you want to.

<!-- TODO: screenshot or short GIF of notat with a few tabs open -->

---

## Install

notat is a single binary. You need [Go](https://go.dev/dl/) 1.27 or newer to build it.

```sh
go install github.com/SimonFrom/notat@latest
```

This puts `notat` in `~/go/bin`. If your shell can't find it, add that folder to your `PATH`:

```sh
# bash / zsh
export PATH="$HOME/go/bin:$PATH"

# fish
fish_add_path ~/go/bin
```

From source:

```sh
git clone https://github.com/SimonFrom/notat.git
cd notat
go install .
```

## Getting started

```sh
notat
```

On the first start, notat asks where your notes should live. Type a new folder, or an existing one such as an Obsidian vault. notat remembers it.

A folder of notes is called a **collection**. You can have as many as you like. With more than one, notat starts on a screen where you pick one, or make a new one.

Press **F1** at any time to see every key. **F2** shows a markdown cheatsheet, and **F3** changes the colours.

## Features

**Writing**
- Live preview like Obsidian's editing view: markdown is styled as you type, and the line with the cursor shows the raw text.
- Headings, bold, italic, strikethrough, `==highlights==`, code, quotes, lists, tasks, links and rules.
- Numbered lists continue on Enter. Tabs stay tabs.
- Undo and redo, word jumps, line numbers.
- Move lines up and down. Edit several lines at once with extra cursors.
- Select with Shift or the mouse, copy to the system clipboard.

**Finding things**
- File tree with folders that fold, like Obsidian's.
- Find a note or folder by name with fuzzy search.
- Search the text of every note. Results open with the cursor on the match.

**Linking**
- `[[wikilinks]]` in every form Obsidian uses: `[[Note]]`, `[[Folder/Note]]`, `[[Note|text]]` and `[[Note#Heading]]`.
- Typing `[[` suggests notes. Links to notes that don't exist yet are greyed out, and following one creates the note.
- Backlinks: see which notes link to the one you're in.

**Working with many notes**
- Tabs, and two notes side by side.
- notat remembers your open notes, cursors and file tree for each collection, and opens them again next time.
- Several collections, with a switcher to jump between them.

**Making it yours**
- Every key can be changed.
- Built-in colour themes, and your own themes in small TOML files.

**Git, if you want it**
- A collection that is a git repository is pulled when it opens.
- One key stages, commits and pushes everything.

## Keys

The most used keys. F1 in notat lists all of them and can be searched.

| Key | |
|---|---|
| `Ctrl+S` | Save |
| `Ctrl+Q` | Quit |
| `Ctrl+P` | Find note or folder |
| `Ctrl+F` | Search in all notes |
| `Ctrl+O` | Open another collection |
| `Ctrl+B` | Show or hide the file tree |
| `Ctrl+E` | Move between file tree and editor |
| `Ctrl+G` | Follow the link under the cursor |
| `Ctrl+L` | Show backlinks |
| `Alt+1` … `Alt+9` | Go to a tab |
| `Alt+Q` | Close tab |
| `Alt+Shift+T` | Two notes side by side |
| `Alt+Up` / `Alt+Down` | Move line up or down |
| `Alt+Shift+Up` / `Alt+Shift+Down` | Add a cursor above or below |
| `Alt+P` | Git pull |
| `Alt+Shift+P` | Git stage, commit and push |
| `F1` `F2` `F3` | Keys, markdown cheatsheet, themes |

In the file tree: `f` new note, `F` new folder, `r` rename, `d` move to the trash.

## Configuration

Settings live in `~/.config/notat/config.toml`. You never have to touch it, but everything is explained inside. Remove the `#` in front of a line to change it, then restart notat.

```toml
theme = "nord"

# line_numbers = true
# scroll_past_end = 25
# min_pane_width = 40

[keybinds]
save = "ctrl+w"
redo = ["ctrl+y", "ctrl+shift+z"]
```

Only the keys you change need to be there. If a key can't be used, for example because two actions share it, notat says so at startup and keeps the default.

## Themes

notat uses your terminal's colours by default, so it already matches your setup. Press **F3** to try another theme: moving through the list shows it right away, Enter keeps it, Esc goes back.

Built in: `catppuccin-mocha`, `catppuccin-latte`, `gruvbox-dark`, `gruvbox-light`, `nord`, `tokyo-night`, `solarized-dark` and `solarized-light`.

To make your own, press **Ctrl+N** in the theme list. notat writes a copy of the selected theme to `~/.config/notat/themes/`, with every colour listed. A theme can also start from another one and change only a few colours:

```toml
base = "nord"
heading = "#ebcb8b"
link = "12"
```

Colours are hex values or terminal colour numbers (`0` to `15`).

## Where things are kept

| | |
|---|---|
| Your notes | Plain `.md` files in your collection. Nothing else is written there. |
| Settings | `~/.config/notat/config.toml` |
| Your themes | `~/.config/notat/themes/` |
| Open notes and cursors | `~/.config/notat/session.toml`. Delete it to start fresh. |
| Deleted notes | Your desktop trash, so they can be restored. |

Hidden folders such as `.obsidian` and `.git` are left alone, and so are files that aren't markdown.

## Good to know

- Developed and tested on Linux. Other systems are untested for now.
- Some terminals keep certain keys for themselves. Alacritty, GNOME Terminal and Konsole use `Ctrl+Shift+F` for their own search, which is why notat searches with `Ctrl+F`.
- Copying uses `wl-copy`, `xclip` or `xsel` when one is installed, and asks the terminal to copy otherwise.
- Git is optional. notat calls the `git` you already have, and leaves merge conflicts for you to solve outside notat.

## Not yet

Syntax highlighting in code blocks, a spell checker, and Vim-style keys are planned.

<!-- TODO: License. Pick one (MIT is common for small tools) and add a LICENSE file. -->
