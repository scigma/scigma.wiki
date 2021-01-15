##### Summary:
Starts at the current set of [[initial conditions]] as initial guess and looks for a [[fixed point]] of the specified [[ODE]] or [[map]], using [[Newtons method]]. On success, a [[graph]] (or a number of graphs if there were several initial conditions) is be created, and some information about the detected fixed point is written to the [console](ui-elements#the-console):

##### Usage at the console:
`g[uess] [name]`
* `name` is an identifier that will be assigned to the resulting graph if a fixed point is successfully detected (defaults are `fpXX` (for ODEs) and `ppXX` (_periodic point_, for maps), where XX is a two-digit number that is increased for each new `guess` command).

##### Preconditions: 
* An ODE or map must already have been defined.

##### Affected by:
[`atol`](atol), [`color`](color), [`dt`](dt), [`marker.size`](marker.size), [`maxtime`](maxtime), [`mxiter`](mxiter), [`mode`](mode), [`nperiod`](nperiod), [`period`](period), [`rtol`](rtol), [`secdir`](secdir), [`secval`](secval), [`secdir`](secdir), [`style`](style), [`threads`](threads), [`type`](type)
* If [`mode`](mode) is not `ode`, the command looks for a fixed point of the [`nperiod`](nperiod)-th iterate of the map. Unstable fixed points are marked with an empty square, stable fixed points are marked with a square with a dot in the center.
* If [`mode`](mode) is `ode`, the command looks for a steady state solution of the dynamical system. Unstable equilibria are marked with an empty circle, stable equilibria are marked with a circle with a dot in the center.
* [`tol`](tol) is the [[odessa]] library, which is the numerical integration backend. 
* [`color`](color), [`delay`](delay), [`marker.size`](marker.size), [`marker.style`](marker.style), [`point.size`](point.size), [`point.style`](point.style) and [`style`](style) influence the appearance of the resulting orbit/trajectory (see the description of the [[Style]] submodule).
* If [`threads`](threads) is `off`, the command only returns after all calculations have finished. If [`threads`](threads) is `on`, the command returns immediately and the trajectory/orbit is calculated in the background.

##### At the [Python console](ui-elements#the-python-console):
The `plot` command is implemented in [iteration.py](../tree/master/scigma/iteration.py) and can be called as follows:
```python
g = scigma.iteration.plot(n, name)
```
The command returns a [[graph pyhton dictionary]] containing the data/metadata of the plotted orbit/trajectory.