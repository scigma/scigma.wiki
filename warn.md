The `warn` command outputs some text to the [console](ui-elements#the-console), using the default color for warning messages (orange).

##### Usage at the console:
`warn <text>`
* `text` is a sequence of characters that will be written to the console. If the sequence contains spaces, the whole sequence must be enclosed in double quotes (e.g. `warn "Hello world!"`). Double quotes are not printable, as are all non-ASCII characters.    

##### At the [Python console](ui-elements#the-python-console):
The `warn` command is implemented in [\_\_init\_\_.py](../tree/master/scigma/__init__.py) and can be called as follows:
```python
scigma.warn("Don't do it!")
```

##### Related Commands
[`data`](data), [`dataln`](dataln), [`error`](error), [`errorln`](errorln), [`note`](note), [`warnln`](warnln), [`write`](write), [`writeln`](writeln)