<img align="right" src="images/ViewSettings.png">

The `xrange.max` setting is the maximum value of the currently visible range for the [expression currently displayed along the x-axis](xexpr). This value may be set together with [`xrange.min`](xrange.min) using the [`xrange`](xrange) command.
 
##### Default value: 
`1.0`
##### Usage at the [console](ui-elements#the-console):
`xrange.max` _print current value_ <br>
`xrange.max 1e3` _set new value (floating-point values only)_

##### Usage at the [Python console](ui-elements#the-python-console):
The `xrange.max` setting is introduced in [view.py](../tree/master/scigma/view.py), but it is accessed via the generic get/set mechanism in [options.py](../tree/master/scigma/options.py)
```python
# get current value
xmax = scigma.options.get("xrange.max")
# set new value
xmax = scigma.options.set("xrange.max", 1e3);
```

##### Related Settings:
[`cexpr`](cexpr), [`crange.max`](crange.max), [`crange.min`](crange.min), [`xexpr`](xexpr), [`xrange.min`](xrange.min), [`yexpr`](yexpr), [`yrange.max`](yrange.max), [`yrange.min`](yrange.min), [`zexpr`](zexpr), [`zrange.max`](zrange.max), [`zrange.min`](zrange.min)