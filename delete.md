##### Summary:
Deletes a single [graph](graphs).

##### Usage at the [console](ui-elements#the-console):
`del[ete] [graph]`

##### Arguments:
* `graph` is the name of the graph. If the graph does not exist, an error is reported. If no argument is given, the currently selected graph is deleted.

##### Preconditions:
If the `graph` argument is not specified, a graph must be currently [selected](picking-initial-conditions#selecting-a-graph), or an error is reported.

##### At the [Python console](ui-elements#the-python-console):
The `delete` command is implemented in [graphs.py](../tree/master/scigma/graphs.py) and can be called as follows:
```python
scigma.graphs.delete("fp05")
```

##### Related Commands
[`clear`](clear), [`hide`](hide), [`replay`](replay), [`save`](save), [`show`](show)