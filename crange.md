The `crange` command sets the lower (blue) and upper (red) limits of the color gradient, if the color gradient is enabled by setting [`axes`](axes) to `xyc` or `xyzc`. Anything outside this range will be displayed in gray.

##### Usage at the [console](ui-elements#the-console):
`cr[ange] <min> <max>`
* `min` is the new lowest visible value on the y axis of the coordinate system (floating-point values only).
* `max` is the new highest visible value on the y axis of the coordinate system (floating-point values only).

The color gradient is a linear interpolation between 
* rgb(0,0,255) / blue at `min`
* rgb(0,255,255) / cyan at `(3*min + max)/4`
* rgb(0,255,0) / green at `(min + max)/2`
* rgb(255,255,0) / yellow at `(min + 3*max)/4`
* rgb(255,0,0) / red at `max`

<img src="images/gradient.png">

##### At the [Python console](ui-elements#the-python-console):
The `crange` command is implemented in [view.py](../tree/master/scigma/view.py) and can be called as follows:
```python
# note that the command is called 'c_range' rather than 'crange'
scigma.view.c_range(-10.0, 10.0)
```

##### Related Commands
[`xrange`](xrange), [`yrange`](yrange), [`zrange`](zrange)

##### Related Settings:
[`axes`](axes), [`cexpr`](cexpr), [`xexpr`](xexpr), [`yexpr`](yexpr), [`zexpr`](zexpr)