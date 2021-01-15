##### Summary:
Makes the specified [graph](graphs) visible if it was previously hidden.

##### Usage at the [console](ui-elements#the-console):
`show [graph]`

##### Arguments:
* `graph` is the name of the graph. If the graph does not exist, an error is reported. If no argument is given, the currently selected graph is used.

##### Preconditions:
If the `graph` argument is not specified, a graph must be currently [selected](picking-initial-conditions#selecting-a-graph), or an error is reported.

##### At the [Python console](ui-elements#the-python-console):
The `show` command is implemented in [graphs.py](../tree/master/scigma/graphs.py) and can be called as follows:
```python
scigma.graphs.show("mf03")
```

##### Related Commands
[`delete`](delete), [`hide`](hide), [`replay`](replay), [`save`](save)