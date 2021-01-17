The `warnln` command outputs a line of text to the [console](ui-elements#the-console), using the default color for warning messages (orange).

##### Usage at the console:
`warnln <text>`
* `text` is a sequence of characters that will be written to the console. After the sequence, a line break is added. If the sequence contains spaces, the whole sequence must be enclosed in double quotes (e.g. `warnln "Hello world!"`). Double quotes are not printable, as are all non-ASCII characters.    

##### At the [Python console](ui-elements#the-python-console):
The `warnln` command is implemented in [\_\_init\_\_.py](../tree/master/scigma/__init__.py) and can be called as follows:
```python
scigma.warnln("Don't do it!")
```

##### Related Commands
[`data`](data), [`dataln`](dataln), [`error`](error), [`errorln`](errorln), [`note`](note), [`warn`](warn), [`write`](write), [`writeln`](writeln)