Iterates the current set of [[initial conditions]] and plots the resulting orbit or trajectory, creating a [[graph]]. Usage at the [console](ui-elements#the-console):

**`p[lot] [n] [name]`**
* `n` is the number of iterations to plot (default is 1)
* `name` is an identifier that will be assigned to the resulting [[graph]] (default is `trXX`, where XX is a two-digit number that is increased for each new `plot` command)

preconditions: 
* An [[ODE]] or [[iterative map]] must already have been defined.

**postconditions:** _None_

**affected by:**
* [`threads`](threads)
* [`dt`](dt)
