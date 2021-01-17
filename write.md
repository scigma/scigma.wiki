The `write` command outputs some text to the [console](ui-elements#the-console), using the default color (white for [[dark]] background, black for [[light]] background).

##### Usage at the console:
`write <text>`
* `text` is a sequence of characters that will be written to the console. If the sequence contains spaces, the whole sequence must be enclosed in double quotes (e.g. `write "Hello world!"`). Double quotes are not printable, as are all non-ASCII characters.    

##### At the [Python console](ui-elements#the-python-console):
The `write` command is implemented in [\_\_init\_\_.py](../tree/master/scigma/__init__.py) and can be called as follows:
```python
scigma.write("Hello world!")
```

##### Related Commands
[`data`](data), [`dataln`](dataln), [`error`](error), [`errorln`](errorln), [`note`](note), [`warn`](warn), [`warnln`](warnln), [`writeln`](writeln)