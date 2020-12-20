The combination of type inference and overload resolution can lead to np-completeness if not careful (see https://blog.hediet.de/post/how-to-stress-the-csharp-compiler). The key is that if overload resolution requires back-tracking in argument type-checking, then we can encode a tree search in the back-tracking, and it becomes np-complete. The fix is to disallow back-tracking. For Pea that means that we cannot determine the argument expression type separately for each overload candidate; we must only determine the argument expression type once for all candidates, without backtracking it.

# Despair

This is unfortunate for Pea, which will not require solving np-complete problems in the compiler. It means that we cannot pass a want-type when checking function arguments, because in the case of overloads, there may be multiple possible types.

For composite literals, this is particularly unfortunate, because, as of [7a209e8
](https://github.com/eaburns/pea/commit/7a209e8bb3021fe93d38030ab46c9f93c52e10c2), we don't know the type of a composite lit when there is no want-type:

	[foo: 5]

Is this a struct with a field `foo`, a union with a case `foo`, or an array with a single element that is the value of calling `foo:` with the argument `5`?

If the want-type is nil, we have to simply return an error that we don't know what the composite literal is.

This means that the following is an error:

	type (X, Y) pair [x: X, y: Y]
	func foo((int, int) pair)
	func foo((string, string) pair)
	... foo([x: 5, y: 6]) // can't infer [x: 5, y: 6] is an (int, int) pair

Without allowing backtracking, we can't infer that `[x: 5, y: 6]` is an `(int, int) pair`.

# Hope

If all three kinds of composite literals were syntactically unambiguous, we _could_ know the type of each literal: we can set it to an un-named type of the corresponding literal kind.

For `[foo: 5]`, if syntactically a struct, set it to struct type `[foo: int]`; if syntactically a union, set it to union type `[|foo: int]`; if syntactically an array, set it to array type `[<return type of foo:(int)>]`.

Now we can add conversions from unnamed composite types, which we planned on adding in the first place:

1) An unnamed struct type can be converted to another type whose base type is an eq() struct type (same fields in the same order with the same types).

	This works, because the types have the exact same memory representation.

2) An unnamed union type can be converted to another type whose base type has a superset of the cases. Every case in the source type has an eq() case in the target type (same name and type, but in this case order does not matter).

	This works for two reasons: 1) the address of the union value (if any) is never exposed, and 2) we can statically map between the tag values at compile time, and since the target type is a superset of the source, we know that it's union value memory is at least as large as the source, so we can copy the memory over. Finally, since the address of a union value is never exposed (it can't be for safety reasons), the copy is never observable.

3) An unnamed array type can be converted to another type whose base type is an eq() array type (same element type).

	This works, because the types have the exact same memory representation.

## Example

Back to our example:

	type (X, Y) pair [x: X, y: Y]
	func foo((int, int) pair)
	func foo((string, string) pair)
	... foo([x: 5, y: 6]) // supposing we know this is a struct literal

Supposing we can determine syntactically that `[x: 5, y: 6]` is a struct literal. When type checking the arguments of `foo(.)`, we will get an argument of type `[x: int, y: int]`. When determining which overload, `(int, int) pair` is convertible, but `(string, string) pair` is not.

Note, however, that this will not work in cases where the struct is determined to have the wrong type:

	type (X, Y) pair [x: X, y: Y]
	func foo((float64, float64) pair)
	func foo((string, string) pair)
	... foo([x: 5, y: 6])

This will fail, because the struct is `[x: int, y: int]`, which does not convert to `(float64, float64) pair`.

This example can be fixed by changing the numeric literals:

	... foo([x: 5.0, y: 6.0])

However, if the foo argument was `(float32, float32) pair`, then we would need an explicit conversion:

	... foo([x: float32 : 5, y: float32 : 6])
	// or
	... foo((float32, float32) pair : [x: 5, y: 6])

# How

This leaves the question of _how_ exactly to make these syntactically unambiguous.

## keep the current syntax

We could keep the current syntax, but force a priority. For example:

	CompLit <- StructLit / UnionLit / ArrayLit

This would make `[x: 5, y: 6]` and `[foo: 5]` structs.

## leading `.` for struct fields

For structs literals, change the syntax to use a leading . on the field names: `[.x: 5, .y: 6]` and `[.foo: 5]`. Since selector function expressions must be parenthesized, `(.length)`, this syntax is free to use for struct literals. It would immediately disambiguate struct literals from array and union literals. There is precedence for this type of syntax in C++ too, which uses . preceding field names in designated initializers.

However, the empty struct and empty array are still ambiguous: `[]`.

We could say that `[]` is the empty array and `[.]` is the empty struct? This parallels the proposed `[?]` for empty union below.

Further, I suspect struct literals are more common than array literals. This makes struct literals a bit noisy, with the `.` and `:` punctuation both being required.

## use `.` and remove `:` for structs

The previous proposal to require . to struct field names was a bit noisy, because it requires two punctuation. What if we just remove the, technically unnecessary, syntactically, trailing colon?

	type (X, Y) pair [.x X, .y Y]

	[.x 5, .y 6]

In my opinion this is a somewhat harder to read: `[.x 5, .y 6]` versus `[x: 5, y: 6]`.

The `.` could go on the other side?

	`[x. 5, y. 6]`

This just looks weird, since the selector functions are defined with the `.` in front. Further, it's ambiguous with arrays:

	[x. y]

Is that an array with an element that is `x.y` or is it a struct with a field `x` of value `y`?

## use a different delimiter for array elements

For array elements, we could use `;` instead of `,` as the delimiter. This would disambiguate `[x: 5, y: 6]` from `[x: 5; y: 6]`. The empty case and the single-element case can be disambiguated by a combination of an optional, trailing `;` and ordered choice:

	[foo: 5] is a struct.
	[foo: 5;] is an array.
	[] is an empty struct.
	[;] is an empty array.

This seems fairly subtle.

## optional leading `|` for union literals

If we wanted `[foo: 5]` to be a union, we can allow an optional, leading or-bar: `[|foo: 5]`. This is	in-line with union type disambiguation: `[|foo: int]` as a union, versus `[foo: int]` as a struct and `[|foo]` as a union versus `[foo]` as an array.

This seems a bit subtle. Honestly, I'm not even happy with this technique for disambiguating types, but a single-case union seems uncommon enough that I was OK with it. For literals, it is the rule, not the exception.

## use `?` as a union case tag

We can remove `?` from the operator set and use it as a case-tag instead:

	type T opt [none?, some? T]

	[some? 3]
	[none?]

This makes unions unambiguous from structs and arrays without requiring any subtle, optional leading or trailing delimiters.

There is currently no such thing as an empty union. But if we decide to add it, it could be: `[?]`.

The `?` could go on the other side. This would parallel the leading `.` for struct fields:

	type T opt [?none, ?some T]
	[?some 3]
	[?none]

	type T tree [
		?empty,
		?node [.left &T tree, .val T, .right &T tree]
	]



# A combined proposal: `?case` and `.field`

Case names begin with `?`, field names begin with `.`, arrays remain the same:

	type T foo_struct [.foo T]
	type T foo_union [?foo T]
	type T foo_array [T]

	[.foo t] // struct
	[?foo t] // union
	[t] // array

	[.x 5, .y 6] // an unnamed struct [.x int, .y int]
	[x: 5, y: 6] // is an array with two elements of type <x: return type>

	[] // is an empty array
	[.] // is an empty struct
	[?] // is an empty union

## more examples

	type (X, Y) pair [.x X, .y Y]
	type (K, V) hash_map [
		.length int,
		.data [[(K, V) pair]],
	]

	func pair_for:each:(p (X, X) pair, f (X){})
	func main() {
		pair_for: [.x 6, .y 6] each: (i int) { print: string(i) }
	}

	type bool [?false, ?true]
	type T opt [?none, ?some T]
	
	type T tree [
		?empty,
		?node [
			.left &T tree,
			.val T,
			.right &T tree,
		],
	]
	
	func new() T tree { return: [?empty] }
	
	func new(t T) T tree {
		return: [?node [
			.left new(),
			.val t,
			.right new(),
		]]
	}
	
	func insert(root &T tree, t T) : <(T, T) bool {
		if: root
		empty: {
			root := new(t)
		}
		node: (node) {
			if: node.val < t true: {
				insert(node.left, t)
			} false: {
				insert(node.right, t)
			}
		}
	}

## are `[]` necessary? (yes)

Do we need `[]`, or are these forms sufficiently unambiguous that we can remove them? 

### structs

Let's consider this:

	foo: .x 5, .y 6

This could be unambiguously parsed as:

	foo: (.x 5, .y 6) // call foo with a struct .x int, .y int argument

But what about this:

	[.x 5, .y 6]

Is this an array with a single struct element or with two struct elements? Of course, the two-struct version would never type-check, but we need to be able to determine which it is from the syntax without figuring it out during type-checking time (which would require backtracking).

So, is the , necessary? That is what causes this confusion. The answer to that is also "yes":

	.x 5 .y + 3

Is this a struct with two fields: `.x=5` and `.y=+3`,
or is it a struct with a single field: `.x=(5.y + 3)`?

### unions

Let's consider:

	bar: ?none

This is clear.

	bar: ?some 5

This is also clear. But what about:

	bar: ?some - 5

Is this `bar:` called with a typed union with value `-5` or `bar:` called on the difference of `?some` and `5`?

	bar: (?some (-5))
	// or
	bar: ((?some) - (5))

`[]` disambiguates:

	bar: [?some -5]
	// or
	bar: [?some] - 5

### `.` is an operator for selecting from a struct; is `?` an operator for cases?

The `.` is used for not only defining struct types and struct literals, but also for accessing fields.

	type point [.x float64, .y float64]
	... p := point : [.x 6, .y 7],
		p.y // select field y of point p

Further, you can define selector-like functions:

	func .length(p point) { return: sqrt(p.x * p.x + p.y * p.y) }
	... p.length // 

If we use `?` for defining union types and union literals, can we somehow use `?` for accessing union cases?

Today, we use `if:case0:case1:`, which looks quite nice for `bool`:

	if: expr true: {stuff} false: {other_stuff}

But it's a bit sad that we don't use `?` to access cases the same way that structs use `.` to access fields:

	expr ?true {stuff} ?false {other_stuff}

Would that be too unnatural? Maybe for `bool` it would, but it certainly doesn't preclude us from just defining an if-function. This is nice, too because we could define it as `if:then:else:` instead of `if:true:false:`, which seemed a bit unnatural:

	 func if:then:(b bool, t (){}) {
		 b ?true t ?false {}
	}
	func if:then:else:(b bool, t (){R}, f (){R}) R {
		return: b ?true t ?false f
	}
	 func if:then:elseif:(b0 bool, t0 (){}, b1 bool, t1 (){}) {
		 b0 ?true t0 ?false { b1 ?true t1 ?false {}}
	}
	 func if:then:elseif:else:(b0 bool, t0 (){R}, b1 bool, t1 (){R}, f (){R}) R {
		 return: b0 ?true t0 ?false { b1 ?true t1 ?false f}
	}

And our tree example becomes:

	func insert(root &T tree, t T) : <(T, T) bool {
		root
		?empty: {
			root := new(t)
		}
		?node: (node) {
			if: node.val < t then: {
				insert(node.left, t)
			} else: {
				insert(node.right, t)
			}
		}
	}

And we can define analogous functions like `.`-selector functions:

	func ?foo(left L, right R) {}
	func ?foo?bar(left L, mid M, right R) {}

This is basically the same as keyword functions, but with `?` in front instead of `:` after each. Further, they have an extra argument, which precedes the first `?`-word as opposed to keyword functions where the first `:`-word precedes the first argument.
