_Subpages: [The Internal Equation Parser](the-internal-equation-parser), [Python equations](python-equations), [Analysis Modes](analysis-modes)._

SCIGMA supports two basic types of dynamical systems, namely [iterated maps](https://en.wikipedia.org/wiki/Iterated_function) and first-order [ODEs](https://en.wikipedia.org/wiki/Ordinary_differential_equation). The table below shows an example for each of those:

|[Hénon Map](https://en.wikipedia.org/wiki/H%C3%A9non_map)|[Forced Harmonic Oscillator](https://en.wikipedia.org/wiki/Harmonic_oscillator#Driven_harmonic_oscillators)|
|-|-|
|<img align="center" src="images/latex/henon.png" width=210>|<img align="center" src="images/latex/fharmosc.png" width=200>|

(note that for the Hénon map, which is a 2-dimensional system, the inverse equations, for stepping backwards, are also given). 

There are two ways to define dynamical systems: 
  * By using the [internal parser](the-internal-equation-parser) (interactively at the [console](ui-elements#the-console), at the [equation](ui-elements/equation-panel)/[value](ui-elements/value-panel) panels, or by loading a [[SCIGMA script file]]. This is the preferred way if the equation systems are small and/or do not need a complete programming language (with arrays, loops, etc.) for their definition.
  * As a set of [Python functions](python-equations). If specifying the equations with the internal parser is not feasible. 

In both cases, the user must inform SCIGMA whether the entered equations should be interpreted as an [iterated map](analysis-modes#iterated-maps) or as a system of [ODEs](analysis-modes#ordinary-differential-equations-odes). This is done by adjusting the [`mode`](mode) setting to `map` or `ODE`, respectively. If the dynamical system represents an ODE, there are two additional [analyis modes](analysis-modes), namely [stroboscopic maps](analysis-modes#stroboscopic-maps)(set [`mode`](mode) to `strobe`) and [Poincaré maps](analysis-modes#Poincaré-maps)(set [`mode`](mode) to `Poincaré`). 

Regardless of the type of dynamical system and of the way equations are defined, SCIGMA distinguishes between these types of user defined symbols:
  * **variables**: Dynamical variables, i.e. (_x_, _y_) and (_x_, _v_) in the two examples above.
  * **parameters**: Independent parameters, which may be changed by the user, but will not change their value during iteration/integration. (_a_, _b_) and (_A_, <img src="https://render.githubusercontent.com/render/math?math=\gamma">, _k_, _m_, <img src="https://render.githubusercontent.com/render/math?math=\Omega">) in the two examples above.
  * **(constant) functions**: Functions depending on variables or parameters, _F_ and <img src="https://render.githubusercontent.com/render/math?math=\omega"> in the forced harmonic oscillator example.
  * **step/time**: _t_ is a reserved symbol for the iteration step / current time that may be used for the definition of non-autonomous systems.

All symbol names used in an equation system must begin with a letter. Starting with the second character, symbol names may contain letters, numbers and the `_` character. Therefore, `x_1`, `temp__`, `p24_A`, `aBcD` are valid names for dynamical variables, parameters or functions,  while `_x1`, `20xy`, `a&b` are not. Symbol names are case insensitive, so it is possible to have dynamical system with a variable `x`and another variable `X`. 
