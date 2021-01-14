Iterates the current set of [[initial conditions]] and plots the resulting orbit or trajectory. Usage at the [console](ui-elements#the-console):

**usage:** `p[lot] [n] [name]`
* `n` is the number of iterations to plot (default is 1)
* `name` is an identifier that will be assigned to the resulting [[graph]] (default is `trXX`, where XX is a two-digit number that is increased for each new `plot` command)

**output:** None

_preconditions_: An [[ODE]] or [[iterative map]] must already have been defined.

_postconditions_: None 

affected by:
* [`threads`](threads)
* [`dt`](dt)

| [console](ui-elements#the-console)&nbsp;syntax | `p[lot] [n] [name]` |
|-|-|
| arguments | <ul><li>`n` is the number of iterations to plot (default is 1)</li><li>`name` is an identifier that will be assigned to the resulting [[graph]] (default is `trXX`, where XX is a two-digit number that is increased for each new `plot` command)</li></ul> |
| output | None |
| affected by |
[`threads`](threads)
whatever
|
| preconditions | an [[ODE]] or [[iterative map]] has been defined |
| postconditions | | 