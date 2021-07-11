The current type conversion syntax has a few issues:
1) the syntax requires whitespace on both sides of :, because without the whitespace there can be ambiguity,
2) the current syntax doesn't look sufficiently distinct from keyword:function:calls:
3) it's somewhat unclear visually which term is being converted:
    `int : u - u_next * base   // just converts the leading u`

Issue 3 is primarily caused by the space requirement:
`int:u - u_next * base   // looks much more clear`


// Current
bytes := [uint8] : new(max_int_string_bytes),
bytes[i] := digits[int : (u - u_next * base)],
return: (string : bytes[i, bytes.length])

func string(u uint64, base uint64, neg bool) string {
	if: base < 2 || base > 16 then: {
		panic("bad base")
	},
	max_int_string_bytes := 65,	// 64 bits for base 2, + 1 for negation.
	digits := [uint8] : ['0', '1', '2', '3', '4', '5', '6', '7', '8', '9', 'a', 'b', 'c', 'd', 'e', 'f'],
	bytes := [uint8] : new(max_int_string_bytes),
	i := bytes.length - 1,
	while: { u >= base } do: {
		u_next := u / base,
		bytes[i] := digits[int : (u - u_next * base)],
		u := u_next,
		i := i - 1,
	},
	bytes[i] := digits[int : u],
	if: neg then: {
		i := i - 1,
		bytes[i] := '-',
	},
	return: (string : bytes[i, bytes.length])
}

// Make conversion top-level:
bytes := [uint8] : new(max_int_string_bytes),
bytes[i] := digits[int : u - u_next * base],
return: string : bytes[i, bytes.length]

func string(u uint64, base uint64, neg bool) string {
	if: base < 2 || base > 16 then: {
		panic("bad base")
	},
	max_int_string_bytes := 65,	// 64 bits for base 2, + 1 for negation.
	digits := [uint8] : ['0', '1', '2', '3', '4', '5', '6', '7', '8', '9', 'a', 'b', 'c', 'd', 'e', 'f'],
	bytes := [uint8] : new(max_int_string_bytes),
	i := bytes.length - 1,
	while: { u >= base } do: {
		u_next := u / base,
		bytes[i] := digits[int : u - u_next * base],
		u := u_next,
		i := i - 1,
	},
	bytes[i] := digits[int : u],
	if: neg then: {
		i := i - 1,
		bytes[i] := '-',
	},
	return: string : bytes[i, bytes.length])
}

// Make conversion top-level, but use ::
// I think this is the winner. It looks the nicest to me,
// and :: for type conversion has some precedence in Haskell
// (though Haskell puts the type _after_ the expression instead of before.)
bytes := [uint8] :: new(max_int_string_bytes),
bytes[i] := digits[int :: u - u_next * base],
return: string :: bytes[i, bytes.length]
x := (int, string) hash_map :: new()

func string(u uint64, base uint64, neg bool) string {
	if: base < 2 || base > 16 then: {
		panic("bad base")
	},
	max_int_string_bytes := 65,	// 64 bits for base 2, + 1 for negation.
	digits := [uint8] :: ['0', '1', '2', '3', '4', '5', '6', '7', '8', '9', 'a', 'b', 'c', 'd', 'e', 'f'],
	bytes := [uint8] :: new(max_int_string_bytes),
	i := bytes.length - 1,
	while: { u >= base } do: {
		u_next := u / base,
		bytes[i] := digits[int :: u - u_next * base],
		u := u_next,
		i := i - 1,
	},
	bytes[i] := digits[int :: u],
	if: neg then: {
		i := i - 1,
		bytes[i] := '-',
	},
	return: string :: bytes[i, bytes.length])
}

// Keep the conversion precedence, but use ::
// I think this is the winner. It looks the nicest to me,
// and :: for type conversion has some precedence in Haskell
// (though Haskell puts the type _after_ the expression instead of before.)
bytes := [uint8] :: new(max_int_string_bytes),
bytes[i] := digits[int :: u - u_next * base],
return: string :: bytes[i, bytes.length]
x := (int, string) hash_map :: new()

func string(u uint64, base uint64, neg bool) string {
	if: base < 2 || base > 16 then: {
		panic("bad base")
	},
	max_int_string_bytes := 65,	// 64 bits for base 2, + 1 for negation.
	digits := [uint8] :: ['0', '1', '2', '3', '4', '5', '6', '7', '8', '9', 'a', 'b', 'c', 'd', 'e', 'f'],
	bytes := [uint8] :: new(max_int_string_bytes),
	i := bytes.length - 1,
	while: { u >= base } do: {
		u_next := u / base,
		bytes[i] := digits[int :: (u - u_next * base)],
		u := u_next,
		i := i - 1,
	},
	bytes[i] := digits[int :: u],
	if: neg then: {
		i := i - 1,
		bytes[i] := '-',
	},
	return: string :: bytes[i, bytes.length])
}

// C-style conversion:
bytes := ([uint8]) new(max_int_string_bytes),
bytes[i] := digits[(int) u - u_next * base],
return: (string) bytes[i, bytes.length]

func string(u uint64, base uint64, neg bool) string {
	if: base < 2 || base > 16 then: {
		panic("bad base")
	},
	max_int_string_bytes := 65,	// 64 bits for base 2, + 1 for negation.
	digits := ([uint8]) ['0', '1', '2', '3', '4', '5', '6', '7', '8', '9', 'a', 'b', 'c', 'd', 'e', 'f'],
	bytes := ([uint8]) new(max_int_string_bytes),
	i := bytes.length - 1,
	while: { u >= base } do: {
		u_next := u / base,
		bytes[i] := digits[(int) (u - u_next * base)],
		u := u_next,
		i := i - 1,
	},
	bytes[i] := digits[(int) u],
	if: neg then: {
		i := i - 1,
		bytes[i] := '-',
	},
	return: (string) bytes[i, bytes.length])
}


// Make conversion top-level, but use ::
bytes := [uint8] :: new(max_int_string_bytes),
bytes[i] := digits[int :: u - u_next * base],
return: string :: bytes[i, bytes.length]
x := (int, string) hash_map :: new()

func string(u uint64, base uint64, neg bool) string {
	if: base < 2 || base > 16 then: {
		panic("bad base")
	},
	max_int_string_bytes := 65,	// 64 bits for base 2, + 1 for negation.
	digits := [uint8] :: ['0', '1', '2', '3', '4', '5', '6', '7', '8', '9', 'a', 'b', 'c', 'd', 'e', 'f'],
	bytes := [uint8] :: new(max_int_string_bytes),
	i := bytes.length - 1,
	while: { u >= base } do: {
		u_next := u / base,
		bytes[i] := digits[int :: u - u_next * base],
		u := u_next,
		i := i - 1,
	},
	bytes[i] := digits[int :: u],
	if: neg then: {
		i := i - 1,
		bytes[i] := '-',
	},
	return: string :: bytes[i, bytes.length])
}

// Use : like quotes? --- wow. no.
bytes := :[uint8]: new(max_int_string_bytes),
bytes[i] := digits[:int :u - u_next * base],
return: :string: bytes[i, bytes.length]
x := :(int, string) hash_map: new()