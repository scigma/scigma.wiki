The `equations` command loads a Python file containing a predefined set of equations. This turns off the [internal parser](equations-systems#the-internal-equation-parser) until the next [`reset`](reset) command. 

##### Usage at the console:
`eq[uations] <filepath>`        _(`filepath` argument is optional with [tkinter](https://wiki.python.org/moin/TkInter) installed)_
* `filepath` is the path of the input file. If the argument is not specified and the user has [tkinter](https://wiki.python.org/moin/TkInter) installed, a file open dialog opens, otherwise, an error is reported. Relative paths are interpreted with respect to the current working directory of the Python interpreter. Please consult the documentation of the [Python equation format](equation-systems#python-equations) for further information on the expected structure of the input file.

##### At the [Python console](ui-elements#the-python-console):
The `equations` command is implemented in [equations.py](../tree/master/scigma/equations.py) and can be called as follows:
```python
scigma.equations.python("ode.py")
```

##### Related Commands
[`load`](load)