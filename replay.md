The `replay` command replays the specified [graph](graphs) on the screen, starting with the first point and adding another point every [`delay`](delay) seconds. Also, the last added point will be drawn with a [[special, bigger symbol]], allowing to better trace the dynamical evolution of the systems state. If the graph has only one point or if the set delay is zero, this command has no effect.

##### Usage at the [console](ui-elements#the-console):
`rep[lay] [graph]`
* `graph` is the name of the graph. If the graph does not exist, an error is reported. If no argument is given, the currently selected graph is used.

##### Preconditions:
If the `graph` argument is not specified, a graph must be currently [selected](picking-initial-conditions#selecting-a-graph), or an error is reported.

##### Affected by:
[`delay`](delay)

##### At the [Python console](ui-elements#the-python-console):
The `replay` command is implemented in [graphs.py](../tree/master/scigma/graphs.py) and can be called as follows:
```python
scigma.graphs.replay("tr01")
```

##### Related Commands
[`delete`](delete), [`hide`](hide), [`save`](save), [`show`](show)