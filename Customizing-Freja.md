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

## Brett Victorian slider

Let's create a slider to change code. Currently hard coded on which line the slider will be rendered, so think of it as a proof of concept.
Copy-paste it, scroll to the top (or hit `Ctrl+Home`) and hit Ctrl+L.

```
(import freja/hiccup :as h)
(import freja/events :as e)
(import freja/state)
(import freja-layout/default-tags :as dt)
(import freja/new_gap_buffer :as gb)
(import freja/evaling :as evaling)
(use freja/flow)

(var width nil)

(set width 354)

(defn resizeable-rec
  [_]
  [custom
   {:render
    (fn [_]
      (draw-rectangle
        0
        0
        width
        width
        :red))}])


(def gb (get-in state/editor-state [:left-state :editor :gb]))


(def slider-state @{:top (get-in gb [:y-poses 12] 0)
                    :left width})

(def deffer
  ~{:dkv (* "(" :s* (+ #"def" "var"
                       "set") :s+ :w+ :s+ (* ($) (some (if-not (+ ")" :s+) 1)) ($)) :s* ")")
    :main (some (+ ':dkv
                   1))})


#(gb/content gb)

(e/put! state/editor-state :right
        resizeable-rec)

(defn hiccup
  [props]
  [:padding {:top (props :top)
             :left (props :left)}
   [:background {:color [0.9 0.9 0.8]}
    [:event-handler
     {:on-event
      (fn [self ev]
        (def pos (if (= :scroll (first ev))
                   (ev 2)
                   (ev 1)))

        (def in?
          (dt/in-rec? pos
                      (dyn :offset-x)
                      (dyn :offset-y)
                      (self :width)
                      (self :height)))

        (match ev
          [:press [x y]]
          (when in?
            (def offset (- x (props :left)))
            (print "hit")
            (put slider-state :dragging true)
            (put slider-state :offset offset)
            true)

          [:release _]
          (when (slider-state :dragging)
            (put slider-state :dragging false)
            true)

          [:drag [x y]]
          (when (slider-state :dragging)
            (e/put! slider-state :left (- x (slider-state :offset)))

            (let [[start stop sexp] (take 3 (peg/match deffer (gb/content gb)))]

              (def old-env (curenv))
              (defer (fiber/setenv (fiber/current) old-env)
                (fiber/setenv (fiber/current) state/user-env)
                (def res (eval-string sexp)))
              #(evaling/eval-it state/user-env sexp)

              (gb/delete-region! gb start stop)
              (gb/insert-string-at-pos! gb start (string (slider-state :left)))

              (put gb :caret start))

            true)))}
     [:padding {:all 0}
      [:text {:size (get gb :text/size)
              :text "|"}]]]]])

(var hiccup-layer nil)

(defn init
  []
  (set hiccup-layer (h/new-layer
                      :overlay
                      hiccup
                      slider-state)))

#
# this will only be true when running load-file inside freja
(when ((curenv) :freja/loading-file)
  (print "reiniting :)")
  (init))

(comment
  (prin "res: ")

  (pp
    (peg/match deffer ``


(def value 99)
``))

  (pp
    (peg/match deffer ``
(def slider-state @{:top (get-in gb [:y-poses 11] 0)
                    :left 0})

(def value 123)
``)))
```