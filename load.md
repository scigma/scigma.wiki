The `load` command saves the command history of the [console](ui-elements#the-console) to a text file.

##### Usage at the console:
`history <filepath> [lines]`        _(`filepath` argument is optional with [tkinter](https://wiki.python.org/moin/TkInter) installed)_
* `filepath` is the path of the output file. If the argument is not specified and the user has [tkinter](https://wiki.python.org/moin/TkInter) installed, a file save dialog opens, otherwise, an error is reported. Relative paths are interpreted with respect to the current working directory of the Python interpreter.
* `lines` is the total number of lines to be stored in the file (counting backwards from the last entered command). If this argument is not provided, the complete history is saved. Note that commands loaded from [script files](global-commands#running-command-scripts) will appear in the history file (instead of the single [`load`](load) command).

##### At the [Python console](ui-elements#the-python-console):
The `history` command is implemented in [\_\_init\_\_.py](../tree/master/scigma/__init__.py) and can be called as follows:
```python
scigma.history("history.txt", 50)
```

##### Related Commands
[`equations`](equations), [`history`](history), [`session`](session)