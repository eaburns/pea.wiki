This expression doesn't compile, even in the case that the result is unused. The reason is that the after seeing arg 1 it infers the return type of the true?false? call and the result of both function arguments to be string: true?false?(bool, (){string}, (){string})string, but the false? argument results in int.

This is a silly example, but a more reasonable one is something like:

   x true? {
      y := "string"
   } false? {
      z := 2
   }

This will fail because `y := "string"` returns a string, and `z := 2` returns an int.

Here are some options to deal with this:

1) leave it, just add `[.] :: ` or `, [.]` in places where you want to return [.]

Of course this is pretty ugly.

1a) leave it, but change := to return [.]. This would make the "more realistic" example above work fine, because both assigns return [.]. Further, I dislike using assignment as an expression in general anyway.

2) XX broken XX -- make top-level statements want type be [.]; when unifying functions, unify the return type first

This seems like it would work:
    x true? { y := "string" } false? { z := 2 }
would have a want return type of [.], which is unified first, causing it to infer the entire call to be `true?false?(bool, (){}, (){})`, which is what we want.

But what about this:
    z := 5
Now this very simply, common statement is broken. It will unify the return first, and we will get: `:=(&[.], [.])[.]`, which is certainly wrong.

3) make all built-in switch functions have [.] return.

This would fix the current problem, but would eliminate an extremely useful pattern:
    return: x true? {1} false? {2}
I would much prefer keep that pattern and use solution #1 --- just deal with it.

4) Make built-in switch methods only for the case where all cases are covered. They always have a return type. Then add a new type of built-in for each union type: a keyword function of the form if:true:false:. One such thing would exist for all combinations of cases, both complete and incomplete, and it would always return [.].

Now you can use the if-form for statement-like case handling and the ?-form for expression-like.

However, I had to have to add a new built-in for this. It's nice having structs~select and unions~switch. With this it would be structs~select and unions~{switch and if}, which breaks the nice symmetry.

5) like #4, but don't have the if-versions be built-in. Require them be implemented.

This works, but -- wow -- it's a bit of a pain to implement the if-form by-hand for all combinations.

5a) like #5, but change keyword functions so that permutations are allowed by default.

This would fix some of the pain of implementing if-like functions: you wouldn't need to manually implement all orderings. But you still need to implement all subsets.

It would also lead to weirdness for some other non-if-like functions:

    for: 0 to: 10 do: {
        x := x + 1
    },

    do: {
        x := x + 1
    } to: 10 for: 0

The ordering issue also makes us unable to purposefully handle different orderings differently. It seems desirable to have a while:do: different from a do:while:, for example.

5b) like 5a, but some solution for default function arguments, which handles the subsets issue:

    func if:foo:bar:baz:(x foo_bar_baz, f (){} := {}, b (){} := {}, z (){} := {}) {
    }

the default must be a literal.

But there is still the `do: {} to: 10 for: 0` weirdness if we allow re-ordering.

I suppose we disallow default argument values for parameter types with type variables.



# scratch

Separately, having complete/incomplete ?-form is a bit annoying.
What if it was always complete and required a "default" case:

    x foo? {
        ...
    } bar? {
        ...
    } ? {
        ...
    }

The if-variant of that would be:

    if: x foo: {
        ...
    } bar: {
        ...
    } : {
        ...
    },

    // incomplete is still fine too though.
    if x foo: {
       ...
    }