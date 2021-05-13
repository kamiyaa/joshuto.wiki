# keymap.toml
This file is for mapping keyboard keys to commands.

```toml
# Put all your mappings under [keymap]
[keymap]

# Example of mapping capital t to new_tab command
[[mapcommand]]
command = "new_tab"
keys = [ "T" ]
```

# Commands available:

- [General]()
- [Navigation]()
- [Tabs]()

## General

### `quit`
Quit joshuto
 - Will not quit if there are pending IO work (paste jobs)

### `force_quit`
Forcefully quits joshuto
 - Will ***NOT*** wait for IO operations to complete

### `:`
Opens the command prompt
 - this does not execute the command, but merely sets the text to it
Example:
 - `:cd /` will open up the command prompt with `cd /` already written

### `shell`
Runs a shell command
Example:
 - `:shell touch file.txt`

### `select`
Select the current file

 - `--toggle=true`: toggle the selected files
 - `--all=true`: selected all files
 - `--deselect=true`: deselect rather than select
 - `glob`: select files based on glob (just like `search_glob`)

### `toggle_hidden`
Toggle hidden files

### `sort`
Change the sort method
 - `sort lexical`: sort lexically (`10.txt` comes before `2.txt`)
 - `sort natural`: sort naturally (`2.txt` comes before `10.txt`)
 - `sort mtime`: sort via last modified time
 - `sort reverse`: reverse the sorting

## Navigation

### `cursor_move_up`
Moves the cursor up by x amount
 - `cursor_move_up`: moves the cursor up by 1
 - `cursor_move_up x`: moves the cursor up by `x` where `x` is a non-negative number

### `cursor_move_down`
Moves the cursor down by x amount
 - `cursor_move_down`: moves the cursor down by 1
 - `cursor_move_down x`: moves the cursor down by `x` where `x` is a non-negative number

### `cursor_move_home`
Moves the cursor to the beginning of the list

### `cursor_move_end`
Moves the cursor to the end of the list

### `cursor_move_page_up`
Moves the cursor up by `x` where `x` is the number of items that can be seen on the screen

### `cursor_move_page_down`
Moves the cursor down by `x` where `x` is the number of items that can be seen on the screen

### `parent_cursor_move_up`
Same as `cursor_move_up` but moves the cursor in the parent list instead of the current list

### `parent_cursor_move_down`
Same as `cursor_move_down` but moves the cursor in the parent list instead of the current list

### `cd`
Changes directories
 - `cd ..` to go to parent directory
 - `cd ~` to go to home directory

### `open`
Open a directory or file
 - If joshuto does not know how to open the file format (via extension currently),
 it will prompt `:open_with ` to open with a specific command
 - If `xdg_open` is `true` in [joshuto.toml](https://github.com/kamiyaa/joshuto), joshuto will try to open it via xdg settings


## Tabs

### `new_tab`
Opens a new tab
 - new tab opens in home directory

### `close_tab`
Close the current tab

### `tab_switch`
Switches to the next/previous tab by x where x is an integer
 - `tab_switch 1`: go to next tab
 - `tab_switch -1`: go to previous tab

## File Operations

### `reload_dirlist`
Reloads the current directory listing

### `mkdir`
Create a new directory (usually used as `:mkdir `)

### `cut_files`
Store the selected files (or current file if none were selected) to be moved later

### `copy_files`
Store the selected files (or current file if none were selected) to be copied later

### `paste_files`
Move/Copy the files stored from a previous `cut_files` or `copy_files` command

### `delete_files`
Deletes the selected files (or current file if none were selected).
 - will ***permanently*** delete files if `use_trash` is `false` in [joshuto.toml](https://github.com/kamiyaa/joshuto)/wiki/Configuration#joshutotoml)
 - if `use_trash` is `true`, this might cause issues with deleting files on mounted filesystems such as on an external hard drive or tmpfs

### `rename`
Renames the current file

### `rename_append`
Opens the command prompt with the rename command and the current file name filled in.
 - Cursor will be set right before the extension of the file (end of file name if no extension)

### `rename_prepend`
Opens the command prompt with the rename command and the current file name filled in.
 - Cursor will be set to the beginning of the file name

### `set_mode`
Sets the read, write, execute permissions of the given file

## Searching

### `search`
Search via string
 - case insensitive

### `search_glob`
Search via shell globbing
Example:
 - `:search_glob *.png`

### `search_next`
Go to the next search result

### `search_prev`
Go to the previous search result

## Misc

### `bulk_rename`
Rename all selected files
 - this will create a file inside `/tmp` and open up your text editor of choice via `$EDITOR` environment variable
 - once you've made your changes to the file, saved and quit, it will use the `mv` command to rename everything

### `show_workers`
Show the pending IO operations and the current progress

