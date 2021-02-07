This is a complete list of
* ***[commands](#commands-and-settings)*** and ***[settings](#commands-and-settings)*** available at the [console](ui-elements#the-console) (e.g. the `plot` or `3d` commands and the `dt` or `point.style` settings). 
* ***[special symbols](#special-symbols)*** used for the definition of dynamical equations (e.g. [[!]] or [[$]]).
* ***[built-in functions](#built-in-functions)*** available for the definition of dynamical equations (e.g. `sin` or `step`). Please note that the available operators and functions for [viewing transformations](viewing-transformations) are _not_ exactly equivalent to the set of built-in functions: Viewing transformations must use GLSL built-in functions. Please consult [[https://www.khronos.org/registry/OpenGL-Refpages/gl4/index.php]] for a list of permitted GLSL built-in functions (i.e. all functions available for GLSL 1.50).

## Commands and Settings

|Submodule | Associated Commands | Associated Settings |
|-|-|-|
| [[Global Commands]] | [[data]], [[dataln]], [[error]], [[errorln]], [[history]], [[load]], [[new]], [[note]], [[pause]], [[quit]], [[reset]], [[session]], [[warn]], [[warnln]], [[write]], [[writeln]] | [[echo]], [[threads]] |
| [[Continuation]] | [[cont]] | [[a0]], [[a1]], [[ds]], [[dsmin]], [[dsmax]], [[epsl]], [[epsu]], [[epss]], [[rl0]], [[rl1]] |
| [[Equation Systems]] |  [[equations]] | [[maxtime]], [[mode]], [[nperiod]], [[period]], [[secval]], [[secvar]], [[secdir]] |
| [[Graphs]] | [[clear]], [[hide]], [[delete]], [[replay]], [[save]], [[show]] | |
| [[Fixed Points]] | [[evals]], [[evecs]], [[guess]], [[guess*]] | [[tol]] |
| [[Iteration and Integration]] | [[plot]], [[plot*]], [[rtime]] | [[atol]], [[dt]], [[mxiter]], [[rtol]], [[type]] |
| [[Invariant Manifolds]] | [[mstable]], [[mstable*]], [[munstable]], [[munstable*]] | [[alpha]], [[arc]], [[fudge]], [[eps]], [[ninit]] |
| [[Picking Initial Conditions]] | [[circle]], [[fill]], [[keep]], [[pert]], [[perts]], [[pertu]], [[pick]], [[select]], [[where]], [[which]] | |
| [[Drawing]] | [[dark]], [[light]] | [[color]], [[delay]], [[marker.size]], [[marker.style]], [[point.size]], [[point.style]], [[style]] |
| [[Sweeping]] | [[sweep]] | |
| [[Viewing Transformations]] | [[2d]], [[3d]], [[axes]], [[crange]], [[fit]], [[xrange]], [[yrange]], [[zrange]] |  [[cexpr]], [[crange.max]], [[crange.min]], [[xexpr]], [[xrange.max]], [[xrange.min]], [[yexpr]], [[yrange.max]], [[yrange.min]], [[zexpr]], [[zrange.max]], [[zrange.min]] |

## Special Symbols

| Symbol | Description | Example |
| - | - | - |
| [!](the-internal-equation-parser#the-deletion-operator) | deletes an already defined dynamical variable or parameter | `!x` |
| [[#(Hash-Sign-Comment)]] | indicates a comment (everything after `#` is ignored) | `x = 10 # assigns a value of 10 to x` |
| [$](the-internal-equation-parser#numerical-expressions) | evaluates an expression | `$(x*y) # prints the current value of x*y` |
| ['](the-internal-equation-parser#variables) | defines an equation for the time derivative (ODE) / next map iteration | `x' = x-1` |
| [,](the-internal-equation-parser#variables) | defines an equation for the inverse map iteration | `x, = x+1` |
| [^ or **](https://en.cppreference.com/w/cpp/numeric/math/pow) | indicates exponentiation | `(1/2^0.5 + 1/2^0.5)**2 # prints 2` |

Basic arithmetic operators, floating-point notation and parentheses work as expected: `a = (.4+1e-2)*(3.012-3.5E2)/2.2` 

## Built-in Functions

| Function | Description | Example |
| - | - | - |
| abs | absolute value, see [[https://en.cppreference.com/w/cpp/numeric/math/fabs]]| `abs(-3) # 3` |
| acos | arc cosine, see [[https://en.cppreference.com/w/cpp/numeric/math/acos]] | `acos(0) # 1.5708... (pi/2)` |
| acosh | inverse hyperbolic cosine, see [[https://en.cppreference.com/w/cpp/numeric/math/acosh]]| `acosh(0) # 1` | 
| asin | arc sine, see [[https://en.cppreference.com/w/cpp/numeric/math/asin]] | `asin(0) # 0` |
| asinh | inverse hyperbolic sine, see [[https://en.cppreference.com/w/cpp/numeric/math/asinh]]| `asinh(0) # 0` |
| atan | arc tangent, see [[https://en.cppreference.com/w/cpp/numeric/math/atan]] |`atan(1) # 0.785398... (pi/4)` |
| atan2 | arc tangent, see [[https://en.cppreference.com/w/cpp/numeric/math/atan2]] |`atan2(1, -1) # 2.35619... (pi*3/4)` |
| atanh | inverse hyperbolic tangent, see [[https://en.cppreference.com/w/cpp/numeric/math/atanh]]| `atanh(0) # 0` |
| cos | cosine, see [[https://en.cppreference.com/w/cpp/numeric/math/cos]] |`cos(0) # 1` |
| cosh | hyperbolic cosine, see [[https://en.cppreference.com/w/cpp/numeric/math/cosh]] |`cosh(0) # 1` |
| exp | exponential function, see [[https://en.cppreference.com/w/cpp/numeric/math/exp]] |`exp(1) # 2.7182818... (e)` |
| ln | natural logarithm, see [[https://en.cppreference.com/w/cpp/numeric/math/log]] |`log(0) # 1` |
| log10 | base 10 logarithm, see [[https://en.cppreference.com/w/cpp/numeric/math/log10]] |`log10(100) # 2` |
| mod | floating-point remainder, see [[https://en.cppreference.com/w/cpp/numeric/math/fmod]] | `mod(1.3,1.1) # 0.2` |
| pow | exponentiation, see [[https://en.cppreference.com/w/cpp/numeric/math/pow]] | `pow(2,0.5) # 1.41421...` |
| pulse | pulse(x,y) = exp(x/y)/(y*(1+exp(x/y))^2), may be used as [approximate delta function](https://en.wikipedia.org/wiki/Dirac_delta_function) (the area under the pulse is equal to 1) | `pulse (0,0.0001) # 2500` |
| sigmoid | sigmoid(x,y) = 1/(1+exp(-x/y)), may be used as [smooth step function](https://en.wikipedia.org/wiki/Sigmoid_function) | `sigmoid (-1,1) # 0.268941... (1/e)` |
| sign | sign(x) = -1 if x < 0, +1 if x > 0, 0 if x = 0, the [sign function](https://en.wikipedia.org/wiki/Sign_function) | `sign(-10.2) # -1` |
| sin | sine, see [[https://en.cppreference.com/w/cpp/numeric/math/sin]] |`sin(0) # 0` |
| sinh | hyperbolic sine, see [[https://en.cppreference.com/w/cpp/numeric/math/sinh]] |`sinh(0) # 0` |
| sqrt | square root, see [[https://en.cppreference.com/w/cpp/numeric/math/sqrt]] | `sqrt(2) # 1.41421...` |
| step |step(x,y) = 0 if x < y, 0.5 if x=y, 1 if x > y, the [Heaviside step function](https://en.wikipedia.org/wiki/Heaviside_step_function) | `step(3,2.9) # 1` |
| tan | tangent, see [[https://en.cppreference.com/w/cpp/numeric/math/tan]] |`tan(0) # 0` |
| tanh | hyperbolic tangent, see [[https://en.cppreference.com/w/cpp/numeric/math/tanh]] |`tanh(0) # 0` |

All built-in functions support symbolic differentiation (used for internal assembly of the Jacobian).
