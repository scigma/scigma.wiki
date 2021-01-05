This is a complete list of
* ***[special symbols](#special-symbols)*** used for the definition of dynamical equations (e.g. [[!]] or [[$]])
* ***[built-in functions](#built-in-functions)*** available for the definition of dynamical equations (e.g. `sin` or `step`). Please note that the available operators and functions for [[viewing transformations]] are _not_ exactly equivalent to the set of built-in functions: Viewing transformations must use GLSL built-in functions. Please consult [[https://www.khronos.org/registry/OpenGL-Refpages/gl4/index.php]] for a list of permitted GLSL built-in functions (i.e. all functions available for GLSL 1.50).
* ***[commands](#commands)*** and ***[options](#options)*** available at the [[console|Manual/The Console]] (e.g. the `plot` or `3d` commands and the `dt` or `point.style` options). The distinction between _commands_ and _options_ is somewhat arbitrary: Usually, a command triggers some kind of computation or visible change in the user interface, while setting an option only adjusts an internal state variable, affecting future commands only. Setting some options (like `mode`), however, will have some immediate side effects (like making new options available), though.    

## Special Symbols

| Symbol | Description | Example | 
| - | - | - |
| [[!]] | deletes an already defined dynamical variable or parameter | `!x`
| [[#|Hash Sign Comment]]| indicates a comment (everything after `#` is ignored) | `x = 10 # assigns a value of 10 to x`
| [[$]]| evaluates an expression | `$(x*y) # prints the current value of x*y`
| [['|Single Quote Operator]]| defines an equation for the time derivative (ODEs) / next map iteration | `x' = -y`
| [[,|Comma Operator]]| defines an equation for the inverse map iteration | `x, = -y`
| [[^ or **|Power Operator]]| indicates exponentiation | `(1/2^0.5 + 1/2^0.5)**2 # prints 2` 

Basic arithmetic operators, floating-point notation and parentheses work as expected: `a = (.4+1e-2)*(3.012-3.5E2)/2.2` 

## Built-in Functions

| Function | Description | Example |
| - | - | - |
| abs | absolute value, see [[https://en.cppreference.com/w/cpp/numeric/math/fabs]]| `x = abs(-3) # 3`|
| acos | arc cosine, see [[https://en.cppreference.com/w/cpp/numeric/math/acos]] | `x = acos(0) # 1.5708... (pi/2)`|
| acosh | inverse hyperbolic cosine, see [[https://en.cppreference.com/w/cpp/numeric/math/acosh]]| `x = acosh(0) # 1`|
| asin | arc sine, see [[https://en.cppreference.com/w/cpp/numeric/math/asin]] | `x = asin(0) # 0`|
| asinh | inverse hyperbolic sine, see [[https://en.cppreference.com/w/cpp/numeric/math/asinh]]| `x = asinh(0) # 0`|
| atan | arc tangent, see [[https://en.cppreference.com/w/cpp/numeric/math/atan]] |`x = atan(1) # 0.785398... (pi/4)`|
| atan2 | arc tangent, see [[https://en.cppreference.com/w/cpp/numeric/math/atan2]] |`x = atan2(1, -1) # 2.35619... (pi*3/4)`|
| atanh | inverse hyperbolic tangent, see [[https://en.cppreference.com/w/cpp/numeric/math/atanh]]| `x = atanh(0) # 0`|
| cos | cosine, see [[https://en.cppreference.com/w/cpp/numeric/math/cos]] |`x = cos(0) # 1` |
| cosh | hyperbolic cosine, see [[https://en.cppreference.com/w/cpp/numeric/math/cosh]] |`x = cosh(0) # 1` |
| exp | exponential function, see [[https://en.cppreference.com/w/cpp/numeric/math/exp]] |`x = exp(1) # 2.7182818... (e)` |
| ln | natural logarithm, see [[https://en.cppreference.com/w/cpp/numeric/math/log]] |`x = log(0) # 1` |
| log10 |||
| mod |||
| pow |||
| pulse |||
| sigmoid |||
| sign |||
| sqrt |||
| step |||
| tan |||
| tanh |||

## Options
aga
dgdas
gdsa
gasd
gasd
gsa
gas
gd
gd
asgd
gda
sgdas
gdsa
gdsa
gds
agads
gds
agds
ag
asdg

## Commands