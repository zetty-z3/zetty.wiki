# Z3 commands
A list of builtin Z3 commands.

## `echo`
`(echo "Hello World!")`

## `declare-const`
`(declare-const a Int)`

Declares a constant `a` of type `Int` with no set value.

## `declare-fun`
`(declare-fun f (Int Bool) Int)`

Declares a function taking `Int` and `Bool`, returning `Int` with no definition.

## `assert`
`(assert <assertion>)`

Pushes an assertion to the stack.

## `check-sat`

Returns `sat`, `unsat` or `unknown` for the current stack of formulae.

## `get-model`

Returns the satisfying model.

## `push`, `pop`

Pushes and pops contexts off the assertion stack. Similar to `{`, `}`