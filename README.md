# ffff (*Fork Fucking Fast File-manager.*)

<a href="https://asciinema.org/a/qvNlrFrGB3xKZXb6GkremjZNp" target="_blank"><img src="https://asciinema.org/a/qvNlrFrGB3xKZXb6GkremjZNp.svg" alt="img" height="210px" align="right"/></a>

A simple file manager written in `bash`.

- It's Fucking Fast 🚀
- Minimal (*only requires **bash** and coreutils*)
- Smooth Scrolling (*using **vim** keybindings*)
- Built for **Linux** first; also runs on **macOS** and **Windows** (Git Bash / MSYS2). See [platforms](#platform-notes).
- Supports `LS_COLORS`!
- File Operations (*copy, paste, cut, **ranger style bulk rename**, etc*) 
<img src="https://i.imgur.com/tjIWUjf.jpg" alt="img" height="213px" align="right"/>

- Instant as you type search
- Tab completion for all commands!
- Automatic CD on exit (*see [setup](#cd-on-exit)*)
- ✨**Display images with chafa**
- Supports `$CDPATH`.
- ✨**New**: vim-like relative number.
- ✨**New**: history directory browser based on .bash_history.
- ✨**New**: directory jump (kinda like Harpoon (Vim plugin)).
- ✨**New**: extract/archive with 7z (falls back to unzip/tar/zip).
- ✨**New**: visual selection and vim-like counts (`10y`, `25G`).
- ✨**New**: undo for trash, move and rename.
- ✨**New**: paste conflict handling (skip, overwrite, rename).
- ✨**New**: sort by name, size or time.
- ✨**New**: opened programs keep running after `fff` closes.
- ❌**Removed**: favourites/bookmarks.


## Table of Contents

<!-- vim-markdown-toc GFM -->

* [Dependencies](#dependencies)
* [Installation](#installation)
    * [Distros](#distros)
    * [Manual](#manual)
    * [CD on Exit](#cd-on-exit)
        * [Bash and Zsh](#bash-and-zsh)
        * [Fish](#fish)
* [Usage](#usage)
    * [Selecting files](#selecting-files)
    * [Paste conflicts](#paste-conflicts)
    * [Undo and trash](#undo-and-trash)
* [Platform notes](#platform-notes)
* [Customization](#customization)
* [Customizing the keybindings.](#customizing-the-keybindings)
    * [Keybindings](#keybindings)
    * [Disabling keybindings.](#disabling-keybindings)
    * [Dealing with conflicting keybindings.](#dealing-with-conflicting-keybindings)
    * [How to figure out special keys.](#how-to-figure-out-special-keys)
* [Why?](#why)

<!-- vim-markdown-toc -->


## Dependencies

- `bash 4.3+` (macOS ships 3.2: `brew install bash`)
- `coreutils`, `findutils` and `file`
    - File operations and file type detection.
- A `ja_JP.UTF-8` locale
    - Used inside `fff` so Japanese file names render. Programs opened from `fff` keep your own `LANG`.
- `xdg-utils` (*optional*, Linux)
    - Program handling (*non-text*).
    - *Customizable (if not using `xdg-open`): `$FFF_OPENER`.*
- `7z` (*optional*)
    - Without it, `zip`, `unzip` and `tar` cover the common formats.

**Dependencies for image display**

- `chafa`


## Installation

### Manual

1. Download `fff`.
    - Release: https://github.com/dylanaraps/fff/releases/latest
    - Git: `git clone https://github.com/dylanaraps/fff`
2. Change working directory to `fff`.
    - `cd fff`
3. Run `make install` inside the script directory to install the script.
    - **El Capitan**: `make PREFIX=/usr/local install`
    - **Haiku**: `make PREFIX="$(finddir B_USER_NONPACKAGED_DIRECTORY)" MANDIR='$(PREFIX)/documentation/man' DOCDIR='$(PREFIX)/documentation/fff' install`
    - **OpenIndiana**: `gmake install`
    - **MinGW/MSys**: `make -i install`
    - **NOTE**: You may have to run this as root.

or one-liner (only works in bash): ```curl -fsSL https://raw.githubusercontent.com/anbe-on/ffff/master/install.sh | bash```

**NOTE:** `fff` can be uninstalled easily using `make uninstall`. This removes all of files from your system.

### CD on Exit
#### Bash
```sh
# Add this to your .bashrc, .zshrc or equivalent.
# Run 'fff' with 'f' or whatever you decide to name the function.
# added append cd history into bash_history
f() {
    local prev_dir="$PWD"
    local cache_dir="${XDG_CACHE_HOME:-$HOME/.cache}/fff"
    fff "$@"
    local new_dir
    new_dir="$(cat "$cache_dir/.fff_d")"
    if [[ "$new_dir" != "$prev_dir" ]]; then
        cd "$new_dir"
        # Save current history to file
        history -a
        history -s "cd $PWD"
        # Append 'cd <path>' command to history file
        shopt -s histappend
        history -w "$HISTFILE"
    fi
}
```

#### Zsh (macOS default)
```sh
# Add this to your ~/.zshrc
f() {
    local prev_dir="$PWD"
    local cache_dir="${XDG_CACHE_HOME:-$HOME/.cache}/fff"
    fff "$@"
    if [[ -f "$cache_dir/.fff_d" ]]; then
        local new_dir
        new_dir="$(cat "$cache_dir/.fff_d")"
        if [[ -n "$new_dir" && "$new_dir" != "$prev_dir" ]]; then
            cd "$new_dir" || return
            print -s "cd $PWD"
            fc -AI
        fi
    fi
}
```

## Usage

```sh
j: scroll down
k: scroll up
h: go to parent dir
l: go to child dir

enter: go to child dir
backspace: go to parent dir

-: Go to previous dir.

g: go to top
G: go to bottom

:: go to a directory by typing.

.: toggle hidden files
/: search
t: go to trash
~: go to home
e: refresh current dir
!: open shell in current dir

x: view file/dir attributes
✨i: display image with chafa (while viewing you can scroll with j/k)
✨z: extract an archive with 7z
✨Z: archive a folder with 7z
✨H: deduplicated `cd` history from ~/.bash_history, or ~/.zsh_history if that is empty (most recent first)

down:  scroll down
up:    scroll up
left:  go to parent dir
right: go to child dir

f: new file
n: new dir
r: rename
X: toggle executable

y: mark copy
m: mark move
d: mark trash (~/.local/share/fff/trash/); inside the trash, delete permanently
s: mark symbolic link
b: mark bulk rename

Y: mark all for copy
M: mark all for move
D: mark all for trash (~/.local/share/fff/trash/)
S: mark all for symbolic link
B: mark all for bulk rename

p: execute paste/move/delete/bulk_rename
c: clear file selections

✨u: undo the last trash, move or rename
✨o: cycle sorting (name, size, time)

✨V: visual mode, move, then y/m/d/s/b (Esc cancels)
✨10y / 10m / 10d / 10s / 10b: mark 10 files from the cursor
✨25G: go to line 25
✨Ctrl+D / Ctrl+U: half page down / up

q: exit with 'cd' (if enabled).
Ctrl+C: exit without 'cd'.

✨[1-9]: repurposed from bookmarks to relative number navigation vim-like.

✨directory jump
✨'(apostrophe): Save current directory1, directory2, and clear saved directories.
✨;(semicolon):  Jump to saved directory1, directory2.

```
✨Example usecase for directory jump:

    Press ' while in /project/docs → Directory 1 saved
    Navigate to /project/src
    Press ' again → Directory 2 saved
    Press ; to switch between /project/docs and /project/src
    Press ' a third time → Saved directories cleared

### Selecting files

Marks follow the file itself, so searching, sorting or showing hidden files keeps them. Marking in another directory starts a new selection.

### Paste conflicts

If a name already exists, `fff` asks before doing anything.

- **One conflict:** a prompt for `s` (skip), `o` (overwrite) or `r` (rename). Any other key cancels.
- **Several:** the list opens in `$VISUAL` / `$EDITOR`. Every line starts as `s`; change it to `o` or `r`. Empty the file to cancel.

```
# s = skip, o = overwrite, r = rename. Empty the file to cancel.
s  report.txt
o  photo.png
r  notes.md
```

`r` pastes as `name_1.ext`. `o` moves the old item to the trash first; a folder is replaced, not merged.

### Extracting

If the target folder already exists, `z` asks to extract into a new one (`name_1`). Declining cancels, so nothing is overwritten.

### Undo and trash

- `u` reverses the last trash, move or rename. It goes back one step and is forgotten on quit. Copies and links are not undone.
- Trashing with a custom `$FFF_TRASH_CMD` can't be undone.
- Inside the trash directory (`t`), `d` then `p` **deletes permanently** after a confirmation.

## Platform notes

- **Linux:** the main target.
- **macOS:** secondary. Needs a newer bash; `fff` looks for a Homebrew or MacPorts one and restarts with it.
- **Windows:** run it from Git Bash or an MSYS2 MINGW shell (not PowerShell or cmd). Office documents open in Microsoft Office. `s` may create a copy instead of a link unless native symlinks are enabled. The plain MSYS shell is not detected as Windows.

## Customization

```sh
# Show/Hide hidden files on open.
# (Off by default)
export FFF_HIDDEN=1

# Use LS_COLORS to color fff.
# (On by default if available)
# (Ignores FFF_COL1)
export FFF_LS_COLORS=1

# Directory color [0-9]
export FFF_COL1=2

# Status background color [0-9]
export FFF_COL2=7

# Selection color [0-9] (copied/moved files)
export FFF_COL3=6

# Cursor color [0-9]
export FFF_COL4=1

# Status foreground color [0-9]
export FFF_COL5=0

# Text Editor
export EDITOR="vim"

# File Opener
export FFF_OPENER="xdg-open"

# File Attributes Command
export FFF_STAT_CMD="stat"

# Enable or disable CD on exit.
# (On by default)
export FFF_CD_ON_EXIT=0

# CD on exit helper file
# Default: '${XDG_CACHE_HOME}/fff/fff.d'
#          If not using XDG, '${HOME}/.cache/fff/fff.d' is used.
export FFF_CD_FILE=~/.fff_d

# Trash Directory
# Default: '${XDG_DATA_HOME}/fff/trash'
#          If not using XDG, '${HOME}/.local/share/fff/trash' is used.
export FFF_TRASH=~/.local/share/fff/trash

# Trash Command
# Default: unset (fff moves files into $FFF_TRASH itself)
#          Define a custom program to use to trash files.
#          The program will be passed the list of selected files
#          and directories.
export FFF_TRASH_CMD="trash-put"

# File format.
# Customize the item string.
# Format ('%f' is the current file): "str%fstr"
# Example (Add a tab before files): FFF_FILE_FORMAT="\t%f"
export FFF_FILE_FORMAT="%f"

# Mark format.
# Customize the marked item string.
# Format ('%f' is the current file): "str%fstr"
# Example (Add a ' >' before files): FFF_MARK_FORMAT="> %f"
export FFF_MARK_FORMAT=" %f*"
```

## Customizing the keybindings.

### Keybindings

This is the list of full keybindings along with their default values. You only need to modify the keybindings that you'd like to change from the default. `fff` will run perfectly fine without any of these defined.

```sh
### Moving around.

# Go to child directory.
export FFF_KEY_CHILD1="l"
export FFF_KEY_CHILD2=$'\e[C' # Right Arrow
export FFF_KEY_CHILD3=""      # Enter / Return
export FFF_KEY_CHILD4=$'\eOC' # Enter / Return

# Go to parent directory.
export FFF_KEY_PARENT1="h"
export FFF_KEY_PARENT2=$'\e[D' # Left Arrow
export FFF_KEY_PARENT3=$'\177' # Backspace
export FFF_KEY_PARENT4=$'\b'   # Backspace (Older terminals)
export FFF_KEY_PARENT5=$'\eOD' # Backspace

# Go to previous directory.
export FFF_KEY_PREVIOUS="-"

# Search.
export FFF_KEY_SEARCH="/"

# Spawn a shell.
export FFF_KEY_SHELL="!"

# Scroll down.
export FFF_KEY_SCROLL_DOWN1="j"
export FFF_KEY_SCROLL_DOWN2=$'\e[B' # Down Arrow
export FFF_KEY_SCROLL_DOWN3=$'\eOB' # Down Arrow

# Scroll up.
export FFF_KEY_SCROLL_UP1="k"
export FFF_KEY_SCROLL_UP2=$'\e[A'   # Up Arrow
export FFF_KEY_SCROLL_UP3=$'\eOA'   # Up Arrow

# Go to top and bottom.
export FFF_KEY_TO_TOP="g"
export FFF_KEY_TO_BOTTOM="G"

# Go to dirs.
export FFF_KEY_GO_DIR=":"
export FFF_KEY_GO_HOME="~"
export FFF_KEY_GO_TRASH="t"
export FFF_KEY_REFRESH="e"

### File operations.

export FFF_KEY_YANK="y"
export FFF_KEY_MOVE="m"
export FFF_KEY_TRASH="d"
export FFF_KEY_LINK="s"
export FFF_KEY_BULK_RENAME="b"

export FFF_KEY_YANK_ALL="Y"
export FFF_KEY_MOVE_ALL="M"
export FFF_KEY_TRASH_ALL="D"
export FFF_KEY_LINK_ALL="S"
export FFF_KEY_BULK_RENAME_ALL="B"

export FFF_KEY_PASTE="p"
export FFF_KEY_CLEAR="c"
export FFF_KEY_UNDO="u"
export FFF_KEY_SORT="o"

export FFF_KEY_RENAME="r"
export FFF_KEY_MKDIR="n"
export FFF_KEY_MKFILE="f"
export FFF_KEY_IMAGE="i"        # display image with chafa

export FFF_KEY_SAVE_DIR="'"     # save current directory to jump to later
export FFF_KEY_GO_SAVED_DIR=';' # go to saved directory

export FFF_KEY_HISTORY='H'      # view history of cd commands

export FFF_KEY_EXTRACT=z        # extract
export FFF_KEY_ARCHIVE=Z        # archive

### Miscellaneous

# Show file attributes.
export FFF_KEY_ATTRIBUTES="x"

# Toggle executable flag.
export FFF_KEY_EXECUTABLE="X"

# Toggle hidden files.
export FFF_KEY_HIDDEN="."
```

### Disabling keybindings.

You can't unset keybindings by making their value `''`. What you need to do is change their value to `off`.

Example:

```sh
# KEY_GO_TRASH was bound to 't', now its unset.
export FFF_KEY_GO_TRASH="off"

# KEY_MKFILE is now set to 't' and its original
# keybinding is also unset 'f'.
export FFF_KEY_MKFILE="t"
```

### Dealing with conflicting keybindings.

When rebinding a key in `fff` make sure you don't have two bindings with the same value. You can avoid this by setting the other conflicting key-binding to something else or by changing its value to `off`.


### How to figure out special keys.

Below is a tiny script I've written which will tell you the exact value to use. It automates the deciphering of special key escape sequences to the exact value `fff` needs. Save this to a file and run it. Give it a key-press and it'll spit out the exact value needed.

```sh
#!/usr/bin/env bash
# Output the key-binding values for 'fff'.
key() {
    case "$1" in
        # Backspace.
        $'\b'|$'\177')
            printf '%s\n' "key: \$'\\b' or \$'\\177'"
        ;;

        # Escape Sequences.
        $'\e')
            read -rsn 2
            printf '%s %q\n' "key:" "${1}${REPLY}"
        ;;

        # Return / Enter.
        "")
            printf '%s\n' "key: \" \""
        ;;

        # Everything else.
        *)
            printf '%s %q\n' "key:" "$1"
        ;;
    esac
}

read -srn 1 && key "$REPLY"
```

## Why?

¯\\_(ツ)_/¯

<sup><sub>dont touch my shrug</sub></sup>
