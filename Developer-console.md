## About
The developer console is a place where debug information in the game is sent. It can be accessed with the 'tilde' key, also known as 'backquote', '`', '¬', '¦', 'the source engine developer console key', or simply 'the key to the left of the 1 key'.
In addition to displaying debug info, you can also type commands into the input field beneath.

## Console commands
### `switchjournal`
Usage: `switchjournal "journal_name"`

Switches the current journal to the given one. Must be enclosed in quotation marks.

### `loadlevel`
Usage: `loadlevel level_name ["journal_name"]`

Loads the given level and optionally switches to the given journal name. Journal name must be enclosed in quotation marks. If you are not in a dream this command will begin a dream.

### `textureset`
Usage: `textureset 1|2|3|4`

Switches the current texture set to 1, 2, 3, or 4.

### `enddream`
Usage: `enddream`

Ends the current dream. Saves progress. It's the same as when the dream timer runs down.

### `greyman`
Usage: `greyman`

Spawns the grey man in front of the player.