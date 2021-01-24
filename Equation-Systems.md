_Subpages: [The Internal Equation Parser](the-internal-equation-parser), [Python equations](python-equations), [Analysis Modes](analysis-modes)._

SCIGMA supports two basic types of dynamical systems, namely [iterated maps](https://en.wikipedia.org/wiki/Iterated_function) and first-order [ODEs](https://en.wikipedia.org/wiki/Ordinary_differential_equation). The table below shows an example for each of those:

|[Hénon Map](https://en.wikipedia.org/wiki/H%C3%A9non_map)|[Forced Harmonic Oscillator](https://en.wikipedia.org/wiki/Harmonic_oscillator#Driven_harmonic_oscillators)|
|-|-|
|<img align="center" src="images/latex/henon.png" width=210>|<img align="center" src="images/latex/fharmosc.png" width=200>|

(note that for the Hénon map, which is a 2-dimensional system, the inverse equations, for stepping backwards, are also given). 

There are two ways to define dynamical systems: 
  * By using the [internal parser](the-internal-equation-parser) (interactively at the [console](ui-elements#the-console), at the [equation](ui-elements/equation-panel)/[value](ui-elements/value-panel) panels, or by loading a [[SCIGMA script file]]. This is the preferred way if the equation systems are small and/or do not need a complete programming language (with arrays, loops, etc.) for their definition.
  * As a set of [Python functions](equation-systems#python-equations). If specifying the equations with the internal parser is not feasible. 

Regardless of the type of dynamical system and of the way equations are defined, SCIGMA distinguishes between these types of user defined symbols:
  * **variables**: Dynamical variables, i.e. (_x_, _y_) and (_x_, _v_) in the two examples above.
  * **parameters**: Independent parameters, which may be changed by the user, but will not change their value during iteration/integration. (_a_, _b_) and (_A_, <img src="https://render.githubusercontent.com/render/math?math=\gamma">, _k_, _m_, <img src="https://render.githubusercontent.com/render/math?math=\Omega">) in the two examples above.
  * **(constant) functions**: Functions depending on variables or parameters, _F_ and <img src="https://render.githubusercontent.com/render/math?math=\omega"> in the forced harmonic oscillator example.
  * **step/time**: _t_ is a reserved symbol for the iteration step / current time that may be used for the definition of non-autonomous systems.

All symbol names used in an equation system must begin with a letter. Starting with the second character, symbol names may contain letters, numbers and the `_` character. Therefore, `x_1`, `temp__`, `p24_A`, `aBcD` are valid names for dynamical variables, parameters or functions,  while `_x1`, `20xy`, `a&b` are not. Symbol names are case insensitive, so it is possible to have dynamical system with a variable `x`and another variable `X`. 

## Python Equations
Using an external Python file to define a dynamical system is a good choice if
  * there is a large number of equations which are difficult to set up (i.e. a lot of debugging), 
  * language constructs that the internal parser does not offer are much more convenient than
    the internal parse (e.g. next-neighbor relations in a chain-like system: `y'[i] = x[i-1]+x[i+1])/2`) or
  * computing the right-hand-side of the dynamical system requires special operations (disc access,
    numpy operations, ...).
While Python is much more expressive than SCIGMA's internal parser, using Python equations also has some drawbacks:
  * The Jacobian must be specified explicitly for most [[algorithms]] to work.
  * The internal parser is not available, meaning no on-the fly calculations and no ad-hoc extensions of the dynamical system are possible. 

The [`equations`](equations) command loads a set of equations from a Python script. SCIGMA scans the script for the following variables / functions:
  * `v_names` is a list of variable names:
     ```python
     v_names = ['x', 'y', 'z']
     ```
  * `v_values` is a list of initial variable values
     ```python
     v_values = [0, 0, 0] 
     ```
     If `v_values` is defined, it must have the same length as `v_names`. If `v_values` is not defined, the variables remain uninitialized.
  * `p_names` is a list of parameter names:
     ```python
     p_names = ['a', 'b', 'c']
     ```
     If `p_names` is not defined, SCIGMA assumes there are no parameters.
  * `p_values` is a list of initial parameter values
     ```python
     p_values = [0, 0, 0] 
     ```
     If `p_values` is defined, it must have the same length as `p_names`, if `p_values` is not defined, the parameters remain uninitialized.
  * `f` is a function defining the right hand side of the dynamical system. `f` can have one of these signatures:
    ```python
    def f(x, xdot):
        ...                # for autonomous systems without parameters
    def f(x, p, xdot):
        ...                # for autonomous systems with parameters
    def f(t, x, xdot):
        ...                # for non-autonomous systems without parameters
    def f(t, x, p, xdot):
        ...                # for non-autonomous systems with parameters
    ```
    SCIGMA decides on the type of system by looking at the number of arguments and the name of the first argument. Therefore, the first argument must always be `t` for non-autonomous systems. SCIGMA will 
    * pass the variables in the first argument (autonomous systems) or second argument (non-autonomous systems),
    * pass the parameters in the second or third argument and
    * expect the right hand side to be written to the third or fourth argument of `f`.

    Note that `x`, `p` and `xdot` are raw pointers to memory, so you are responsible to not access them beyond there limits, which are given by the length of the `v_names` and `p_names` lists, respectively. 
  * `fi` is a function defining the inverse of a map. If `fi` is defined, it must have the same signature as `f`, for example
    ```python
    def fi(x, xPrev)
        ...                # for autonomous systems without parameters
    ```
  * `dfdx` is a function defining the Jacobian of the dynamical system. If the Jacobian is not defined, most [[algorithms]] will not work, with the exception of [[integration of ODEs]] and [[iteration of maps]]. If `dfdx` is defined, it must have the same signature as `f`, for example 
    ```python
    def dfdx(x, jac)
        ...                # for autonomous systems without parameters
    ```
    SCIGMA expects the Jacobian in column major ordering, i.e. if there are N variables, the first N entries of `jac` contain the partial derivatives of the right hand side with respect to the first variable and so on. You do not need to provide zero elements of the Jacobian.
  * `f_names` is a list of additional function names
    ```python
    f_names = [`f`, `g`, `h`]
    ```
    If defined, these are some additional functions of interest which are computed and stored along with the variables. Other than with the internal parser, SCIGMA does not make a distinction between constant and variable functions here. 

  * `func` is a function returning the values of the additional functions of interest defined in `f_names` for a specific set of variables and parameters. Again, `func` must have the same signature as `f`:
    ```python
    def func(x, values):
        ...                # for autonomous systems without parameters
    ```
    `func` must be defined if `f_names` is defined and has at least one entry. 

### Analysis Modes
### Iterated Maps
### Ordinary Differential Equations (ODEs)
#### Stroboscopic maps
#### Poincare maps


## Examples: 
### The Henon Map
#### Internal Parser
#### Python Script
### The Forced Harmonic Oscillator
#### Internal Parser
#### Python Script