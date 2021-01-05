_This needs more work. The conclusion that Option 6 works is wrong, because we cannot have an expected type for top-level expressions or it breaks unification for calls to any function with a type variable return._


All of these should work:
```
    x ?a {} ?b {}
    x ?a {1} ?b {2}
    x ?a {1} ?b {"hello"}
    int : (x ?a {1} ?b {2})
    var v _ := x ?a {1} ?b {2}
```
The current approach is that ?a?b has two built-in functions, one without a return and one with:
```
    func ?a?b(x _, a (){R}, b (){R})R
    func ?a?b(x _, a (){}, b (){})
```
This is flawed, because it does not handle all the cases:
* `x ?a {} ?b {}` is OK, because the no-return one matches.
* `x ?a {1} ?b {2}` will fail, because both versions can match: ambiguous
* `x ?a {1} ?b {"hello"}` is OK because the no-return version will match.
* `int : (x ?a {1} ?b {2})` is OK because the return version will match.
* `var v _ := x ?a {1} ?b {2}` will fail, because both versions can match even though the no-return version would ultimately be invalid

I looked at various options and settled on Option 6, which is to remove the idea of non-returning functions, and just make it a short-hand for returning an empty struct type. This handles all the above cases.

# Option 1: keep the current version

This would require a type conversion to handle the second use-case:
```
    x ?a (){} : {1} ?b {2}
```
That is _quite_ ugly.

# Option 2: disallow the return version, just the no-return version.

In this case, the last use-case `int : (x ?a {1} ?b {2})` is effectively made invalid. Or it would require us to add a separate function with a separate name to handle the return case.

# Option 3: Add a "none" expected type — broken

This could be used only for inference, but not for type mismatch or conversions. It would allow to rule out methods with returns in places where no return is needed.

This is broken, because it would mean that you essentially always have to explicitly ignore any unused function return:

    func foo() int
    ... foo() // invalid, because foo() returns int, not the none expected type.

# Option 4: only a single ?a?b, but make it special on the return type

If the expected type is nil, `?a?b` could allow for any parameters. On the final parameter, if their result types all match, then set the return type to that. If they don't all match, then it has no return.

This would fix all the cases:
• `x ?a {} ?b {}` is OK, all results match nil: no return
* `x ?a {1} ?b {2}` is OK, all results match int: return int
* `x ?a {1} ?b {"hello"}` is OK, results mismatch: no return
* `int : (x ?a {1} ?b {2})` is OK, all results match int: return int
* `var v _ := x ?a {1} ?b {2}` is OK, all results match int: return int

However, it would be inconsistent with user-defined functions would could not reproduce this same behavior. The user-defined functions would fall into the same trap that built-in switches fall into today.

# Option 5:  make expected types have Any, Some, or a type — broken

Any would allow nil, or a type.
Some would allow a type, but not nil,
And a specific type would allow just that type.

Top-level expressions would expect Any.
Expressions, expected to result in a value, would expect Some or a type.

This would not fix the problem. It would be the exact same error we see today.
* `x ?a {} ?b {}` is OK, because the no-return one matches.
* `x ?a {1} ?b {2}` will fail, because both versions can match: ambiguous
* `x ?a {1} ?b {"hello"}` is OK because the no-return version will match.
* `int : (x ?a {1} ?b {2})` is OK because the return version will match.
* `var v _ := x ?a {1} ?b {2}` will fail, because both versions can match even though the no-return version would ultimately be invalid

# Option 6: make nil return mean [.]-type return, just 1 ?a?b, and top-level expect is [.], all types convertible to [.] — broken.

This is similar to pea_old. _Everything_ has a return. But if it is not specified, then it is [.] — the empty struct.

Have only a single implementation for ?a?b:

    func ?a?b(x _, a (){R}, b (){R}) R

A top-level expression _expects_ [.], but doesn't type-check to match it. This fixes an annoyance in pea_old, which expected nil for the top expr, and required annoying empty structs to be added to the end of the 1st block in a switch.

* `x ?a {} ?b {}` is OK, because R is [.]
* `x ?a {1} ?b {2}` is OK, because R is [.]
* `x ?a {1} ?b {"hello"}` is OK because R is [.]
* `int : (x ?a {1} ?b {2})` is OK because R is int
* `var v _ := x ?a {1} ?b {2}` is OK, because R is int; v infers int
* `var v _ := x ?a {1} ?b {"hello"}` gives the correct error that "hello" is not a int

## This doesn't work.

If top-level expressions have a non-nil expect, then unification of top-level calls with type variables for their return will always unify incorrectly to `[.]`.
```
   a := 1
```
with an expected return of `[.]`, will unify to `:=(&[.], [.])[.]`, which would be very inconvenient.

# Option 7: ?a?b always returns a T

This means that `x ?a {1} ?b {"foo"}` won't compile (`int` != `string`). Somewhere a conversation must be added to tell the compiler to infer a `[.]` return.

This makes the full enumerated switch different than partial, in that it returns, but partial does not.

Since `if:then:else` will almost always be used with a `[.]` return, it should just have no return, so this case isn't ambiguous.

# Option 8: ?a?b always returns [.]

This means there is no built-in returning switch.

This makes the full enumerated switch consistent with partial, in that none of them return.

However this breaks a useful idiom of returning the result of a switch. This is useful for the last expression in a block:
```
    {x ?true {5} ?false {6}}
```
becomes
```
    {
        a := 0,
        x ?true {a := 5} ?false {a := 6},
        a
    }
```

and to remove `panic: "impossible"` for cases where the compiler thinks a return is missing:
```
    func foo()int {
        return: x ?true {5} ?false {6}
    }
```
becomes
```
    func foo()int {
        x
        ?true {return: 5}
        ?false {return: 6},
        panic: "impossible"
    }
```

(Note, this assumes missing return checking is simpler: last expression is a return. The missing return error could instead be detected during control flow analysis, but no other errors need to wait for control flow time. I'd prefer avoid this one.)