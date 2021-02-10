The `xrange` command sets the extension of the visible region of phase/parameter space along the x axis of the [coordinate system](ui-elements#the-coordinate-system).

##### Usage at the [console](ui-elements#the-console):
`xr[ange] <min> <max>`
* `min` is the new lowest visible value on the x axis of the coordinate system (floating-point values only).
* `max` is the new highest visible value on the x axis of the coordinate system (floating-point values only).

##### At the [Python console](ui-elements#the-python-console):
The `xrange` command is implemented in [view.py](../tree/master/scigma/view.py) and can be called as follows:
```python
# note that the command is called 'x_range' rather than 'xrange'
# due to a name collision with a Python keyword
scigma.view.x_range(-10.0, 10.0)
```

##### Related Commands
[`crange`](crange), [`yrange`](yrange), [`zrange`](zrange)

##### Related Settings:
[`axes`](axes), [`cexpr`](cexpr), [`xexpr`](xexpr), [`yexpr`](yexpr), [`zexpr`](zexpr)