The `zrange` command sets the extension of the visible region of phase/parameter space along the z axis of the [coordinate system](ui-elements#the-coordinate-system). Note that `zrange` only has a visible effect if the [`axes`](axes) setting is `xyz` or `xyzc`. 

##### Usage at the [console](ui-elements#the-console):
`zr[ange] <min> <max>`
* `min` is the new lowest visible value on the y axis of the coordinate system (floating-point values only).
* `max` is the new highest visible value on the y axis of the coordinate system (floating-point values only).

##### At the [Python console](ui-elements#the-python-console):
The `zrange` command is implemented in [view.py](../tree/master/scigma/view.py) and can be called as follows:
```python
# note that the command is called 'z_range' rather than 'zrange'
scigma.view.z_range(-10.0, 10.0)
```

##### Related Commands
[`crange`](crange), [`xrange`](xrange), [`yrange`](yrange)

##### Related Settings:
[`axes`](axes), [`cexpr`](cexpr), [`xexpr`](xexpr), [`yexpr`](yexpr), [`zexpr`](zexpr)