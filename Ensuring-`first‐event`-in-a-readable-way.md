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
                  (first-event? state side :corp-reveal valid-ctx?))))
 :msg "gain 1 [Credits]"
 :async true
 :effect (effect (gain-credits eid 1))}
```
