# Problem

The current want-type approach to inference is very all-or-nothing. This shows specifically in argument expression type inference: if all the overload candidates agree on one exact, fully grounded type, then this type is used; otherwise it's just nil.

In some common cases, the candidates can _mostly_ agree on the type, but with some _parts_ of the type differing. The specific example where this happens a lot is with switch functions:

	u := [a? a_type, b? b_type, c? c_type] :: foo(),
	u a? (a a_type){
		…
	} b? (b){
		…
	} c? (c){
		…
	}

For this union type there is a function a?b?c? that returns some parameterized type T. The function-typed parameters all have function types that return T. When checking the the a? argument, T is not yet bound, the parameter type is not grounded, and the want type ends up being nil. This means we require specifying the type of the block literal argument. After the block literal is checked, we know the result type of the block, which we can bind to T, and the rest of the argument expressions have fully-grounded want-types.

But when checking the a? argument, we _do_ know the types to use for the block literal's parameters. It would be nice if we could at least pass that info down. How can we do that?


# Type patterns

A type pattern is a type and type parameters.

Type variables in the type of a type pattern that refer to one of the pattern's paramteres are said to be _bound_.

A type pattern that has unreferenced type parameters, is equivalent to the same pattern with those parameters removed.

A type pattern with an equivalent pattern that has no parameters, is a type.

Two type patterns can be unioned to create a no-less-general type pattern; this is commutative.

A type can unify with a type pattern, giving a new pattern with type parameters substituted with components of the type.


# Notation

We write type patterns like types. However, we need a way to denote which type variables are bound to the parameters of the pattern.

A bound type parameter is written as _n where n is a number, used to show which occurrences are referring to the same type parameter. If a type parameter is only referenced by a single type variable, we can elide the number and just use _, since there is no need to show which occurrences of _ are referring to the same parameter.

Examples:

	// Just regular types.
	int
	&int
	[int]
	[.x int, .y int]
	T		// a free type variable
	_		// a bound type variable, only referenced once.
	_1		// a bound type variable
	[.x _, .y _]		// .x and .y's types are different bound type variables.
	[.x _1, .y _1]	// both .x and .y's types are the same bound type variable


# Type properties

A type T's _literal representation_ is:
* If T is a reference literal, &U, the composite literal representation of U.
* If T is the built-in type bool, then [false?, true?].
* If T is a defined type with an exported definition of defining type U, then the literal representation of U.
* Otherwise T.

Examples:

	literal(int) = int
	literal(T) = T
	literal([.x int, .y int]) = [.x int, .y int]
	literal(&[.x int, .y int]) = &[.x int, .y int]
	literal(bool) = [false?, true?]
	type point [.x int, .y int]
	literal(point) = [.x int, .y int]
	literal(&point) = &[.x int, .y int]
	type point_ref &point
	literal(point_ref) = &[.x int, .y int])
	literal(&point_ref) = & & [.x int, .y int]

A type is a reference type if:
* it is a reference type literal, &U, and U is called its element type; or
* if it is an exported, defined type, where the type in the definition is a reference type, and the element type of the definition reference type is its element type.


# Unification

The _unifying assingment_ of a type T to a pattern P is an assignment of types to P's type parameters such that when substituting the assigned type to the type variables in P, the resulting type is T. If no such assingment is possible, there is no unifying assingment.

The _unification_ of a type T with pattern P is a type, such that:
* if P's type is a literal type, it is the unification of the literal representation of T with P; or
* if T is a literal type, it is the unification of T with the pattern P with its type replaced by its literal representation; or
// This case is written in the code, but I think it's handled by the default case.
// * if T is a reference literal type &U and P's type is a reference literal type &Q, it is P's type substituted with the unifying assingment of U to pattern Q; or
* if T is a reference type &U, it is P's type substituted with the unifying assingnment of U to P; or
* if P's type is a reference type &Q, it is P's type substituted with the unifying assingnment of T to Q; or
* it is P's type substituted with the unifying assingment of T to P
If the unifying assignment in any cases does not exist, then T _does not unify_ with pattern P.


# Struct literal expressions.

A struct literal expression defines a new struct literal value or reference to a new struct literal value. The type of the struct literal depends on the type pattern, P, for the expression.

If P's type is a single, bound type variable, the type of the expression is a struct literal type with fields corresponding to the literal field names, and each field's type and value is given by the field expression for a single, bound type variable pattern.

Otherwise it is an error if P's type's literal representation is not a struct literal type or a reference to a struct literal type.

The pre-unified type of the value is a struct literal type with fields corresponding to the expression's field names, and each field's type is the type of the field expression for for a pattern of P's struct literal type's corresponding field pattern. The type of the literal itself is the unification of the pre-unified type with P.

The value of the struct literal expression is a struct value of the corresponding type with fields corresponding to the literal field names, and each field's type is given by the type field expression for a pattern of P's struct literal type's corresponding field pattern.

All of these must work:

	[.x 5, .y 6] for T
	[.x 5, .y 6] for [.x int32, .y int32]
	[.x 5, .y 6] for &[.x int32, .y int32]

	type point [.x int, .y int]
	[.x 5, .y 6] for point
	[.x 5, .y 6] for &point

	type point_ref &[.x int, .y int]
	[.x 5, .y 6] for point_ref
	[.x 5, .y 6] // ERROR for &point_ref

	type (X, Y) pair [.x X, .y Y]
	[.x 5, .y "hello"] for (X, string) pair // X=int, Y=string

	type a b
	type b c
	type c [.x int, .y int]
	[.x 5, .y 6] for a

	type high [.mid mid]
	type mid [.low low]
	type low int
	[.mid [.low 5]] for high

	type T int_T_pair (int, T) pair
	[.x 5, .y "hello"] for string int_T_pair
	[.x 5, .y "hello"] for T int_T_pair // T=string



# Union literal expressions.

TODO: Unlike structs where the unification leaves no bound type variables, for union literals this may not be the case. The reason is that the union literal only covers one case. If any of the other cases have bound type variables in the pattern, then they will not be substituted by unification. This is an error: "it is an error if the resulting type has type variables bound in P".


# Common type patterns

Informally, _the most specific, simple common type pattern_ of type patterns A and B is the type pattern with all mismatching components of A and B are replaced by new, bound type variables.

More formally, let's consider a few definitions.

A _common type pattern_ C of type patterns A and B is a type pattern such that there is both an assignment of types to C's parameters such that substituting C with the assignment is equivalent to A, and an assingment of types to C's parameters such that substituting C with the assingment is equivalent to B.

A _simple common type pattern_ of A and B is a common type pattern of A and B that only adds uniquely referenced type parameters — every type parameter not corresponding to one from A or B has only a single referring type variable in the type common pattern's type.

The _most specific simple common pattern_ of A and B is that with the fewest possible number of type parameters and all bound type variables appearing only in the deepest necessary places.

_Note: there is the possibility of a most specific non-simple common pattern; tt would be more expressive, but it would likely be very difficult to compute, so we stick to simple for the time being._

Theorem:
The most specific simple common pattern of A and B is unique.
Proof:
Suppose there are two, non-equivalent most specific common patterns of A and B: C1 and C2.
There must be a first place in which they differ by an in-order traversal.
Let's call the differing sub-tree type in C1 D1, and in C2 D2.
D1 and D2 must not be the same type, since they are a difference.

Neither D1 nor D2 is a type variable.
Suppose D1 is a type variable (the equivalent if we pick D2 instead),
then D2 must not be a type variable, since they differ.
If the type D2 does not contain any type variables, D1 is not a necessary type variable; it could have been replaced by D2 instead, which contains no type variables. This contradicts that C1 only contains necessary type variables.
If the type D2 does contain a type variable, then D1 could be replaced with D2 to move the type variable deeper. This contradicts that C1's type variables are as deep as possible.
Either way it's a contradiction.

So D1 and D2 must be types.
Since they are types, all substitutions of bound type variables in C1 differ from all possible substitutions of bound type variables in C2, because they at least differ at this, non-variable type.
Since C1 is an most specific common pattern of A and B, it must be a common pattern of A and B.
This means there is an assingment of bound type variables in C1 that gives a type equivalent to A.
But then there must not be any assingment of bound type variables in C2 that gives A.
This contradicts C2 being an most specific common pattern (and thus common pattern) of A and B.
☐

Here's a procedure for finding it:
For type patterns A and B, common0(A, B) is the type pattern such that,

* if A is an unbound type variable and B is an unbound type variable with the same definition,
	common0(A, B) is a type pattern with type A (or equavalently B) and no type parameters.

* if A is a named type with type arguments (A1, …, AN)
	and B is a named type type arguments (B1, …, BN)
	and the definition of A and B are the same
	(meaning, they refer to the same built-in type,
	or are instances of the same defined type),
	common0(A, B) is a type pattern with a type that is a named type
	of the same definition with arguments (common0(A1, B1), …, common0(AN, BN)),
	and type parameters that are the most specific common pattern of the type parameters of common0(A1, B1), …, common0(AN, BN).

* if A is a reference type literal &T and B is reference type literal &U,
	common0(A, B) is a type pattern with type &common0(T, U),
	and type parameters equal to those of common0(T, U).

* if A is an array type literal [T] and B is an array type literal [U],
	common0(A, B) is a type pattern with type [common0(T, U)],
	and type parameters equal to those of common0(T, U).

* if A is a struct type literal with field types A1, …, AN
	and B is a struct type with field types B1, …, BN,
	and the field names match in the same order,
	common0(A, B) is a type pattern with a type that is a struct type
	with fields of the same names and in the same order as those of A (or equivalently B),
	and field types common0(A1, B1), …, common0(AN, BN),
	and type parameters that are the most specific common pattern of the type parameters of common0(A1, B1), …, common0(AN, BN).

* if A is a union type literal with case types A1, …, AN
	and B is a union type with case types B1, …, BN,
	and the case names match in the same order and typedness,
	common0(A, B) is a type pattern with a type that is a union type
	with cases of the same names and typedness, and in the same order as those of A (or equivalently B),
	and case types common0(A1, B1), …, common0(AN, BN),
	and type parameters that are the most specific common pattern of the type parameters of common0(A1, B1), …, common0(AN, BN).

* if A is a function type literal (A1, …, AN){A0} and B is a function type (B1, …, BN){B0},
	common0(A, B) is a type pattern with type (common0(A1, B1), …, common0(AN, BN)){common0(A0, B0)},
	and type parameters that are the most specific common pattern of the type parameters of common0(A0, B0), …, common0(AN, BN).

* otherwise, common0(A, B) is a type pattern with a type that is a type variable and a type parameter that binds it.
