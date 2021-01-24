_This is a subpage of [Equation Systems](equation-systems)._

The [`equations`](equations) command loads a set of equations from a Python script. The format of the script is [described below](python-equations#format), followed by [some examples](python-equations#examples). Using an external Python file to define a dynamical system is a good choice if
  * there is a large number of equations which are difficult to set up (i.e. a lot of debugging), 
  * language constructs that the internal parser does not offer are much more convenient than
    the internal parse (e.g. next-neighbor relations in a chain-like system: `y'[i] = x[i-1]+x[i+1])/2`) or
  * computing the right-hand-side of the dynamical system requires special operations (disc access,
    [numpy](https://numpy.org) operations, etc.).

While Python is much more expressive than SCIGMA's internal parser, using Python equations also has some drawbacks:
  * The Jacobian must be specified explicitly for most [[algorithms]] to work.
  * The internal parser is not available, meaning no on-the fly calculations and no ad-hoc extensions of the dynamical system are possible. 

## Format
SCIGMA scans the script for the following variables / functions:
  * `v_names` is a list of variable names:
     ```python
     v_names = ['x', 'y', 'z']
     ```
  * `v_values` is a list of initial variable values
     ```python
     v_values = [0, 0, 0] 
     ```
     `v_values` must have the same length as `v_names`.
  * `p_names` is a list of parameter names:
     ```python
     p_names = ['a', 'b', 'c']
     ```
     If `p_names` is not defined, SCIGMA assumes there are no parameters.
  * `p_values` is a list of initial parameter values
     ```python
     p_values = [0.1, 2.3, 4.5] 
     ```
     `p_values` must have the same length as `p_names`.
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
    Note that `fi` will be ignored if [`mode`](mode) is not `map`. 
  * `dfdx` is a function defining the Jacobian of the dynamical system. If the Jacobian is not defined, most [[algorithms]] will not work, with the exception of [[integration of ODEs]] and [[iteration of maps]]. If `dfdx` is defined, it must have the same signature as `f`, for example 
    ```python
    def dfdx(x, jac)
        ...                # for autonomous systems without parameters
    ```
    SCIGMA expects the Jacobian in column major ordering, i.e. if there are N variables, the first N entries of `jac` contain the partial derivatives of the right hand side with respect to the first variable and so on. You do not need to provide zero elements of the Jacobian.
  * `dfdxi` is a function defining the Jacobian of the inverse map. If `dfdxi` is defined, it must have the same signature as `f`, for example 
    ```python
    def dfdxi(x, jaci)
        ...                # for autonomous systems without parameters
    ```
    Note that `dfdxi` will be ignored if [`mode`](mode) is not `map`. Analog to the regular Jacobian `dfdx`, the ordering of the matrix should be column major and zero elements need not be provided.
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

## Examples: 
### The Hénon Map
<img align="right" src="images/latex/henon.png" width=210>

```python
v_names = ['x', 'y']; v_values = [0, 0]
p_names = ['a', 'b']; p_values = [1.4, 0.3]

def f(x, p, xnext):
    xnext[0] = 1 - p[0]*x[0]**2 + x[1]
    xnext[1] = p[1]*x[0]

def fi(x, p, xprev):
    xprev[0] = x[1]/[p1]
    xprev[1] = -1 + x[0] + p[0]*(x[1]/p[1])**2

def dfdx(x, p, jac):
    jac[0] = -2*p[0]*x[0]
    jac[1] = p[1]
    jac[2] = 1

def dfdxi(x, p, jaci):
    jaci[1] = 1
    jaci[2] = -1/p[1]
    jaci[3] = 2*p[0]/p[1]*x[1]
```

### The Forced Harmonic Oscillator
<img align="right" src="images/latex/fharmosc.png" width=200>

```python
import math

v_names = ['x', 'v']; v_values = [0, 0]
p_names = ['gamma', 'k', 'm', 'Omega', 'A']; p_values = [0.1, 1, 1, 2, 0.1]

def omega(k,m):
    return math.sqrt(k/m)

def F(Omega, A, t):
    return A*math.sin(Omega*t)

def f(t, x, p, xdot):
    xdot[0] = x[1]
    xdot[1] = -omega(p[1],p[2])**2*x[0] - 2*p[0]*x[1] + F(p[3], p[4], t)

def dfdx(t, x, p, jac):
    jac[1] = -omega(p[1], p[2])**2
    jac[2] = 1
    jac[3] = -2*p[0]

# the definitions below are only necessary if you would like to plot
# or display the values of F and omega in the SCIGMA user interface

f_names = ['omega', 'F'] 

def func(t, x, p, values):
    values[0] = omega(p[1], p[2])
    values[1] = F(p[3], p[4], t)
```