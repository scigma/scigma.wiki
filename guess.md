##### Summary:
Starts at the current set of [[initial conditions]] as initial guess and looks for a [[fixed point]] of the specified [[ODE]] or [[map]], using [[Newtons method]]. On success, a [[graph]] (or a number of graphs if there were several initial conditions) is be created, and some information about the detected fixed point is written to the [console](ui-elements#the-console):

##### Usage at the console:
`g[uess] [name]`
* `name` is an identifier that will be assigned to the resulting graph if a fixed point is successfully detected (defaults is `fpXX` (for ODEs) and `ppXX` (_periodic point_, for maps), where XX is a two-digit number that is increased for each new `guess` command).

##### Preconditions: 
* An ODE or map must already have been defined.

##### Affected by:
[`atol`](atol), [`color`](color), [`dt`](dt), [`marker.size`](marker.size), [`maxtime`](maxtime), [`mxiter`](mxiter), [`mode`](mode), [`nperiod`](nperiod), [`period`](period), [`rtol`](rtol), [`secdir`](secdir), [`secval`](secval), [`secdir`](secdir), [`style`](style), [`threads`](threads), [`type`](type)
* If [`mode`](mode) is `map`, the command iterates the map and plots every [`nperiod`](nperiod)-th point.
* If [`mode`](mode) is `ode`, the command integrates the differential equations for `n` time steps [`dt`](dt) and plots the trajectory.
* If [`mode`](mode) is `strobe`, the command plots every [`nperiod`](nperiod)-th point of the stroboscopic map of
the differential equations with a time interval [`period`](period) (this is effectively the same behavior
as for `ode`, with [`period`](period)*[`nperiod`](nperiod) as time step instead of [`dt`](dt)).
* If [`mode`](mode) is `Poincare`, the command constructs a Poincare map for the intersection of the [`secvar`](secvar)=[`secval`](secval) plane, then iterates and plots every [`nperiod`](nperiod)-th point. [`maxtime`](maxtime) determines how far
the program will integrate before giving up on finding an intersection. [`secdir`](secdir) determines
whether the value of [`secdir`](secdir) should be increasing or decreasing at the intersection.
* [`atol`](atol), [`mxiter`](mxiter), [`rtol`](rtol) and [`type`](type) (`stiff`/`non-stiff`) are parameters that are passed on to the [[odessa]] library, which is the numerical integration backend. 
* [`color`](color), [`delay`](delay), [`marker.size`](marker.size), [`marker.style`](marker.style), [`point.size`](point.size), [`point.style`](point.style) and [`style`](style) influence the appearance of the resulting orbit/trajectory (see the description of the [[Style]] submodule).
* If [`threads`](threads) is `off`, the command only returns after all calculations have finished. If [`threads`](threads) is `on`, the command returns immediately and the trajectory/orbit is calculated in the background.

##### At the [Python console](ui-elements#the-python-console):
The `plot` command is implemented in [iteration.py](../tree/master/scigma/iteration.py) and can be called as follows:
```python
g = scigma.iteration.plot(n, name)
```
The command returns a [[graph pyhton dictionary]] containing the data/metadata of the plotted orbit/trajectory.