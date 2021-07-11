auto-convert to if the iface funcs are available.

iface funcs get built-in funcs that virtual dispatch through iface.

which type is the iface type?

iface (T, U) sequence :
    .length(T)int,
    [](T, int)&U,
    [](T, int, int)T


T or U? use '_'

    type U sequence [
        .length(_)int,
        [](_, int)&U,
        [](_, int, int)T
    ]

or

    type U virtual_sequence (_, U) sequence

    type printable [+=(printer, _)printer]


no '_'? any or no type is ok
mostly useless though.

    type any_type_is_ok [
        print(string) // this exists, so anything is good
    ]

    type no_type_is_ok [
        nothing_implements_this_function()
    ]

what's the empty interface type?
[] is it.
a bit confusing with empty array literal?
just make a name for it in the library:
     type any []


It is illegal to have _ appear more than once in a signature:

    // ***** this is an error.
    type illegal_eq_type [
        =(_, _)bool // error: _ appears twice in virtual definition.
    ]

    iface T equal : =(T, T)bool
    type also_illegal_type _ equal

    type this_is_ok [
         // but without reflection, this is either not be very useful
         // or it is confusing, because it probably doesn't do equality.
         =(_, this_is_ok)bool
    ]





example

    type printable [+=(printer, _)printer]
    Func print_string(ps [printable])string
    Func format(fmt string, xs [printable])string

    // hypothetical ...
    Func format(fmt string, xs ...printable)string