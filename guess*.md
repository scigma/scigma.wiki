The `guess*` command looks for a [[fixed point]] using [[Newton's method]], starting at the current set of [[initial conditions]] as initial guess. On success, a [[graph]] (or a number of graphs if there were several initial conditions) visualizing the detected fixed point(s) is created. For any type of map ([iterated](equation-systems#iterated-maps), [stroboscopic](equation-systems#stroboscopic-maps) or [Poincaré](equation-systems#Poincaré-maps)), the visualization _includes intermediate steps if_ [`nperiod`](nperiod) _is greater than 1_. Additionally, some information regarding location and stability of the detected point(s) is written to the [console](ui-elements#the-console). This command is equivalent to the [`guess`](guess) command, if [`mode`](mode) is `ode` or [`nperiod`](nperiod) is 1.

##### Usage at the console:
`g[uess]* [name]`
* `name` is an identifier that will be assigned to the resulting graph if a fixed point is successfully detected (defaults are `fpXX` (for ODEs) and `ppXX` (_periodic point_, for maps), where XX is a two-digit number that is increased for each new `guess` command).

##### Preconditions: 
* An [ODE](equation-systems#odes) or [iterated map](equation-systems#iterated-maps) must already have been defined.

##### Output (on success only):
* A list of all variable values at the fixed point(s).
* The spectrum of eigenvalues of the linearized dynamics at the fixed point(s) (or, the spectrum of [[Floquet multipliers]] of the periodic point(s)) - here are some examples:
    - `1RS / 2CU`: one real stable eigenvalue / Floquet multiplier, two complex-conjugate unstable eigenvalues / Floquet multipliers.
    - `1RN / 1RU / 2CS`: one real neutral eigenvalue / Floquet multiplier , one real unstable eigenvalue / Floquet multiplier, two complex-conjugate stable eigenvalues / Floquet multipliers.

##### Affected by these settings:
[`atol`](atol), [`color`](color), [`dt`](dt), [`marker.size`](marker.size), [`maxtime`](maxtime), [`mxiter`](mxiter), [`mode`](mode), [`nperiod`](nperiod), [`period`](period), [`rtol`](rtol), [`secdir`](secdir), [`secval`](secval), [`secdir`](secdir), [`style`](style), [`threads`](threads), [`type`](type)
* If [`mode`](mode) is not `ode`, the command looks for a fixed point of the [`nperiod`](nperiod)-th iterate of the map. Unstable fixed points are marked with an empty square, stable fixed points are marked with a square with a dot in the center.
* If [`mode`](mode) is `ode`, the command looks for a steady state solution of the dynamical system. Unstable equilibria are marked with an empty circle, stable equilibria are marked with a circle with a dot in the center.
* [`tol`](tol) is the tolerance of [[Newton's method]]
* [`atol`](atol), [`mxiter`](mxiter), [`rtol`](rtol) and [`type`](type) (`stiff`/`non-stiff`) are parameters that are passed on to the [[odessa]] library, which is the numerical integration backend (used if [`mode`](mode) is `strobe` or `Poincare`).  
* [`period`](period) is used to construct the [stroboscopic map](equation-systems#stroboscopic-maps) if [`mode`](mode) is `strobe`
* [`maxtime`](maxtime), [`secdir`](secdir), [`secval`](secval) and [`secdir`](secdir) are used to construct the [Poincaré map](equation-systems#Poincaré-maps) if [`mode`](mode) is `Poincare`
* [`color`](color) and [`marker.size`](marker.size) affect the size and color of the markers mentioned above (see also the description of the [[Style]] submodule).
* If [`threads`](threads) is `off`, the command only returns after all calculations have finished. If [`threads`](threads) is `on`, the command returns immediately while still searching for fixed points in the background.

##### At the [Python console](ui-elements#the-python-console):
The `guess*` command is implemented in [guessing.py](../tree/master/scigma/guessing.py) and can be called as follows:
```python
fixedPoint = scigma.guessing.guess(showall=True)
namedFixedPoint = scigma.guessing.guess("name", showall=True) 
```
The command returns a [[graph python dictionary]] (or a list of such dictionaries) containing the data/metadata of the found fixed point.

##### Related Commands
[`guess`](guess)