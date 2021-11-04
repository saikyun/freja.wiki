# Start customizing

Run `freja --open-init`

This opens your `init.janet`-file, in which you can put customizations.

To see where this file resides (it differs based on OS), run `freja --paths`

## Changing hotkeys

The default hotkeys are in [`freja/default-hotkeys.janet`](https://github.com/saikyun/freja/blob/main/freja/default-hotkeys.janet).

There are different tables which contain context-specific hotkeys.

* `global-keys` -- used by all text areas, this is set as a prototype to the following hotkey tables
* `gb-binds` -- used by main text area, i.e. where you generally edit your code
* `file-open-binds` -- used in the file open area, that opens when you press `File > Open`
* `search-binds` -- used in the search area, opened by `Edit > Search`

To set global hotkeys, use `default-hotkeys/global-set-key`. To set context-specific hotkeys, use `input/set-key`.

The `def`s at the beginning of `default-hotkeys.janet` (e.g. `(def undo!2 (comp reset-blink gb/undo!))`) are recommended to use, since using these means the menu items will show the correct hotkey as well.

## Example custom bindings

Put this in your `init.janet`:

```
(import freja/default-hotkeys :as dh)
(import freja/input)

# Bindings inspired by: https://readline.kablamo.org/emacs.html

(input/set-key dh/gb-binds [:control :f] nil) # Remove default search binding
(input/set-key dh/gb-binds [:control :alt :f] dh/search-dialogue) # Add alternative search binding

(dh/global-set-key [:control :a] dh/move-to-start-of-line) # Move to the start of the current line.
(dh/global-set-key [:control :e] dh/move-to-end-of-line) # Move to the end of the line.
(dh/global-set-key [:control :f] dh/forward-char) # Move forward a character.
(dh/global-set-key [:control :b] dh/backward-char) # Move back a character.
(dh/global-set-key [:alt :f] dh/forward-word) # Move forward to the end of the next word.
(dh/global-set-key [:alt :b] dh/backward-word) # Move back to the start of the current or previous word.
```