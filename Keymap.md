# Keymap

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

## Commands available:

### `bulk_rename`: rename all selected files
  - This will create a file inside `/tmp` and open up your text editor of choice via `$EDITOR` environment variable
  - Once you've made your changes to the file, saved and quit, it will use the `mv` command to rename everything
- `cd`: changes directories
  - `cd ..` to go to parent directory
-

            Self::ChangeDirectory(_) => "cd",
            Self::NewTab => "new_tab",
            Self::CloseTab => "close_tab",
            Self::CommandLine(_, _) => "console",

            Self::CutFiles => "cut_files",
            Self::CopyFiles => "copy_files",
            Self::PasteFiles(_) => "paste_files",
            Self::CopyFileName => "copy_filename",

            Self::CursorMoveUp(_) => "cursor_move_up",
            Self::CursorMoveDown(_) => "cursor_move_down",
            Self::CursorMoveHome => "cursor_move_home",
            Self::CursorMoveEnd => "cursor_move_end",
            Self::CursorMovePageUp => "cursor_move_page_up",
            Self::CursorMovePageDown => "cursor_move_page_down",

            Self::ParentCursorMoveUp(_) => "parent_cursor_move_up",
            Self::ParentCursorMoveDown(_) => "parent_cursor_move_down",

            Self::DeleteFiles => "delete_files",
            Self::NewDirectory(_) => "new_directory",
            Self::OpenFile => "open",
            Self::OpenFileWith => "open_with",
            Self::ParentDirectory => "cd ..",

            Self::Quit => "quit",
            Self::ForceQuit => "force_quit",
            Self::ReloadDirList => "reload_dirlist",
            Self::RenameFile(_) => "rename_file",
            Self::RenameFileAppend => "rename_append",
            Self::RenameFilePrepend => "rename_prepend",

            Self::SearchString(_) => "search",
            Self::SearchGlob(_) => "search_glob",
            Self::SearchNext => "search_next",
            Self::SearchPrev => "search_prev",

            Self::SelectFiles(_, _) => "select",
            Self::SetMode => "set_mode",
            Self::ShellCommand(_) => "shell",
            Self::ShowWorkers => "show_workers",

            Self::ToggleHiddenFiles => "toggle_hidden",

            Self::Sort(_) => "sort",
            Self::SortReverse => "sort reverse",

            Self::TabSwitch(_) => "tab_switch",

