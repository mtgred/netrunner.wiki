# Style/Implementation guide

**Table of Contents**
1. [req vs. NCIGS](#req-vs-no-change-in-game-state)
2. [using the changed? macro](#using-the-changed-macro)
3. [first-event in a readable way](#ensuring-first-event-in-a-readable-way)

## req vs no-change-in-game-state

* `:req` should be used for restrictions pertaining to the *use* of an ability (is it legal for me to play this)
* `:no-change-in-game-state` should be used for restrictions pertaining to the *consequences* of an ability (when I use this, does it do anything)?
* when using no-change-in-game-state, subroutines and consequences/second-order abilities should be silent, first-order/direct abilities should be loud

### Examples:
1) Border Control
```Clojure
(defcard "Border Control"
  {:abilities [{:label "End the run"
                :msg "end the run"
                :async true
                :req (req this-server run) ;; cannot play this ability except during a run on this server
		:cost [(->c :trash-can)]
                :effect (effect (end-run eid card))}]})
```
2) Subroutines that trash cards
```Clojure
(def trash-program-sub
  {:prompt "Choose a program to trash"
   :label "Trash a program"
   :msg (msg "trash " (:title target))
   :waiting-prompt true
   ;; this subroutine *does nothing* if there are no programs installed to trash, 
   ;; but the log already says the sub is fired, so we don't need to waste time 
   ;; and log space forcing the players to click through this menu
   :change-in-game-state {:silent true 
                          :req (req (seq (filter program? (all-installed state :runner))))}
   :choices {:card #(and (installed? %)
                         (program? %))}
   :async true
   :effect (effect (trash eid target {:cause :subroutine}))})
```

3. Economic Warfare
> Play only if the Runner made a successful run during their last turn.<br>
> If the Runner has at least 4[credit], they lose 4[credit].

```Clojure
(defcard "Economic Warfare"
  {:on-play
   {:req (req (last-turn? state :runner :successful-run)) ;; the runner must have made a successful run last turn
    :async true
    :change-in-game-state {:req (req (>= (:credit runner) 4))} ;; but if they have 0 credits, we will just print "do nothing" in the log
    :msg "make the runner lose 4 [Credits]"
    :effect (effect (lose-credits :runner eid 4))}})
```
> kelly spends [click] and pays 0 [credits] to play Economic Warfare.<br>
> kelly uses Economic Warfare to do nothing.

## Using the `changed?` macro
In unit tests, you can check if a value changes by doing:
```Clojure
(is (changed? [(:credit (get-corp)) 4
               ...]
  (play-from-hand state :corp "Hedge Fund"))
  "Gained 4 Credits")
```

You can make your text editor indent these nicely as if they were any other macro with:
### Emacs
```Clojure
;; these follow the form (name style) in define-clojure-indent                                        
(add-hook 'clojure-mode-hook
          (lambda ()
            (define-clojure-indent
              (before-each '(1 ((:defn)) nil)))
            (define-clojure-indent
              (changed? '(1 ((:defn)) nil)))))
```
### Everything else
You should be able to find a way to add this pattern to your linter: `{:style/indent [1 [[:defn]] :form]}`


## Ensuring 'first-event' in a readable way
I like this particular pattern because (I think) it's pretty readable, and it doesn't require a lot of code duplication.

```Clojure
(letfn [(valid-ctx? [[ctx]] (whatever-set-of-preds-works ctx))]
  (and (valid-ctx? [context]) 
       (first-event state side :whatever-event valid-ctx?)))
```

If you don't want to box context, you can just pass in `targets` instead (context is the first arg of targets).

Additionally, you can destructure ctx like `(valid-ctx? [[{:keys [relevant-key other-relevant-key]}]]`, to make it even easier to read/write.

Here's Hyoubu right now:

```Clojure
{:event :corp-reveal
 :req (req (letfn [(valid-ctx? [[{:keys [cards] :as ctx}]] (pos? (count cards)))]
             (and (valid-ctx? [context])
```