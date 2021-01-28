The `quit` command closes the [graphics window](ui-elements#the-graphics-window-s) in which the command was entered. In the process, all equations and data belonging to that window are erased from memory. It does not, however, completely end the SCIGMA session, the [Python console](ui-elements#the-python-console) still remains active, as do potential other graphics windows. 

##### Usage at the [console](ui-elements#the-console):
`quit <filepath> [lines]`

##### At the Python console:
The `quit` command is implemented in [\_\_init\_\_.py](../tree/master/scigma/__init__.py) and can be called as follows:
```python
scigma.quit()
```

##### Related Commands
[`new`](new)