The `new` command creates a new [graphics window](ui-elements#the-graphics-window-s) in which the command was entered. It does not, however, completely end the SCIGMA session, the [Python console](ui-elements#the-python-console) still remains active, as do potential other graphics windows. 

##### Usage at the [console](ui-elements#the-console):
`n[ew]`

##### At the Python console:
The `new` command is implemented in [\_\_init\_\_.py](../tree/master/scigma/__init__.py) and can be called as follows:
```python
window = scigma.new()
```
Note that the return value is important when more than one graphics window is opened simultaneously. Most Python commands take an optional parameter identifying the window for which the command is intended, which is not necessary when there is only one window [[example]].

##### Related Commands
[`quit`](quit)