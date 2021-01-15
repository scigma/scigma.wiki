##### Summary:
Outputs a line of text to the [console](ui-elements#the-console), using the default color for error messages (red).

##### Usage at the console:
`errorln <text>`
* `text` is a sequence of characters that will be written to the console. After the sequence, a line break is added. If the sequence contains spaces, the whole sequence must be enclosed in double quotes (e.g. `errorln "Not cool!"`). Double quotes are not printable (when used from the console), as are generally all non-ASCII characters.    

##### At the [Python console](ui-elements#the-python-console):
The `errorln` command is implemented in [\_\_init\_\_.py](../tree/master/scigma/__init__.py) and can be called as follows:
```python
scigma.errorln("Error!")
```

##### Related Commands
[`data`](data), [`dataln`](dataln), [`error`](error), [`note`](note), [`warn`](warn), [`warnln`](warnln), [`write`](write), [`writeln`](writeln)