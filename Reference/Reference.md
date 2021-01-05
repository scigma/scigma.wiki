This is a complete list of all
* ***[[commands|Manual/Basic Concepts#Commands]]*** available at the [[console|Manual/The Console]] (e.g. [[plot]] and [[3d]])
* ***[[options|Manual/Basic Concepts#Options]]*** governing the execution of commands (e.g. [[dt]] and [[point.style]])
* ***functions*** available for the definition of dynamical equations and/or viewing transformations (e.g. `sin` or `step`)
* ***operators*** available for the definition of dynamical equations (e.g. [[!]] or [[$]])

| Keyword or Symbol|Type|Description|Example 
| - |:-------------:| -|-|
| [[!]]| operator | deletes an already defined dynamical variable or parameter | `!x`
| [[#|Hash Sign Comment]]| operator | indicates a comment (everything after `#` is ignored) | `plot 100 # plots 100 points`
| [[$]]| operator | evaluates an expression | `$(x*y) # prints the current value of x*y`
| [['|Single Quote Operator]]| operator | defines an equation for the time derivative (ODEs) / next map iteration | `x' = -y`
| [[,|Comma Operator]]| operator | defines an equation for the inverse map iteration | `x, = -y`
| [[^ or **|Power Operator]]| operator | indicates exponentiation | `(1/2^0.5 + 1/2^0.5)**2 # prints 2` 

