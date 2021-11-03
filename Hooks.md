The textareas in Freja has a few hooks:  
* `:hooks/invalidate-cache` -- called whenever any amount of lines has to be recalculated, e.g. because characters were inserted
* `:hooks/new-line` -- called for each line that is word-wrapped a new

# Example usage

## Cache


You can implement a cache per line using hooks.

The purpose of a cache in this context is to only run code whenever a line actually changes. This is to maintain performance on big files. Certain operations are costly, and would slow Freja down if called on the whole buffer each time something changes.

### Example code

Copy-paste into freja, then hit Ctrl+L. After that, you should be able to see some prints whenever the file changes. You can also put the cursor after `cache` and hit Ctrl+Enter, to see the content of the cache. It should contain all lines up until the bottom of the screen.

```
(import freja/new_gap_buffer :as gb)
(import freja/state)

# will contain the text in all lines
(def cache @[])

(def gap-buffer (get-in state/editor-state [:left-state :editor :gb]))

(gb/add-hook
  gap-buffer
  # the hook we want to use
  :hooks/new-line
  # our given name to the hook
  # this is used to update / remove the hook later
  :store-lines
  # k will be equal to :store-lines
  # line-i is the line index that was added
  # current-line is a buffer that is cleared after each call to :hooks/new-line
  (fn [gb k line-i current-line]
    (loop [i :range [(length cache) line-i]]
      (print "pushing nil to i: " i)
      (array/push cache nil))
    # so we copy the buffer
    (print "line added to cache: " current-line)
    (array/insert cache line-i (string current-line))))

# to recalculate all cache, we can clear lines
(array/clear (gap-buffer :lines))
# and say that it was changed
(put gap-buffer :changed true)

(gb/add-hook
  gap-buffer
  :hooks/invalidate-cache
  :store-lines
  # line-i is the line index that is invalidated
  # that means all following lines will be recalculated,
  # so we remove those
  (fn [gb k line-i]
    (print "removing from: " line-i " to " (length cache))
    (when (< line-i (length cache))
      (array/remove cache line-i (length cache)))))
```