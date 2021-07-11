# recursive inst

when a function instantiation calls a parameterized func that needs to be instantiated:

```
// infinite recursive instantiation.
func foo(t T) {
    foo(&T :: t)
}
```

`foo(int)` needs
`foo(&int)` needs
`foo(&&int)` needs ...

we limit this by limiting recursion depth. say, to 10 deep max. — clang uses 1024 now, it seems?

not sure we can do better here.


# recursive interfaces

when checking interface satisfiability requires instantiating.

```
func foo(t T) : foo(&T) {}
```

`foo(int)` requires
`foo(&int)` requires
`foo(&&int)` requires ...


previously we limited this by excluding foo from the scope of it's own interface check. but this seems too strong. consider:

```
func string(a [T]) string : string(T) string {...}
```

if `string([T])string` can't be considered in the interface check then we can't pass a nested array (since the inner array, which binds T, has no string function).

# options:
1) limit of N deep
    pro: simple
    pro: consistent with recursive inst
    con: this limits the depth of array you can string.

2) require iface to never take type parm nested in another type
    con: limits ifaces

3) limit of 10 if arg type depth is increasing, otherwise no limit
    pro: unlimited array string depth
    con: this is complex to specify