Iterates the current set of [[initial conditions]] and plots the resulting orbit or trajectory, creating a [[graph]]. Usage at the [console](ui-elements#the-console):

**`p[lot] [n] [name]`**
* `n` is the number of iterations to plot (default is 1). If `n` is negative, the iteration will be backwards (using the [[inverse map]] or backwards [[integration]]).   
* `name` is an identifier that will be assigned to the resulting [[graph]] (default is `trXX`, where XX is a two-digit number that is increased for each new `plot` command).

**preconditions**: 
* An [[ODE]] or [[iterative map]] must already have been defined.

**affected by:** [`color`](color), [`delay`](delay), [`dt`](dt), [`marker.size`](marker.size), [`marker.style`](marker.style), [`point.size`](point.size), [`point.style`](point.style), [`maxtime`](maxtime), [`mode`](mode), [`nperiod`](nperiod), [`period`](period), [`secval`](secval), [`secvar`](secvar), [`style`](style), [`threads`](threads)
* If [`mode`](mode) is `map`, the program iterates the map and plots every [`nperiod`](nperiod)-th point.
* [`dt`](dt)

* [`threads`](threads)
