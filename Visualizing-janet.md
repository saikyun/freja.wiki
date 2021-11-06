Sometimes you want to see the data you're interacting with. One way to do this is to use `pp` and `tracev`. These are great when the data is updating slowly. But for real time applications dealing with graphics, it can be a bit too much to get 60+ prints per second.

One alternative to this is to display debugging data inside Freja.

## Basic example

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

## Debugging Freja's textarea

```
(import freja/state)
(import freja/events :as e)
(use freja-jaylib)
(import ./freja/custom :as c)
(import freja/render_new_gap_buffer :as rgb)

(defn safe-slice
  [s start stop]
  (string/slice s start (min (length s) stop)))

(defn debug-string
  [v]
  (-> (string/format "%p" v)
      (safe-slice 0 1000)))

(defn show-keys
  [o ks]
  (string/join
    (seq [k :in ks
          :let [s (string/format "%p %p" k (get o k))]]
      (safe-slice s 0 1000))
    "\n"))

(e/put!
  state/editor-state :right
  (fn [{:left-state rs}]
    (def {:editor editor} rs)
    (def {:gb gb} editor)

    [:background {:color :white}
     [:padding {:all 10}
      [c/custom
       {:render
        (fn [el]
          (c/draw-text
            (string/format
              "%p"
              (rgb/current-line-number gb))
            [0 0])

          (c/draw-text
            (show-keys gb [:caret :lines])
            [0 24]
            :font :monospace
            :size 14))}]]]))
```