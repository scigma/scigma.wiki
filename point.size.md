<img align="right" src="images/DrawingSettings.png">

The `point.size` setting determines the point size (in pixels) of newly created [[graphs]] with multiple points (with the exception of [[continuation branches]] - for these, the point size is handled by the [`cont`](cont) command). This setting only takes effect if [`style`](style) is set to `points`. 
 
##### Default value: 
`8.9`
##### Usage at the [console](ui-elements#the-console):
`point.size` _print current value_ <br>
`point.size 3.5 ` _set new value (positive floating-point values only)_

##### Affects these commands:
[`mstable`](mstable), [`mstable*`](mstable*), [`munstable`](munstable), [`munstable*`](munstable*), [`plot`](plot), [`plot*`](plot*), [`sweep`](sweep) 

##### Usage at the [Python console](ui-elements#the-python-console):
The `point.size` setting is introduced in [style.py](../tree/master/scigma/style.py), but it is accessed via the generic get/set mechanism in [options.py](../tree/master/scigma/options.py)
```python
# get current value
size = scigma.options.get("point.size")
# set new value
scigma.options.set("point.size", 3);
```
##### Related Settings:
[`color`](color), [`marker.size`](marker.size), [`marker.style`](marker.style), [`point.style`](point.style), [`style`](style)