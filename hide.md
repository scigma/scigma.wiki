##### Summary:
Makes the specified [graph](graphs) invisible.

##### Usage at the [console](ui-elements#the-console):
`hide [graph]`

##### Arguments:
* `graph` is the name of the graph that will be hidden. If the graph does not exist, an error is reported. If no argument is given, the currently selected graph is used as argument.

##### Preconditions:
If the `graph` argument is not specified, a graph must be currently [selected](picking-initial-conditions#selecting-a-graph), or an error is reported.

##### At the [Python console](ui-elements#the-python-console):
The `hide` command is implemented in [graphs.py](../tree/master/scigma/graphs.py) and can be called as follows:
```python
scigma.graphs.hide("tr01")
```

##### Related Commands
[`delete`](delete), [`save`](save), [`show`](show)