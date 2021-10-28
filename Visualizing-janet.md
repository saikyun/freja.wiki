Sometimes you want to see the data you're interacting with. One way to do this is to use `pp` and `tracev`. These are great when the data is updating slowly. But for real time applications dealing with graphics, it can be a bit too much to get 60+ prints per second.

One alternative to this is to display debugging data inside Freja.

## Example

Start Freja, insert the following code, and hit Ctrl+L:

```
(import freja/state)
(import freja/events :as e)
(use freja-jaylib)
(import ./freja/custom :as c)

# data that changes a lot
(def obj-to-inspect @{})

(put obj-to-inspect :dogs 1)

# this will run many times per second
(ev/spawn
  (forever
    (update obj-to-inspect :dogs inc)
    (ev/sleep 0.01)))

# create a custom-component that doesn't cache data
# instead rendering new data each frame
# (normally components cache their props and only re-compile when e/put! is used)
(e/put!
  state/editor-state :right
  (fn [_]
    [:background {:color :white}
     [:padding {:all 10}
      [c/custom {:render
                 (fn [el]
                   (c/draw-text (string/format "%p" obj-to-inspect)
                                [0 0]))}]]]))
```

You should see the number increasing in the right pane.

Now try changing `inc` to `dec`, and hit Ctrl+L again. This way you can quickly get a feeling for how your code changes the data.