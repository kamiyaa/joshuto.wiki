
#### Exit to current directory
```sh
function joshuto() {
	TIMESTAMP=$(date '+%Y%m%d-%H%M%S')
	CWD_FILE="/tmp/$USER/joshuto-cwd-$TIMESTAMP"
	env joshuto --last-dir "$CWD_FILE" $@

	if [ -e "$CWD_FILE" ]; then
		JOSHUTO_CWD=$(cat "$CWD_FILE")
		rm "$CWD_FILE" && cd "$JOSHUTO_CWD"
	fi
}
```