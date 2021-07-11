Consider

    Func sort:(ts [T]) : <(T,T)bool

What if T has < implemented on references?

    Func <(a &Ty, b &Ty)bool

It seems like we should still be able to sort it. (The argument applies equally if sort takes <(&T,&T)bool and the type has < implemented on values.)

When doing interface function lookup we could allow referencing/dereferencing conversion. But this doesn't work in general.

Imagine we would allow to satisfy with bar(T), bar(&T), bar(&&T), ... in the following.

    Func foo(t T) : new()T, bar(T) {
        // bar is passed the address
        // of the result of a function.
        // we can take the address
        // of a function return once,
        // but not twice.
        bar(&T :: (T :: new()))
    }

    // This is OK.
    // `&int :: (int :: new())` can convert to int.
    func bar(i int)
    ... foo(int :: 5)

    // This is OK.
    // `&int :: (int :: new())` can convert to &int.
    func bar(i &int)
    ... foo(int :: 5)

    // This fails.
    // `&int :: (int :: new())` cannot convert to &&int.
    func bar(i &&int)
    ... foo(int :: 5)

What if we allow for just one reference to be added:

    Func foo(t T) : new()T, bar(&T) {
        bar(&T :: (T :: new()))
    }
 
    func bar(i &&int)
    ... foo(int :: 5)

It still, because we cannot convert &T :: (T :: new()) to &&T needed for bar(&&int).






Disallow >1-reference types.

Questions:

Consider a type defined as a reference

    type int_ref &int

Is &int_ref ok?
I think it should be. Implementation wise it is no difference than if int_ref were a struct.

    type int_ref [.val &int]

But as far as type conversion is concerned, never will more than one & be added to a defined type. That defined type might itself be a & under the hood, but the conversion does not see that.

Next consider passing a reference to a type variable and taking the reference of that type variable.

    foo(&int :: 5)
    func foo(t T) {
        // What is x when T is &int
        // It is & &int, same as &int_ref above.
        x := &T :: t
    }

This should be fine. It is the same as the int_ref case above.

Note that C++ doesn't have to answer these questions, because you do not add levels of reference to a type in C++ using casting. You do it using the & operator, which makes things pointers, not references. (Pea has pointers too, just not built-in. They are in the library.)

Now let's consider whether this solves the problems demonstrated above.

    Func foo(t T) : new()T, bar(T) {
        bar(&T :: (T :: new()))
    }

    // This is still OK, just as before.
    // `&int :: (int :: new())` can convert to int.
    func bar(i int)
    ... foo(int :: 5)

    // This is still OK, just as before.
    // `&int :: (int :: new())` can convert to &int.
    func bar(i &int)
    ... foo(int :: 5)

    // This fails above, but it's not even allowed in the new proposal.
    func bar(i &&int) // ******* would be ungramatical
    ... foo(int :: 5)

And

    Func foo(t T) : new()T, bar(&T) {
        bar(&T :: (T :: new()))
    }
 
    func bar(i &&int) // ******** would be ungramatical.
    ... foo(int :: 5)

Does this proposal break assignment?

I don't think so. Assignment would basically work like C++ where you can initialize a reference, but you cannot re-point it. You can assign to the memory that it refers to, but you can't make it refer to a new location.

None of the following differ from today:

    // Here there is just one variable;
    // it is initialized to 5 and assigned 6.
    x := &int :: 5,
    x := &int :: 6,

    // a and z both refer to y
    y := 5,
    z := &int :: y,
    a := &int :: z,

However, today you can say:

    a := 6,
    b := 7,
    c := &int :: a,
    // re-point c.
    &&int :: c := &int :: b, // ****** this would be ungramatical

Instead use pointer:

    a := 6,
    b := 7,
    c := &a, // c is `int pointer` type
    c := &b,