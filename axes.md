<img align="right" src="images/AxesSettings.png">

The `axes` setting determines the [type of the coordinate system](viewing-transformations#types-of-coordinate-systems).
 
##### Default value: 
`xy`
##### Usage at the [console](ui-elements#the-console):
`a[xes]` _print current value_ <br>
`a[xes] <new value> ` _set new value_

Here, `<new value>` must be one of
* `xy`
* `xyc`
* `xyz`
* `xyzc`
* _(please ignore the other options offered in the drop down menu of the [[view settings panel]])_

##### Usage at the [Python console](ui-elements#the-python-console):
The `axes` setting is introduced in [view.py](../tree/master/scigma/view.py), and can be accessed as follows:
```python
# get current value
axes = scigma.view.axes()
# set new value
scigma.view.axes("xyz");
```

##### Related Commands:
[`2d`](2d), [`3d`](3d), [`crange`](crange), [`xrange`](xrange), [`yrange`](yrange), [`zrange`](zrange)

##### Related Settings:
[`cexpr`](cexpr), [`xexpr`](xexpr), [`yexpr`](yexpr), [`zexpr`](zexpr)