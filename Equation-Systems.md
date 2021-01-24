_This is the top-level page [Equation Systems](equation-systems). It has these subpages: [The Internal Parser](the-internal-parser), [Python equations](python-equations), [Analysis Modes](analysis-modes)._

SCIGMA supports two basic types of dynamical systems, namely [iterated maps](https://en.wikipedia.org/wiki/Iterated_function) and first-order [ODEs](https://en.wikipedia.org/wiki/Ordinary_differential_equation). The table below shows an example for each of those:

|[Hénon Map](https://en.wikipedia.org/wiki/H%C3%A9non_map)|[Forced Harmonic Oscillator](https://en.wikipedia.org/wiki/Harmonic_oscillator#Driven_harmonic_oscillators)|
|-|-|
|<img align="center" src="images/latex/henon.png" width=210>|<img align="center" src="images/latex/fharmosc.png" width=200>|

(note that for the Hénon map, which is a 2-dimensional system, the inverse equations, for stepping backwards, are also given). 

There are two ways to define dynamical systems: 
  * By using the [internal parser](equation-systems#internal-parser) (interactively at the [console](ui-elements#the-console), at the [equation](ui-elements/equation-panel)/[value](ui-elements/value-panel) panels, or by loading a [[SCIGMA script file]]. This is the preferred way if the equation systems are small and/or do not need a complete programming language (with arrays, loops, etc.) for their definition.
  * As a set of [Python functions](equation-systems#python-equations). If specifying the equations with the internal parser is not feasible. 

Regardless of the type of dynamical system and of the way equations are defined, SCIGMA distinguishes between these types of user defined symbols:
  * **variables**: Dynamical variables, i.e. (_x_, _y_) and (_x_, _v_) in the two examples above.
  * **parameters**: Independent parameters, which may be changed by the user, but will not change their value during iteration/integration. (_a_, _b_) and (_A_, <img src="https://render.githubusercontent.com/render/math?math=\gamma">, _k_, _m_, <img src="https://render.githubusercontent.com/render/math?math=\Omega">) in the two examples above.
  * **(constant) functions**: Functions depending on variables or parameters, _F_ and <img src="https://render.githubusercontent.com/render/math?math=\omega"> in the forced harmonic oscillator example.
  * **step/time**: _t_ is a reserved symbol for the iteration step / current time that may be used for the definition of non-autonomous systems.

All symbol names used in an equation system must begin with a letter. Starting with the second character, symbol names may contain letters, numbers and the `_` character. Therefore, `x_1`, `temp__`, `p24_A`, `aBcD` are valid names for dynamical variables, parameters or functions,  while `_x1`, `20xy`, `a&b` are not. Symbol names are case insensitive, so it is possible to have dynamical system with a variable `x`and another variable `X`. 

## The Internal Equation Parser
Using the internal parser to define a dynamical system is a good choice if
  * there is a manageable number of equations 
  * that fit onto one screen or less (including width) and
  * that do not benefit from any control structures or language constructs like loops and arrays.

One big advantage of the internal parser is the automatic symbolical calculation of the Jacobian, which is both accurate and convenient.

### Variables
A variable is defined by appending the `'` operator to the variable name and providing the right-hand side of the dynamical equation (white space characters are ignored):
<img align="right" src="images/InternalParserVariables1.png">
````
x' = x-1
````
If the symbol `x` was already defined before, the old numerical value of `x` is kept, otherwise `x` is initialized with zero. Whether the equation above is interpreted as the time-derivative of an ODE or as an iterated map, depends on the [`mode`](mode) setting (see also [Analysis Modes](equation-systems#analysis-modes)).
The current value of the variable can be set with:
<img align="right" src="images/InternalParserVariables2.png">
````
x = 0.5
````
If an iterated map is defined, it can be useful to define the inverse map as well (otherwise, [[backward stepping]] as well as looking for [[stable manifolds]] will not work). This is done by appending the `,` operator to the variable name and providing the right hand side:
<img align="right" src="images/InternalParserVariables3.png">
````
x, = x+1
````
Note that all inverse equations are ignored whenever [`mode`](mode) is not equal to `map`.

### Parameters
Assigning a value to an unused symbol creates a parameter:
<img align="right" src="images/InternalParserParameters1.png">
````
a = 2
````
Parameters are also created implicitly (initialized to zero) when symbols appear for the first time in any expression:
<img align="right" src="images/InternalParserParameters2.png">
````
x' = b*x + y
y' = -x
````
The first line creates the two parameters `b` and `y`, the second line turns the parameter `y` into a variable.

### Functions 
An assignment creates a function rather than a parameter if the right hand side contains at least one user defined symbol:
<img align="right" src="images/InternalParserFunctions1.png">
```
zSquare = z**2
```
The newly defined function `zSquare` keeps track of `z` and updates itself accordingly when `z` changes or is completely redefined. The same goes for all expressions depending on user defined symbols. Entering the following line illustrates this point:
<img align="right" src="images/InternalParserFunctions2.png">
```
z' = zSquare + a**b
```
This will promote `z` from parameter to dynamical variable. As a result, `zSquare` is not listed as constant function anymore (i.e. it is not independent of `t` and all dynamical variables) in the [equation panel](ui-elements#equation-panel). The resulting effective dynamical equation for `z` is <img src="https://render.githubusercontent.com/render/math?math=\dot{z}=z^{2} %2B z^{b}">. Redefining `b` as 
<img align="right" src="images/InternalParserFunctions3.png">
```
b = x+y
``` 
will change the effective equation to <img src="https://render.githubusercontent.com/render/math?math=\dot{z}=z^{2} %2B a^{x %2B y}">. Due to the implicit update of previous definitions, the order in which you enter a set of equations does not matter.   

### Builtin mathematical functions
Aside from the operators `+`, `-`, `*`, `/` and `**`, there are a number of mathematical functions that can be used for the definition of equations:
```
x' = (sin(x) - sqrt(y)) / pow(x, 0.1)
```
The [list of built-in functions](reference#built-in-functions) has a short description of all available mathematical functions.

### Numerical Expressions
In the absence of any user defined symbols, the internal parser acts as a simple calculator, printing the evaluation of any entered expression on the [console](ui-elements#the-console):
```
cos(0)            # prints out 1
2^(3+1)           # prints out 16
...
``` 
Whenever an expression contains user defined symbols, the `$`-operator can be used to replace any symbol by its current numerical value:
```
x = 1.2
$x/2              # prints out 0.6
y = 3
z = $(x/2 + y*3)  # assigns the value 9.6 to the parameter z
```
Please do not use the evaluation operator `$` inside a function definition, because it will yield unexpected results:
```
y = 1
z = x+$y          # equivalent to z = x+y, NOT z = x+1
```

### The Deletion Operator
The `!` operator removes the immediately following variable, parameter or function from the equation system if possible:
```
!x
```
Note that this may fail if there are other symbols depending on the symbol to be removed.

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