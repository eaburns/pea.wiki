Conversions

_This page is a work-in-progress, but here's a copy of my current note for the record._


Conversions are necessary. When checking call overloads, we may not know the argument type; it will instead be inferred. Once the correct overload is found, the argument then needs to be converted.

# Problems

Today there are two problems with conversions:
1) they are applied inconsistently, specifically literal expressions often infer instead of convert
2) reference and dereference conversion are asymetiric.

## Literal expression type inference versus conversion

The first issue is essentially that literals are too smart in deciding what their type is. Today a literal expression can infer the type to be roughly anything that the underlying literal value type could implicitly convert to — except that it also has the ability to add a single reference, which otherwise would not be possible.

This means that literals have a lot of duplicate logic to determine their ultimate type, whether it's named, whether it needs unification with a type parameter of the named type, how many, if any, references, and so forth. That logic needs to be fairly carefully crafted to match conversion — except where it doesn't match.

Further it means that error messages are inconsistent. Sometimes error messages complain about inability to convert an expression, but if the expression is a literal, the error instead will be that it can't unify/bind/match the pattern.

## Reference and dereference asymmetry

There is asymmetry between reference and dereference conversion. You can remove as many references as you please. But you cannot always _add_ references. First, you can not add more than one reference (I think). And when you can add a reference depends on the ultimate expression you are converting — if it is an implicit deref conversion, you can make it a reference, essentially by popping off the deref.

This adds complexity in two ways.

First, it is difficult to specify the rules for when you can add a reference (in fact, you can see above that I'm not even clear on whether the rules, whatever they are, allow adding more than one). This essentially equates to "addressability" rules in other languages.

The rules are somewhat complex. I _think_ the current rule is something like: every expression can have a single reference added to it unless it is the result of a conversion that is already adding a reference to an expression. But I'm not entirely sure.

The implementation is essentially: literals, identifiers, and function calls all are references underneath, but a deref node is always automatically stuck above them to make them look like values (except in the case of literals with an inferred type that is supposed to be a value — which gets us back to the literal inference complexity).

To implement referencability/addressability, we allow conversion to pop off this deref node. If the expression itself is a conversion, there may not be a deref node there to pop off, so it's not addressable.

This is likely difficult to specify.

The second problem is that there is no reliable way to tell if one type is convertable to another type (or type pattern). The reason is that convertability relies not only on the type, but on the _expression_. Specifically, is it referencable?

Several places during checking need to decide whether a type is convertible in the absense of an actual expression (for example, in interface satisfiability). The two ways to handle this are to be optimistic and assume you can always add a reference, or to be pessimistic and assume you cannot.

Currently, this code is optimistic and assumes a reference can always be added. I _think_ for interface satisfiability, this is true. But I can't exactly recall why — probably something to do with type variables being kind of like named types. Anyway, the point is that I shouldn't _need_ to struggle to decide whether optimistic conversion will always work. It should be clear from just a type, without considering its underlying expression, whether it can convert.

# Idea

First, we need to add generalized reference conversion.

The previous reference conversion "removed a deref node, if there was one"; the new one adds a new variable. You can do it as much as you'd like (though this does not include a change to the syntax to allow &&, which was forbidden by the grammar by [this](https://github.com/eaburns/pea/wiki/Issue-with-multi-references-&-&).

This necessitates two changes, one to identifiers and one to assignment. It also implies other changes that aren't strictly required, but that become obvious simplifications.

## Changes to identifiers.

This requires changing identifier expressions. They currently return a value type, which is a dereference of an underlying reference access to the identified variable. This needs to change, because reference conversion no longer removes a dereference, it adds a variable. In an expression like

	x := 5,
	foo(&int :: x)

we don't want `&int :: x` to add a variable. We want it to be a reference to the variable `x`. If `x` is a deref of an access to the variable, as it is today, then the behavior would be to dereference `x`, copy its value into a new variable, and result in the reference to that variable. Not what we want.

Identifier expressions will be a reference to their underlying value type. Essentially, we are just removing the extra dereference node automatically added.

This change cascades to assignment.

## Changes to assignment.

If identifiers are always references types, then without changes to assignment, this following code gives somewhat surprising (to me at least) behavior.

Today:

	x := 5,	// x's type is int.
	y := x,	// x's type is int, so y's type is int
	z := y,	// y's type is int, so z's type is int.

all of x, y, and z are type `int` (a `&int` with an automatic deref node), and they all hold distinct copies of the value 5.

If identifiers become references, this changes to:

	x := 5,	// x's type is &int.
	y := x,	// x's type is &int, so y's type is &&int
	z := y,	// y's type is &&int, so z's type is &&&int.

Which is probably not what anyone wants, and honestly, I find it surprising. The behavior I want is that x's type is `&int`, y's type is `&int` and z's type is `&int`, and all of x, y, and z hold distinct copies of the value 5.

To get the desired behavior, we need to change assingment to a new local variable. The way it should work is, if the right-hand-side (RHS) is a conversion, the type of the new variable is a reference to the converted value, and the variable is initialized with the value of the expression. But (and here's the new part), if the RHS is not a conversion, the variable's type is the value type of the RHS (essentially, remove all literal references from the front of the type), and the variable's value is initialized to the underlying, referred value.

```
This changes other behavior today. Specifically, assignment will remove more references after this change. I'm unsure if that will cause an issue.

For example today:

	array := [5, 6, 7],
	x := array[0],	// array[0]'s type is &int; x's type is &int

x holds a reference to the 0th element of array. But after this change:

	array := [5, 6, 7],
	x := array[0],	// array[0]'s type is &int; x's type is &int

x holds a copy of the value at the 0th element of the array. In order to get the reference you need:

	array := [5, 6, 7],
	x := &int :: array[0],	// array[0]'s type is &int; x's type is &&int

Here x holds the reference to the 0th element.
```

The above is untrue. Today calls are complex too! The behavior is this: if the return type of the function is a reference, it is dereferenced, so the function is returning a value. Such a function call can be converted to a reference. But a function call that returns a _value_ type cannot be referenced. The complexity of the existing approach keeps adding up.

That said, it means that there is actually no change here when assigning a reference-returning function to a new local: it's the value that's assigned today and it will be after the change too.

* Composite literals are always literal value types that will implicitly convert to an appropriate pattern.
* Numeric and string literals are always an untyped numeber that will always convert to an appropritate pattern.
* Calls are the type of the called function (constant fold taking precedence).
** Function arguments are always converted to the type (this removes untyped constants).
* Conversions are the conversion destination type.
* Identifiers are a reference to the variable's value type.
* Top-level expressions with untyped constant type are an error.

* "Unify", as it is today (conversion + strict-unify), goes away.
* Strict unify is renamed "unify"; it matches equal types, but for type variables, and returns a binding on success.
* Implicit conversion is defined recursively and incorporates unification.

# Numeric literals

	"If the pattern's type is a literal reference type,
	the literal is the same as if with the pattern type's element type.

	Otherwise, the value is a numeric value.
	The type is an untyped integer type if an integer literal,
	otherwise it is an untyped floating point type."

# String literals
	"If the pattern's type is a literal reference type,
	the literal is the same as if with the pattern type's element type.

	Otherwise, the value is a string value.
	The type is an untyped string type."

# Compound literals


## Array
	"If the pattern's type is a literal reference type,
	the literal is the same as if with the pattern type's element type.

	If the pattern's type is a defined type,
	the literal is the same as if with the pattern type's defined type.

	If the pattern's type is a literal array type,
	the value is an array value with element values and types of
	the literal's expressions each with the pattern's element pattern.

	If the pattern's type is a single, bound type variable,
	the value is an array value.
	It is an error if there are 0 expressions.
	The value of the 0th element is the corresponding expression value
	each with a new pattern of a single, bound type variable.
	The value of each subsequent element is the value of the expression
	with a type pattern equal to the type of the 0th element.

	The type of the expression an array literal type
	with the element type of the type of the 0th element.

	Otherwise, the literal fails to match the pattern."

## Struct
	"If the pattern's type is a literal reference type,
	the literal is the same as if with the pattern type's element type.

	If the pattern's type is a defined type,
	the literal is the same as if with the pattern type's defined type.

	If the pattern's type is a literal struct type
	with fields matching name, number, and order to the literal,
	the value is a struct value with field values and types of
	the literal's expressions each with the corresponding field pattern.

	If the pattern's type is a single, bound type variable,
	the value is a struct value with fields of the literal's field names,
	and the value of each field is the corresponding expression value
	each with a new pattern of a single, bound type variable.

	The type of the literal is a literal struct type
	with the corresponding field names and types of
	those of the field values.

	Otherwise, the literal fails to match the pattern."

## Union
	"If the pattern's type is a literal reference type,
	the literal is the same as if with the pattern type's element type.

	If the pattern's type is a defined type,
	the literal is the same as if with the pattern type's defined type.

	If the pattern's type is a literal union type
	with a case corresponding to the literal's case name
	that has a type if and only if the literal has an expression,
	the value is a case value.
	If the literal has an expression, the case's value
	is the value of the expression
	with the pattern's corresponding case pattern.
	The type of the literal is the pattern's type
	with the corresponding case type replaced
	with the case value's type, if any.
	It is an error if the resulting type has bound type variables.

	If the pattern's type is a single, bound type variable,
	the value is a case value.
	If the literal has an expression, the value is a typed case
	with a case value corresponding to the expresson
	with a new pattern with a single, bound type variable.
	The type of the literal is a literal union type
	with a single case with the name of the literal's case name,
	and if the literal has an expression,
	the case has a type of the case value's type.

	Otherwise, the literal fails to match the pattern."

## Function
	"If the pattern's type is a literal reference type,
	the literal is the same as if with the pattern type's element type.

	If the pattern's type is a defined type,
	the literal is the same as if with the pattern type's defined type.

	If the pattern's type is a literal function type
	with arity matching the literal, the value is a function value.
	The type of the literal is a literal function type
	with parameter types as per the types of the pattern's parameter types
	and a return that is the type of the last expression
	of the literal with a the pattern's return type;
	but if the pattern's return type is [.], then the return type is [.]
	regardless of the last expression,
	and if there are no expressions,
	the return type is the pattern's return type.
	It is an error if there are bound type variables in the literal's type.

	If the pattern's type is a single, bound type variable,
	the value is a literal function value.
	It is an error if any of the parameters of the literal
	do not have an explicitly specified type.
	The type of the literal is a literal function type
	with parameter types as per the types of the literal
	and a return that is the type of the last expression
	of the literal with a new pattern with a single, bound type variable;
	if there are no expressions then the return type is [.].

	Otherwise, the literal fails to match the pattern."

# Identifiers
An identifier is a reference to the type of value it holds.

# Function Calls

If the function consists of only untyped arguments
and the function name corresponds to a built-in operator,
then the call is to a constant fold.
Regardless of overload candidates;
the result is the compile-time evaluation of the operation
on the operators (with [reasonable] precision, in the case of numerics)
and the result is an untyped constant type of the corresponding result.
// Probably just enumerate the built-ins here.
// Don't forget:
// 	[](string)uint8
// 	.length(string)int

A function call is the return type of the called function.

# Conversions
A conversion is the type converted to.


# Implicit conversions

An expression can implicitly convert to a pattern, giving the resulting value and type…

* If the expression's type strictly unifies with the pattern.
	=> the conversion value is the expression value,
	and its type is the pattern's type with the unification binding substitutions.

* If the expression's type is an untyped numeric constant and the pattern's type is a numeric type.
	=> the conversion value is the expression value,
	and its type is the pattern's type.

* If the expression's type is an untyped string constant and the pattern's type is a string type.
	=> the conversion value is the expression value,
	and its type is the pattern's type.

* If the expression's type is a literal reference and its element type implicitly converts to the pattern,
	=> the conversion value is the referee of the resulting value of the underlying conversion,
	and its type is the type of the reference element.

* If the expression's type is a literal reference and the type implicitly converts to its element pattern.
	=> the conversion value a new variable which stores
	a reference to the resulting value of the underlying conversion,
	and its type is a reference to the type of the pre-converted expression.

* If the expression's type is a defined type and the pattern's type is a literal type and the type's definition type literal converts to the pattern.
	=> the conversion value is the resulting value of the underlying conversion,
	and its type is the pattern's type substituted with the result
	of strictly unifying the resulting expression's type
	with the pattern's type's definition type.

* If the pattern's type is a defined type and the expression's type is a literal type and the the expression's type literal converts to the pattern's type definition type.
	=> the conversion value is the resulting value of the underlying conversion,
	and its type is the pattern's type substituted with the result
	of strictly unifying the resulting expression's type
	with the pattern's type's definition type.

* Otherwise the expression is not implicitly convertable to the pattern.

A type is a literal type if and only if:
* it is a literal reference with a literal type element
* it is a literal array type
* it is a literal struct type
* it is a literal union type

==> But conversion doesn't use "equal". Instead, it always uses strict unification.
Two types are equal if and only if:
* they are both literal reference types and their element types are equal
* they are both named built-in types with the same name
* they are both defined types with the same definition and all corresponding type arguments are equal
* they are both literal array literal types and their element types are equal
* they are both literal struct types with the same number of fields with the same names in the same order and their corresponding field types are equal
* they are both literal union types with the same number of cases with the same names and the corresponding cases are either both untyped or have equal types
* they are both literal function types with the same number of arguments and their corresponding arument types are equal and their return types are equal
* they are both type variables with the same defining type parameter
<==
Note: non-strict unification is no longer needed. It's all defined by conversion instead.

## Explicit conversion

The same as implicit with two additional rules:

1) numeric conversion
2) same defined type conversion.