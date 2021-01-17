The **`data`** command outputs some text to the [console](ui-elements#the-console), using the default color for numerical data (dark green).

##### Usage at the console:
`data <text>`
* `text` is a sequence of characters that will be written to the console. If the sequence contains spaces, the whole sequence must be enclosed in double quotes (e.g. `data "Hello world!"`). Double quotes are not printable, as are all non-ASCII characters.    

##### At the [Python console](ui-elements#the-python-console):
The `data` command is implemented in [\_\_init\_\_.py](../tree/master/scigma/__init__.py) and can be called as follows:
```python
scigma.data("1234.56")
```

##### Related Commands
[`dataln`](dataln), [`error`](error), [`errorln`](errorln), [`note`](note), [`warn`](warn), [`warnln`](warnln), [`write`](write), [`writeln`](writeln)