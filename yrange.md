The `yrange` command sets the extension of the visible region of phase/parameter space along the y axis of the [coordinate system](ui-elements#the-coordinate-system).

##### Usage at the [console](ui-elements#the-console):
`yr[ange] <min> <max>`
* `min` is the new lowest visible value on the y axis of the coordinate system (floating-point values only).
* `max` is the new highest visible value on the y axis of the coordinate system (floating-point values only).

##### At the [Python console](ui-elements#the-python-console):
The `yrange` command is implemented in [view.py](../tree/master/scigma/view.py) and can be called as follows:
```python
# note that the command is called 'y_range' rather than 'yrange'
scigma.view.y_range(-10.0, 10.0)
```

##### Related Commands
[`crange`](crange), [`xrange`](xrange), [`zrange`](zrange)

##### Related Settings:
[`axes`](axes), [`cexpr`](cexpr), [`xexpr`](xexpr), [`yexpr`](yexpr), [`zexpr`](zexpr)