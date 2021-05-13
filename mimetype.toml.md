# mimetype.toml
This file tells joshuto what programs to use when opening files.

There are currently 2 ways to configure opening files:
 - via extension
 - via mimetype (***CURRENTLY DOES NOT WORK***)

```toml
[extension]
png = [
	{ command = "qimgv", fork = true, silent = true },
	{ command = "krita", fork = true, silent = true },
	{ command = "mediainfo", confirm_exit = true } ]
mkv = [
	{ command = "mpv", args = [ "--" ] , fork = true, silent = true },
	{ command = "mediainfo", confirm_exit = true },
	{ command = "mpv", args = [ "--mute", "on", "--" ], fork = true, silent = true } ]
rs = [
	{ command = "micro" },
	{ command = "gedit", fork = true, silent = true },
	{ command = "bat", confirm_exit = true } ]
```

each extension is a list of objects that specify how to open the file:
 - `command`: the command to run
 - `args`: (optional) list of arguments for the command
 - `fork`: tells joshuto to run the program in foreground or background
   - foreground will pause joshuto
 - `silent`: tells joshuto to discard all output of the program
   - useful when the program outputs debug messages into the terminal,
   potentially ruining joshuto's UI
 - `confirm_exit`: requires the user's input before going back to joshuto
   - useful when you want to read the output of the command

## Explanation of the configuration above
For files with `.png` extension, joshuto opens them with `qimgv`.
Joshuto suppresses all terminal output from `qimgv` to prevent UI disturbance.
Joshuto forks `qimgv` so we can continue using joshuto will viewing the image.
Alternatively, we can open it with `krita` or `mediainfo`
via `:open_with 1` and `:open_with 2`.
With `mediainfo`, we want to see the output of the command before going back to joshuto,
so we have `confirm_exit = true`

For files with `.rs` extension, joshuto will open it with `micro`, a command line text editor.
In order for joshuto and `micro` to not conflict, joshuto will wait for `micro` to exit, before
redrawing. Joshuto will also not suppress `micro`'s output.
