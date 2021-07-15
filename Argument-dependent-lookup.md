Argument dependent lookup (ADL) will solve two problems in Pea:
1) The constant need to capital Import modules, and
2) Ambiguous overloads hindering inference of numeric literal types.

# Background

When doing overload resolution for a non-module-qualified identifier call, the function candidates are looked up in the current scope which includes the current module plus any capital Imported modules in the current file.

We would like to reduce the need for capital Importing. It adds many names to the current scope and risks adding more chances to make calls ambiguous. However, capital Importing is very often necessary (practically necessary, but not technally strictly necessary) today. This comes up with operators, for example. If an imported type defines operators, we want to be able to use those without needing to qualify them by module.

Consider the time module. It defines the duration type. Durations can be multiplied by integers to get new durations. For example, `10 * time#nanosecond` would make a duration that is 10 nanoseconds. If the time module is not capital Imported, we need to instead write the much more clumsy `10 time#* time#nanosecond` or `(time#*)(10, time#nanosecond)`.

In this case, capital Importing is particularly problemtic. Since durations currently have 64-bit nanosecond precision, the time package provides * for int64 and duration:

	func *(_ int64, _ duration)duration{ /* ... */}

Typically * with int64 as the first operator has only one possible function: the built-in * function, `func *(_ int64, _ int64)int64`. This means if we write `(int64 :: 5) * 6`, the only valid overload after the first argument is checked is one where the second argument is int64. We will then use int64 as the want-type when checking `6`, and we will infer it to be an int64, not the otherwise default, int.

Now, if we capital Import time, however, there are 2 * functions that begin with int64:

	func *(_ int64, _ int64)int64 // built-in
	func *(_ int64, _ duration)duration{ /* ... */} // capital Imported from time.

If we write `(int64 :: 5) * 6`, we cannot infer the type of `6`, since there are two possible overloads and they disagree on the argument type. We will fall-back to the default and infer it to be an int. The call will fail, since there is no `func *(_ int64, _ int)` function.

# Argument dependent lookup

Argument dependent lookup will add functions to the overload resolution candidate set based on the types of the argument values. It would work as follows:

> After checking a call argument, if it's type is not from the current module and is not from a module that is capital Imported into the current scope, then add all appropriately named functions from the argument type's module to the candidate set, eliminating any where the arguments checked thus-far cannot be implicitly converted to the function's paramater type.

With this, one can use the time module by lower-case importing it. Reconsider:

	(int64 :: 5) * 6

This works as expected. After checking the first argument, type int64, there is only one candidate, the built-in `func *(_ int64, _ int64)int64` function. The * function from the time package is never considered, because the time package is not capital imported and not involved in any of the argument types of the call. We will then infer the type of `6` to be to be int64.

This also works:

	(int64 :: 5) * time#nanosecond

And it works even without the clumsy module tag on the * operator. It works as follows:
After checking the first argument there is only one candidate, the built-in `func *(_ int64, _ int64)int64` function. After checking the second argument, the built-in function is eliminated, but the argument type is from a module not capital Imported into the current scope. So we will add candidate * functions from that module, eliminating any for which the currently-checked argument types do not implicitly convert to the parameter types. This will leave us with only a single remaining candidate: `func time#*(_ int64, _ time#duration)time#duration`. Which is exactly what we want.
