We need `a === b` for some reference-type variables `a` and `b` to return whether they refer to the same object in memory.

We can't implement it generally in C without compiler changes:
    func reference_eq(a &T, b &T)bool
When substituting different types for T, we create new instances. Currently this causes the compiler to emit multiple definitions for the same C-name, and LLVM barfs.

We could add built-in
    func ===(a &T, b &T)bool
But regardless of how we implement it, this type of function is quite subtle to use. The reason is automatic variable referencing. Since we automatically add references, it is easy to pass a non-reference to === and have it automatically referenced before checking equality.

# uintptr option
Another option is to add uintptr as a type. You cannot convert any int to/from uintptr. You can only _explicitly_ convert a reference to uintptr.

Then you can get the effect of === by using:

    a := &T :: fooy,
    b := &T :: booy,
    same := (uintptr :: a) = (uintptr :: b),

Since the `uintptr::` must be explicit, and since its argument must be a reference, the worry of auto referencing goes away.

uintptr may have other uses too, for example in system calls.
But note that in Go unsafe.Pointer is quite complex (https://golang.org/pkg/unsafe/#Pointer). I worry that uintptr could end up similar? However, I think the primary complexity is converting unintptr _back_ to a true pointer, since there is no guarantee that the pointed object exists any more. In the use-case outlined here, we aren't doing that. We are just converting to an integer type and comparing the integer values.

# special === option
We could make === a special operator. It is just like any old function, but disallows implicit conversion of its arguments. This would take away much of the subtly.

There is precedence for special operators like this. := is pretty special.