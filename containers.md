https://docs.google.com/spreadsheets/d/16Zbjxw36VdXW12vHDALlqmD6tVwI3liyeXbTY5EzEcQ/edit?usp=drivesdk


Containers below, from simplest to most complex (roughly):

```
array
    .length
    .front
    .back
    []
    [] // slice
    for:each:
```

built-in arrays have a constant length, index, and slice. You can iterate them. They are pretty simple, mostly intended to implement other structures.

arrays are sortable, sequencable, and [uint8] is a string.

```
vector
    .length
    .front
    .back
    []
    [] // slice
    push_back
    pop_back
    for:each:
```

vector is like array, but growable on one side, the "back". You can push to the back in amortized constant time, and pop from the back in constant time.
    
vectors are sortable, sequencable, and uint8 vector is a string.

```
ring_buffer
    .length
    .front
    .back
    []
    push_back
    pop_back
    push_front
    pop_front
    for:each:
```

ring_buffer is like vector, but you can push/pop from the front in amortized-constant and constant time respectively, however you cannot slice it and the overhead is slightly more (two additional ints of memory, and a tiny bit extra CPU of book-keeping).
    
ring_buffers are sortable, sequencable, and uint8 ring_buffer is a string.

```
binary_heap
    .length
    .first
    pop_first 
    insert
    for:each:
```

binary_heap has constant length and min key element access, lg(n) push and pop

```
linked_list
    .length
    .front
    .back
    push_back
    pop_back
    push_front
    pop_front
    delete  // deletes a node
    for:each:
    sort:by: // merge sort
    sort:
cursor
    .prev // node option
    .next
    .value
```

linked_list has constant length, front and back access and removal, and delete

```
hash_map
    .length
    find
    insert
    delete
    for:each:
```

hash_map has amortized constant length, insert, find, and delete. Iteration is unordered.
   
```                 
tree_map
    .length
    .first
    .last
    find
    insert
    pop_front
    pop_back
    delete  // deletes a node
    for:each:
```

tree_map has constant length, lg(n) insert, find, and delete, and first and last access.

```
// index sequence is
//    length,
//    [](C, int)T
// sequences have a length and can be indexed.
sequence#sort:by:(_ C, (T, T)bool) : C sequence<T>, <(T, T)bool
sequence#sort:(_ [T]) : <(T, T)bool
sequence#sort:(_ T vector) : <(T, T)bool
sequence#sort:(_ T ring_buffer) : <(T, T)bool
sequence#binary_search_by(_ C, _ T, _ (T, T)bool) int : C T sequence<T>
sequence#binary_search(_ C, _ T) int : C T sequence<T>, <(T, T)bool
sequence#binary_contains(_ C, _ T) bool : C T sequence<T>, <(T, T)bool
sequence#linear_search(_ C, _ T) int : C sequence<T>, =(T, T)bool
sequence#linear_contains(_ C, _ T) bool : C sequence<T>, =(T, T)bool
//
// non-index sequence
//
sequence#sorted_by(_ T linked_list, (T, T)bool) T linked_list: <(T, T)bool
sequence#sorted(_ T linked_list) T linked_list: <(T, T)bool
sequence#linear_contains(_ T linked_list, _ T) bool : =(T, T)bool

// strings are:
//    .length(S)int,
//    [](S,int)uint8,
//    [](S, int, int)S
// strings are strings are strings.
string#has_prefix(_ S, _ T) bool : S string, T string
string#trim_prefix(_ S, _ T) bool : S string, T string
string#has_suffix(_ S, _ T) bool : S string, T string
string#trim_suffix(_ S, _ T) bool : S string, T string
string#contains(_ S, _ T) bool : S string, T string
string#index(_ S, _ T) int : S string, T string
string#index(_ S, _ rune) int : S string
string#index(_ S, _ (rune){bool}) bool : S string
string#last_index(_ S, _ T) int : S string, T string
string#last_index(_ S, _ rune) int : S string
string#last_index(_ S, _ (rune){bool}) bool : S string
string#split(_ S, _ T) [S] : S string, T string
string#split(_ S, _ rune) [S] : S string
string#split(_ S, _ (rune){bool}) [S] : S string
string#replace(_ S, _ T, _ U, _ int) string : S string, T string, U string
```


What do the function look like?
Convention:
```
    x .foo --- trivial accessor
    x[y]  --- index, can be assigned to
    foo(x, y) --- non-trivial or non-unary accessor
    foo(x) --- mutator that returns a value
    foo: x --- unary mutator, no ret val
    x foo: y bar: z --- n>1-ary mutator, no ret val
```

Consider:
    * could use index-like operator for map lookup: map[key], but it wouldn't be assignable to, so maybe find(map, key) is best.

Examples:

```
vector
    x.length
    x.back
    x[10]
    pop_back(x)
    x push_back: 5
    push: 5 back: x

ring_buffer
    x.length
    x.front
    x.back
    x[10]
    pop_front(x)
    pop_back(x)
    x push_front: 5
    x push_back: 6

binary_heap
    x.length
    x.first
    pop_first(x)
    x insert: 5

linked_list
    x.length
    x.front
    x.back
    pop_front(x)
    pop_back(x)
    x push_front: 5
    x push_back: 6
cursor
    .value
    next: x
    prev: x
    remove_and_next: x
    remove_and_prev: x
    x insert_before: 5
    x insert_after: 6

hash_map
    x.length
    find(x, 5)
    x set: 5 to: 6
    x delete: 5

tree_map
    x.length
    x.first
    x.last
    find(x, 5)
    pop_front(x)
    pop_back(x)
    x set: 5 to: 6
    x delete: 5
```