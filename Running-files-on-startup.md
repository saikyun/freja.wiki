## Warning

The following can run arbitrary code, so don't use this on files you don't trust.

## --dofile

By running `freja --dofile path/to/file.janet`, Freja will run `main/run-file` (which in turn calls `file-handling/freja-dofile`) on the path provided.

Example:
```
$ cat test-dofile.janet
(import freja/state)
(print "hello")
(set state/quit true)

$ freja --dofile test-dofile.janet
# ... a lot of text
=> (freja-dofile "./test-dofile.janet")
hello
# ... more text
```

This can be useful for automatic testing.

## Automatic testing

Put the following code in `example-automatic-test.janet`, then run `freja --dofile example-automatic-test.janet`.
You should see the caret being moved, then some text being entered in the editor window.

```
(import freja/frp)
(import freja/events :as e)
(import freja/default-hotkeys :as dh)
(import freja/state)

(var commands
  @[@[:key-down :down]
    @[:key-down :down]
    @[:key-down :down]
    @[:key-down :down]
    @[:char :h]
    @[:char :e]
    @[:char :l]
    @[:char :l]
    @[:char :o]])

(defn run-commands
  [& _]
  (do
    (print "running commands")
    (ev/spawn
      (ev/sleep 0.2)
      (loop [c :in commands]
        (ev/sleep 0.000001) # this means we will get ~1 input per frame
        (print "pushing c: ")
        (pp c)
        (if (= :char (first c))
          (e/push! frp/chars @[;c])
          (e/push! frp/keyboard @[;c]))))))

(dh/global-set-key [:control :r] run-commands)

(run-commands)
```