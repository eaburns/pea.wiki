merge types/vars with union-find
error if multiple types in one set
error if no types in one set
otherwise, good!

```
type bindSet struct {
    rank int
    parent *bindSet
}

type bindSets map[Type]*bindSet

func findBindSet(sets bindSets, t Type) *bindSet {
    root := sets[t]
    if root == nil {
        root = &bindSet{rank: 0},
        root.parent = root
        sets[t] = root
    }
    for root.parent != root {
        root = root.parent
    }
    for x.parent != root {
        p := x.parent
        x.parent = root
        x = parent
    }
    return root
}

func mergeBindSet(sets bindSets, a, b Type) {
    x := findBindSet(sets, a)
    y := findBindSet(sets, b)
    if x == y {
        return
    }
    if x.rank < y.rank {
        x, y := y, x
    }
    y.parent = x
    if x.rank != y.rank {
        x.rank++
    }
}

func bindings(parms map[*TypeVar]bool, sets bindSets) (map[*TypeVar]Type, []error) {
    var errs []error
    setType := make(map[*bindSet]Type)
    for _, t := range sets {
        if tv, ok := t.(*TypeVar); ok && parms[tv] {
            continue
        }
        root := findBindSet(sets, t)
        if prev := setType[root]; prev != nil {
            // multiple binding
            errs = append(errs, ...)
            continue
        }
        setType[root] = t
    }
    bind := make(map[*TypeVar]Type)
    for _, t := range sets {
        tv, ok := t.(*TypeVar)
        if !ok || !parms[tv] {
            continue
        }
        root := findBindSet(sets, t)
        typ := setType[root]
        if typ == nil {
            // no ground binding
            errs = append(errs, ...)
            continue
        }
        bind[tv] = t
    }
    if len(errs) > 0 {
        return nil, errs
    }
    return bind, nil
}
```


now, unifyStrict is like today, but first check if src or dst are type vars. if so, stop recurring and merge sets instead. at the end use bindings() above to get the bindings map (or errors).

the scope of iface funcs is everything lexically following. I'm other words, a preceding iface func can help satisfy a following iface arg's iface.


unification order also matters:

    func foo(s S) : [](S, int)T, <(T, T)bool

<(T, T)bool isn't going to match anything unless first T is substituted from [](S, int)T.