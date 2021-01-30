The `plot` command iterates the current set of [[initial conditions]] and plots the resulting orbit or trajectory, creating a [[graph]].

##### Usage at the [console](ui-elements#the-console):
`p[lot] [n] [name]`
* `n` is number of points to plot (default is 1). If `n` is negative, the iteration will be backwards (using the [[inverse map]] or backwards [[integration]]).   
* `name` is an identifier that will be assigned to the resulting graph (default is `trXX`, where XX is a two-digit number that is increased for each new `plot` command).

##### Preconditions: 
* An [ODE or iterated map](equation-systems) must already have been defined.

##### Affected by these settings:
[`atol`](atol), [`color`](color), [`delay`](delay), [`dt`](dt), [`marker.size`](marker.size), [`marker.style`](marker.style), [`point.size`](point.size), [`point.style`](point.style), [`maxtime`](maxtime), [`mxiter`](mxiter), [`mode`](mode), [`nperiod`](nperiod), [`period`](period), [`rtol`](rtol), [`secdir`](secdir), [`secval`](secval), [`secdir`](secdir), [`style`](style), [`threads`](threads), [`type`](type)
* If [`mode`](mode) is `map`, the command iterates the map and plots every [`nperiod`](nperiod)-th point.
* If [`mode`](mode) is `ode`, the command integrates the differential equations for `n` time steps [`dt`](dt) and plots the trajectory.
* If [`mode`](mode) is `strobe`, the command plots every [`nperiod`](nperiod)-th point of the [stroboscopic maps](analysis-modes#stroboscopic-maps) of
the differential equations with a time interval [`period`](period) (this is effectively the same behavior
as for `ode`, with [`period`](period)*[`nperiod`](nperiod) as time step instead of [`dt`](dt)).
* If [`mode`](mode) is `Poincare`, the command constructs the [Poincaré map](analysis-modes#Poincaré-maps) for the intersection of the [`secvar`](secvar)=[`secval`](secval) plane, then iterates and plots every [`nperiod`](nperiod)-th point. [`maxtime`](maxtime) determines how far
the program will integrate before giving up on finding an intersection. [`secdir`](secdir) determines
whether the value of [`secdir`](secdir) should be increasing or decreasing at the intersection.
* [`atol`](atol), [`mxiter`](mxiter), [`rtol`](rtol) and [`type`](type) (`stiff`/`non-stiff`) are parameters that are passed on to the [ODESSA](https://dl.acm.org/doi/10.1145/42288.214371) library, which is the numerical integration backend. 
* [`color`](color), [`delay`](delay), [`marker.size`](marker.size), [`marker.style`](marker.style), [`point.size`](point.size), [`point.style`](point.style) and [`style`](style) influence the appearance of the resulting orbit/trajectory (see the description of the [[Style]] submodule).
* If [`threads`](threads) is `off`, the command only returns after all calculations have finished. If [`threads`](threads) is `on`, the command returns immediately and the trajectory/orbit is calculated in the background.

##### At the [Python console](ui-elements#the-python-console):
The `plot` command is implemented in [iteration.py](../tree/master/scigma/iteration.py) and can be called as follows:
```python
trajectory = scigma.iteration.plot(100)
namedTrajectory = scigma.iteration.plot(100, "name")
```
The command returns a [[graph pyhton dictionary]] containing the data/metadata of the plotted orbit/trajectory.

##### Related Commands
[`plot*`](plot*), [`sweep`](sweep)