
| Elixir | Elm | Elmchemy | implemented? |
| --- | --- | --- | --- |
| var | let in | let in | yes |
atom | none | Types == atoms | yes
tuple | tuples | tuples with first atom == types with params & normal tuples | yes
charlist | String | none | TBD
binary (string)  | none | String | yes
One element charlist | Char | Char | yes
integer | Int | Int | yes
float | Float | Float | yes
number | number | number | yes
none | comparable | comparable = term | 1/2
| 0 arity fun | same | same | yes 
\> 0 arity fun | curried fun | curried & multi arity funs with one definition | yes
@spec | type definition | type definition compiles to typspec | yes but buggy 
tests | tests | - - | planned 
doctest | no | one line doctest | yes
@doc | {-\| -} | {-\| -} | yes 
