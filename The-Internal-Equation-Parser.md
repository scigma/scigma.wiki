_This is a subpage of [Equation Systems](equation-systems)._

By default, systems of dynamical equations are specified on the [console](ui-elements#the-console) or in [script files](global-commands#running-command-scripts) in SCIGMA's own internal equation format, which is [described below](the-internal-equation-parser#format), followed by [some examples](the-internal-equation-parser#examples). Using the internal parser is a good choice if
  * there is a manageable number of equations 
  * that fit onto one screen or less (including width) and
  * that do not benefit from any control structures or language constructs like loops and arrays.

One big advantage of the internal parser is the automatic symbolical calculation of the Jacobian, which is both accurate and convenient.
If using the internal parser is not feasible for one reason or another, equations may also be specified in a [Python script](python-equations). 

## Format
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

### Builtin Mathematical Functions
Aside from the operators `+`, `-`, `*`, `/` and `**`, there are a number of mathematical functions that can be used for the definition of equations:
```
x' = (sin(x) - sqrt(y)) / pow(x, 0.1)
```
The [list of built-in functions](reference#built-in-functions) has a short description of all available mathematical functions.

### Numerical Expressions
In the absence of any user defined symbols, the internal parser acts as a simple calculator, printing the evaluation of any entered expression on the [console](ui-elements#the-console):
```
cos(0)            # prints out 1
2^(3+1)           # prints out 16 (** and ^ both denote exponentiation)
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

## Examples: 
### The Hénon Map
<img align="right" src="images/latex/henon.png" width=210>

```
x' = 1 - a*x^2 + y
y' = b*x
x, = y/b
y, = -1 + x + a*(y/b)^2
a = 1.4
b = 0.3
```

### The Forced Harmonic Oscillator
<img align="right" src="images/latex/fharmosc.png" width=200>

```
x' = v
v' = -omega^2*x - 2*gamma*v + F
omega = sqrt(k/m)
F = A*sin(Omega*t)
gamma = 0.1
k = 1
m = 1
Omega = 2
A = 0.1
```