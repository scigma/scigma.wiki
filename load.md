The `load` command loads a [SCIGMA command script](global-commands#running-command-scripts) or a [Python script](global-commands#running-python-scripts) and executes its content.

##### Usage at the [console](ui-elements#the-console):
`l[oad] <filepath>`        _(`filepath` argument is optional with [tkinter](https://wiki.python.org/moin/TkInter) installed)_
* `filepath` is the path of the input file. If the argument is not specified and the user has [tkinter](https://wiki.python.org/moin/TkInter) installed, a file loading dialog opens, otherwise, an error is reported. Relative paths are interpreted with respect to the current working directory of the Python interpreter. Files with the extension `*py` will be treated as Python source code, all other files will be treated as a sequence of SCIGMA [commands](reference#commands-and-settings) and [equations](the-internal-equation-parser). 

##### At the [Python console](ui-elements#the-python-console):
The `load` command is implemented in [\_\_init\_\_.py](../tree/master/scigma/__init__.py) and can be called as follows:
```python
scigma.load("myscript.dat")
```

##### Related Commands
[`equations`](equations), [`history`](history), [`session`](session)