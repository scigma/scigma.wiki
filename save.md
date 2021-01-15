##### Summary:
Saves the data of the specified [graph](graphs) to a text file (see also the description of the [file format](graphs#saving-graphs-to-disk)).

##### Usage at the [console](ui-elements#the-console):
`sav[e] [graph] [filepath]`

##### Arguments:
* `graph` is the name of the graph. If the graph does not exist, an error is reported. If no argument is given, the currently selected graph is used.
* `filepath` is the path of the output file. If the argument is not specified, the identifier of the graph is used, followed by the extension ".dat" (e.g. "tr01.dat"). Relative paths are interpreted with respect to the current working directory of the Python interpreter. 

##### Preconditions:
If the `graph` argument is not specified, a graph must be currently [selected](picking-initial-conditions#selecting-a-graph), or an error is reported.

##### At the [Python console](ui-elements#the-python-console):
The `save` command is implemented in [graphs.py](../tree/master/scigma/graphs.py) and can be called as follows:
```python
scigma.graphs.save("tr01", "myfile.txt")
```

##### Related Commands
[`delete`](delete), [`replay`](replay), [`save`](save), [`show`](show)